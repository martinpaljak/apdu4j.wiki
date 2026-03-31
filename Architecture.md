# Omelettes and Mimosas with Smart Cards

Smart card programming hasn't changed much since the late 80s. You still send bags of bytes and get bags of bytes back.
The bytes have a specific archaic structure (APDU-s, defined in ISO 7816-4), and there's a surprising amount of
bit-fiddling involved even in 2026. What has changed is how we can structure the code around it.

`apdu4j` tackles this in three layers. Reader management handles the physical connection - finding a reader, connecting
to a card, negotiating a protocol. The transport stack (`BIBO`, `BIBOSA`, `StatefulBIBO`) handles getting bytes there
and back with protocol handling, logging, and secure channel wrapping. Apdulette handles the application logic -
describing what to say to a card and how to interpret the response, as composable type-safe recipes. All three share
a typed `Preferences` system that threads configuration and discovered facts through the entire stack.

> **Etymology**
>
> _Apdulette_ is a portmanteau of APDU, omelette, and applet. The culinary theme runs deep - the API has
> `Recipe`-s, `Chef`-s, a `Cookbook`, and `Dish`-es. _BIBOSA_ is short for BIBO Stack Application, and yes, it
> rhymes with mimosa. The name fits the family, but the resemblance to cocktails ends there.

## PC/SC and Reader Management

PC/SC is the ages-old desktop C API for enumerating smart card readers and talking to cards. `javax.smartcardio` is the
Java adaptation. [jnasmartcardio](https://github.com/jnasmartcardio/jnasmartcardio) is the JNA re-implementation that
fixes the many bugs in SunPCSC. `apdu4j` uses jnasmartcardio as the preferred provider and adds per-reader
single-threaded executors on top, so PC/SC operations for a given reader never race.

`CardBIBO` bridges the gap - it wraps a `javax.smartcardio.Card` as a `BIBO`, handling logical channels transparently
by inspecting the CLA byte. From this point on, the rest of the stack doesn't know or care whether bytes come from
PC/SC, Android NFC, OpenMobileAPI, or a test mock.

The `Readers` class provides a fluent API for the ceremony of finding a reader and connecting:

```java
Readers.select("Identiv")
    .withCard()
    .protocol("T=1")
    .log(System.out)
    .run(bibo -> bibo.transmit(new CommandAPDU(0x00, 0xA4, 0x04, 0x00)));
```

`select()` returns a `ReaderSelector` that chains filtering, configuration, and execution. `withCard()` filters to
readers that have a card present. `run()` manages the full connect-execute-disconnect lifecycle and hands you an
`APDUBIBO`. For access to the transport metadata, `open()` hands you a `BIBOSA` instead:

```java
Readers.select().withCard().open(stack -> {
    var protocol = stack.preferences().valueOf(Readers.NEGOTIATED_PROTOCOL);
    return new APDUBIBO(stack).transmit(cmd);
});
```

For continuous operation, `whenReady()` blocks until a card appears, and `onCard()` fires for every card tap - useful
for kiosk-style readers and NFC. Modern environments like Android NFC have no notion of PC/SC, but the `BIBO` concept
carries through. `apdu4j-core` works in all of these - PC/SC is optional via `apdu4j-pcsc`.

For apdulette recipes, `KitchenManager` extends this pattern. `PCSCKitchenManager` binds recipes to PC/SC readers,
providing a `ChefSession` with a configured `SousChef` and the accumulated preferences from the transport stack:

```java
var km = new PCSCKitchenManager(Readers.select().withCard(), prefs);

// Single operation - teppanyaki style, chef cooks right in front of you
km.teppanyaki(session -> {
    var secured = session.wrap(s -> s.then(secureChannelMiddleware));
    return secured.cook(recipe, session.preferences());
});

// Continuous - kitchen pass, one dish per tap
km.kitchenPass(recipe, dish -> handle(dish), (p, err) -> log(err));
```

## The Transport Stack

### BIBO - Bytes In, Bytes Out

> [!IMPORTANT]
> Smart cards are simple - _"Bytes In, Bytes Out"_ state machines.

`BIBO` is the core transport interface: send bytes, receive bytes (or an exception). That's it.

```java
byte[] transceive(byte[] bytes) throws BIBOException;
```

This maps to `SCardTransmit` in PC/SC, `CardChannel.transmit()` in `javax.smartcardio`, `IsoDep.transceive()`
on Android. The technical requirements for implementing a `BIBO` are intentionally left undefined - could be a
UNIX pipe, UDP, JSON over HTTP, Bluetooth LE, or a mock for testing.

BIBO decorators combine like Unix pipes - each layer wraps the next, processing bytes:

```
App -> LoggingBIBO -> GetResponseWrapper -> CardBIBO -> PC/SC
          |                   |                 |
       log APDU         chain 61xx         SCardTransmit
```

Chain with `then()`:

```java
var bibo = transport
        .then(GetResponseWrapper::wrap)
        .then(b -> LoggingBIBO.wrap(b, System.out));
```

This covers the "getting bytes there and back" part. But smart card interactions also need context - what protocol
did we negotiate? What's the max command size? Is there a secure channel eating into that budget?

### Preferences - Knowing the Guest

What makes a good restaurant great isn't just the food - it's knowing the guests. The chef adapts the recipe to
your taste, but stays in control. A good barman remembers what the regulars drink. Both work from the same knowledge
of the guest, and it grows through the evening.

`Preferences` works the same way. It's a typed, immutable bag of cross-cutting configuration that threads through
both the transport stack and the recipe chain. Nobody owns it. Everyone reads it, some refine it.

Two kinds of knowledge about a guest:

```java
// Tunable: the guest's stated preference, any layer can refine
var BLOCK_SIZE = Preference.of("gp.block.size", Integer.class, 255, false);

// Fact: discovered via interaction, readonly once set
var SCP_VERSION = Preference.parameter("gp.scp.version", GPSecureChannelVersion.class, true);
```

`Preference.Default` has a sensible default value - `get()` always returns something. Think of it as "how spicy?"
with a house default. `Preference.Parameter` has no default - it's a fact you learn about the guest. "Allergic to
gluten" is readonly once discovered. You can't un-discover it, and no downstream layer should try to overwrite it.

The `Preferences` bag itself is immutable, copy-on-write:

```java
var prefs = new Preferences()
    .with(BLOCK_SIZE, 200)
    .with(STATUS_USE_TAGS, true);

int bs = prefs.get(BLOCK_SIZE);              // 200 (or default 255 if not set)
var merged = prefs.merge(other);             // safe: skips readonly conflicts
```

External configuration resolves through `PreferenceProvider` - environment variables, system properties, or
a plain map. `GP_BLOCK_SIZE=200` in the environment, `-Dgp.block.size=200` as a JVM property, or
`.with(BLOCK_SIZE, 200)` in code all resolve to the same typed value.

> [!NOTE]
> Preferences are for cross-cutting concerns - values that multiple unrelated subsystems read or refine.
> `BLOCK_SIZE` is a Preference because SCP crypto, `load()`, and `store_data_blob()` all need it and none of
> them own it. `AID packageAID` in `install_for_load()` is a regular parameter. See
> [PREFS.md](https://github.com/martinpaljak/apdu4j/blob/master/PREFS.md) for the full design rationale.

### BIBOSA - Transport with Typed Metadata

Plain BIBO decorators are stateless byte pipes - great for logging, protocol handling, and session recording. But
some layers need to communicate metadata to the layers above. A secure channel wraps the transport AND reduces
the effective block size. The card's ATR tells you what protocol was negotiated. These facts need to travel with
the transport.

`BIBOSA` wraps a `BIBO` with a `Preferences` sidecar. It implements `BIBO`, so it drops in anywhere a plain
transport is expected, but it also carries typed metadata that accumulates as you build the stack.

Two composition patterns:

```java
var stack = new BIBOSA(transport)
        .then(GetResponseWrapper::wrap)      // Function<BIBO, BIBO> - preferences unchanged
        .then(secureChannelMiddleware);       // BIBOMiddleware - wraps transport AND adds preferences
```

A plain `Function<BIBO, BIBO>` wrapper (like `GetResponseWrapper`) passes preferences through untouched - it only
cares about bytes. A `BIBOMiddleware` receives the entire `BIBOSA` (transport + accumulated preferences), and
returns a new one with potentially different transport AND enriched preferences:

```java
BIBOMiddleware secureChannel = stack -> {
    var session = openSecureChannel(stack.bibo(), keys);
    var blockSize = stack.preferences().get(BLOCK_SIZE);
    var available = blockSize - macLength;  // SCP eats into the budget
    return new BIBOSA(session, stack.preferences().with(BLOCK_SIZE, available));
};
```

For runtime-conditional composition, `adapt()` reads the accumulated preferences to decide which middleware to
apply next:

```java
stack.then(initUpdateMiddleware)                              // sets SCP_VERSION
     .adapt(prefs -> createWrapper(prefs.get(SCP_VERSION)));  // picks SCP02 vs SCP03
```

The design is inspired by WSGI's environ dict - each middleware can read what's below it and contribute facts
for what's above.

### StatefulBIBO - Secure Channel State

Stateless decorators like `GetResponseWrapper` transform one APDU at a time with no memory between calls. Secure
channels need the opposite: state that evolves with every command-response cycle. Encryption counters increment,
chaining values update, MACs accumulate.

`StatefulBIBO<S>` threads a typed state `S` through pluggable `Wrap` and `Unwrap` functions on each `transceive`.
Wrap transforms the outgoing command and evolves state. Unwrap transforms the incoming response and evolves state
again. One atomic cycle:

```java
var scp = new StatefulBIBO<>(transport, initialState,
    (cmd, state) -> { /* add MAC, increment counter, return wrapped cmd + new state */ },
    (resp, state) -> { /* verify RMAC, return unwrapped resp + new state */ });
```

State commits only after the full wrap-send-unwrap cycle completes. If the transport throws or unwrap fails, the
counter stays at its pre-cycle value - no desync with the card. In practice, the SCP factory wraps the result in
`BIBOSA` to attach the adjusted block size:

```java
var secured = new BIBOSA(scp, prefs.with(BLOCK_SIZE, computeAvailable(session)));
```

## Apdulette - Cooking with Smart Cards

The kitchen metaphor gets literal here. A `Recipe<T>` is a pure
description of a card interaction that produces a value of type `T`. It's a blueprint - no I/O happens, no APDU-s
are generated, no bytes fly, until a `Chef` executes it. Think of it as writing down a recipe versus actually
cracking eggs.

> [!TIP]
> A `Recipe` does not contain APDU-s. It contains a blueprint of **how to generate** the APDU-s once
> a `Chef` actuates the recipe with `Preferences`.

See also the [Apdulette](Apdulette) page for the high-level mental model.

### Composition

Recipes compose:

```java
Recipe<byte[]> readAfterSelect = Cookbook.data(selectCmd)
        .map(fci -> fci.length)
        .then(len -> Cookbook.data(new CommandAPDU(0x00, 0xB0, 0x00, 0x00, len)));
```

`then()` chains a dependent operation on the result (monadic flatMap). `map()` transforms the result without
card I/O. `and()` sequences two recipes, discarding the first result.

Because `Recipe.prepare()` takes `Preferences`, the same recipe adapts to different card configurations without
rewriting. `Cookbook.send()` defers APDU construction to prepare-time:

```java
var recipe = Cookbook.send(
        prefs -> new CommandAPDU(0x00, 0xB0, 0x00, 0x00, prefs.get(READ_LENGTH)),
        Cookbook.expect(0x9000));
```

### The Kitchen Staff

`SousChef` is the real-time executor - it takes a `Recipe<T>`, applies
`Preferences`, and runs a trampoline loop: prepare the recipe, transmit commands, let the taster - which receives both the responses and the current preferences - decide what happens next.

```java
var chef = new SousChef(bibo);
var result = chef.cook(recipe, prefs);

// Or get the result with accumulated preferences:
var dish = chef.serve(recipe, prefs);
var discoveredFact = dish.preferences().valueOf(SOME_PARAMETER);
```

`MiseEnPlaceChef` is the dry-run executor - it runs recipes using declared expected responses instead of real card
I/O. Useful for pre-validating recipe structure, generating APDU sequences, or testing without hardware.

### The Cookbook

`Cookbook` provides static methods for common patterns:

```java
Cookbook.send(cmd)                   // send command, check 9000
Cookbook.send(cmd, 0x9000)           // send command, check specific SW
Cookbook.data(cmd)                   // send, extract response data on 9000
Cookbook.uid()                       // GET DATA for card UID
```

These are the building blocks you compose into larger workflows. Domain-specific cookbooks extend this vocabulary -
a GlobalPlatform cookbook adds `authenticate()` and `load()`, an EMV cookbook adds `readRecord()`, each building on
the same primitives.

### When Things Go Wrong

The taster returns a `Verdict` with three judgments: `Ready<T>` (done, here's the dish), `NextStep<T>` (continue with
a new recipe, optionally enriching preferences), and `Error<T>` (unexpected SW, carries the full `ResponseAPDU`
for diagnostics).

Errors are scoped and composable:

```java
// Try primary, fall back to secondary
var recipe = Cookbook.send(selectPrimary)
        .orElse(Cookbook.send(selectSecondary));

// Probe without aborting the chain
var recipe = Cookbook.uid().optional()
        .then(opt -> opt.isPresent()
            ? Recipe.premade("UID: " + HexUtils.bin2hex(opt.get()))
            : Recipe.premade("no UID support"));

// Try several alternatives
var recipe = Cookbook.firstOf(List.of(
        Cookbook.send(selectAid1),
        Cookbook.send(selectAid2),
        Cookbook.send(selectAid3)));
```

Unhandled errors throw `KitchenDisaster`. Error handlers are scoped to their step - downstream continuations
are not affected by upstream handlers.

## Two Axes of Preferences

Preferences thread through the system on two independent axes.

### Vertical: the recipe chain

`Chef.serve()` returns a `Dish` with both the result and accumulated preferences. Callers thread preferences
through sequential recipe execution - pre-auth recipes discover card facts, post-auth recipes consume them.
Preferences also reach the taster at evaluate-time - when the chef calls `taster.apply(responses, currentPrefs)`,
the taster sees the same accumulated preferences that were used to prepare the recipe. A recipe can build commands
from preferences at prepare-time and interpret the responses using those same preferences at evaluate-time.

```java
// Each step enriches the preferences bag with discovered facts
Recipe<Preferences> discover = locate_isd(extraAIDs)
    .then(p -> fold_data(p, CPLC, 0x9F, 0x7F, true))
    .then(p -> fold_data(p, IIN, 0x00, 0x42, false))
    .then(p -> fold_data(p, CIN, 0x00, 0x45, false))
    .then(p -> fold_data(p, CARD_DATA, 0x00, 0x66, false));
```

Each `fold_data` sends one APDU, folds the result into the bag as a readonly `Parameter`, and passes the
enriched bag forward. By the end, all card facts live in one typed container. CPLC can't be overwritten
once discovered - the kitchen learned something permanent about this guest.

### Horizontal: the transport stack

Each middleware layer refines what's technically possible. The card reports a maximum block size of 239 bytes.
The secure channel eats 17 bytes for MAC and encryption padding. The load recipe reads the final value at
prepare-time and chunks accordingly:

```
255 (default) -> 239 (card limit) -> 222 (after SCP03) -> chunks
```

Each layer refines a value it doesn't own. The recipe that chunks data doesn't know about SCP overhead. The SCP
factory doesn't know about card-specific limits. They both just read and write `BLOCK_SIZE`, and the
`Preferences` bag carries the refined value through.

### Where they meet

The barman and the chef both consult the same guest card. Transport layers discover card facts (ATR, protocol,
max block size) that flow into `Preferences`. Recipe chains discover application facts (CPLC, key info, SCP
version) that also flow into `Preferences`. A recipe can read a fact that a transport middleware set, and vice
versa. One typed, immutable bag of knowledge about this particular card, growing through the interaction.

## Putting It All Together

A complete interaction, from transport setup to recipe execution:

```java
// The guest's stated preferences (from environment, CLI, or code)
var prefs = Preferences.fromEnvironment(BLOCK_SIZE, PROTOCOL)
        .with(STATUS_USE_TAGS, true);

// Build the transport stack - each layer contributes metadata
var stack = new BIBOSA(cardTransport)
        .then(GetResponseWrapper::wrap)              // protocol handling
        .then(b -> LoggingBIBO.wrap(b, System.out))  // debug trace
        .then(secureChannelMiddleware);               // wraps + adjusts BLOCK_SIZE

// Compose the recipe
var recipe = Cookbook.send(selectISD)
        .then(fci -> authenticate(keys))
        .then(auth -> installForLoad(packageAID))
        .then(receipt -> load(capFileBytes));          // reads BLOCK_SIZE at prepare-time

// Let the chef cook
var chef = new SousChef(stack);
var dish = chef.serve(recipe, stack.preferences().merge(prefs));
```

The same recipe works whether the transport is PC/SC with SCP03, a mock for unit testing, or a remote proxy
over HTTP. The preferences flow through - from environment to transport stack to recipe chain - and each layer
reads what it needs, contributes what it learns, and stays decoupled from the rest.

### Testing without hardware

Record a session with `DumpingBIBO`, replay it in tests with `MockBIBO.fromDump()`. Or use `MiseEnPlaceChef`
to dry-run recipes with synthetic expected responses - validate the entire recipe chain without touching a card:

```java
var mock = MockBIBO.fromDump(getClass().getResourceAsStream("/card.dump"));
var chef = new SousChef(mock);
var result = chef.cook(recipe, prefs);
```

The decoupling between recipe composition and execution is the whole point - describe what you want from the
card, let someone else worry about how the bytes get there and back.

## Background

Smart cards have been around since the late 80s and have accumulated a fair share of archaic cruft. ISO 7816-3
[dates back to 1989](https://www.iso.org/standard/14734.html) and cards still look a lot like computers from
that era - counted kilobytes of memory, bit-level protocol negotiation, and a command-response model that
predates HTTP.

Over 25 years of writing smart card code in C, Python, Java (Card), JavaScript, Scala and others, the same
patterns keep appearing: construct APDU-s from parameters, handle per-card quirks, layer protocol handling,
parse responses. The specifics vary wildly - [tortilla espanola](https://en.wikipedia.org/wiki/Spanish_omelette),
[tamagoyaki](https://en.wikipedia.org/wiki/Tamagoyaki), and a French omelette are all "eggs" but each subtly
different.

These abstractions exist to make the patterns composable, testable, and type-safe, while still handling the
real-world mess of T=0 vs T=1, short vs extended APDU-s, per-card bugs, and whatever creative interpretation
of the specs your card vendor decided to ship.

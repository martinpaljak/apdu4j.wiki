# Apdulette

> The mental model for composable smart card interactions.

Smart card programming is fundamentally imperative - send a command, check the response, decide what to
do next, repeat. Apdulette turns this inside out. Instead of writing the control flow yourself, you
describe what you want from the card as a value - a `Recipe` - and let someone else handle the execution.

Think of it as writing a recipe on paper versus actually cracking eggs. The paper doesn't cook anything.
It's a description of a process, not the process itself. You can copy it, hand it to someone else, combine
it with another recipe, or file it away. It only becomes real when someone walks into a kitchen and starts
following the steps.

## Three concepts

A `Recipe<T>` is a lazy, composable description of a card interaction that produces a value of type `T`.
Composing recipes does zero I/O - you're just building up a program. Recipes chain with `then()`, where
the next step can depend on the previous result. They branch with `orElse()` and `recover()` for error
handling. They combine with `map()` for pure transformations. The same recipe works whether the card is
real hardware, a simulator, or a recorded session - the recipe doesn't know and doesn't care.

A `Chef` is the interpreter. It takes a recipe and actually runs it - transmitting APDUs, reading
responses, following the verdicts. Different chefs execute differently: `SousChef` talks to a real card,
`MiseEnPlaceChef` dry-runs with expected responses for testing. The separation is the whole point - the
protocol logic lives in the recipe, not in the execution machinery.

A `Cookbook` is the vocabulary. It provides the building blocks you compose recipes from - `send()`,
`data()`, `gather()` - and the combinators for assembling them - `sequence()`, `firstOf()`,
`traverse()`. Domain-specific cookbooks extend this base vocabulary with higher-level operations. A
GlobalPlatform cookbook adds `authenticate()` and `load()`. An EMV cookbook adds `readRecord()` and
`getProcessingOptions()`. Each builds on the same primitives.

## The key insight

The separation of description from execution gives you three things for free.

**Composability.** Small recipes snap together into complex protocols without callback hell. "Select this
AID, then authenticate, then load a CAP file" reads like a sentence in code, and each piece is independently
testable and reusable.

**Testability.** Swap the chef, not the protocol logic. Record a real card session, replay it against your
recipes, and verify that the protocol logic handles every response correctly - without touching hardware.

**Dynamic branching.** A recipe's taster (the response evaluator) can inspect what the card said and
redirect execution to an entirely different recipe at runtime. Protocols that retry with different
parameters, fall back to an older applet version, or probe for optional features are just normal
composition - not special-cased control flow.

## Preferences thread context

Recipes don't use global state. Instead, `Preferences` - a typed, immutable bag of configuration and
discovered facts - threads through the entire execution. A recipe reads block size at prepare-time. A
secure channel adjusts that block size downstream. A discovery step learns the card's SCP version and
stashes it as a readonly fact. Each layer reads what it needs and contributes what it learns, without
knowing about the others.

> [!TIP]
> See the [Architecture](Architecture#apdulette---cooking-with-smart-cards) page for the full API
> treatment - verdict types, code examples, combinators, and how preferences flow through both the
> transport stack and the recipe chain.

## Internals

Under the hood, execution is a trampoline. When you call `chef.cook(recipe, prefs)`, the chef enters a
loop that bounces between three types until it lands on a result or throws.

The cycle starts with `recipe.prepare(prefs)`, which returns a `PreparationStep<T>` - a sealed interface
with three variants. `Premade` means the value is already known (pure computation, no card needed).
`Failed` means something went wrong at prepare-time before any APDU was sent. `Ingredients` is the
interesting one - it carries a list of commands to send and a `Taster` that will evaluate the responses.

The chef transmits the commands (or in `MiseEnPlaceChef`'s case, substitutes canned `9000` responses),
then hands the response list and the current preferences to the taster. The taster returns a `Verdict<T>`:

- `Ready` - done, here's the value. The loop terminates and returns a `Dish` with the result and any
  accumulated preferences.
- `NextStep` - not done yet. The verdict carries a new recipe and optional preference contributions.
  The chef merges the preferences and loops again with the new recipe.
- `Error` - the card said something unexpected. The verdict carries the actual `ResponseAPDU` so that
  upstream combinators like `orElse()` and `recover()` can inspect the SW and decide what to do.
  If nothing catches it, the chef throws a `KitchenDisaster`.

This is why `then()` works the way it does. When you write `recipeA.then(v -> recipeB)`, the composed
recipe rewires the taster: if the original taster returns `Ready`, the continuation is wrapped in a
`NextStep` that feeds back into the trampoline. The chef never recurses - it just keeps looping. This
means a recipe that chains fifty `then()` calls doesn't build fifty stack frames.

`Taster<T>` itself is a `@FunctionalInterface` - just a `BiFunction` that takes responses and preferences
and returns a verdict. But it has `map()` and `refine()` methods that let you compose evaluation logic
without writing nested lambdas. `Cookbook.expect(0x9000)` returns a taster. Chain `.map(ResponseAPDU::getData)`
and you get a taster that checks the SW and extracts data. Add `.refine(b -> b.length > 0, "empty")`
and you get validation too. Each step is independently testable.

Preferences flow through everything. Recipes read them at prepare-time (to build commands). Tasters
receive them at evaluate-time (to make decisions based on discovered card state). Verdicts can contribute
new preferences that get merged into the running context. The `Dish` that comes out at the end carries
the full accumulated preferences - useful when downstream code needs metadata that a recipe discovered
along the way, like a session key or a card serial number.

`SousChef` does the real work - it transmits over a `BIBO` transport and optionally validates responses
against expectations baked into the `Ingredients`. `MiseEnPlaceChef` skips I/O entirely, feeding either
explicit expected responses or synthetic `9000`s to the taster. This is what makes dry-run validation
possible: same recipes, same tasters, same verdict logic, no card.

## The pattern in a nutshell

Describe what you want (`Recipe`), provide the vocabulary (`Cookbook`), let someone else do the
work (`Chef`). The rest is composition.

# Comparison with other Java smart card libraries

There are several Java libraries for talking to smart cards. They range from dead-but-historically-interesting to
actively-maintained-but-solving-a-different-problem. This page explains what each one does, where it falls short, and
how apdu4j differs.

See also the [quick comparison in README](https://github.com/martinpaljak/apdu4j#similar-and-related-projects).

## OpenCard Framework (OCF)

[OCF](http://www.openscdp.org/ocf/) was the first serious attempt at a Java smart card framework, circa 1997.
Consortium-driven by IBM, Gemplus, Schlumberger and friends. It predates `javax.smartcardio` by almost a decade.

The architecture is enterprise Java of its era: `CardTerminal` -> `CardService` -> `CardServiceRegistry` -> your
application. You register card types by ATR patterns in XML config files, the framework dispatches to the right
`CardService` subclass, and everything goes through a scheduler. Sending one APDU requires navigating multiple
registries, factories, and service layers.

The ATR-based dispatch idea was sound - different cards do need different handling. But the ceremony was punishing. The
framework was abandoned long before `javax.smartcardio` landed in Java 6. No maintained fork exists.

## SCUBA

[SCUBA](http://scuba.sourceforge.net/) (Smart Card Basic Architecture) spun off from the [JMRTD](https://jmrtd.org/)
project (Java Machine Readable Travel Document). It is maintained at Radboud University and is still in use.

The core abstraction is `CardService` wrapping a `javax.smartcardio.CardChannel` with open/close lifecycle. On top of
that, `CardFileInputStream` provides a file-oriented read model - natural for ePassport data groups. The `APDUWrapper`
pattern for BAC/PACE secure messaging is clean and composable.

SCUBA enhances JSR 268 with card insertion/removal polling. It also has Android support via `IsoDepCardService` wrapping
`android.nfc.tech.IsoDep`.

Where it falls short: `CardService` lifecycle adds ceremony for simple APDU exchange. The transport assumption is always
either `javax.smartcardio` or Android NFC - no story for network transports, simulation, or testing without hardware.
And while nominally generic, the abstractions leak eMRTD assumptions (file-oriented access patterns, data group
reading).

## jnasmartcardio

[jnasmartcardio](https://github.com/jnasmartcardio/jnasmartcardio) is not an application library - it is a drop-in
replacement `javax.smartcardio` SPI provider that uses JNA instead of JNI to call PC/SC.

It exists because SunPCSC is broken in several ways:

- On 64-bit macOS (JRE 7/8), `Terminal.isCardPresent()` always returns `false`, `Terminals.list()` occasionally causes
  SIGSEGV
- `SCardEstablishContext` is called exactly once at startup. If `pcscd` is not running yet (common on macOS and Windows
  8+ where the daemon starts on reader insertion), the process can never connect again
- `waitForCard()` and `waitForChange()` do not actually wait on some platforms

jnasmartcardio fixes all of this. It is small, has minimal dependencies, and is used by apdu4j as the preferred PC/SC
provider. Think of it as "the javax.smartcardio that should have shipped with the JDK."

See also [Ludovic Rousseau's post](https://blog.apdu.fr/posts/2020/04/pcsc-sample-in-java-using-intarsys/) and his
earlier write-up
on [why javax.smartcardio is bogus](https://ludovicrousseau.blogspot.com/2017/10/oracle-javaxsmartcardio-is-bogus-at.html).

## intarsys smartcard-io

[intarsys smartcard-io](https://github.com/intarsys/smartcard-io) is similar to jnasmartcardio in that it provides an
alternative `javax.smartcardio` provider, but it is a bigger library with three API layers:

- Low-level: `_PCSC` / `IPCSCContext` / `IPCSCConnection` - direct PC/SC native mapping
- Mid-level: readable wrappers with platform workarounds
- High-level: `javax.smartcardio`-compatible provider

The key differentiator from jnasmartcardio is dedicated PC/SC context per terminal and card. SunPCSC creates one global
`SCardEstablishContext` - this is fine on Windows but causes `SCARD_F_COMM_ERROR` on pcsc-lite (Linux/macOS) when
multiple threads access different readers. intarsys creates separate contexts, which is the correct model for pcsc-lite.

It also has an event-driven card model with `IStatusListener` callbacks and a `CardTerminalMonitor` helper class, plus
transaction support and shared/exclusive connection modes.

The trade-off: it is significantly larger than jnasmartcardio, has more dependencies, and is Gradle-based.

## Where apdu4j fits

The libraries above fall into two categories:

- **Providers** (jnasmartcardio, intarsys) fix the native PC/SC binding. They stay within the `javax.smartcardio` type
  system. You still write `CardChannel.transmit()` code.
- **Frameworks** (OCF, SCUBA) structure how you build card applications with lifecycle management, service dispatch,
  and (in SCUBA's case) secure messaging. They assume a specific transport.

apdu4j takes a different approach at three levels. The `BIBO` interface (`byte[] transceive(byte[])`) is the universal
transport primitive. Composable decorators stack via `then()` for logging, protocol handling, and session recording.
`BIBOSA` adds a typed `Preferences` sidecar to the transport - each middleware layer can contribute metadata (block
sizes, protocol version, security parameters) that downstream layers and callers read after the stack is built.
`Apdulette` (Java 21+) goes further: `Recipe<T>` values describe card interactions as composable data structures,
executed by a `Chef` - separating what to say to a card from how bytes get there and back.

The core module (`apdu4j-core`) has zero `javax.smartcardio` dependency and includes BIBO, BIBOSA, and all decorators.
It works on Android, in tests, over network transports - anywhere bytes flow. The fluent reader API
(`Readers.select().withCard().run(bibo -> ...)`) handles the PC/SC ceremony when you need it, and `MockBIBO` /
`SynthesizedCardTerminal` handle testing when you do not. See [Architecture](Architecture) for the full picture.

## At a glance

|                       | OCF                    | SCUBA            | jnasmartcardio      | intarsys               | apdu4j                           |
|-----------------------|------------------------|------------------|---------------------|------------------------|----------------------------------|
| Role                  | Framework              | Framework        | SPI provider        | Provider + API         | Library                          |
| Core abstraction      | `CardService` registry | `CardService`    | `javax.smartcardio` | `IPCSCContext`         | `BIBO` / `BIBOSA` / `Recipe`     |
| Transport-agnostic    | Own terminals          | No               | No                  | No                     | Yes                              |
| Android / NFC         | No                     | Yes              | No                  | No                     | Yes (core)                       |
| Typed config          | No                     | No               | No                  | No                     | `Preferences`                    |
| Middleware metadata   | No                     | No               | No                  | No                     | `BIBOSA`                         |
| Composable recipes    | No                     | No               | No                  | No                     | `Recipe` + `Chef` (Java 21+)    |
| Threading             | Scheduler              | Caller's problem | None                | Per-context            | Per-reader executor              |
| Card events           | Registry callbacks     | Polling          | None                | `IStatusListener`      | Monitor + `onCard()`             |
| APDU logging          | No                     | No               | No                  | No                     | `LoggingBIBO`                    |
| Test without hardware | No                     | No               | No                  | No                     | `MockBIBO` + `MiseEnPlaceChef`   |
| PC/SC context model   | Own                    | Single (SunPCSC) | Fresh on reconnect  | Dedicated per terminal | Thread-local (jnasmartcardio)    |
| Lines for 1 APDU      | ~30 + XML              | ~15              | ~10                 | ~15                    | ~3                               |
| License               | IBM PL                 | LGPL             | CC0                 | BSD-3                  | MIT                              |
| Status                | Dead                   | Maintained       | Maintained          | Maintained             | Active                           |

## The `javax.smartcardio` single-context problem

This deserves its own mention because it is the root cause behind both jnasmartcardio and intarsys existing at all.

SunPCSC calls `SCardEstablishContext` once at JVM startup and shares that single context across all threads. On Windows
this works fine. On pcsc-lite (Linux, macOS, FreeBSD), sharing a context across threads accessing different readers
causes `SCARD_F_COMM_ERROR`. Multi-threaded applications that need to talk to more than one reader simultaneously simply
break.

Each library handles this differently:

- jnasmartcardio creates a fresh context when needed, avoiding the stale-context problem
- intarsys creates a dedicated context per terminal/card - the most correct model for pcsc-lite
- apdu4j uses jnasmartcardio for the provider and adds per-reader single-threaded executors on top, so PC/SC operations
  for a given reader never race

See also [Java and PC/SC](Java-and-PC-SC).

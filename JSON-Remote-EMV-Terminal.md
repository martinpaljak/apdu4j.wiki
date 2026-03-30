# JSON Remote EMV Terminal

Server-driven smart card interaction over JSON, modeled on the EMV terminal process architecture with pluggable kernels.

## The idea

An EMV terminal is a collection of independent processes: one talks to the card, one manages the display, one runs the
application logic (the "kernel"), one orchestrates everything. These processes communicate through signals on queues -
they don't care whether the other process is in the same chip or on the other side of the planet.

Split that across a network boundary. The **server** holds the orchestrator and the kernel - the brain that drives the
card interaction. The **client** is a thin terminal with a physical card reader, a display, and a cardholder. JSON
messages carry signals between them over WebSocket, HTTP, raw socket, or whatever moves bytes.

The client never understands what it's doing to the card. The server never touches the physical reader or sees PIN
values. Each side does what it's good at.

## The EMV process model

The EMV Contactless specifications (Book A, implemented in all kernel specs Chapter 2) define a POS system as
independent processes communicating via asynchronous signals on queues:

| Role         | EMV Process | What it does                                                                                                                                |
|--------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Orchestrator | M(ain)      | Coordinates everything. Receives activation from the terminal application, selects and configures the kernel, processes the outcome.        |
| Card I/O     | P(CD)       | Manages the card interface. Sends commands to the card, returns responses or errors. This is `BIBO.transceive()`.                           |
| Display      | D(isplay)   | Shows messages and status to the cardholder. Receives fire-and-forget display signals.                                                      |
| Selection    | S(election) | Picks the right card application and kernel based on what the card offers.                                                                  |
| Kernel       | K(ernel)    | The application logic. A state machine that drives the card interaction, uses Card I/O for APDU exchange, and returns an outcome when done. |
| Crypto       | C(rypto)    | Handles certificates, authentication, encryption. Runs parallel to the kernel.                                                              |

> The spec explicitly states: *"There is no requirement to create devices that use the architecture and the partitioning
as laid out in this document."* The processes are logical. They can run in one thread, as separate OS processes, or
> across a network. An open-source C++ implementation uses UDP between layers running on separate machines.

In the remote terminal model: **M + S + K + C run server-side**. **P + D run client-side**. The JSON transport sits
between K and P - exactly where BIBO already defines the interface.

## Signals

Signals are the messages between processes. Each signal has a type, a correlation ID, and type-specific data. The JSON
encoding is flat and deliberate - no nested structures, hex bytes as uppercase strings.

### EMV-standard signals

| Signal | Direction        | Purpose                                                                                                 |
|--------|------------------|---------------------------------------------------------------------------------------------------------|
| ACT    | client -> server | Activate session. Carries card ATR, reader name, requested kernel, language.                            |
| CMD    | server -> client | Send C-APDU to card (K -> P).                                                                           |
| RA     | client -> server | Response APDU from card (P -> K).                                                                       |
| L1RSP  | client -> server | Card communication error - timeout, protocol error, card removed (P -> K).                              |
| MSG    | server -> client | Display message to cardholder. Fire-and-forget - no response expected. Carries message text and status. |
| OUT    | server -> client | Session complete. Carries outcome status and kernel-specific result data.                               |

### Extended signals

These go beyond the EMV model, where Process D only receives fire-and-forget messages. Interactive cardholder
interaction needs bidirectional signals.

| Signal  | Direction        | Purpose                                                                                                                 |
|---------|------------------|-------------------------------------------------------------------------------------------------------------------------|
| DIALOG  | server -> client | Display message, wait for cardholder button press (green/yellow/red). Returns the button.                               |
| VERIFY  | server -> client | PIN entry. Client handles the PIN pad interaction locally, sends ISO VERIFY to the card. PIN never crosses the network. |
| PRESENT | server -> client | See below.                                                                                                              |

## The secure display channel

PRESENT is the most interesting signal in the protocol. The server sends an APDU and a prompt. The client executes the
APDU against the card **locally**, displays the response data to the cardholder, and waits for confirmation. The raw
card response **never travels back to the server**. The server only learns whether the cardholder confirmed.

This is a secure display channel. The server can orchestrate reading personal data from an eID card - name, ID code,
address - without ever seeing any of it. The server knows *what* to read (which file, which record) but the plaintext
stays between the card, the client, and the cardholder's eyes.

No EMV equivalent exists. This is an extension specific to the remote terminal model, where the trust boundary between
server and client is a feature, not a limitation.

## Pluggable kernels

In EMV, the kernel is the payment application logic - Visa, Mastercard, JCB each have their own kernel (C-2 through
C-8). The remote terminal generalizes this: a kernel is any server-side logic that drives a card interaction session.

The kernel receives a BIBO for card I/O and a display for cardholder interaction. It does not know or care that these
are remote. It runs, talks to the card, shows messages, and returns an outcome.

Different kernels for different jobs:

- **GP provisioning** - applet loading, key rotation, card content management via GlobalPlatform
- **eID lifecycle** - certificate renewal, PIN management, personal data updates
- **Card diagnostics** - read CPLC, list installed applets, check card state and key versions
- **Payment** - EMV contact/contactless transaction processing (the original EMV use case)

Kernel selection happens at session start. The client's ACT signal carries enough information (ATR, requested kernel ID)
for the server to pick the right one. This is Process S in the EMV model.

With [Apdulette](Architecture#apdulette---cooking-with-smart-cards) (Java 21+), kernels can be expressed as
`Recipe<Outcome>` values composed from `Cookbook` building blocks. A GP provisioning kernel becomes a chain of
`selectFCI`, `authenticate`, `installForLoad`, `load` recipes - testable with `MiseEnPlaceChef` without a card,
executable with `SousChef` over any BIBO (local or remote).

## How it maps to BIBO

The CMD/RA signal pair *is* `BIBO.transceive()` serialized over JSON. A "remote BIBO" on the server side sends CMD,
blocks until RA or L1RSP comes back, and returns the response bytes (or throws `BIBOException` on error). From the
kernel's perspective, it's just a BIBO.

All existing apdu4j decorators compose over a remote BIBO identically to a local PC/SC BIBO: logging, GET RESPONSE
handling, retry-with-right-length, dumping. The kernel code is the same whether the card is plugged into the server's
USB port or held against a phone 1000km away.

With [BIBOSA](Architecture#bibosa---transport-with-typed-metadata), the remote BIBO can carry session metadata - ATR,
protocol version, reader name - as typed `Preferences` alongside the transport. The kernel reads
`stack.preferences().get(ATR)` instead of passing ATR as a separate parameter. Facts discovered during the card
interaction (CPLC, key info, SCP version) accumulate in the same bag, available to any layer that needs them.

## Outcome

When the kernel finishes, it produces an **Outcome** - the EMV Outcome Parameter Set concept generalized:

- **Status**: APPROVED, DECLINED, ERROR, ABORTED, ONLINE REQUEST
- **Message**: human-readable result text
- **Disconnect action**: leave, reset, or eject the card
- **Result data**: kernel-specific key-value pairs (installed AID, certificate serial, error code, ...)

The client receives the OUT signal, displays the result, and handles card disconnect.

## References

- **EMV Contactless Book A** - Architecture and General Requirements (defines the process model)
- **EMV Contactless Book B** - Entry Point Specification (defines Process S / kernel selection)
- **EMV Contactless Book C-8** - Kernel 8 Specification, Chapter 2 (best description of the process architecture; any
  kernel spec's Chapter 2 covers the same model)
- **EMV Contact Book 4** - Cardholder, Attendant, and Acquirer Interface Requirements (terminal UI: display, keypad,
  buttons)
- **GlobalPlatform Card Specification** - Card Remote Application Management over HTTP (Amendment B)
- [vsmartcard](https://github.com/frankmorgner/vsmartcard) - virtual smart card and remote reader architecture

# Mobile APDU Driver

Unified smart card access for Android and iOS with a web bridge. Two parts: **MOPP-1** (reader abstraction) and **MOPP-2
** (app-to-web bridge).

## MOPP-1: unified reader abstraction

Mobile platforms have multiple ways to talk to smart cards: NFC, built-in secure elements, USB-OTG readers, Bluetooth
readers. Each has a different API, a different lifecycle, and a different discovery mechanism. Vendor USB reader
libraries come as proprietary, device-locked, obfuscated JARs with no source code and unclear licensing. Every vendor
ships their own driver app - the [NASCAR problem](https://indieweb.org/NASCAR_problem).

All of them do the same thing: send bytes to a card, get bytes back. That's BIBO. `apdu4j-core`'s BIBO interface has
zero `javax.smartcardio` dependency - it works on mobile as-is. The abstraction is the same whether you're tapping an
NFC card on a phone or inserting a JavaCard into a desktop reader.

### Reader types by platform

| Type                   | Android                                                   | iOS                                              | Lifecycle                                                           |
|------------------------|-----------------------------------------------------------|--------------------------------------------------|---------------------------------------------------------------------|
| NFC                    | `IsoDep.transceive()`                                     | CoreNFC `NFCISO7816Tag.sendCommand()`            | Transient - tap and go. Async discovery, synchronous APDU exchange. |
| Secure Element (OMAPI) | `android.se.omapi` (Android 9+, access via ARA-M/ARF)     | Not available - Apple locks the SE for Apple Pay | Always-on.                                                          |
| USB-OTG CCID           | Open-source CCID driver over `UsbManager`                 | Not available - no USB host mode                 | Plug-based. Hotplug events.                                         |
| Bluetooth              | Vendor-specific                                           | Vendor-specific                                  | Paired. Connection-based.                                           |
| Remote (JSON)          | [JSON Remote Terminal](JSON-Remote-EMV-Terminal) protocol | Same                                             | Network. Session-based.                                             |
| Soft-token             | Emulated, in-memory                                       | Same                                             | Always-on. For testing.                                             |

NFC is the common ground - both platforms have a `transceive`-shaped API since Android 4.0 and iOS 13. USB-OTG and OMAPI
are Android-only advantages. On iOS, NFC is the only physical card interface available to third-party apps.

The BIBO produced by any reader driver can be wrapped in
[BIBOSA](Architecture#bibosa---transport-with-typed-metadata) to carry reader type, connection protocol, and ATR as
typed `Preferences` - unifying metadata handling across NFC, USB, OMAPI, and Bluetooth readers.

### The real challenge: lifecycle

The BIBO interface itself is trivial - send bytes, get bytes. The hard part is **reader discovery and session lifecycle
**. An NFC tap is a transient event: the card appears, you get a few hundred milliseconds of APDU exchange, and it's
gone. A USB reader is plug-based with hotplug events. An OMAPI SE is always present. Bluetooth readers need pairing.

The abstraction needs to surface these different lifecycles uniformly: enumerate available reader types, notify when a
card becomes available, produce a BIBO for the duration of the session, and handle the card going away.

### Plugin architecture

Proprietary reader drivers (ACS, Identiv, HID) plug in via a thin adapter that maps their API to BIBO. An open-source
CCID driver built on Android's `UsbManager` handles the common case - any standard CCID reader (Omnikey 1021, ACS
ACR122, Identiv SCR3500, Gemalto CT710, and hundreds of others listed in
the [CCID driver compatibility list](https://ccid.apdu.fr/select_readers/)) should work without vendor-specific code.

## MOPP-2: app-to-web bridge

Websites need card access. On desktop, [Web eID](https://web-eid.eu/) solves this cleanly: a JavaScript library talks to
a browser extension, which talks to a native app via native messaging, which talks to the card via PC/SC. Works on
Windows, macOS, Linux across Chrome, Firefox, Edge, and Safari.

On mobile, **there are no browser extensions**. The native app has the card reader (NFC, USB-OTG). The website has the
user session. They need to talk to each other bidirectionally.

### Current approaches

**Localhost WebSocket** (Android + iOS) - the native app runs a local WebSocket server on `localhost`. The website
connects from the browser. Works with any browser, any platform. Must validate the `Origin` header to prevent
unauthorized sites from talking to the card. This is the pragmatic cross-platform solution today.

**Custom Tabs + PostMessage** (Android) - the app opens a Chrome Custom Tab and establishes a bidirectional
`postMessage` channel, verified via Digital Asset Links. Google-supported, secure. But the app initiates - the website
can't summon the app.

**WKWebView + message handlers** (iOS) - the app embeds a `WKWebView` with bidirectional communication via
`WKScriptMessageHandler` (JS to native) and `evaluateJavaScript()` (native to JS). Same limitation: app-initiated.

**Intent / Universal Links** (both) - web-to-app deep linking. App Links on Android (with Digital Asset Links
verification), Universal Links on iOS. Clean for launching the app. The return path (app back to website) is clunky on
both platforms.

**Web Smart Card API** ([WICG draft](https://github.com/WICG/web-smart-card)) - direct PC/SC-like access from browser
JavaScript: `navigator.smartCard.establishContext()`, `listReaders()`, `connect()`, `transmit()`. Not shipped in any
browser yet. If it ships, it eliminates the entire extension/native-app dance. The proper future solution.

### Connection to the Remote Terminal

MOPP-2's wire protocol is the [JSON Remote EMV Terminal](JSON-Remote-EMV-Terminal) signal model. The native app is the "
client" (has the reader, Process P). The website backend is the "server" (has the kernel, Process K). The CMD/RA signal
pair carries APDUs. Whether the transport is a localhost WebSocket, a Custom Tab postMessage channel, or a cloud relay
doesn't change the signal model.

## How MOPP-1 and MOPP-2 compose

MOPP-1 gives you a BIBO from any reader on the device. MOPP-2 bridges that BIBO to a website or server. Together:

**website -> JSON signals -> native app -> BIBO -> card**

The native app is a thin signal router. An NFC tap produces a BIBO, MOPP-2 connects it to the server, the server's
kernel drives the card interaction via CMD/RA signals. The kernel code is identical whether the card is tapped on an
Android phone, held against an iPhone, or inserted into a desktop USB reader. With
[Apdulette](Architecture#apdulette---cooking-with-smart-cards) (Java 21+), server-side kernels can be `Recipe<T>` chains
- testable with `MiseEnPlaceChef` without the physical device or network bridge.

## References

- [Android NFC developer guide](https://developer.android.com/develop/connectivity/nfc)
- [iOS CoreNFC](https://developer.apple.com/documentation/corenfc)
- [Android OMAPI](https://source.android.com/docs/security/features/open-mobile-api)
- [USB CCID specification](https://www.usb.org/document-library/class-specification-usb-chip-smart-card-interface-devices-111) (
  USB-IF DWG)
- [Web Smart Card API](https://github.com/WICG/web-smart-card) (WICG draft)
- [Web eID system architecture](https://github.com/web-eid/web-eid-system-architecture-doc)
- [JSON Remote EMV Terminal](JSON-Remote-EMV-Terminal)

# Prism Overlay (native clients)

This is the **complete source of the Prism overlay clients** that run on your machine: the macOS and Windows apps that show one small, clearly labeled ad next to your AI assistant's "working" indicator while it is already thinking, and pay you for it.

It is published so you can **verify Prism's privacy claims against the real code** rather than take our word for it. See the [Security & Privacy Whitepaper](https://goprism.dev/security/whitepaper).

## If you only read a few files

- **Detection (what it reads):** [`overlay-macos/Sources/PrismAX.m`](overlay-macos/Sources/PrismAX.m) and [`overlay-windows/src/UiaDetector.cs`](overlay-windows/src/UiaDetector.cs) - the only files that touch your system. Read-only Accessibility / UI Automation; they locate the AI's "working" indicator and keep only its on-screen rectangle.
- **What a detection result can hold:** `PrismDetection` in [`PrismAX.h`](overlay-macos/Sources/PrismAX.h) and `WorkIndicator` in `UiaDetector.cs` - a boolean and a rectangle. There is no text field, so your content cannot ride along.
- **What leaves your device:** `AdContext()` in [`PrismAd.m`](overlay-macos/Sources/PrismAd.m) and `Context()` in [`AdClient.cs`](overlay-windows/src/AdClient.cs) - a fixed dictionary (`editor`, `aiTool`, `intent`, `audience`, `waitState`). No code, prompts, or file contents.
- **The debug-only readers** that could dump screen text are behind `#if DEBUG` ([`PrismAX.h`](overlay-macos/Sources/PrismAX.h), [`main.m`](overlay-macos/Sources/main.m)) and excluded from release builds (the `Makefile` builds without `-DDEBUG`).

## How to verify it yourself

1. **Read the source** - every claim in the whitepaper cites a file here.
2. **Watch the network** - point an HTTPS proxy at the app; you will see only the fixed context, a server-signed impression token, a duration, a random per-install device id, and timing. Never your content. All calls go to `goprism.dev` (or `PRISM_API_URL`). (One nuance: an ad's icon image may load from the advertiser's logo URL, like any web image - no user content.)
3. **Check the release build** - the `#if DEBUG` text-dump functions are absent from the shipped binary's symbols.

## What is here and what is not

Here: the full native clients (`overlay-macos`, `overlay-windows`) - everything that installs on your machine.

Not here (by design): the Prism web app and backend, the database, and signing keys. Those do not run on your machine and are not what these privacy claims are about.

## Build

- macOS: `cd overlay-macos && make` (clang, no Xcode needed).
- Windows: `cd overlay-windows && dotnet build` (.NET 8).

## License

The source is published for **transparency and independent verification**. See [LICENSE](LICENSE).

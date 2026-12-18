# Honk Industries

Independent systems research and engineering.

- Operating systems and kernel research
- Embedded systems, firmware analysis and reverse engineering
- AI agent infrastructure and distributed computing
- Toolchain development

## Recent projects

- **[iOS 27.3 VoWiFi Handover Failure Analysis](https://github.com/Honk-Industries/ios-vowifi-handover-analysis)** - black-box reconstruction of an active Wi-Fi Calling failure during LTE IMS handover using cross-subsystem telemetry. Identified a destination IPv6 DAD timeout, inconsistent handover readiness states, premature source transport release, registration throttling, and misleading signal-bar presentation. Conducted without source code, private symbols, baseband instrumentation, or vendor engineering access. Underlying root cause remains unresolved.
- **[Darwin/µ](https://github.com/archpc/darwin-micro)** *(private)* — minimal, source-built ARM64 Darwin distribution on Apple Virtualization.framework. Boots a VZGENERIC XNU kernel to a writable HFS+ root, zsh and tmux, with a custom libSystem and AF_UNIX sockets.
- **[Hermes/µ](https://github.com/archpc/hermes-micro)** — minimal portable C11 agent runtime using the Nintendo Wii (Broadway, stock IOS58) as its constrained reference platform.
- **[Hermes Native](https://github.com/archpc/hermes-native)** *(private)* — native macOS SwiftUI/AppKit client for Hermes speaking the existing gateway protocol; prototype with no Electron or web view.
- **Dingus** *(private)* — an OpenAI ChatGPT dot wired to Hermes as a native peer, exchanging peer DMs and pushes through a local dots-bridge adapter.
- **Project Granola Missile** *(private)* — public-source research into the 2024 Subaru Crosstrek Sport 11.6-inch STARLINK infotainment platform (Denso CP1.5): QNX hypervisor and Linux guest, a QEMU lab with a measured CarPlay/RTSP baseline, AudioManagerCore built from Denso's published source archive, and a guest GStreamer 1.10.2 probe that grew into Granola Deck, a portrait infotainment concept built from real factory artifacts. No hardware purchased, no vehicle modified.
- **Tabular foundation models** *(local research)* — local proof of concept for Prior Labs TabPFN 3.5 on Apple Silicon MPS (97.20% accuracy, 139/143, in 3.38 s on the breast-cancer dataset), plus a proposed isolated evaluation on Hermes telemetry for provider reliability, latency and routing; not yet evaluated on Hermes data.
- **[Computers That Were Minding Their Own Business](https://archpc.github.io/computers-minding-their-own-business/)** — computer preservation through an institutional hardware register, published as a static site.

### Experimental research visualization

- **[Granola Deck](https://honk-industries.github.io/granola-deck/)** — an experimental, offline research visualization of an infotainment platform: a full-width audio dashboard built from real factory captures (routing config, GStreamer spectra, and a CarPlay/RTSP baseline). Simulation-only controls; not a product, and not affiliated with Subaru, Denso, or Apple.

---

*Also a vertically integrated Zimbabwean chromite mining and ferrochrome conglomerate.*

# Project status (December 18, 2026)

- **Current release:** [0.8.4](https://github.com/scottconverse/Describer-Workbench/releases/tag/v0.8.4) (Windows signed ZIP, macOS arm64 DMG, Linux DEB and tar). Main is the source of truth; no work lives outside GitHub.
- **Start on a new machine:** clone this repository and follow the [developer guide](DEVELOPER-GUIDE.md) (Windows) or the [platform guide](UNIX-INSTALL.md) (macOS, Linux). FFmpeg and the virtual environment are rebuilt from those guides. CI (`ci.yml`) runs the full test suite on a clean runner.
- **Release:** build per the developer guide, sign Windows executables per [CODE-SIGNING.md](CODE-SIGNING.md), build macOS and Linux packages with the `unix-addons.yml` workflow. Pages publishes the website and manuals from `website/` and `docs/`.
- **Open decisions:** no 0.8.5 is planned. WeMM-Video 2B (Tencent, checked December 4, 2026) was judged not ready: Linux and NVIDIA only, no published 2B scores, and its soundtrack input would need a new transport.
- **History:** older specs, audits, handoffs and test receipts are in the private repository `scottconverse/Describer-Workbench-archive` (branches `site-v050` and `site-v060` hold the old ChatGPT Sites source).

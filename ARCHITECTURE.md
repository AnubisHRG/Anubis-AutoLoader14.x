# Architecture

The installer ELF serves a browser installer page over localhost. After caching completes, the installer registers the homescreen app, which opens the versioned Anubis page from the local browser cache.

The page runs the bundled WebKit and kernel exploit chain for PS5 firmware 14.00–14.42. On success, it hands the bundled autoloader ELF to elfldr using a local file URI. The complete runtime flow works offline after installation.

## Main components

- `src/main.c` initializes PS5 services, writes the bundled payload, starts the local server, and launches the browser.
- `src/http_server.c` serves staged content, verifies cache completion, installs the app, and handles repair routes.
- `frontend/installer-page/` provides the installer UI and cache/repair flow.
- `frontend/pointer/` checks firmware and cache state before redirecting to the versioned app page.
- `frontend/elnino/` contains the cached page, firmware data, exploit chain, and elfldr.
- `tools/build_elnino_page.py`, `tools/gen_file_registry.py`, and `tools/gen_embedded_autoload.py` stage and embed app resources for the ELF.

Generated version headers, app metadata, embedded payload sources, and file registries are produced by the Makefile during builds and should not be edited manually.

# Anubis AutoLoader 14.x

An offline PS5 homescreen autoloader for firmware 14.00–14.42. The installer caches the Anubis page locally, installs the homescreen app, and hands off to the bundled payload after the jailbreak chain succeeds.

![AnubisVI Pharaoh edition menu branding](assets/header.png)
## Build

The build requires Python 3, Node.js (for tests), Docker, and the PS5 Payload SDK. The SDK Dockerfile and shared installer helpers are provided by the `ps5-webkit-remote-loader` submodule.

GitHub Actions runs the tests and builds an installer artifact; it does not publish releases automatically.

Clone this repository with its dependencies:

```sh
git clone --recurse-submodules <repository-url>
cd <repository-directory>
make test
```

Build the installer ELF with the included SDK image:

```sh
docker build -t anubis-autoloader-sdk \
  -f third_party/ps5-webkit-remote-loader/Dockerfile.sdk \
  third_party/ps5-webkit-remote-loader
docker run --rm -u "$(id -u):$(id -g)" \
  -v "$PWD":/src -w /src \
  anubis-autoloader-sdk make clean all
```

The build produces `installer.elf` in the repository root. The bundled `frontend/elnino/elfldr.elf` and `payloads/autoload.elf` are required runtime payloads, not build outputs.

## Project layout

- `frontend/elnino/` — cached exploit page and bundled elfldr
- `frontend/installer-page/` — installer interface
- `frontend/pointer/` — homescreen entry point
- `src/` and `include/` — native installer and server
- `payloads/` — bundled autoloader payload and supporting source
- `tools/` — staging, metadata, embedding, and test scripts
- `assets/` — Anubis branding and app metadata template

## Licensing

This project is distributed under GPL-3.0; see [LICENSE](LICENSE). Third-party license terms and required notices are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

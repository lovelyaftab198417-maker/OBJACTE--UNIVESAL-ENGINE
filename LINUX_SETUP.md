# Linux setup for Object Reconstruction Engine

These instructions cover a local Ubuntu installation of the Rust API and Angular UI. The separate Go/Python AI lab and the Nginx/systemd files are deployment templates, not prerequisites for the basic app. Linux execution has not yet been verified in this workspace.

## Dependencies

- A recent stable Rust toolchain with Cargo (the workspace uses Rust edition 2024).
- Node.js compatible with Angular 22: `^22.22.3`, `^24.15.0`, or `^26.0.0`, plus npm. See https://angular.dev/reference/versions. Ubuntu's default `nodejs` package may be too old; install a compatible Node release using your preferred trusted distribution method.
- Python 3, pip and venv for the Python tools; the versions pinned in `requirements.lock.txt` must have compatible distributions for the chosen Python and Linux architecture.
- A C/C++ toolchain, pkg-config, OpenSSL development headers, curl and git.

On Ubuntu, install the system prerequisites:

```bash
sudo apt update
sudo apt install build-essential pkg-config libssl-dev curl git python3 python3-venv python3-pip
```

Install Rust using https://rustup.rs/ and install a compatible Node.js version separately. Confirm with `rustc --version`, `cargo --version`, `node --version`, `npm --version` and `python3 --version`.

## Install project dependencies

From the project root:

```bash
python3 setup.py --build
```

This creates `.venv-linux`, installs the pinned Python packages, runs `npm ci` in `web`, and builds the frontend. The separate Linux venv avoids overwriting a Windows `.venv` when sharing a checkout. Package installation needs network access. Do not reuse Windows `web/node_modules` in Linux; `npm ci` replaces it, so use separate checkouts if both systems need their dependencies simultaneously.

## Run and check

```bash
bash start.sh --check
bash start.sh
```

The launcher runs the Rust API at `http://127.0.0.1:8789` and Angular at `http://localhost:4200`. Keep the terminal open; Ctrl+C stops its child processes. In another terminal:

```bash
curl http://127.0.0.1:8789/api/health
```

`npm test` runs the repository check including Rust workspace tests, Angular tests/build, ledger validation, and a local API smoke test. It uses port 8791, so stop any existing service on that port first. This is not a real-photo quality or production-readiness test.

## Browser WASM

The repository includes browser WASM assets under `web/public`; rebuilding them is not needed for the basic setup. If rebuilding, the browser target is `wasm32-unknown-unknown`, not the old `wasm32-wasi` name. Mask and segmentation also use wasm-bindgen and need matching generated JavaScript bindings. Rebuild and validate all assets using the existing module-specific scripts before replacing shipped files; a bare Cargo build alone does not update the web assets.

## Optional AI lab

The lab additionally needs Go 1.23 or compatible, Python packages from `lab/requirements.txt`, configured service tokens, and an API provider key for real model requests. Its local fake-provider validation is distinct from a live provider test. See the lab plan embedded in `ALL_DOCUMENTATION_COMBINED.md` and `lab/nginx-object-lab.conf.template`; do not expose the example configuration directly to the internet.

The code's quality path uses a 300 MiB internal buffer budget and records some process memory metrics; neither this nor a successful build proves a whole-process RAM ceiling, physical reconstruction accuracy, or medical suitability.

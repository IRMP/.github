# Contributing to IRMP

Thanks for helping port legacy Android and alternative operating systems to modern mobile hardware!

## Branch & Repository Structure

- Repositories are organized **by target OS** (e.g., `IRMP/Android-5.1`).
- **`main`** contains only shared tools, documentation, Bionic compatibility headers, and CI.
- **Device ports live on dedicated branches** named cleanly without spaces (e.g., `Pixel-7`, `Pixel-6a`, `Nothing-Phone-1`).

## Hard Rules for Pull Requests

1. **No large binaries or copyrighted blobs in Git:** Never commit factory images, `.img`, `.zip`, `.ko`, `.apk`, `.so`, or prebuilt toolchains. Scripts must download official upstream images or extract locally.
2. **Keep everything self-contained:** Build scripts should work reproducibly on Ubuntu/WSL2 `x86_64` with `aarch64-linux-gnu-gcc` / `arm-linux-gnueabihf-gcc`.
3. **Document rollback clearly:** Every device `README.md` must include exact `fastboot` restore commands for stock `init_boot` / `boot` / `vendor_boot`.
4. **Commit messages:** Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `ci:`, `refactor:`).

## Workflow

1. Fork the target OS repository and branch off `main` (or the target device branch).
2. Make sure `bash -n scripts/*.sh` and cross-compilation of `src/*.c` succeed cleanly.
3. Open a Pull Request describing the target device, kernel version, and what was tested (`fastboot boot`, Stage 1 ADB/DRM, Stage 2 `SurfaceFlinger`/UI).

## Summary
<!-- Describe what this PR changes, which device branch it targets, and why. -->

## Checklist
- [ ] No large binaries, factory images, `.so`, `.ko`, `.img`, or `.apk` files committed
- [ ] Scripts pass `bash -n` syntax check
- [ ] C sources compile cleanly with `aarch64-linux-gnu-gcc` / `gcc`
- [ ] Device `README.md` updated (including stock rollback commands if applicable)
- [ ] Tested on hardware (or verified offline via `unpack_bootimg` / `readelf` — specify which)

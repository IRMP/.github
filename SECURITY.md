# Security & Hardware Safety Policy

## Hardware & Partition Safety

- IRMP ports are designed to run **in RAM (`tmpfs`)** without modifying `/system`, `/vendor`, or `/userdata` on flash.
- On newer devices (e.g., Android 13+ with `init_boot`) where `fastboot boot` ignores custom ramdisks, flashing a test image to `init_boot` **modifies a boot partition**. Always keep a verified backup of your stock `init_boot.img` / `boot.img` / `vendor_boot.img` and test on unlocked devices only.
- Never disable AVB or flash untrusted bootloader/radio partitions as part of an IRMP port.

## Reporting Vulnerabilities

If you discover a security issue in IRMP tooling (e.g. `mini_adbd`, build scripts, or CI workflows), please open a private security advisory via GitHub Security Advisories on the affected repository rather than a public issue.

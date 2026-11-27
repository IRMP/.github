# IRMP — In-RAM Mobile Ports

**IRMP (In-RAM Mobile Ports)** is an experimental hardware-hacking and systems engineering organization focused on booting **legacy Android versions and alternative operating systems purely in RAM (`tmpfs`)** on modern smartphones — without modifying or wiping on-flash `system`, `vendor`, or `userdata` partitions.

---

## Philosophy & Approach

Modern mobile devices ship with locked-down vendor stacks, GKI 5.x/6.x kernels, Project Treble, dynamic partitions, and proprietary GPU drivers that make traditional ROM porting slow or destructive. IRMP takes a **non-destructive, in-RAM PoC approach**:

- **Stock GKI Kernel + Vendor `.ko` Reuse:** No full kernel rebuilds from scratch — boot the device's stock kernel and curate only the required `.ko` modules for display, touch, USB Type-C/UDC, power, and storage.
- **Two-Stage `initramfs` -> `tmpfs` Boot:** Bypass `boot` / `init_boot` partition size limits (`8 MB`–`64 MB`) by booting a tiny Stage 1 BusyBox environment with USB ADB, pushing compressed userspace images directly into `tmpfs`, and executing `switch_root`.
- **Minimal HAL Shims Over Reverse Engineering:** Instead of reverse-engineering proprietary GPUs (e.g. Mali-G710), bridge legacy `SurfaceFlinger` / `gralloc` / `hwcomposer` directly to Linux **DRM/KMS dumb buffers** paired with software OpenGL ES (`libGLES_android` / SwiftShader).
- **Targeted Binary & Userspace Adaptation:** Patch legacy `init`, `init.rc`, `binderfs` mounts, `configfs` USB FunctionFS (`mini_adbd`), and SELinux initialization to run cleanly on modern Linux 5.x+ ABIs.

---

## Repositories & Active Ports

| Repository | Target OS | Supported Devices (Branches) | Status |
| :--- | :--- | :--- | :--- |
| [**`IRMP/Android-5.1`**](https://github.com/IRMP/Android-5.1) | Android 5.1.1 (Lollipop, `arm64-v8a`) | **Google Pixel 7 (`panther`)** — [`Pixel-7`](https://github.com/IRMP/Android-5.1/tree/Pixel-7) | Active PoC |

---

## Repository Structure Convention

Each OS repository in **IRMP** follows a branch-per-device structure:

- **`main`** — Shared architecture documentation, cross-device tools (`mini_adbd`, `drm_test`, `simg2img`), and Bionic HAL compatibility headers.
- **`<Device-Name>`** (e.g. `Pixel-7`) — Device-specific HAL shims (`gralloc`, `hwcomposer`), kernel module extraction/packing scripts, `init.rc` adaptations, and `fastboot`/`adb` boot instructions.

---

## Contributing & Disclaimer

- Every port in IRMP is an **engineering Proof-of-Concept**, not a daily-driver ROM. Subsystems such as cellular/RIL, Wi-Fi, Bluetooth, camera, audio hardware, and sensors are stubbed or disabled unless explicitly noted.
- Always back up stock `boot` / `init_boot` / `vendor_boot` images before testing on real hardware.
- Pull requests, new device branches, and OS ports (Android 4.4 KitKat, mainline Linux, etc.) are welcome!

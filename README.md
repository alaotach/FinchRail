# Rill OS

**Applications without boundaries.**

Rill OS is a planned, Rust-first, open-source desktop operating system built on Arch Linux. Its goal is to make applications from different operating systems work together on one Linux desktop, without requiring users to manually configure compatibility layers, manage virtual machines, or constantly switch operating systems.

Rill is designed for people who want to use Linux but depend on software from other platforms, especially engineering, design, productivity, and creative applications.

> **Project status:** Early development and design. The architecture and roadmap below describe intended functionality, not features that have already been implemented. There is no supported installation image or application compatibility guarantee yet.

## Why Rill?

Linux already has remarkable compatibility technologies. Wine, Proton, Waydroid, Darling, and virtualization can make foreign applications run on Linux. But launching an application is not the same as making it usable.

Professional applications may fail to install, render black viewports, open menus in incorrect windows, lose GPU acceleration, or break after an update. Users often have to diagnose missing APIs, dependencies, graphics drivers, and runtime settings themselves.

Rill aims to solve these problems at the compatibility, graphics, and desktop-integration layers. Rather than simply bundling existing tools, we intend to improve them, contribute general-purpose fixes upstream, and measure outcomes against real workflows.

## Design principles

- **Compatibility first:** Prioritize whether applications perform their intended tasks, not just whether they launch.
- **One desktop:** Linux, Windows, Android, and eventually supported macOS applications should participate in the same desktop experience.
- **Rust first:** Build new system services, the compositor, and management infrastructure in Rust. Improve existing compatibility projects in their native languages when necessary.
- **Open development:** Publish source code, build instructions, compatibility recipes, patches, and benchmark results.
- **No forced migration:** Preserve native Arch packages, Pacman workflows, and Linux applications.
- **Honest support:** Distinguish verified compatibility, known limitations, experimental support, and unsupported software.

## Architecture

```mermaid
flowchart TD
    U[Rill Shell and Rill Store]
    P[Universal Package Manager]
    C[Rill Compositor]
    B[Rill Bridge]
    U --> P
    U --> C
    P --> B
    C <--> B
    B --> L[Linux: Pacman, Flatpak, containers]
    B --> W[Windows: Wine, Proton, KVM]
    B --> A[Android: Waydroid / AOSP]
    B --> M[macOS: Darling, experimental]
    L --> H[Arch Linux + Linux LTS]
    W --> H
    A --> H
    M --> H
```

| Component | Proposed approach |
| --- | --- |
| Base system | Arch Linux and an upstream Linux LTS kernel, configured for desktop compatibility |
| Native packages | Pacman and libalpm |
| Desktop | Rill Shell and a Rust-based Wayland compositor using Smithay |
| Application management | A unified Rust package manager and graphical application store |
| Compatibility | Rill Bridge, with runtime-specific adapters and a compatibility database |
| Windows | Wine and graphics translation, with optional KVM-backed Windows environments |
| Android | Waydroid and an Android runtime |
| macOS | Darling, initially experimental |
| Graphics | Existing Linux graphics stack, runtime-specific translation, and shared-GPU virtualization research |
| System integration | systemd, PipeWire, NetworkManager, and standard Linux services |
| Recovery | Btrfs snapshots and coordinated system recovery |
| Distribution | Archiso-based bootable images and signed package releases |

Rill is a Linux distribution, not a replacement for the Linux kernel. It will build on established infrastructure and introduce new components where they solve genuine compatibility problems.

## Rill Bridge

Rill Bridge is the proposed application compatibility and lifecycle service. It will coordinate runtime selection, application installation, dependency configuration, permissions, launch, updates, diagnostics, and recovery.

### Windows

- Maintain tested Wine runners with fixes for desktop and professional applications.
- Investigate missing APIs, rendering failures, embedded browser dependencies, installer issues, and regressions.
- Support isolated application environments with pinned runtime versions.
- Offer an optional Windows VM backend when a task cannot be completed reliably with Wine.
- Improve cross-runtime window, input, audio, clipboard, and filesystem integration.

A Windows VM requires a suitable Windows installation and license. VM fallback is a separate installation path, not a guaranteed transparent migration of running application state.

### Android

- Manage Android runtime lifecycle and APK installation.
- Integrate Android applications with the desktop, audio, notifications, file access, and input devices.
- Investigate graphics compatibility, ARM-to-x86 translation, and split APK support.

Android application availability will depend on architecture, runtime support, services, hardware access, and application-specific restrictions.

### macOS

- Investigate Darling-based support for Mach-O applications and application bundles.
- Contribute to GUI, framework, and graphics compatibility where feasible.

macOS application support is a research track, not a prerequisite for the first stable release. Complex applications and ARM-only binaries may remain unsupported.

## Universal application management

Rill's package manager will provide a consistent application interface without replacing native package managers. Pacman will remain authoritative for Arch packages.

| Application type | Proposed backend |
| --- | --- |
| Arch packages (`.pkg.tar.zst`) | libalpm / Pacman |
| Flatpak | Flatpak |
| AppImage | AppImage integration |
| Debian and RPM packages | Compatible isolated Linux containers |
| Windows (`.exe`, `.msi`) | Wine or an optional Windows VM |
| Android (`.apk`, split APKs) | Android package management through the runtime |
| macOS (`.app`, `.dmg`, `.pkg`) | Darling, where supported |

Users will still be able to use Pacman directly. Rill will respect Arch's full-system upgrade model rather than independently upgrading shared system libraries.

The following illustrates the proposed CLI experience; these commands are not implemented yet:

```bash
rillpkg search fusion360
rillpkg install ./setup.exe
rillpkg install ./app.apk
rillpkg list
rillpkg launch fusion360
rillpkg doctor fusion360
```

The unified application registry will track source, version, runtime, permissions, shortcuts, dependencies, compatibility status, and installation history. A versioned recipe format will describe reproducible per-application configurations.

Package detection does not imply compatibility. Installers must be verified and untrusted foreign applications must not receive elevated host privileges by default. Vendor licenses and redistribution restrictions will be respected.

## Desktop and graphics

Rill Shell and its compositor will be designed around the behavior of applications from multiple operating environments.

- Correctly handle parent-child window relationships, popups, menus, tooltips, and modal dialogs.
- Support floating and tiling layouts, keyboard and mouse focus, scaling, and multiple displays.
- Expose foreign applications through the same launcher, task switcher, notifications, and file associations.
- Provide permission-aware clipboard, drag-and-drop, filesystem, and peripheral integration.
- Investigate graphics acceleration and rendering correctness across Intel, AMD, and NVIDIA GPUs.
- Evaluate paravirtualized GPU drivers for Windows guests, including existing VirtIO, Venus, and related projects.

Not every rendering problem belongs to the compositor. Rill will isolate failures across the application, compatibility runtime, graphics translation, compositor, and physical driver before deciding where to make a fix.

## Compatibility benchmarks

Rill will report application support against complete workflows, not just successful startup.

| Initial target | Example verification workflow |
| --- | --- |
| Autodesk Fusion | Create a sketch, extrude a model, save, reopen, and export STEP |
| CapCut | Import footage, edit a timeline, preview, and export a video |
| Microsoft Excel | Open, recalculate, save, and reopen a workbook |
| Adobe Photoshop | Edit a layered document, save, and export an image |
| Android applications | Install, launch, resize, use required permissions, and persist data |

Additional targets will be selected based on reproducible failures and user demand.

Track installation success, workflow completion, rendering defects, crashes, launch latency, GPU performance, memory usage, and recovery behavior. Compare against stock Arch and, where relevant, native Windows on comparable hardware using matched application versions and workloads.

The compatibility database will record exact application and runtime versions, hardware, test results, and known limitations. Results that cannot be reproduced will not be marked verified.

## Development roadmap

### Phase 1 — Foundation and proof of concept

- [ ] Establish a Rust workspace and continuous integration.
- [ ] Implement the application registry, manifest format, and runtime adapter interface.
- [ ] Build native package and Wine adapters on an existing Arch installation.
- [ ] Support installation, launch, listing, removal, and diagnostics for a small test set.
- [ ] Reproduce Fusion and CapCut failures and record baseline results.

### Phase 2 — Desktop compatibility

- [ ] Build a minimal Smithay-based compositor and test nested execution.
- [ ] Implement window lifecycle, focus, transient windows, and popup handling.
- [ ] Add runtime-specific integration for clipboard, file associations, and notifications.
- [ ] Fix reproducible professional application bugs and publish regression tests.

### Phase 3 — Extended runtimes and graphics

- [ ] Add Android application management and desktop integration.
- [ ] Integrate an optional Windows VM backend.
- [ ] Evaluate GPU-sharing and presentation approaches on real hardware.
- [ ] Publish comparative performance and compatibility reports.

### Phase 4 — Bootable distribution

- [ ] Build an Archiso live image with Rill services and desktop components.
- [ ] Add the application store, settings, and essential desktop tools.
- [ ] Establish signed package releases, update testing, rollback, and installation.
- [ ] Validate installation and hardware support on physical machines and VMs.

### Phase 5 — Experimental macOS compatibility

- [ ] Add a Darling runtime adapter.
- [ ] Verify a small, explicitly supported application set.
- [ ] Investigate framework and graphics gaps through upstream collaboration.

Security, documentation, upstream contributions, and automated regression testing are continuous work, not something deferred until release.

## Built with the open-source community

Rill is intended to collaborate with, rather than replace, the projects that make cross-platform applications possible.

- [Arch Linux](https://archlinux.org/)
- [Linux](https://kernel.org/)
- [Smithay](https://github.com/Smithay/smithay)
- [Wine](https://www.winehq.org/)
- [Proton](https://github.com/ValveSoftware/Proton)
- [DXVK](https://github.com/doitsujin/dxvk)
- [VKD3D-Proton](https://github.com/HansKristian-Work/vkd3d-proton)
- [QEMU](https://www.qemu.org/) and KVM
- [Waydroid](https://waydro.id/)
- [Darling](https://www.darlinghq.org/)

## Contributing

Early contributions are welcome in systems programming, compatibility engineering, graphics, testing, and documentation.

The most valuable initial contributions are reproducible compatibility reports: application version, host configuration, runtime version, expected behavior, actual behavior, and relevant logs with private information removed.

Before implementing a large subsystem, discuss its design and how its success will be measured. Fixes applicable to upstream projects should be developed in accordance with their contribution policies.

## License

Rill is intended to be free and open-source. The license for Rill's original components is to be finalized before code is distributed. Existing third-party projects retain their respective licenses. Proprietary applications and guest operating systems are not part of Rill's open-source code.

---

**Rill OS** · Built for a world where software crosses platforms.

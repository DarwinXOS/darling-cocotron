# DarwinXOS Cocotron

The GUI frameworks for DarwinXOS, an XNU-based operating system built to run Mac apps.

Based on [Darling's fork of The Cocotron](https://github.com/darlinghq/darling-cocotron).

## Status

Early. The DarwinXOS port has not started: the code is still set up to build inside Darling on Linux, and does not yet build for DarwinXOS. See [PLAN.md](PLAN.md).

## Goals

- Run DarwinXOS system apps (Finder, Settings, Terminal, Dock) as Mach-O binaries
- Then run Mac apps: Telegram, VS Code, Chrome, Brave, WhatsApp
- x86-64 first, keeping the code portable to ARM64

## Layout

| Directory | Framework | DarwinXOS work |
|---|---|---|
| `AppKit` | Windows, views, controls, events | New `DarwinXOS.backend` |
| `CoreGraphics` | 2D graphics and window server connection | New `DarwinXOS.backend` |
| `Onyx2D` | 2D renderer (private) | Port |
| `CoreText` | Text | Port |
| `QuartzCore` | Core Animation and Core Image | Later |
| `CoreAutoLayout`, `CollectionViewCore` | Layout classes (private) | Needed to build AppKit |
| `CoreData` | Object graphs (AppKit depends on it) | Port as needed |
| `Cocoa` | Umbrella framework | With AppKit |

The `X11.backend` and `Wayland.backend` folders are kept as reference.

## Not in this repository

Kernel, dyld, libSystem, Objective-C runtime, CoreFoundation, Foundation, Metal, the window server and drivers.

## Building

There is no standalone build yet. Upstream builds this repository as part of Darling, as the `src/external/cocotron` submodule ([instructions](https://docs.darlinghq.org/build-instructions.html)).

## Testing

There's no test target. `tests` has programs written to run inside Darling; we will reuse them as the port progresses. `examples` has small applications.

## Code formatting

`clang-format` needs a patch to format Objective-C correctly. Run `cd formatting; ./build.sh` to build it, then `./format.sh`.

## License and credits

This project is the work of The Cocotron's authors and the Darling developers, with changes for DarwinXOS recorded in the Git history.

Licenses differ by file. `LICENSE` is MIT-style, while many files are GPL-3.0. See [LICENSE](LICENSE), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and each file's header. Keep all copyright and license notices.

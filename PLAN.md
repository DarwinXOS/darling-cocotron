# Port plan

Finish each step's test before starting the next.

| Step | Work | Done when |
|---|---|---|
| 0. Base system | dyld, libSystem, Objective-C runtime, CoreFoundation, Foundation on DarwinXOS | A Foundation program prints a string |
| 1. Reference | Build unchanged inside Darling on Linux | `examples/TextEditor` runs |
| 2. Standalone build | Replace Darling's CMake macros; start with Onyx2D and CoreGraphics | Onyx2D draws a rectangle into a bitmap on DarwinXOS |
| 3. Window server | Create a window, share a buffer, present it (one window) | A test program shows a colored window |
| 4. CoreGraphics backend | Connection, window and surface classes | CoreGraphics draws into that window |
| 5. AppKit backend | Display and window classes; mouse and keyboard | A button responds to a click |
| 6. Text | CoreText, FreeType, fonts | A text field accepts typing |
| 7. System apps | Terminal, then Finder and Settings, then Dock and menu bar | All run together |
| 8. Mac apps | Telegram, then VS Code, Chrome, Brave, then WhatsApp (needs UIKit) | Each opens and is usable |

## Known blockers

- **Build system:** the CMake files use Darling's own macros.
- **Linux dependencies:** parts of AppKit, CoreGraphics and Onyx2D reach Linux libraries through Darling's `elfcalls`. Each needs a Mach-O build or a replacement.
- **Third-party libraries:** FreeType, fontconfig, libpng, libjpeg, libtiff, giflib, ICU.
- **D-Bus:** used for menus, file dialogs and shortcuts. Remove or replace with Mach IPC.
- **Other frameworks:** AppKit also links CoreServices, CoreUI, CoreSVG, UIFoundation, HIToolbox, ImageIO, OpenGL, CoreAudio and others that are not in this repository.

## Backends

**CoreGraphics/DarwinXOS.backend**
- Subclass `CGSConnection`, `CGSWindow` and `CGSSurface`.
- `CGS.m` loads backends by `NSPriority` in `Info.plist` and picks the first whose `+isAvailable` returns true.
- `NSPrincipalClass` names the connection class.

**AppKit/DarwinXOS.backend**
- Subclass `DarlingDisplay` and `CGWindow`.
- `NSPrincipalClass` names the display class.

Use the Wayland backends as the model. They are large, so implement only what the current step needs.

## Rules

- Keep changes in new files where possible, to make upstream merges easier.
- Log every unimplemented method an app calls.
- Keep copyright headers.

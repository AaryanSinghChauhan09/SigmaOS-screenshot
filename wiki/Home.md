# SigmaOS-screenshot

Applications component for SigmaOS, inspired by Debian flameshot.

**Status:** Implemented · rust · GPL-3.0-or-later

## Component Contract

- **Provides:** `sigmaos-screenshot`
- **Depends on:** none declared
- **Test evidence:** `GitHub Actions CI workflow present (.github/workflows)`

## Overview

See the [releases](https://github.com/SigmaOS/omasnap/releases) for what changed in each version.

A native Wayland screenshot and annotation overlay designed for SigmaOS and Hyprland.
It captures the focused monitor before mapping an exclusive layer-shell surface, so the
editor never appears in its own screenshot. The editor retains annotations as movable,
resizable vector layers and preserves the monitor's native pixels on scaled displays.

Select a capture and it copies straight to the clipboard, with a floating preview for
copying again, dragging into another app, or opening the editor on demand.
The preview fades after 7 seconds of idle time. Hovering and unfinished actions
pause its countdown. The pin button, `Ctrl+P`, `T` while hovered, or dragging the
preview keeps it on screen.

[![Looping Omasnap demonstration](assets/omasnap.gif)](assets/omasnap.mp4)

## Features

*See `../README.md` for full documentation.*

## See Also

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-screenshot)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)

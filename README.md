# TouchDroid

TouchDroid is planned as an iPhone-first Progressive Web App (PWA) that turns a phone into a wireless touchpad for a Linux PC. The phone connects to the companion TouchDroidServer on the same local network.

This README describes the clean-start project direction. Older Android application code in this repository is outside the current product scope and is not a statement of implemented features.

## MVP Scope

- Connection and Touchpad screens.
- Pair with the desktop server by scanning its QR code or entering connection details manually.
- Move the pointer with one-finger relative motion.
- Use dedicated left-click and right-click buttons, double left-click, and wheel scrolling.
- Connect to one desktop server at a time over the same local network.
- Show connection state, connection loss, and actionable setup errors.

The companion desktop server targets Linux Wayland first. Remote access, Windows, and macOS support are future work, not part of this MVP.

## Connection Security

Control traffic is planned to use a secure WebSocket (`wss://`). The QR code can carry the server address and a short-lived pairing token, but it does not make the server's TLS certificate trusted. The iPhone certificate trust and local connection flow must be proven on a physical device before the full touchpad workflow is built.

## Project Status

The PWA and server workflows are in planning and feasibility testing. This project is not yet ready for end-user setup. The frontend framework and build instructions will be documented after they are selected and verified.

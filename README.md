# tide-display-updates

Over-the-air firmware update feed for a home-built e-paper tide display.

Devices fetch `version.json` from https://neil293.github.io/tide-display-updates/version.json once a day.
If it lists a newer version, they download the `.bin`, check its SHA-256 and install it.

This repo only holds released binaries. The source code is kept privately.

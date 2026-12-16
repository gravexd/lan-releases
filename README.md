# LAN Relay

Play PlayStation LAN / system-link games with friends over the internet.

## Download

**[lanrelay.zip](https://github.com/gravexd/lan-releases/raw/main/lanrelay.zip)**: extract it and run `lanrelay.exe`.
It needs [Npcap](https://npcap.com) installed (default options). The setup steps are on the app's control page,
which opens in your browser.

You only download it once. After that, the app checks this page every time it starts, updates itself, and restarts.

## Files

| File | What it is |
|---|---|
| `lanrelay.zip` | the app plus `forward-port.bat` (for the host), for first-time download |
| `lanrelay.exe` | the app itself, used by auto-update |
| `update.txt` | the current version number and the exe's SHA-256 checksum |
| `update.sig` | the release signature; the app refuses any update without a valid one |

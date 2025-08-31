# 🛠 Troubleshooting + Logs

## Common Issues
- 🔇 Subtitles not showing → fixed by ensuring UTF-8 encoding
- 🔌 Jellyfin not scanning → fixed by cleaning `.nfo` files
- 🚫 MeTube errors → switched to `yt-dlp` backend

## Tools Used
- `journalctl -u docker`
- `docker logs <container>`
- `ping` and `tailscale status`
---
name: tv-control
description: Control the Xiaomi TV A65 in the living room through the cloud-native MiTV Cinema device channel (no Mac dependency). Use for TV volume, launching apps, opening Xiaomi or Jellyfin items, opening official Xiaomi/Jellyfin search results pages, opening official Xiaomi playlists/rankings, searching the cloud media catalog, or reporting current/last playback status. Triggers include 电视, 遥控, 音量, 客厅电视, 打开电视, 小米影视, Jellyfin, 播放, 在播什么, 搜片, 榜单, TV, remote, volume.
---

# TV Control — Xiaomi TV A65

The TV is on the home LAN. The cloud Hermes container must **not** talk to the TV directly,
must **not** use ADB/MiLink/6095, and must **not** use `ssh tv` or `ssh mac` for TV actions.
All TV actions go through the cloud MiTV Cinema API and the TV-initiated authenticated
device channel:

```text
python3 /opt/data/mitvcinema/tv_cloud.py <action> [args...]
```

The script prints exactly one JSON object. Parse it and check `ok`. If `ok` is false,
report the `error` to the user and do not claim success. The script uses a dedicated
service token (`/opt/data/mitvcinema/hermes_service_token`) and pins the API certificate
(`/opt/data/mitvcinema/api_ca.crt`). Never print or copy the token.

The TV accepts only commands queued by the API (whitelist below). The TV polls its own
queue every 3 seconds with its device token; media playback stays independent of Hermes.

## Actions

| Action | Example | Notes |
|---|---|---|
| `status` | `... tv_cloud.py status` | Volume and playback provider status. |
| `volume` | `... tv_cloud.py volume get` / `up` / `down` | Volume is on the TV music stream. |
| `open-app` | `... tv_cloud.py open-app org.jellyfin.androidtv` | Allowed: org.jellyfin.androidtv, org.smarttube.stable, is.xyz.mpv, com.ktcp.video, com.cibn.tv, com.xiaodianshi.tv.yst, com.quark.yun.tv, com.netflix.ninja, com.spotify.tv.android. |
| `open-mitvhub` | `... tv_cloud.py open-mitvhub` | Brings the custom 影视中心 app to the front. |
| `open-xiaomi` | `... tv_cloud.py open-xiaomi 2676927` | Opens the original Xiaomi detail/player for a numeric content id. May start playback. |
| `open-xiaomi-search` | `... tv_cloud.py open-xiaomi-search 云初令` | Opens the official Xiaomi full-catalog search results page. The user picks a result. |
| `open-playlist` | `... tv_cloud.py open-playlist 71679` | Opens an official MiList/ranking page by numeric playlist id. Does not start playback. |
| `open-jellyfin` | `... tv_cloud.py open-jellyfin 10a24ed267f172f750967f270343e75c` | Opens a Jellyfin item (detail/playback) by item id. |
| `open-jellyfin-search` | `... tv_cloud.py open-jellyfin-search 中文` | Opens Jellyfin search results. The user picks a result. |
| `search` | `... tv_cloud.py search 纪录片` | Searches the **cloud media catalog** only (current catalog is empty until cloud drives are authorized). This does not search Xiaomi personal favorites/history. |
| `input` | `... tv_cloud.py input hdmi1` / `hdmi2` | Switches HDMI input through the TV app's native input API. |
| `playback` | `... tv_cloud.py playback` | Read-only provider status: `active`, `mediaid`, `ci`, `playtype`. |
| `now-playing` | `... tv_cloud.py now-playing` | Same as `playback`; title-level mapping is not available yet. If `active` is false, say no active Xiaomi playback was reported. |

Not available: key presses, power, uninstall/disable, arbitrary shell/ADB, account or
membership changes, absolute volume (use get/up/down), Xiaomi personal-library search
(cloud catalog only). Ask the user to use the TV remote or the 影视中心 app for those.

## Typical flows

- User: “打开电视 / 看看电视” → `status`; if needed `open-mitvhub`.
- User: “声音小一点” → `volume down`; “音量大一点” → `volume up`; “音量多少” → `volume get`.
- User: “打开 Jellyfin / SmartTube / Netflix” → `open-app <package>`.
- User: “在 Jellyfin 搜一下某部片” → `open-jellyfin-search <query>`.
- User: “播放《云初令》” → if you know a verified numeric Xiaomi id, `open-xiaomi <id>`;
  otherwise `open-xiaomi-search 云初令` and ask the user to choose. Do not invent an id.
- User: “打开一周热门电影排行榜 / 我的片单” → `open-playlist <id>` when the id is known;
  otherwise open the official Xiaomi search page and let the user pick.
- User: “播放 Jellyfin 里的某部片” → if a verified Jellyfin item id is known, `open-jellyfin <id>`;
  otherwise `open-jellyfin-search <query>` and ask the user to choose.
- User: “回到影视中心” → `open-mitvhub`.
- User: “电视现在在播什么 / 刚才看了什么” → `now-playing`; report the provider status
  truthfully. Do not claim a title is playing without an active provider id.

## Safety and boundaries

- **Never power off, uninstall/disable apps, change system settings, or expose ADB.**
- Before switching apps or inputs while something is playing, confirm with the user
  (or only do it when they explicitly asked to exit/switch).
- Never buy/upgrade membership or change accounts. Xiaomi detail/search pages may show
  VIP/ads prompts; ignore them.
- `open-xiaomi` may start playback. Use it only when the user asked to open/play a title.
- `open-xiaomi-search`, `open-jellyfin-search` and `open-playlist` open results/navigation
  pages only; they do not start playback.
- If the API or TV is unreachable, report the JSON error; the TV remains usable locally.
- Do not print tokens, passwords, account ids, or device ids in the reply.

## Verification

Start with `status` and check `"ok": true`. The API is reached at the cloud host gateway
(`https://172.17.0.1:18443`) from inside the container; the public HTTPS entry is
`https://<服务器IP>/mitv-api/` and is not needed for Hermes. The TV must be paired to the
cloud API (device channel) for commands to complete.

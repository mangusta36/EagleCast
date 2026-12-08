# Keyword Cannibalization Review

## Confirmed architecture

No duplicate primary keywords were found in the source inventory. Each article has a declared primary keyword and a distinct slug. The main risk is semantic overlap, not exact duplication.

## Risk pairs and resolution

- `/blog/fix-iptv-buffering`: diagnose symptoms and fixes. `/blog/internet-speed-for-iptv`: explain capacity and network requirements. Link between them; do not merge.
- `/blog/internet-speed-for-iptv`: bandwidth planning. `/blog/how-to-optimize-home-network-for-iptv-streaming`: router, Wi-Fi, Ethernet, and QoS workflow. Keep separate.
- `/blog/best-devices-for-iptv`: choose hardware. Platform setup articles: install/configure on a named platform. Use platform-specific anchors.
- `/blog/iptv-login-formats-m3u-xtream-codes-portal`: account fields and safe login terminology. `/blog/iptv-playlist-formats-m3u-xtream-codes-guide`: playlist format concepts. Keep the former operational and the latter explanatory.
- `/blog/best-iptv-apps-comparison-tivimate-smarters-xciptv`: compare players. `/blog/tivimate-iptv-player-setup-guide`: configure TiviMate. Keep comparison versus instruction intent.
- `/blog/what-is-iptv`: definition and delivery model. `/`: branded service choice. Do not target generic definition terms in the homepage title.
- `/blog/iptv-picture-quality-hdr-codecs-frame-rates`: standards and diagnostic model. `/blog/fix-iptv-buffering`: delivery interruptions. Keep image quality separate from playback stability.
- `/blog/iptv-subtitles-closed-captions-accessibility`: accessibility tracks and controls. Platform setup pages: device setup only. Link contextually without changing primary intent.

## Monitoring

After URL-level GSC data is exported, group queries by normalized intent and inspect pages receiving impressions for the same query. Do not redirect, canonicalize, or merge pages based on title similarity alone.

# Pranto Play

General live TV — news, entertainment, movies, sports, music and more —
in a clean mobile-first Android app.

- Package `com.ahad.prantotvmobile`, Media3 ExoPlayer, single activity.
- The channel list lives in `channels.m3u` in this repo; the app fetches it
  on every start (cached copy, then the built-in asset, as fallbacks), so
  channel fixes never need a new APK.
- Signed with the permanent Pranto TV key (CI secrets), same as Pranto TV.

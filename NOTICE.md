# Attribution and provenance

This project redistributes modified source from:

- jasonxu114514/opencode2api — https://github.com/jasonxu114514/opencode2api
- Source baseline commit: 2e938ef0e3d030ceee7036a4cec8ee44d859d959
- License: GPL-3.0-or-later, with the upstream LICENSE retained verbatim.

Local changes are an experimental snapshot from 2026-12-09 (WIB): legacy Docker builder compatibility, source IPv6 prefix validation accepting delegated /80, WARP device token retention and best-effort cleanup, generated registration identifiers, and a shorter local egress cooldown. These changes have not demonstrated a successful upstream completion and do not establish a fix for HTTP 429.

The new README, local deployment example, and investigation notes distinguish this snapshot from upstream. Original source authorship and license notices remain intact. No upstream Git history, production credentials, Android APK, or private captures are included.

Related deployment/reference projects discussed during investigation:
- https://github.com/ebouther/opencode-unlimited-proxy
- https://github.com/ignicat/opencode-unlimited-usage

Those projects are references; their full source is not bundled in this snapshot.

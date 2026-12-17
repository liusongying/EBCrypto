# Deployment note

This repository is a fork of [Henglie/EBCrypto](https://github.com/Henglie/EBCrypto),
deployed as a separate, non-commercial CTF learning site. The upstream project
and its contributors retain their respective copyrights. The upstream code is
used under the Apache License 2.0; see `LICENSE` and the third-party notices in
the repository. Third-party resources, including the Cheonhyeong font, remain
subject to their own terms and must not be used commercially where those terms
prohibit it.

Deployment changes in this fork:

- Added `vercel.json` for static hosting on Vercel, including the
  cross-origin isolation headers required by multithreaded WASM.
- Added `.vercelignore` so local launchers, MCP/bridge code, documentation
  images, and development tools are not published as website assets.
- Changed the Service Worker install step to precache the application shell
  plus the one-key decoder's static module closure (about 4 MiB), instead of
  the complete upstream core precache. Other algorithm modules and heavy
  assets are cached after use, and the existing optional offline packs remain
  available for explicit installation. This avoids downloading roughly
  23 MiB and making about 1,120 requests for every first-time visitor while
  keeping the homepage's main feature fast on first use.
- Added parallel cache warming in the one-key decoder Worker before its
  ordered module imports, preserving the upstream registration and detect
  patch order.

The browser toolbox itself is upstream EBCrypto. Features that require a
local bridge, local MCP service, or other programs on the visitor's computer
still require those local programs; the static deployment does not provide a
public backend for them.

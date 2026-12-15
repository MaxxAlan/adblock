# ESP blocklist
Public download: https://raw.githubusercontent.com/MaxxAlan/adblock/main/blocklists/blocklist.bin

This is an ESP format-v2 snapshot (176,826 entries), not a live build service.
It adds the ten observed banner, pop-up, and redirect domains for TruyenQQ and LX Manga
from data/custom.txt without targeting the two reading-site hostnames.

The combined blocklist data is licensed under GPL-3.0. It incorporates
[HaGeZi Multi LIGHT](https://github.com/hagezi/dns-blocklists) (GPL-3.0)
and [StevenBlack hosts](https://github.com/StevenBlack/hosts) (MIT); their source
snapshots and notices sit in sources/. The firmware is separate and retains
its upstream MIT license.

Rebuild from the repository root:
    python tools/build_blocklist.py blocklists/blocklist.bin blocklists/sources/stevenblack-hosts.txt blocklists/sources/hagezi-light.txt data/custom.txt

Vietnamese ad-server review: the list includes `ads.zdn.vn` from [hostsVN](https://github.com/bigdargon/hostsVN/blob/be42ea69ce4b73b714621cac32ed4f616d5eb1d8/source/adservers.txt) (MIT; notice in sources/). Broad site, chat and CDN domains are not imported from that source.

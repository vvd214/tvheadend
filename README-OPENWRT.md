# Tvheadend OpenWrt / ImmortalWrt Lite

Unified branch: `build/openwrt`.

| Target | Device | SDK target | IPK architecture |
| --- | --- | --- | --- |
| immortalwrt | XY-C5 | ImmortalWrt 23.05.6 ramips/mt7621 | mipsel_24kc |
| buffalo | WZR-HP-AG300H / WZR-600DHP | OpenWrt 19.07.9 ar71xx/generic | mips_24kc |

The two SDK jobs retain the previously successful recipes, source selection, feed pins, feature flags and platform-specific validation. ImmortalWrt builds the current branch source (including the WebUI locale fix); Buffalo builds upstream commit `547f8bfaec9307d3ba59370159df792295593f59` with all nine legacy patches. The shared XMLTV grabber and UCI config are copied into each SDK recipe before compilation. The init scripts remain separate.

## Build

`.github/workflows/build-openwrt.yml` supports manual dispatch with target `all` (default), `immortalwrt`, or `buffalo`. The build jobs are independent and run in parallel for `all`. There is no push or schedule trigger. GitHub requires a workflow with `workflow_dispatch` on the default branch to enable manual dispatch; the default branch has intentionally not been modified during this consolidation. Register the workflow on the default branch before attempting the first manual run, then select `build/openwrt` as the ref.

The release job publishes only after all selected builds succeed. A full build publishes one prerelease with two architecture-specific ZIPs and SHA256SUMS; single-target builds use separate tags. Each ZIP includes its IPK(s), checksums and build metadata. Buffalo includes the previously collected dependency IPKs.

## Installation

Extract only the ZIP for your firmware and CPU architecture. Back up `/etc/tvheadend` and `/etc/config/tvheadend` before updating. On ImmortalWrt, install the Tvheadend IPK using the matching feeds for dependencies. On Buffalo, install the extracted IPKs together with `opkg install ./*.ipk`. USB DVB tuners need matching kernel drivers and firmware. Restrict ports 9981 and 9982 to trusted networks.

The shared EPG grabber supports HTTP/HTTPS via curl and local XML via the WebUI Extra arguments field. Do not change either SDK or legacy source pin without separate validation. No build has been run as part of the consolidation.

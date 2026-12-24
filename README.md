# PirateBox for OpenWrt

File sharing, forum and live chat: anonymous, local and offline. Lightweight static frontend (light/dark theme saved in the browser), backend written in ucode running on `uhttpd`. No IP or request logging.

Requires OpenWrt 22.03 or later with `opkg` (up to 24.10), including GL.iNet firmware based on 22.03. Depends on `ucode`, `ucode-mod-fs` and `uhttpd`.

## Build

```sh
./build.sh                                            # dist/piratebox_1.0.0-1_all.ipk
ARCH=mips_24kc RELEASE=22.03.4 ./build.sh --offline   # dist/piratebox-offline_1.0.0-1_mips_24kc.tar.gz
```

The `--offline` bundle (needs `curl` on your computer) contains the `.ipk` plus the dependencies downloaded from the official OpenWrt feed and verified with SHA256, so the router does not need internet access. `ARCH` is the router architecture (`opkg print-architecture`, e.g. `mips_24kc` for the GL-AR300M) and `RELEASE` is the OpenWrt version (`/etc/openwrt_release`).

Alternatively, with the OpenWrt SDK: copy this folder to `package/piratebox` and run `make package/piratebox/compile`.

## Tested hardware

| Router | Firmware | Architecture | Wi-Fi driver |
| --- | --- | --- | --- |
| GL.iNet GL-AR300M | GL.iNet 4.2 (OpenWrt 22.03.4) | `mips_24kc` | `mac80211` (Atheros) |
| GL.iNet GL-MT300N-V2 | OpenWrt 22.03.4 | `mipsel_24kc` | `mtk` (MediaTek) |

Other OpenWrt 22.03+ routers should work but are untested; build the offline bundle with the right `ARCH`.

## Install

**Without internet on the router** (works on GL.iNet and plain OpenWrt):

```sh
scp dist/piratebox-offline_*.tar.gz root@192.168.1.1:/tmp/
ssh -t root@192.168.1.1 "cd /tmp && tar xzf piratebox-offline_*.tar.gz && sh piratebox-offline/install.sh"
```

The script installs only the dependencies that are not already present, then PirateBox.

**With internet on the router:**

```sh
scp dist/piratebox_*.ipk root@192.168.1.1:/tmp/
ssh -t root@192.168.1.1 "opkg update && opkg install /tmp/piratebox_*.ipk"
```

On GL.iNet the router IP is `192.168.8.1`. During installation you are asked for:

1. **Access point SSID** (open network, created on every Wi-Fi radio)
2. **Local hostname** mapped to the router IP (default `pirate.box`)
3. **Path** where files, forum and chat are stored (default `/mnt/sda1/piratebox` if a USB drive is present, otherwise `/srv/piratebox`)

At the end a summary of the values you entered is shown. Then just connect to the SSID and the captive portal should be triggered, if not turn off mobile data and open `http://<hostname>/`.

Non-interactive: prefix `PB_SSID="Pirate Net" PB_HOSTNAME=pirate.box PB_PATH=/mnt/sda1/piratebox` to `opkg install` or to `sh piratebox-offline/install.sh`.

## Management

| Action | Command |
| --- | --- |
| Reconfigure | `piratebox-setup` |
| Remove | `opkg remove piratebox` (data stays in the chosen path) |
| Delete a file | `rm <path>/files/<name>` |
| Clear chat / forum | `rm <path>/chat.jsonl*` / `rm <path>/forum/*` |
| LuCI panel | `http://192.168.1.1:8080` / `https://192.168.1.1:8443` (port 80 belongs to PirateBox) |

## Notes

- Use a USB drive for the data: the router flash is small (uploads are rejected when less than 2 MB are free). The per-file limit is `max_upload_mb` in `/etc/config/piratebox` (default 512).
- Captive portal: when a phone joins the network it checks for internet access by contacting well-known hosts (e.g. `connectivitycheck.gstatic.com`, `captive.apple.com`). PirateBox answers those lookups with the fake public address `203.0.113.1` (phones ignore private addresses) and a firewall rule (`firewall.pb_captive_http`) forwards that traffic to the router, which replies with a redirect to `http://<hostname>/`. The phone concludes it is behind a captive portal and shows the "sign in to network" notification that opens PirateBox, while mobile data keeps working for everything else.
- Uploads from phones: some captive portal assistants block access to the phone's local files. If choosing a file does not work there, turn off mobile data and open `http://<hostname>/` manually in the browser to upload.

## Layout

```
root/                 files installed on the router (web, ucode CGI, init, setup)
control/              .ipk metadata and scripts
offline/install.sh    installer included in the offline bundle
PirateBox-logo.svg    logo (copied into the web app at build time)
build.sh, Makefile    standalone build / OpenWrt SDK
```

## DIY Hardware & Captive portal UI

<img width="1200" alt="WhatsApp Image 2026-10-08 at 11 00 28" src="./20261116_212753.jpg" />

<img width="1074" height="1928" alt="WhatsApp Image 2026-10-08 at 11 00 28(1)" src="./Screenshot_20261116_212217_Captive Portal Login.jpg" />

<img width="1200" alt="WhatsApp Image 2026-10-31 at 15 06 54" src="./20261224_134505.jpg" />

<!--<img width="1200" height="1600" alt="WhatsApp Image 2026-10-31 at 15 06 54" src="https://github.com/user-attachments/assets/0a68521d-1016-4b52-a7b4-b4bf6df967b6" />-->

## Bill of materials

- Solar Power Management Module (D) Accessory for 6V~24V Solar Panel: https://amzn.eu/d/03f6ytJU | ~23€
- GL.iNet GL-MT300N-V2 Mango Travel Wi-Fi mini router: https://amzn.eu/d/07KRFFI3 | ~31€
- Enjoysolar Mono 20W 12V Monocrystalline Solar Panel: https://amzn.eu/d/0fhp0rX2 | ~35€
- Amazon Basics USB-A 2.0 Male to Micro USB: https://amzn.eu/d/0aUsbZih | ~6€
- Waterproof Junction Box for Outdoors IP67: https://amzn.eu/d/02zbTvOM | 23€
- 3x 3.7V Rechargeable 18650 batteries that you can buy in e-cig stores | ~30€
- Bipolar electric cable for outdoor 3mt | ~2€

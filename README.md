# Home Wi-Fi Fix: Airtel AOT5221ZY + TP-Link Archer AX12 Mesh

*Work done 2–3 December 2026. Passwords and the real Wi-Fi names are deliberately left out; [home Wi-Fi] and [backup Wi-Fi] stand for the two network names.*

## 1. The problem

- The **Airtel AOT5221ZY** fibre router and the **TP-Link Archer AX12** both broadcast the Wi-Fi name **"[home Wi-Fi]"**, but they were **two separate networks** (192.168.1.x and 192.168.0.x). Phones jumped between them and lost their connection.
- The TP-Link's LAN address had been set to clash with the Airtel's range (the TP-Link later corrected itself to 192.168.0.1).
- The TP-Link's 2.4 GHz used Auto and landed on **channel 4**, overlapping the Airtel's channel 6.
- Old firmware on every TP-Link device: AX12 **1.1.22**, RE205 and RE305 **1.0.23**.

## 2. What was tried, and what we learned

| Attempt | Result |
|---|---|
| TP-Link in **Access Point mode** (one network) | Worked for internet, but the Airtel has its own **EasyMesh controller locked ON by Airtel**. With it on the same network, the TP-Link refused to run its mesh, and the RE205 and RE305 lost their connection. |
| TP-Link joins the **Airtel's mesh** as a satellite | Failed: the two brands didn't cooperate. The TP-Link got stuck and needed a **factory reset**. |
| **Final:** TP-Link in **Router mode** as mesh main + Airtel Wi-Fi renamed | ✅ Works. One "[home Wi-Fi]" network across all three floors. |

**Lesson:** don't switch this TP-Link to AP or satellite mode while the Airtel's locked mesh controller is on the network.

## 3. Final setup

| Device | Where | Role | Wi-Fi name | Channels | Firmware |
|---|---|---|---|---|---|
| Airtel AOT5221ZY | 1st floor | Internet (PPPoE), network 192.168.1.x | **[backup Wi-Fi]** (same password) | Auto (5 GHz 36, 2.4 GHz 1/6) | R_2.29 (unchanged) |
| TP-Link Archer AX12 | 1st floor, shelf | Router mode, **EasyMesh main**, network 192.168.0.x | **[home Wi-Fi]** (Smart Connect) | 2.4 GHz **ch 11** @ 20 MHz · 5 GHz **ch 149** @ 20/40/80 MHz | **1.5.1** |
| TP-Link RE205 | Ground / 2nd floor | EasyMesh satellite | [home Wi-Fi] | Follows main | **1.0.50** |
| TP-Link RE305 | Ground / 2nd floor | EasyMesh satellite | [home Wi-Fi] | Follows main | **1.0.50** |

Cabling: Airtel LAN port → TP-Link **blue (Internet)** port. Admin pages: Airtel `http://192.168.1.1`, TP-Link `http://192.168.0.1`.

## 4. Changes made

1. Updated the AX12 firmware: 1.1.22 → 1.4.1 → **1.5.1**.
2. Set fixed channels (11 / 149) so the mesh doesn't overlap the Airtel.
3. Tried AP mode, then reverted. Factory-reset the AX12 and set it up again with the Tether app (Dynamic IP, Smart Connect, same Wi-Fi name and password).
4. Re-paired the **RE205** and **RE305** into the mesh using **WPS**: a quick click of the router's physical button, then the repeater's button, with the repeater placed near the router.
5. Updated both repeaters to firmware **1.0.50** from the TP-Link's mesh page.
6. Renamed the Airtel's Wi-Fi (both bands) to **[backup Wi-Fi]**, so only the mesh uses "[home Wi-Fi]".
7. Declined the TP-Link's offer to share client information with a third party.
8. Moved the TP-Link **off the top of the fridge** onto a wooden shelf, away from the Airtel box, with the antennas set 2 up and 2 sideways.

## 5. Results

| Measurement (laptop on 1st floor) | Before | After |
|---|---|---|
| Download near the router | 84–90 Mbps | **97–102 Mbps** (full plan, ~100 Mbps) |
| Upload | 42 Mbps | 51 Mbps (a later test showed 8–12, see below) |
| Ping | 48 ms | **33 ms** |
| Via a repeater | not measured | ~54 Mbps down / 47 up |
| Wi-Fi signal to router | 81% | **94%**, 1,201 Mbps link |

## 6. Open items and recommendations

- ⚠️ **Upload dropped to ~9 Mbps** in the last test (3 Dec, after midnight), while download stayed at full speed. Wi-Fi is not the cause. Most likely another device was uploading (a phone backup, CCTV or a video call). Re-test; if it stays low, call Airtel on 121.
- **For full speed on the ground and 2nd floors:** connect each repeater to the TP-Link with an Ethernet cable (Ethernet backhaul is supported), or use powerline adapters.
- **Use strong, separate passwords** for the Wi-Fi and for each router's admin login.
- Save a **TP-Link config backup** (Advanced → System → Backup & Restore).
- Put the **Airtel box on the mini UPS** too, so the internet stays up during power cuts.

## 7. Quick help

- **TP-Link WPS/Reset button:** a *quick click* starts WPS pairing; *holding it for ~10 s* is a **factory reset**.
- **A repeater lost connection?** Unplug it and plug it back in. If it's still not back: bring it near the TP-Link, give the TP-Link's button a quick click, then press the repeater's WPS button within 2 minutes.
- **Backup Wi-Fi:** if the TP-Link fails, connect to **[backup Wi-Fi]** (same password).

---
*Prepared with Claude Code.*

# [12/23/2026]
- <b>December 2026 Security Update</b>
- Upstream trees from LineageOS
- Upstream kernel to 5.10.276
- Fix FaceUnlock (ParanoidSense) where it keeps saying "Something went wrong, Try again." for every 4 hours + improvement
### Changes from LineageOS mt6895/plato trees:
- Drop unused NFC configs / blobs
- Pull missing fts touch firmware
- Grab LPPeServices blobs from Pacman + Pull LBS Blobs
- Support A-GPS Toggle
- Build the MediaTek Wi-Fi HAL and wpa_supplicant_8 lib

## Changes from LineageOS mt6895/plato trees:
- Drop unused NFC configs / blobs
- Pull missing fts touch firmware
- Grab LPPeServices blobs from Pacman + Pull LBS Blobs
- Support A-GPS Toggle
- Build the MediaTek Wi-Fi HAL and wpa_supplicant_8 lib
# [11/14/2026]
- [PixelOS November 2026 Update](https://blog.pixelos.net/blogs/2026-11-09-November-Update)
- Synced MT6895 Kernel source from LineageOS
- Removed CIT

# [10/23/2026]
- [PixelOS October 2026 Update](https://blog.pixelos.net/blogs/2026-10-19-October-Update) - Certificate removals and blocklist fix included (10/22/2026) 
- Upgrade kernel to 5.10.272
- Introduce Bluetooth A2DP Offload Support
- Switch to lineage fork of displayservice HIDL
- Enable MML support
- Commonize mediatek HIDL audio service
- Build mtkradioex and netdagent from source

# [10/05/2026]
- Update blobs from OS2.0.217.0.VLQMIXM
- Update MSSI IMS stack from Pacman B4.1-260813-0941
- Build MSSI common overlay from source 
- Build Mediatek {Telecom, Telephony}-common from source
- Tune memory management and ZRAM configurations
- Included MiuiCamera Leica mod project by [NaufalSaputraa/PlatoCamera]((https://github.com/NaufalSaputraa/PlatoCamera)

## Notes: 
- Credits to NaufalSaputraa, ItzDfPlayer, HolyBearHome, Sevtinge - for MiuiCamera Leica Mod, other modifications and fixes!
- Modem seems to not randomly crash anymore after new firmware update from HyperOS. Report if modem still crashes! Provide logs if you're able to.
- For users who were having issues with Dual-Sim in the past, try testing after updating. Report if it still doesn't work.

--- 

# [09/12/2026]
- Initial Release of PixelOS A17 for Xiaomi 12T September 2026 Update
- Update kernel to 5.10.269
- Opt in legacy UDFPS enroll UI
- Addressed all denials for CITApp
- RenderEngine now uses SkiaGLThreaded

---
Learn more at [blog.pixelos.net](https://blog.pixelos.net)

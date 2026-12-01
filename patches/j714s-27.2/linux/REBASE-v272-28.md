# linux-aurora r28 rebase: v272-27's 24 patches onto current upstream

> 2026-12-01: re-pinned again on main b32acf0b7844. Old 0004 (new 0003, AVE 26B123) is dropped: aurora-silicon/linux #3395 merged the same build (CRC 0xd33ed3b4, same layout), enabled rather than probe-only. The J716s jack patch (new 0009) took upstream's Touch ID pin 138 into its gpio-reserved-ranges. The series below is renumbered 0001-0016 in the repo; this table keeps the first re-pin's numbers.

- Old base: aurora-silicon/linux 7f00dc6bc52c (v272-27) + 24 patches (/tmp/r28-patches)
- New base: origin/main ea7aa3645c1cb853c0320b0f9f1a8515f63d5479 (1232 commits later)
- Tree: /tmp/r28, HEAD 0177be40d902
- Series: /tmp/r28-out/0001..0017, written with `git format-patch origin/main`
- Control: all 24 old patches still `git am` in order onto 7f00dc6bc52c (checked in a scratch worktree, since removed)
- Not done: no kernel image or package built, nothing pushed or published

## Per-patch decisions

| Old | Decision | New | Evidence |
| --- | --- | --- | --- |
| 0001 adaptive sync param name | (c) ported clean | 0001 | Upstream still sends a bare `15` at both fw27 sites (iomfb_template.c). #3616 (af1413ddc1c7) touched dcp-refresh.h/iomfb.c/tests only. No functional change |
| 0002 refuse brightness after DCP crash | (a) upstream | - | 1e5eebd9656d, PR #3283 (ba10707d4b6b): identical `dcp->crashed` checks in dcp_get/set_brightness |
| 0003 fw 27.3 full IOMFB table + 27.3 swap record | (c) ported clean | 0002 | iomfb_v27.c/.h and iomfb-peer-runtime-v27.inc are unchanged since the old base. Upstream dcp_methods_27_3 is still the 20 traced entries |
| 0004 AVE T6050 27.2 26B123, probe only | (c) ported, adapted | 0003 | Upstream df3607c3ac9d (#3447) added a *different* T6050 27.2 build: "26B8125", CRC 0x1e27a926, read from a K114s stub, with 26A428 layout. Ours is 26B123 CRC 0xd33ed3b4 (J714s IPSW AppleAVE2FW_H17D), probe-only. Kept beside theirs. ave-abi-test.c build_count 3 -> 4, plus a builds[3] check |
| 0005 J714s HDMI DT | (c) ported | 0004 | Upstream J714s still has atc3_phy disabled and no HDMI. Only the #include context changed (upstream moved AVD/AVE to t6050-media.dtsi). The dp-phy driver and dcp mux-index/dp-xbar support are upstream. The DT matches atc-t6050-dp.c on main: 3 domains usb-aon/common/wrapper, and the "dp0" names are for combo PHYs only. The j714s/j716c machine check there is the combo CIO sleep path, not this PHY. #3609 (39e3e079aec5) is driver-only: DCPAV on endpoint 0x2a for every t6050-dcpext, which this port gets too. No DT requirement |
| 0006 T6050 HDMI: complete flips locally while connecting | (c) ported, adapted | 0005 | Upstream da9a2c94b1ef (#3252) arms the swap watchdog for fixed HDMI. 0006's own message says that alone did not help on the J714s, so it is kept. Upstream folded the boot HPD sample into dcp_fixed_hdmi_reconnect(). The "sink at boot" hold moved there, taken only on the bring-up call (poweroff_unplugged), not on the deep-sleep reconnect |
| 0007 T6050 HDMI: set the output up again after sleep | (c) ported clean, see Unsure | 0006 | dcp_fixed_hdmi_reinit_locked() and the s2idle path of dcp_platform_resume() are still gated on external_native. The crossbar driver's apple_dpxbar_resume() is still T6030-only (t6030_dpin). Upstream's new firmware-sleep path (dcp_s2r_*: converter power on, dcp_fixed_hdmi_reconnect(dcp, false)) also does not reselect the crossbar. But #3591 (36f0cac7fee1) changed the fixed DP PHY under it: see Unsure |
| 0008 centauri t6050 WPA/WPA2 mixed (TKIP group) | (c) ported clean | 0007 | centauri_wifi.c is unchanged upstream. Connect still requires a CCMP group cipher |
| 0009 J716s front camera | (c) partly upstream, rest ported | 0008 | ISP include upstream (63f9b860c981, #2275: J716s includes t6050-isp.dtsi, same isp0 as old t6050-j716c-isp.dtsi). Kept only the &isp0 override: 1280x720 preset1, plus the cil reg, apple,cil-config, apple,cil-active-high and apple,imx958-setfile, none of which has a reader in the kernel tree (same as v272-27) |
| 0010 macaudio apple,j716-macaudio -> jack-only cfg | (b) superseded | - | d64ac3782ae9 (#3085) maps apple,j716-macaudio to macaudio_j716_cfg: speakers only behind the v2 Speaker Protection lease (spk_v2_only). macaudio_k114_cfg no longer exists. Our entry would be dead (first match wins). The J716s DT has no speaker link and holds amp shutdown low. macaudio sets has_speakers only when it finds a speaker dai-link, so a jack-only card drops the speaker controls and the v2 lease path is never set up. Not run on hardware |
| 0011 J716s jack, mics, AOP; speakers held off | (c) ported clean | 0009 | Upstream J716s still says "Audio is not brought up" |
| 0012 sleep: admit binned part (#3419) | (c) ported from PR head | 0010 | PR open. Cherry-picked head 9c56dce5a3b2: same diff as 0012, with the PR's message and Signed-off-by |
| 0013 J714s software camera indicator (#3661) | (c) ported from PR head | 0011 | PR open. Cherry-picked head 2c29469663cf (same DT lines, the PR's message and Signed-off-by) |
| 0014 J714c SEP and Touch ID | (c) ported | 0012 | Not upstream for the J714c (upstream's shared t6050-touchid.dtsi, 077c62ee6d8c #3376, does not cover it). Context only. New 0016 later switches the J714c to the shared file |
| 0015 J714c High Power mode | (c) ported clean | 0013 | Not upstream |
| 0016 J714c GPU + panel hand-off | (c) ported clean | 0014 | Not upstream |
| 0017 J714c jack, mics, AOP; speakers held off | (c) ported clean | 0015 | Not upstream |
| 0018 J714c keep FAB1_SOC on | (a) upstream (equivalent) | - | 88d188d9e642 (#2278): t6050-media.dtsi sets ps_fab1_soc apple,always-on, and the J714c includes it |
| 0019 J714c described as the J714s | (c) ported, regenerated | 0016 | Rebuilt from current upstream t6050-j714s.dts with the same J714c values. Follows upstream: t6050-soc-max.dtsi (e36ad0d661e3), shared t6050-touchid.dtsi with j714c files, t6050-media.dtsi, t6050-isp.dtsi, shared t6050-sn012776-speakers.dtsi with `/delete-node/ dai-link@1` (amps described, no speaker link, as before). peripherals.dtsi apciec0/1_dart conditions gained T6050_J714C beside upstream's T6050_ATCn_USB4_ROUTER |
| 0020 aop-audio: sense from driver-owned ring | (a) upstream | - | edf11ddd623b, PR #3084 (71806e8212ac) |
| 0021 aop-audio: guard sense_ring_done | (a) upstream | - | b7028feb2f7a, PR #3084 |
| 0022 aop-audio: constrain sense FE buffer | (a) upstream | - | cf330a1c264c, PR #3084 |
| 0023 aop-audio: verified pw0 before rearm | (a) upstream | - | 5f1321879f34, PR #3084. Upstream t8152_aop_audio.rs = old base + 0020..0023 + #3312 (dfc98f5efa46) exactly |
| 0024 J714s LSTX pin back | (c) ported clean | 0017 | Not upstream. Still needed because new 0004 re-reserves AOP pin 79 |

Totals: 24 old patches -> 17 remaining. 7 dropped: 0002, 0018, 0020-0023 already upstream, 0010 superseded.

Ported commits keep the original author, date and message. Each adapted one has a
"[r28 port: ...]" line saying what changed.

## Checks

- DTBs: all 11 apple/t6050-*.dtb built (defconfig, archlinux:base-devel, O=/tmp/r28-o),
  with no dtc warnings.
- Old vs new DTBs: J714c, J714s and J716s from the old series (built in the scratch worktree) compared with
  the new ones (decompiled, sorted, phandles masked).
  - J714c and J714s: the same upstream-caused differences on both boards (acio2/acio3
    rework, media DART reg-names, gpu-busy, SMC dark-wake and SoC-die keys) and nothing else.
  - J716s: our isp0, sound, AOP, i2c2 and hog nodes are unchanged.
- C objects: aurora_defconfig + COMPILE_TEST, with DRM_APPLE, VIDEO_APPLE_AVE (and its KUnit),
  APPLE_SOC_SLEEP and APPLE_CENTAURI_T6050(_WIFI); RUST off; aarch64-linux-gnu-gcc.
  - Built: drivers/gpu/drm/apple/ (all iomfb_v* template objects and appledrm.o),
    drivers/media/platform/apple/ave/ (including ave-abi-test.o), drivers/soc/apple/sleep.o,
    drivers/net/wireless/apple/centauri/t6050/.
  - Result: no errors or warnings at the default W level, and no modpost or link step.
  - W=1 stops on an existing -Werror in apple_drv.c, which no patch touches.
- KUnit: not run.
- Cleanup: the scratch worktree /tmp/r28-base and the fetched refs/pr/3419 and refs/pr/3661
  are removed from ~/m5/work/linux. Build outputs are left in /tmp/r28-o and /tmp/r28-oc
  (DTBs and C objects), plus /tmp/r28-dts (decompiled DTBs).

## Unsure

- **New 0006 (old 0007), together with upstream #3591 (36f0cac7fee1)**. On main a fixed DP
  PHY (the HDMI ATC3 one) is started once at probe and never stopped. Deactivation now only
  drops the link. atc_start() returns early while `enabled`, and the PHY driver has no
  suspend/resume handling for a non-combo PHY. 0007's message assumes the opposite: "the
  suspend's DPTX deactivate stops that PHY and the next activate starts it again".
  - If ATC3's domains lose power across s2idle, nothing on main restarts the PHY, and 0007's
    crossbar reselect alone may not bring HDMI back after a wake.
  - This cannot be settled without hardware. 0007 is ported as it is; its PHY reasoning is out
    of date. Needed: s2idle with a display on HDMI, on the J714s.
- Upstream's shared t6050-isp.dtsi (63f9b860c981) no longer marks ps_isp_sys
  `apple,always-on`, which the old t6050-j716c-isp.dtsi did. That is the one
  "power-controller@3a0" difference in the J714s/J714c DTB comparison. It is upstream's
  change and is not an ATC3 domain.
- New 0003 (AVE): CRC 0xd33ed3b4 comes from the IPSW image, not from a running J714s. If the
  J714s 27.2 stub actually preloads the build upstream calls 26B8125 (0x1e27a926), upstream
  already covers it and this patch is redundant. `dmesg | grep -i ave` on the J714s settles it.
- New 0005: upstream's #3252 watchdog and our local-completion hold now coexist. Held flips
  never reach the firmware, so the watchdog is not armed for them. Untested on hardware.
- New 0008: the cil and imx958-setfile properties are inert in the kernel (as in v272-27). The
  boot loader might read them; not checked.
- New 0016: a regenerated file, not a mechanical port. The J714c also takes later upstream
  J714s changes, notably the SMC soc-die 100/110 C limits "from the J714sAP ADT's PMP nub",
  which are not verified for the M5 Max. The J714c also still binds apple,j714-macaudio
  (as before).
- New 0002: upstream dcp-firmware-test.c still expects fw 27.3 -> DCP_FIRMWARE_UNKNOWN in
  dcp_check_firmware_version() (a separate gate from the method table); KUnit not run.

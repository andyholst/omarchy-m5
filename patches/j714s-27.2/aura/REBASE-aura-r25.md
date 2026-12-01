# Aura r25: the J714s 27.2 series rebased onto aura main f6d78b68

Old base 22b71758dfd048f6a874073db55fbe6bd1d17f44 (11 patches), new base
f6d78b6872ac28eb6c1d92e998617642e70d5ee4 (v1.0.0b18-6, 1167 commits newer). New series: 3 patches
(0001-0003 in this directory), concatenated as aura-j714s-27.2.patch
(sha256 99e209fd47e86dc7e57e8da9b1b33de63c3625a8cb2a1d87a87453b35c6fdd7a).

## Per old patch

- 0001 GPU + display hand-off on 27.3 beta 1 (TripleU): SPLIT. GPU 26B123 G17S row: PORTED as new
  0001 (author kept). Upstream's T6050 G17S build table has 26A428 S, 26B8125 S, 26A428 D and
  26B123 D only; the J714s 26B123 G17S digest 2b4613c6... is nowhere in main. Without it
  dt_set_gpu_t6050() refuses at check 1 and #534's t6050_gpu_opps() never runs (it is called only
  after the digest match). The digest is the one v272-28's hw/t6050.rs admits as
  "27.2 (26B123), G17S"; the record offsets are byte-identical to upstream's 26B8125 row.
  26C5035r G17S (J714s, 27.3 beta 1) row: OBSOLETE (firmware target is 27.2, not the 27.3 beta).
  DCP 27.3 beta 1 unpinned path + compat <27 3 0>: OBSOLETE for the J714s (27.2 target); upstream
  7d9d6b00/8df57f43 now carry a pinned 27.3 beta row (J714c image 58CB3FFC-..., ESP Stage 2 only).
- 0002 notch rows by default (TripleU): UPSTREAM, #452 (9e1df433, Ryan Murray). kboot_show_notch()
  now defaults to the ADT's /product partially-occluded-display and sets /chosen/asahi,show-notch
  = "1" when rows are kept; chosen.asahi,show-notch=0 still opts out. Ours was unconditional on
  T6050/T6051. The J714s ADT must have partially-occluded-display: 22b71758's get_notchless_fb()
  cropped the notch only on that same property, and 0002 existed because the J714s was cropped.
  Inferred, not read from a live ADT.
- 0003 M5 Max 27.3 GPU digest, aura #172 (TripleU, co-author joshuaswarren): PORTED as new 0002.
  Upstream's #281 G17C fill (a3353bdf, ADT-driven, no digest) only takes apple,agx-g17c nodes;
  v272-28's t6050-j714c.dts includes t6050-j714s-gpu-panel.dtsi, whose sgx node is
  "apple,agx-g17s", so the J714c still goes through the G17S digest table. Logged as G17C.
  27.3-beta only, kept for parity with the old series; drop if no one runs the M5 Max on 27.3.
  NOT cross-checked with v272-28: the kernel's "27.3 (26C5035r), G17C" entry has digest
  543f7cf9... with records at 0x4976c/0x9d1ec, while #172's row is b7971783... with 26A428's
  records (0x49720/0x9d1d8). Same firmware normalized two ways is possible but unverified.
- 0004 J714s camera on 27.3 beta 1: UPSTREAM/OBSOLETE. #362 (5cde310b "take the camera's sensor type
  from the ADT on every board") removed the board table; dt_set_t6050_isp() now takes any board
  with an isp alias on firmware >= 27.0 (or unknown) whose ADT isp0 has a sensor-type and exactly
  the two segments TEXT iova 0 size 0xc1c000 remap 0x10000000000, DATA iova 0xc1c000 size
  0x13d0000 remap 0x10000c1c000 - the J714s's values. Same DT props as before (apple,platform-id,
  apple,cam-connections-scheme, apple,firmware-version), which v272-28 isp-drv.c reads.
- 0005 internal display on 27.2, DCP image C51FB0C8-...: UPSTREAM. t6050_images[] has
  {V27_2, "C51FB0C8-C45D-39B0-85BC-520E600FC950", ext=true} (a2929539, Joshua Warren, labelled
  J775c). t6050_pick_image() matches on the ADT nub uuid + OS firmware 27.2 only (no board check),
  and a row without dcp_fw publishes apple,firmware-version/-compat from os_firmware (27.2.0) and
  the uuid, external engines handed off - exactly 0005's behaviour. The upstream comment says
  image ids are not shared across boards; 0005 read C51FB0C8 from the J714s identity in the 26B123
  IPSW (t605xdcp.im4p), so the same image id covers both. No captured J714s 27.2 Aura log or ADT
  on ush or in the repo shows the live nub uuid, so it is not known whether the current release
  hands the panel off or falls back to simpledrm (a refused pin still boots). Covered by code;
  the check after the update is Aura's "internal display handed off" line versus
  "OS firmware 27.2 with DCP image ... is not a known pair".
- 0006 J714s camera on 27.2: UPSTREAM via #362 (see 0004).
- 0007 ATC tunables for a fixed DP PHY (FatBoy721): UPSTREAM, 5bbec96f (Ryan Murray, in #559
  ef509c9c), the same nine lists and ADT-bank checks. New gates: a combo PHY now needs
  apple,guest-port-reserved, a DP PHY needs port != 0. v272-28 satisfies both: combo ports 1-2
  carry guest-port-reserved, the HDMI dp-phy is port 3 (t6050-j714s-hdmi.dtsi), port 0 (no
  guest-port-reserved) is skipped as it always was.
- 0008 K116s/K114s 27.2 DCP image 3D6C8857-... (Jens Axboe, adapted by chrisohearn): UPSTREAM, #226
  (6ba9efc9) then #535 (f3443a1e), which now hands the external engines off too (ext=true); the
  old 0008 kept them with iBoot. Behaviour change for K114s/K116s owners.
- 0009 J716s camera on 27.2 (sensor 0x76): UPSTREAM via #362 (the patch itself said to drop it then).
- 0010 M5 Max G17C 27.2 GPU 26B123 (XY55bqg6iAw8ttP): PORTED as new 0003 (author kept); same
  reason as 0003 (J714c DT names the GPU apple,agx-g17s). Digest 6648ece7... matches v272-28
  hw/t6050.rs "27.2 (26B123), G17C".
- 0011 J714c camera row (sensor 0x73): UPSTREAM via #362.

## Upstream changes since 22b71758 that can change behaviour on the J714s (27.2)

GPU
- ef68bfdb/#534 (46484c11, Jens Axboe): fill G17S OPPs from ADT sgx perf-states / afr / cs, ESP
  Stage 2 only, after a digest match. Needs the ADT perf-state-count to equal the DT's 14 states
  and perf-state-table-count == 2; otherwise "operating points: not filled (-N)" and the driver
  keeps its board tables (harmless, no gain).
- 88d36bff/82688576/0da8ceb7 (termg): SRAM voltages from perf-states-sram (out of Stage 1).
- 5d2ec8f0: apple,firmware-version on the GPU node; 24edc2ba/t6050_gpu_leakage: leakage words.
MCC / SLC
- #549 (1610cf53 Erik Bourget, 9152b9ad DjDeveloperr): single-die apple,t6050-mcc node in
  t6050-max.dtsi (status disabled) is filled from ADT /arm-io/mcc + /chosen/lock-regs/amcc and
  enabled, ESP Stage 2 only. v272-28 has CONFIG_APPLE_MCC=y and the node. First time the SLC is on
  for the J714s: new code path in the kernel too (apple_mcc, mcc-boot-dma for the DCP).
- mcc.c fail-closed changes (18b5e396, b5cb7c7d, 95e31266, a88879cf): carveout unmap failures fatal.
DCP / display
- #282 (1b527526) T6050 display rework: row table picked by image id, prewired-tree path (J716c),
  external engines' version edits in scratch transactions, fail closed (9b661123, e6a3bcb1,
  1ddba986, f6e5eace, be98aca9, 4101923f). J714s tree is aliased, not prewired: same path as before.
- 7d9d6b00/8df57f43/f9a498f1: 27.3 beta row and "adopted" path (dcp+disp0 already enabled in the DT).
- 9b40b3c8/c82794e2/675be880/e11535d2 (Jeff Queisser): USB-C display routes written from the ADT.
- d825552c/c45becea/5986ba6a/623c7b6a/b356bbce (Erik Bourget): dcpext memory keep from the ADT; an
  ESP Stage 2 now REFUSES to boot Linux if dcpext memory that may be in use cannot all be kept.
- 3daee929/b75e490c/bfbef733/5017fffb/31bd7d91 (Ryan Murray): live DCP ownership across stages.
  Triggers only when an earlier aura stage wrote aurora,dcp-retained-heap into the ADT copy.
- fa6b2bfb/#589, #559, #590, #338: T6050 DPTX PHY behind the HDMI converter (desktop dptx-phy,t6050),
  HDMI route from the ADT. J714s HDMI uses the ATC3 DP PHY path; check HDMI after the update.
- a6a0efbd: panel apple,max-brightness from the ADT.
ISP / camera
- #362 (5cde310b): board table removed, ADT sensor-type on every board (see 0004).
ATC / DP
- 5bbec96f (DP PHY), 3fd4f4cc/b1ce57ad (port 0 tables on a normal boot if the tree enables and
  reserves it), 30998403 (usb-drdN controller defaults on every port), fb07615a (code placement).
PMP / sleep
- 78343765 (Erik Bourget): apple,sram-keep for the T6050 PMP from the ADT __DATA segment (affects
  s2idle/deep sleep restart of the PMP). 76f6d953: sleep controller wake sources.
SEP
- 149ff327/af837e99/eebd8e0e: SEP reservation split around DCP logs only when the ADT shows SEP warm
  and RTBuddySeg inside SEPFW; malformed trees beside a DCP log now fail the hand-off.
  8593e574: SEPFW and manifests must lie in DRAM.
SPTM
- Only SPTM-virt (dev builds, SPTM_VIRT=1, not in our flags) and d5bafec1 sptm_patch. Our Stage 1
  is kcbz 0 (no SPTM); nothing in the release path changes.
Stage 1 / chainload / ESP Stage 2 format
- Load header still "AURALOAD" version 1 at the same offset; flags gain F_LIVE_DCP (2) and
  F_LIVE_RTKIT (4). 22b71758's chainload.c only tests flags & F_RUN_BASE, so an old Stage 1 loads
  the new Stage 2.
- f4c24747 RELR: the image applies its own .relr.dyn in start.S; the old Stage 1 applies no target
  relocations (22b71758 chainload.c has no rela/relr code), so no Stage 1 change needed.
- 19390e03: I-cache on at _start; chainload_asm.S streamlined (only matters for the new Stage 2's own
  chainloads).
- 4f68a253: the ESP Stage 2 arms its own boot watchdog until hand-off (a hang in Stage 2 now
  restarts the Mac instead of waiting for the power button).
- d69a0b1d (#614): RVBAR relay for non-aura Stage 1s that stage the next image far up; ESP Stage 2.
- 8aa25d5f: release Stage 1 no longer gives the proxy to an unrequested host (affects only a newly
  enrolled Stage 1; the new package's Stage 1 objects carry it).
- payload.c: an inline devicetree header is now checked; ESP Stage 2 ranks DTBs with
  payload_profile_rank_fw() (only T8112 fw27 and J613/J615 25G83 trees rank differently; the
  J714s DTBs rank 1 as before). 6f3001f0: the payload hand-off is now REFUSED on every chip when a
  secondary CPU, mitigations or TSO setup fails (before, only T8140 refused; others booted with
  fewer CPUs or without apple,tso). dcp.afk-live= is a new config var (ignored if absent).
- Size: ESP Stage 2 (usr/lib/asahi-boot/m1n1.bin) is 3833856 bytes vs 4063232 in aurora24 v272-4,
  so m1n1/boot-ctxr.bin shrinks by ~229 KB (release 10's was 10389172 B against the 11 MB Stage 1
  loader limit).
- fill_stage1_config.py unchanged, macho_boot_object.py only a docstring; boot_options.c and
  boot_storage.c unchanged. docs/macho-boot-object.md: a padded Stage 1 loads m1n1/boot-ctxr.bin.

## Stage 1

No re-enrol needed: the update path that refreshes only the ESP Stage 2 stays valid. Evidence above
(header version/offsets, flag test, self-relocation, unchanged config block and tools). The chain
"Stage 1 from 22b71758+series -> Stage 2 from f6d78b68+r25" has not been booted yet.

## Build

docker archlinux:base-devel on ush, makepkg as user b, CARCH=aarch64 --ignorearch, Rust 1.99.0
(upstream's stage1-size CI pin for alarm-aurora; was 1.89.0), clang. check() passed
(fill_stage1_config + --execute-window padded Mach-O). Host tests in a throwaway container:
test_t6050_g17c_fill, test_t6050_mcc_handoff, test_chainload_run_base, test_t6050_tree_shape,
test_t6050_handoff_bounds, test_t6050_atc_dp_phy: 173 passed.

Recipe: ush:~/m5/work/a25/PKGBUILD (_commit f6d78b68, pkgver 1.6.1.aurora25.v272, pkgrel 1, Rust
1.99.0, new header, sha256sums regenerated by makepkg -g and moved to the end of the file).
Package: ush:~/m5/work/a25/m1n1-aurora-1.6.1.aurora25.v272-1-aarch64.pkg.tar.zst
  sha256 e453633afc9f6a3e2c41e15cdc0aa93730ff58246427417b32b9c4d4502eabd2
  usr/lib/asahi-boot/m1n1.bin (ESP Stage 2) d4773ab4cbe75d6a439011bd8d3fdac6fc836c1aefa56fe303b9dddfdfb39e45
  Stage 1 aura-raw.bin 8415152e92ab0ba2a61d61aaaac08cc3f39708a1f3de1eef960be3c8d233f771
  Stage 1 aura.macho ad78c907bbaed9aeb47973c5de2b8fda679ecf42eb032c0ff6d408e41d9d2b0b
  Stage 1 aura-boot.macho c29a049f3c54b6fcb2a76ab60e3594e955e930c1b37fc8306e88edef75289c7e
  (Stage 1 objects changed, e.g. 8aa25d5f proxy policy; nothing enrolls them.)
Verified in the ESP Stage 2: digests 2b4613c6 (J714s 26B123 G17S), 6648ece7, b7971783, 85d0fd82
(26A428) present; strings "T6050 operating points" (#534) and "T6050 MCC: enabled" (#549)
present, and absent from Stage 1 by design (both are ESP_STAGE2-only).

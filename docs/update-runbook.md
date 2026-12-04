# J714s update runbook (personal fork notes)

Personal notes for this fork of [`betizzel/omarchy-m5`](https://github.com/betizzel/omarchy-m5),
kept here so the rules and the exact commands are in one place. It records what a
correct setup looks like, how to tell when there is something new, and when to
re-run `enable`, when to re-sync this fork, and when to leave `[omarchy-m5]` for the
official channel.

**This fork is not in the update path.** The machine updates from `betizzel`'s signed
`[omarchy-m5]` pacman repo and from the upstream `enable` script. Nothing on this Mac
reads this fork; it exists to read, diff and (optionally) build.

State captured 2026-12-04 on the J714s (14-inch MacBook Pro, M5 Pro, 18 CPU):

| Item | Value |
| --- | --- |
| Upstream head | `ad77090` (2026-12-03, docs only) |
| Latest package release | `repo-aarch64`, published 2026-12-02 |
| Kernel | `linux-aurora 7.3.0.aurora17.v272-28` (upstream `b32acf0b7844` + 16 patches) |
| Loader | `m1n1-aurora 1.6.1.aurora25.v272-1` (Aura `f6d78b68` + 3 patches) |
| GPU | `mesa-aurora` / `vulkan-aurora` `1:26.3.0_devel.20261127.234134.a6853addcd0-1` |
| Firmware | `omarchy-aurora-firmware 20261014.j714s16-5` |
| SEP | `aurora-sep 1.17.g8679514f4dff-3` |
| Compositor | `hyprland-m5 0.57.2-5` |

`omarchy-m5.db` sha256 at that date: `b7ce20f85a830a98487ca6084205a775b433cd0958212a0622d2d52123d51ac1`.

## 1. What "correct" looks like

All four of these must hold. Each check is read-only.

```sh
# 1. the repo is included ABOVE [omarchy] and pinned out of IgnorePkg
grep -n 'omarchy-m5' /etc/pacman.conf
grep -n '^IgnorePkg' /etc/pacman.conf
```

`IgnorePkg` must be exactly:

```
aurora-speaker-upgrade libfprint-aurora omarchy omarchy-mac omarchy-mac-boot omarchy-settings speakerguardd-v2 uboot-aurora
```

That is the upstream `enable` script's `PINNED` list minus its `SERVED` list. If a
served package (`linux-aurora`, `m1n1-aurora`, `omarchy-aurora-firmware`, `hyprland-m5`,
`mesa-aurora`, `vulkan-aurora`, `aurora-sep`) appears there, updates for it are frozen.

```sh
# 2. the served packages are not pinned, and pacman resolves them from omarchy-m5
pacman -Sl omarchy-m5
pacman -Qu                      # only "[ignored]" lines may appear
```

```sh
# 3. the local sync db is the published one
sha256sum /var/lib/pacman/sync/omarchy-m5.db
gh release view repo-aarch64 -R betizzel/omarchy-m5 --json assets --jq '.assets[].name'
```

```sh
# 4. the boot chain matches the installed kernel, loader and firmware
sudo -n omarchy-apple-silicon-boot-check --boot-chain
# expected: "running linux-aurora <ver>; installed boot files match"
```

`omarchy` itself, `omarchy-settings`, `omarchy-mac`, `omarchy-mac-boot` and
`uboot-aurora` showing up as `[ignored]` upgrades is **normal**. The image pins the
J714s runtime, and `00-omarchy-m5-boot-guard.hook` (from `omarchy-aurora-firmware`)
refuses any transaction that would replace `linux-aurora`, `m1n1-aurora`,
`uboot-aurora` or `omarchy-aurora-firmware` with a non-J714s build.

## 2. Reading the version strings

`7.3.0.aurora17.v272-28` unpacks as: upstream kernel 7.3.0, Aurora rebase series 17,
rebased on `aurora-silicon/linux` main at upstream tag/commit `v272-28`, plus this
repo's 16 J714s patches.

- Plain `7.3.0.aurora6` = the official Omarchy Mac channel's generic Apple Silicon
  build. It exists for every Mac; it is not the J714s-tested build.
- `postfix .v272-XX` = follows `aurora-silicon/linux` main, where the M5 work lands.
- Higher `auroraNN` is always newer; `aurora17` is far ahead of `aurora6`.

Same for `m1n1-aurora`: `1.6.1.aurora25.v272-1` (Aura-based, J714s patches) vs
`1.6.1.aurora23-5` (official channel).

## 3. Weekly check: is there something new?

```sh
pacman -Qu | grep -v '\[ignored\]'            # expect nothing from [omarchy-m5]
gh release view repo-aarch64 -R betizzel/omarchy-m5 --json publishedAt,assets \
  --jq '.publishedAt, (.assets[].name | select(test("linux-aurora|m1n1|mesa|firmware")))'
gh api 'repos/betizzel/omarchy-m5/commits?per_page=10' \
  --jq '.[] | "\(.commit.author.date) \(.commit.message | split("\n")[0])"'
cat docs/news.md | head -20                      # newest release note first
```

Signals that a kernel/loader/GPU update is out: `pacman -Qu` shows a served package
without `[ignored]`, or `repo-aarch64` gained a `linux-aurora-…-v272-NN` asset newer
than the installed one.

Then update:

```sh
omarchy update
```

Run it **interactively**. The nightly `omarchy-update.timer` runs
`omarchy update -y` as your user, and the script's first action is `sudo true`, so
without a TTY it dies with `sudo: a password is required` unless a passwordless
window happens to be open (see §9).

Never bypass the wrapper: a direct `pacman -Syu` is refused by
`omarchy-update-pacman-guard`. The wrapper is also what takes the snapshot, applies
migrations, updates AUR and mise, and runs the `update-verify` boot check, so a raw
`pacman -Syu` would skip all of it. Read-only diagnosis (`pacman -Qu`,
`pacman -Syu --print`) is fine; installing is not.

Good output to look for:

- `Apple Silicon boot check: running linux-aurora …; installed boot files match`
- `warning: <pkg>: ignoring package upgrade` for the pinned list only
- exit status 0 (`Script done … [COMMAND_EXIT_CODE="0"]` in `/tmp/omarchy-update.log`)

**Reboot only when the kernel, `m1n1-aurora` or the firmware changed.** After a reboot:

```sh
uname -r                                   # must match pacman -Q linux-aurora
sudo -n omarchy-apple-silicon-boot-check --boot-chain
systemctl --failed --no-legend             # expect empty
journalctl -b -p err --no-pager | tail     # expect nothing striking
cat /sys/class/drm/card*/device/uevent | grep -E 'DRIVER|COMPATIBLE_0'   # DRIVER=aurora, apple,agx-g17s
```

### Staying notified between checks

- `tools/watch/watch.sh` (in this repo, needs `gh` logged in) prints every watched M5
  upstream branch whose head moved since the last run: `aurora-silicon/linux`,
  `aurora-silicon/aura`, `aurora-silicon/mesa`, the omacom repos, the other M5 owners'
  forks, plus open T6050/J714 pull requests. The first run only records state.
- GitHub: Watch → Custom → **Releases** on `betizzel/omarchy-m5`, or the feed
  `https://github.com/betizzel/omarchy-m5/releases.atom`.
- `docs/news.md` is the human-written "what shipped" list; `docs/todo.md` says what is
  being worked on next (next kernel re-pin, next loader, camera indicator).

### When upstream has it but you don't see it (repo shadowing)

`[omarchy-m5]` is listed first, so a package it serves always wins — even when `[omarchy]`
has a newer one. `pacman -Qu` cannot show that case: pacman only reports the best
candidate, which is the m5 build. After M5 work merges upstream, the m5 repo usually
republishes within days, but to see the gap now compare both repos explicitly:

```sh
for p in linux-aurora m1n1-aurora omarchy-aurora-firmware \
         mesa-aurora vulkan-aurora aurora-sep hyprland-m5; do
  printf '%-26s m5=%-46s omarchy=%s\n' "$p" \
    "$(pacman -Si omarchy-m5/$p 2>/dev/null | awk '/^Version/{print $3}')" \
    "$(pacman -Si omarchy/$p 2>/dev/null | awk '/^Version/{print $3}')"
done
```

Reading it (2026-12-04 example): kernel/loader/firmware show a **higher** m5 version —
nothing to do. Mesa shows `a6853addcd0` against the channel's newer `a47a8a6766b` — that
is shadowing, not "up to date". An empty `omarchy=` column means the channel does not
carry the package at all (`aurora-sep`, `hyprland-m5`).

Options for a shadowed package, in order of preference: wait for the m5 republish (it
rebases on upstream main, usually days); install the channel build explicitly
(`sudo pacman -S omarchy/<pkg>`, snapshot first); or drop the repo (`enable --disable`,
§8). **Never** do the explicit install for `linux-aurora`, `m1n1-aurora`,
`omarchy-aurora-firmware` or `uboot-aurora` — those must stay J714s builds, and the boot
guard will refuse the channel version anyway.

## 4. Space on the ESP — the failure that looks like nothing

`/boot/efi` is a fixed 500 MB partition and it holds more than the kernel: one unified
image (`EFI/Linux/omarchy_linux-aurora.efi`, ~82 MB), a copy of the previous one under
`<machine-id>/limine_history/` (~82 MB), `asahi/all_firmware.tar.gz` (~59 MB),
`vendorfw/firmware.tar` + `.cpio` (~56 MB each), the Asahi kernelcache (~33 MB), and
m1n1 stage 1/2 (~40 MB, including `.old` copies).

```sh
df -h /boot/efi                    # J714s on 2026-12-04: 499M, 399M used, 101M free (80%)
sudo -n du -sh /boot/efi/* | sort -h
```

A kernel update writes the new UKI *before* the old entry is retired, so it needs ~82 MB
free on top of what is already there. Measured 2026-12-04: the `limine_history` copy is
byte-identical to the live UKI (same sha256 `6f7c0db8…`), i.e. 82 MB duplicated, so the
ESP is 80% full with only ~101 MB of headroom — one kernel update's worth. And
the K114s free-space hook (`01-omarchy-m5-esp-space.hook`) is a **no-op on the J714s**,
so nothing stops the transaction: it fails late, in mkinitcpio or the Limine deploy,
after the packages are already installed.

Guard rails:

- Keep `LIMIT_USAGE_PERCENT` in `/etc/limine-snapper-sync.conf` at `50` (it is `85` on
  this install). That stops snapshot entries from eating the ESP; upstream gives the
  same advice to anyone keeping a fallback kernel.
- Check `df -h /boot/efi` before an update that moves the kernel, and after any update
  that mentions boot files or the ESP.
- Safe to reclaim: `m1n1/*.old` (~20 MB) once the current pair has booted fine, and
  `<machine-id>/limine_history/` copies you no longer want to roll back to.
  **Never** delete `EFI/Linux/omarchy_linux-aurora.efi`, `m1n1/boot*.bin`, `asahi/`,
  `vendorfw/` or `aurora/stage1-*`.

## 5. If the update stops

Read the real error, not the wrapper's summary — `/tmp/omarchy-update.log` keeps the
full transcript, and these reproduce it read-only:

```sh
sudo -n pacman -Syu --print        # resolves and prints the genuine conflict
sudo -n pacman -Syu -w             # download-only, same resolution
```

- **`could not satisfy dependencies` / `installing X breaks dependency 'libY.so=N'`** —
  a served package is still pinned, or `pacman.conf` lost the repo line, so the stock
  stack upgraded under a custom build. Re-run `bash enable` (§6); do not hand-edit
  `IgnorePkg`.
- **`failed to commit transaction (conflicting files)`** — two packages own the same
  path, historically the J714 UCM profiles and `avd-fw-v5-t2.bin`. Fixed in firmware
  `j714s16-5`; if it returns, check `pacman -Q omarchy-aurora-firmware` is at least that
  version and report it (issue #40 was this exact class).
- **`sudo: a password is required`** — the nightly timer, not a package problem (§9).
- **Boot or ESP errors after the packages installed** — §4, then
  `sudo -n omarchy-apple-silicon-boot-check --boot-chain`; the previous kernel is still
  selectable in the Limine menu, and §10 has the rollback.

## 6. When to re-run `bash enable`

`enable` is idempotent: it re-adds the signing key, rewrites the `Include` above
`[omarchy]`, recomputes `IgnorePkg` (keeps your extra pins, drops the served
packages), reinstalls the `pre-refresh-pacman` hook and runs `pacman -Sy`.

```sh
cd /tmp
curl -fsSLO https://raw.githubusercontent.com/betizzel/omarchy-m5/main/tools/update-source/enable
bash enable
```

Re-run it when **any** of these is true:

1. `docs/news.md` or the README has a "Turned it on before <date>? Run `bash enable`
   once more" note newer than your local hook. That note means a package was added
   to what the repo serves.
2. `pacman -Sl omarchy-m5` lists a package that is still sitting in `IgnorePkg`
   (compare against the exact list in §1).
3. `/etc/pacman.conf` lost the `Include = /etc/pacman.d/omarchy-m5.conf` line — e.g.
   after `omarchy refresh pacman`, `omarchy reinstall` or a channel switch. Upstream
   issue #11 is exactly this; the hook installed by `enable` normally restores it,
   verify before trusting it.
4. The repo's key was rotated (fingerprint check fails: expected
   `E86FAF980FDC450871B7EA99FCA533429F69AE22`).

Do **not** hand-edit `IgnorePkg` to force one package: the repo listing is what
supplies the matching build, and a mismatched SONAME is how `omarchy update` breaks.

Check whether your hook is current:

```sh
diff -q ~/.config/omarchy/hooks/pre-refresh-pacman.d/omarchy-m5.script \
  /tmp/enable && echo "hook is current"
```

## 7. Keeping THIS fork in sync with upstream main

Because this fork now carries local commits (these notes plus the README pointer),
`main` is `upstream/main + 2 doc commits`. Sync with a merge, never a hard reset:

```sh
# once per clone
git remote add upstream https://github.com/betizzel/omarchy-m5.git

git fetch upstream
git switch main
git merge upstream/main            # fast-forwards until upstream rewrites a doc touched here
git push origin main
```

Rules of thumb:

- `git merge upstream/main` — keeps the notes. Merge conflicts, if any, will be in
  `README.md`; keep the local "My notes" section and take upstream for everything else.
- **Never** `gh repo sync --force`, `git reset --hard upstream/main` or a force-push
  on `main`: that deletes these notes.
- Experiments and per-install findings belong on a `docs/…` branch (there is already
  `docs/j714s-mac17-9-install`), not on `main`.
- Syncing the fork is for reading/building only. It does not update the laptop, and
  a stale fork cannot hold back any package.

## 8. When to leave `[omarchy-m5]` for the official channel

The repo's stated goal is to disappear: it carries M5/J714s work until the patches
land upstream, then drops its copy. Switch when **all** of these hold:

1. The m5 repo's `docs/news.md` / README says the J714s patches merged upstream, or
   its TODO no longer lists a "next kernel / next loader" item for this machine.
2. The official channel serves builds at least as new:
   `pacman -Si omarchy/linux-aurora`, `pacman -Si omarchy/m1n1-aurora`,
   `pacman -Si omarchy/omarchy-aurora-firmware` compared with the `omarchy-m5/…`
   versions, and the official kernel suffix is a J714s build (`.v272-XX`), not the
   plain `.auroraN` generic.
3. Last releases were booted and reported by other J714s owners, with no open
   regression issue in the tracker.

Then:

```sh
bash /tmp/enable --disable     # removes the Include, re-pins the served packages, removes the hook
omarchy update
sudo -n omarchy-apple-silicon-boot-check --boot-chain
```

`--disable` also deletes the `pre-refresh-pacman` hook, so `omarchy refresh pacman`
stops re-adding the repo. Re-enable later with the normal `bash enable` if the
official channel regresses.

Note the Mesa asymmetry while both are on: `[omarchy]` can serve a **newer**
`mesa-aurora` than `[omarchy-m5]` (on 2026-12-04: `a47a8a6766b` vs `a6853addcd0`),
because the m5 repo only ships Mesa builds booted on a J714s and repo order makes its
older build win. Do not force `pacman -S omarchy/mesa-aurora` to "catch up" unless you
are willing to be the tester.

What "landing upstream" does and does not change for you:

- **Kernel and loader:** the m5 repo keeps rebasing on upstream main, so as the patches
  merge you keep receiving J714s-tested rebuilds automatically — no action needed. Only
  when the repo retires (README/news says so) does the official channel's build become
  the one you want.
- **Mesa/Vulkan:** the channel can be newer while the m5 build shadows it. You will not
  see that in `pacman -Qu`; check with the loop in §3 and either wait, install the channel
  package explicitly, or `--disable`.
- **Nothing changes automatically.** An upstream merge does not rewrite `/etc/pacman.conf`:
  `[omarchy-m5]` stays first, and its builds stay pinned-out of `IgnorePkg`, until you run
  `bash /tmp/enable --disable`. That command is the switch, not the merge.

## 9. The nightly timer

`omarchy-update.service` (00:03 daily) fails with `sudo: a password is required`
unless a passwordless window is open. `omarchy-sudo-passwordless` grants one for
60 minutes (`/etc/sudoers.d/99-omarchy-nopasswd-<uid>`, `NOTAFTER` expiry); the menu's
update entry runs it before `omarchy update`, which is why an interactive run works
and the next nightly run fails.

Options:

- Update interactively (`omarchy update`) and treat the timer as best-effort.
- `omarchy-sudo-passwordless permanent` — persistent passwordless `sudo` for this user.
  Security trade-off; the timer then works unattended.

Check: `systemctl status omarchy-update.service --no-pager -l`.

## 10. Rollback

- **Snapshot:** `limine-snapper-sync` snapshots before each update; pick the
  pre-update entry in Limine at boot. `limine-mkinitcpio-hook` keeps boot files in
  sync with snapshots.
- **Package:** the previous build stays in `/var/cache/pacman/pkg/`:
  `sudo pacman -U /var/cache/pacman/pkg/linux-aurora-<prev>-aarch64.pkg.tar.zst` then
  reboot. Superseded builds are also still in the `repo-retired` release on GitHub
  (download + `pacman -U`).
- **Boot chain:** `sudo -n omarchy-apple-silicon-boot-check --boot-chain` after any
  rollback; it compares the kernel, initramfs, DTs and m1n1 stage 2 against the
  installed packages.
- Never `pacman -Rdd` or force-install a non-J714s kernel — the boot guard hook is
  there to stop exactly that (see upstream issue #11).

## 11. Do not "fix" these pins

| Package | Why pinned |
| --- | --- |
| `omarchy`, `omarchy-settings` | `4.5.0-3.7141` is the J714s runtime build; the channel offers the generic edge `4.6.0rc3-1` |
| `omarchy-mac`, `omarchy-mac-boot` | Apple Silicon support and boot layer, validated per image |
| `uboot-aurora` | the J714s U-Boot; the boot guard rejects other builds |
| `aurora-speaker-upgrade`, `speakerguardd-v2`, `libfprint-aurora` | speaker-protection and Touch ID stack |

To move any of them deliberately, check `pacman -Qi <pkg>` for the J714s build, take a
snapshot, and expect the guard to refuse a non-J714s replacement — that refusal is the
feature working.

## 12. Quick pre-flight checklist

```sh
pacman -Q linux-aurora m1n1-aurora omarchy-aurora-firmware mesa-aurora hyprland-m5
uname -r
pacman -Qu | grep -v '\[ignored\]'
grep -c 'omarchy-m5' /etc/pacman.conf
df -h /boot/efi                            # keep >100M free before a kernel update
sudo -n omarchy-apple-silicon-boot-check --boot-chain
systemctl --failed --no-legend
```

If those are clean: nothing to do. If `pacman -Qu` shows a served package, run
`omarchy update`, reboot if the kernel, loader or firmware moved, then re-run the
boot check. If `df -h /boot/efi` is near full, free space first (§4) — otherwise a
kernel update installs its packages and then fails writing the new boot image.

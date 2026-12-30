# PIXEL PROFILE — PIXEL 9 PRO XL (KOMODO)

> **PUBLIC / SANITIZED EDITION.** A condensed, reorganized public edition
> derived from the maintained *Pixel Profile* and its session notes in the
> private My Tech Docs set, current as of **2026-12-29**.
>
> Following the same rule as
> [SANITIZED_KOMODO_SESSION_LOG_05.md](./SANITIZED_KOMODO_SESSION_LOG_05.md):
> **device identifiers, build fingerprints, the exact firmware level and active
> slot, attestation and keybox details, credential names and paths, account
> details, installed-app inventory, and the root-concealment configuration are
> omitted.** The approval rules, flashing guardrails, conflict-prevention and
> rollback principles, tool traps and lessons are kept. Tailscale addresses are
> placeholders; the tailnet name and SSH key fingerprint are removed.

**Owner:** Matthew Thompson
**Scope:** a rooted Android 17 Pixel administered from the Fedora workstation
over ADB/fastboot, Termux and Tailscale.

---

## 1. Device and host

| Item | Value |
|---|---|
| Device | Google Pixel 9 Pro XL, codename **komodo** (not caiman, comet or tokay) |
| OS | Android 17 (API 37), stock Google kernel |
| SELinux | Enforcing — `getenforce` is authoritative; module UIs have misreported it |
| Root | **APatch** (full mode, patches `boot`, not `init_boot`) on one slot; the other slot keeps a stock boot image |
| Tailscale | `pixel-9-pro-xl` · `100.64.0.2` |
| Host | the Fedora workstation does all ADB and fastboot work |

Treat build, root state, active slot, module list, connection state and rollback
images as **unknown until verified live**.

**Command labels:** `[FEDORA]`, `[PIXEL TERMUX]`, `[FASTBOOT]`, `[PIXEL UI]`.
Termux and Android root shells may not support GNU flags.

**Update posture (decided 2026-12-26):** stay on the current build and skip
newer monthly OTAs until the root stack is shown to work on a newer build. The
conditions: several user reports of the root manager and the Zygisk layer
working on the target build, about two weeks of stable running on the current
stack, and a verified backup copied to the workstation. Skipping a month is
fine. Move sooner if Google reports active attacks on a flaw fixed after the
current build. Play Store and OTA auto-update stay **off**.

⚠️ **Why the caution:** on this device a patched boot image can only be
test-booted on a new build *after* the OTA is installed. If the root stack fails
there, the result is no root (and likely broken apps that depend on it), and
going back to the older build may require a wipe.

---

## 2. Approval rule

- **Read-only checks** (`adb devices`, `getprop`, `getenforce`, `dumpsys`,
  `ls`, `ps`, hash checks) may run without per-command approval.
- **Anything through `su`** needs the owner's approval for that session, even if
  it only reads.
- **Every write** — ADB push/rm, `pm`, `settings put`, module changes, reboots,
  flashing, Termux or root writes — needs the exact command shown and explicit
  approval first. Earlier approvals and handoff notes never carry forward.

---

## 3. Root stack guardrails

- **APatch's `u:r:magisk:s0` SELinux context is compatibility behaviour, not
  Magisk.** Compare `versionCode`, not `versionName`, before trusting an update.
- **A load-bearing metamodule** handles module mounting for APatch. Disabling or
  removing it immediately breaks every mounted module.
- **On a modified device, reported boot-state properties can't be taken at face
  value.** Check state with the root manager and live commands instead. OEM
  unlocking stays **on**.
- **Conflict prevention:** only one module may own any given job. Where two
  modules overlap, the second one's overlapping feature stays unused.
- 🚨 **Installers can have side effects on other modules.** One module's
  installer offers an option that silently uninstalls a different module.
  Read installer prompts before pressing anything, and keep auto-update off for
  modules with a history like that.
- **Zygisk:** replaced on 2026-12-24 by an implementation whose release notes
  list support for newer Android builds (untested on this device's newer
  builds). The previous one is kept installed but **disabled** as the rollback —
  **the two must never run together.** A companion module that only works with
  the old one stays off unless rolling back.
- **Diagnose before hardening.** When an app misbehaves, find out why before
  changing anything, change one thing at a time, and keep each change
  reversible.
- **Ad blocking** owns `/system/etc/hosts`. Re-check the hosts line count after
  every OTA (hundreds of thousands, not tens).

---

## 4. App patching and update posture

- **One patch manager is the system of record.** Never install a second module
  for an already-patched package; always patch clones from clean original APKs.
- Not every patched app is a mount module — some are direct installs signed by
  the patch manager's key. Check before assuming a mount.
- **Verify active mounts** by package name in `/proc/<zygote-pid>/mounts` plus
  an MD5 of the live `base.apk` against the patched APK. Never grep the
  manager's name in mounts (it only shows the backing `dm-N` device), and never
  trust its own log file (it can be stale while the mount is live).
- **The APK updater is APK-only** and must never track a patched app — it would
  overwrite the patched build with stock. Modules self-report updates to the
  root manager instead.
- Patched APKs are copied weekly from the phone to the VPS by the
  workstation's timer, without `--delete`, so files removed from the phone
  aren't removed from the backup. That is not versioning: a same-named file is
  overwritten, and a successful timer run doesn't prove a fresh copy (see the
  Fedora profile).

---

## 5. Root cron and memory

Four busybox root cron jobs (verified 2026-12-14): a daily maintenance script
(zRAM/PSI tuning, cache trim, `fstrim`, log cap), a per-minute guard that keeps
wireless debugging on **only on home Wi-Fi**, a morning cleanup, and an hourly
**memory-relief** job.

The memory-relief job acts only when swap use reaches 75%: it force-stops a
short fixed list of heavy apps, **skips any app on screen**, does nothing if the
on-screen check fails, never touches messaging apps, and logs each run.

**Cached-process cap (2026-12-23):** `max_cached_processes` capped at 48. Cached
apps fell from 97 to 43 and swap use from ~100% to ~75%. The cap survived two
reboots (verified 2026-12-25). Setting it needed both a `device_config`
override **and** a `put` — the override alone did not take effect.

---

## 6. Firmware, flashing and workstation paths

- **All factory images, boot images and slot dumps live on the workstation's
  backup drive** (`/mnt/storage/komodo/`), never in `$HOME` or Downloads. Keep
  stock boots, factory ZIPs and slot dumps permanently. The stored copies'
  SHA-256 hashes were re-verified 2026-12-17.
- **Stored images vs. the device:** verifying the stored files proves the
  backups are intact; it says nothing about what is on the phone's partitions
  right now. Check the device separately before relying on either.
- **Verify every recovery image by hash, not filename.** Two images on disk are
  known to be mislabelled.
- 🚨 **Never dump a boot partition with `adb exec-out "su -c 'dd …'"`** —
  `dd`'s stderr is mixed into the stream and silently inflates the 64 MiB image.
  Instead: `dd` to an on-device file, hash it on the device, pull it, and
  confirm the hashes match. Give the temporary file only the access needed for
  the pull, and delete it from the device afterwards.
- **Record both slots.** Every handoff records the last verified build, the
  active slot, what is known to be on each slot, and any pending OTA or reboot,
  so a rollback never depends on memory.
- **Pre-write checklist:** device identity, build, active slot, inactive slot
  contents, matching stock image (hash-verified), both 64 MiB boot backups, a
  usable rollback plan, battery, time, a reliable connection, module conflicts.
- **Boot changes:** patch to a file, `fastboot boot` the image as a test first,
  then flash.

**Hard bans**

- Never flash blind.
- Never use the root manager's *Install to inactive slot (After OTA)* — it caused
  earlier overnight AVB shutdowns.
- Never factory-reset to fix a boot-partition problem.
- For no-wipe factory-image flashes, visually confirm `-w` is removed from
  `flash-all.sh` before running it.
- Fastboot only on a direct motherboard USB port, never through a hub.

---

## 7. Connectivity, Termux and on-device agents

- **USB-C drops under heavy ADB load**, so Wi-Fi/Tailscale ADB is the standing
  path for long transfers. Wireless-debugging ports randomize on every reboot or
  toggle, and an `adb` server restart silently drops the wireless attach —
  rediscover with `adb mdns services`. Pass `-s <target>` when both USB and
  Wi-Fi are attached.
- **Termux SSH to the VPS:** passphrase-protected ED25519 key; alias
  `contabo-vps` over Tailscale with `IdentitiesOnly yes`. Switching Termux builds
  (F-Droid ↔ Play) requires an uninstall that wipes `~/.ssh` — back up the key or
  re-key first.
- **Local models from the phone:** a chat client reaches the workstation's
  Ollama through its Tailscale Serve proxy, and the VPS's Open WebUI through a
  separate tailnet-only Serve route.
- **Claude Code on the phone** runs inside an Ubuntu PRoot in Termux
  (`claude-safe`), with read-only sync of the Pixel docs. Synced copies are
  reference only — **they don't count as loading the docs**, so private work
  there stops at the route check. Private Pixel work is done from the
  workstation.
- **Hermes on the phone** runs in its own isolated PRoot (`hermes-safe`) through a
  third-party model proxy, with no Drive sync and no shared-storage mounts.
  Private data stays out of its prompts.
- ⚠️ **PRoot separates filesystems, not identities.** Every PRoot environment
  runs as the Termux app, so they all share Termux's Android identity and
  permissions. Separate Ubuntu environments are not separate security
  boundaries from Android's point of view.
- **frida-server** lives in `/data/adb/tools/` (root-owned), is kept at the same
  version as the workstation's frida (last updated 2026-12-28; operator-run,
  with output pasted back), and is started only when needed and stopped
  afterwards, because some apps flag it while it runs.

---

## 8. Shell and tool traps

| Trap | What to do |
|---|---|
| `pgrep -x crond` fails — the process is named `busybox` | `ps -A -o PID,USER,ARGS \| grep crond` |
| `pm install` can't parse APKs under `/data/media` | copy to `/data/local/tmp`, install, **delete immediately** — some apps scan that folder; tools belong in `/data/adb/tools` |
| `adb shell su -c 'a; b'` runs only `a` as root | the local shell consumes the single quotes, so the device receives `su -c a; b` and runs `b` as the normal user. Wrap the whole command for the device: `adb shell "su -c 'a; b'"` |
| Android shell `$((…))` is 32-bit signed — overflows above ~2.1 GB | sum sizes in Python; `numfmt` only formats a number, it doesn't add |
| `uiautomator dump` doesn't show the keyboard | check `dumpsys input_method \| grep mInputShown` before swiping after typing |
| Files written into Termux's home via `su` | restore Termux's UID and SELinux label afterwards |
| A debloat module whites out a whole overlay directory when given a flat overlay APK | never target flat `/product/overlay/*.apk` or `/vendor/overlay/*.apk` entries |
| A module overlay of a system XML blocked a Pixel feature (*Now Playing*) with "association not allowed" | removed one incompatible line in the module's copy; **re-check after every update of that module** |
| `umount` inside `unshare` without verified private propagation | it dropped a system overlay until reboot — verify propagation first |

---

## 9. Backups and privacy

- The primary app-backup tool is verified by checking that `/data/data`
  archives actually exist — an earlier tool silently produced empty encrypted
  backups while reporting success.
- Some messaging apps use device-tied encryption; only phone-to-phone migration
  produces a restorable backup.
- Opening a module's companion app can trigger a silent root self-update —
  check its updater settings first.
- Never copy attestation material into chats or handoffs. Scrub
  `/sys/fs/pstore/pmsg-ramoops-0` before sharing logs (it contains plaintext
  account emails).
- `adbd` logs full command strings to logcat — never pass a secret through
  `adb shell` (see session log #05).

---

## 10. Changes since session log #05

- **Zygisk implementation replaced** (2026-12-24); its newer-build support is
  per its release notes and untested here. The old one is kept disabled as the
  rollback.
- **Update posture decided:** stay on the current build until the conditions in
  §1 are met.
- **Memory:** cached-process cap at 48 plus an hourly memory-relief job.
- **On-device agents:** PRoot environments for Claude Code and Hermes.
- **Tailscale** for ADB, SSH to the VPS and local-model access.
- **RCS** given up by the owner's choice (2026-12-26) after Google's RCS
  registration kept refusing the device, even with Messages excluded from root;
  the owner reports group texts now arrive as SMS/MMS.
- **frida-server** moved to root ownership in `/data/adb/tools` and kept in step
  with the workstation (operator-run update, 2026-12-28).

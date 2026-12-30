# FEDORA PROFILE — WORKSTATION (FEDORA 45)

> **PUBLIC / SANITIZED EDITION.** A condensed, reorganized public edition
> derived from the maintained *Fedora Profile* and its session notes in the
> private My Tech Docs set, current as of **2026-12-29**. Public IPs use RFC 5737
> documentation ranges, the domain is rewritten to `.example`, Tailscale
> addresses are replaced with placeholder `100.64.0.x` values, and the tailnet
> name, MAC address, connection UUIDs, account emails, cloud project IDs, key
> fingerprints and file hashes are removed. Internal RFC 1918 addressing,
> hostnames, paths and ports are kept. A few current-state details (open
> hardening items, backup locations, unresolved runtime findings) are
> generalized; the architecture and the rules behind them are kept.
>
> This document replaces the workstation half of
> [SANITIZED_BASELINE_v17.md](./SANITIZED_BASELINE_v17.md) (2026-08-08), which is
> kept unchanged as a historical snapshot.

**Owner:** Matthew Thompson
**Status labels:** *verified live (date)* · *operator-reported* · *historical —
verify live*.

---

## 1. Machine identity and hardware

| Item | Value |
|---|---|
| OS / desktop | Fedora 45 · KDE Plasma 6 on Wayland · zsh · US Central clock |
| Hostname / user | `minn-corp-workstation` / `Minn-Corp` |
| CPU / GPU / RAM | AMD Ryzen 9 5900X · Radeon RX 6700 XT (**12 GB VRAM ceiling**) · 48 GB |
| Kernel | 7.3.11-300.fc45 — newest in the repos, verified live 2026-12-28 |
| Tailscale | `minn-corp-workstation` · `100.64.0.1` |

**Command label:** every workstation command is labelled `[FEDORA]`. Confirm the
host before writing — this machine is entirely separate from the VPS.

---

## 2. AI agents and execution boundaries

Several assistants run on this machine. Each one is checked separately before it
may read private documentation (see the README's *route check*).

| Assistant | Notes |
|---|---|
| **Claude Code** | Independent of the VPS install (no shared state, config or skills). **No TTY and no sudoers carve-out** — any privileged check (`btrfs`, `smartctl`, `sudo ss -tlnp`) is run interactively by the owner. |
| **Codex Desktop** | Runs without a TTY and with `NoNewPrivs=1`, which blocks setuid `sudo` and `pkexec`. Configured with *On request* approval, a read-only sandbox, and a rule to escalate through `run0 --pipe` so the KDE Polkit fingerprint/password prompt appears. |
| **Claude Desktop** | Unofficial community RPM build, updated daily by a root timer; `dnf5-automatic` stays security-only. The previous, locally repackaged build's RPM is kept for rollback. Accepted temporarily while the owner tests; he plans to return to the official client. |
| **Antigravity (Google)** | Unofficial community COPR build, updated daily by its own root timer (app only). Older copies kept for rollback. Same temporary acceptance. Uses the official Google Docs/Drive plugins. |
| **Grok Bot** | Installed from the vendor's downloaded RPM (inspected first; no editor), with the vendor's GPG-checked repository configured for updates. Approved as a documentation route on 2026-12-26. |
| **Hermes Agent** | Intended as CLI-only on this machine. Details in §6. |

**Instruction files.** Claude Code `~/.claude/CLAUDE.md` · Codex
`~/.codex/AGENTS.md` (adds the `run0` rule and a route check) · Antigravity
`~/.gemini/GEMINI.md` + `~/AGENTS.md` · Qwen `~/.qwen/QWEN.md` · default Hermes
`~/.hermes/SOUL.md` (adds one Drive-access line). All carry the shared Global
Instructions wording, rev 11 as of 2026-12-27, read back byte-for-byte after
each install.

⚠️ **Trap:** saving settings in Claude Desktop's Code tab or the ChatGPT desktop
app can silently rewrite `~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md` (seen
2026-12-27). Re-check those files after changing app settings.

**Removed 2026-12-17:** global model-provider overrides in `~/.zshrc` that
redirected API traffic. Shells opened before that date may still carry them
until restarted.

---

## 3. Storage and the Btrfs recovery order

🚨 **NVMe device names swap between boots.** Never copy a device name from notes
into a disk command. Confirm live with `findmnt` on the running system, or
`lsblk -f` from a rescue USB (Btrfs on partition 3 = system drive; ext4 on
partition 1 = backup drive).

| Mount | Filesystem | Purpose |
|---|---|---|
| `/` | Btrfs, `compress=zstd:1`, subvols `root` and `home` | system |
| `/mnt/storage` | ext4, separate physical drive | backups, including Pixel factory images and boot dumps (`komodo/`, do not delete) |
| `/mnt/music_collection` | NTFS-class FUSE | not covered by Btrfs tools |

**Btrfs recovery order** (from an August 2026 read-only-root incident; root
cause unresolved). Get data off first, diagnose second, repair last:

1. Verify exact devices and mount points with `findmnt` (or `lsblk -f` from
   the rescue USB).
2. If `/` locks read-only: boot the Ventoy live USB and mount read-only with
   `mount -o ro,rescue=all`.
3. Back up the critical tier to `/mnt/storage` and **verify a copied file**.
4. **Diagnose before changing anything:** read the kernel log and run the
   read-only `btrfs check` (its default mode changes nothing).
5. `btrfs rescue zero-log` is **only** for a mount that fails during log
   replay — the kernel backtrace mentions `open_ctree` together with
   `replay`, `recover` or `log_tree` functions. It discards the log tree, so
   the most recent writes (typically up to ~30 seconds) are lost. Without
   that evidence, don't run it.
6. `btrfs check --repair` is listed upstream as a **dangerous option** ("do
   not use unless you know what you're doing"). Consider it only after
   diagnosis, with verified backups, preferably with experienced guidance,
   and accepting that it can lose data. (Its backup-root option is `-b`;
   there is no `--backup-root`.)

Never run filesystem repair blindly, and never confuse `/` with `/mnt/storage`.

After the 2026-12-23 power outage: `btrfs device stats /` showed 0 errors on all
counters and both filesystems mounted read-write (verified live).

---

## 4. Local AI, Tailscale proxy and containers

**Containers: rootless Podman only.** Docker was retired on this machine (it
lives on the VPS); there is no `docker` command here. `docker.io/...` image names
in `podman images` are Docker Hub pulls, not Docker. Published ports bind to
`127.0.0.1`.

### Inference paths

| Path | Address | Notes |
|---|---|---|
| Ollama (native systemd) | `127.0.0.1:11434` | 🚨 rejects multi-label hostnames (`*.ts.net`) with **HTTP 403**; `OLLAMA_ORIGINS` is CORS-only and does **not** fix it |
| `ollama-tailnet-proxy` (user unit) | `127.0.0.1:11435` | small proxy that rewrites the Host header, so `tailscale serve` can reach Ollama without changing its loopback bind |
| llama.cpp in Podman | `127.0.0.1:8000` | on demand via `swap-llama`; the first `/health` probe can return 503 while loading |
| llama.cpp native Vulkan | `127.0.0.1:8082` | on demand |
| Private cloud-GPU tunnel | `127.0.0.1:8002` | user unit with back-off (retries every 10 min while the VM hibernates) |

Every inference endpoint binds to loopback only.

📝 **A loopback address doesn't mean a local model.** `127.0.0.1:8002` ends at
a remote GPU through an SSH tunnel. Before letting any assistant read private
material, check where its model endpoint actually terminates, not just the
address in its config.

- `~/.local/bin/swap-llama` launches models; GGUF weights live in
  `~/llama-models`. One model in VRAM at a time.
- Ports **8000** and **11434** are reserved by the workstation's cloudflared
  tunnel — do not repurpose them.
- 🚨 **Never `pkill -f` near systemd-managed services.** It once nearly matched
  the system Ollama. Kill by exact PID.
- Removed 2026-12-11: an agent desktop app with its container and images, an
  unused Open WebUI test container and ~16 GB of unused images (Open WebUI runs
  on the VPS; Ollama runs natively).

---

## 5. Networking, backups and security

### Network

- **Primary wired NIC:** Realtek `enp39s0`, `192.168.50.156`, the primary IPv4
  route. Its NetworkManager profile is addressed **by UUID**, because another
  profile shares its name.
- **Wake-on-LAN** (2026-12-26): magic-packet wake saved on that profile. Owner
  reported waking from deep suspend and from full power-off; workstation logs
  confirmed both suspend cycles and a fresh boot. No router settings changed.
- **Tailscale** coexists with the workstation's cloudflared tunnel. Tailscale
  Serve on `tailscale0:443` → the Ollama proxy, so the phone can use local
  models over the tailnet.
- **SSH:** `Host contabo-vps` (MagicDNS, user `minncore`, `IdentitiesOnly yes`)
  over Tailscale; `ssh contabo` (root over the public IP) left untouched.
- **NordVPN:** *not installed* (verified 2026-12-11). Rules for a reinstall stay
  documented: auto-connect off, kill switch off, DNS override off, allowlist the
  VPS `/32` and the home LAN. Systemd trap: disabling `nordvpnd.service` alone
  does nothing while `nordvpnd.socket` is enabled — the socket restarts the
  daemon on first use, so stopping it at boot means disabling both. A
  browser-only Spain VPN launcher (isolated Thorium profile + the vendor's
  extension) is used instead, with no host route changes.

### Automated Pixel APK backup

`morphe-backup.timer` (user unit, Sundays 04:00, persistent, 15 min random
delay, linger enabled) discovers the phone's wireless-ADB port with
`adb mdns services`, connects over Tailscale, pulls the patched-APK folder, and
rsyncs to the VPS **without `--delete`** (files removed on the phone stay on the
VPS; a same-named file is still overwritten, so this is not versioning).

📝 The script exits 0 when the phone is unreachable — by design, so the timer
doesn't fail every week the phone is away. The consequence: a "successful" run
does **not** mean a fresh backup. Check the log or the newest file's date to
know when the last real transfer happened.

### Security posture

- SELinux enforcing. Never bypass agent permission prompts or mount a container
  runtime socket into a container.
- `antivirus_can_scan_system` SELinux boolean is **on** (2026-12-11). With it
  off, the login ClamAV scan silently scanned **0 files**.
- Non-loopback listeners seen 2026-12-11: sshd `:22` (all interfaces), LLMNR
  `:5355`, KDE Connect `:1716`, Tailscale Serve `:443`, libvirt DNS
  `192.168.122.1:53`.

### Login malware scan (task paused)

A login-triggered maintenance job runs ClamAV, RKHunter, Unhide and a
cryptominer check. `/home` holds ~2.34 M files, which pushed the scan past its
worker's 1,795 s limit, so the fix split it:

- **Login run** skips `/home`; Unhide uses `quick reverse` with a 600 s cap.
  The log is opened in append mode and no longer passed to `clamscan`/`freshclam`
  (that hand-off caused the SELinux write denials).
- **Weekly `/home` scan:** root timer, Sundays 14:00, persistent, six directory
  exclusions. The first run (2026-12-20) took ~4 h and flagged 12
  potentially-unwanted-software alerts; the next run's results are still to be
  reviewed and compared.
- **RKHunter** (`/etc/rkhunter.conf.local`): `SKIP_INODE_CHECK=1` stops false
  warnings for files that a package update merely replaced — contents, owner and
  permissions are still checked against the RPM database. Three named
  `/dev/shm/lttng-ust-wait-*` files (created by Fedora's tracing library via
  WirePlumber) are allow-listed. **Trade-off:** a binary swapped by someone who
  also altered the RPM database is less likely to be noticed.
- First OK login-scan result observed with the new settings: 2026-12-28.

### Packages and desktop traps

- Use `dnf5` and read the **full** transaction before confirming removals.
- Never hand-edit Plasma's applet config while `plasmashell` runs — use
  `kwriteconfig6` or D-Bus.
- If a login update hangs in `appstreamcli refresh --force`, killing that PID is
  safe: packages stay installed and the transaction still completes OK (seen
  2026-12-28, hung 67 min at 100% CPU).
- **rclone:** `gdrive-ro:` is read-only; `gdrive-music-rw:` is writable. Never
  generalize read-only guarantees across remotes. `rclone copy --ignore-existing`
  is additive only, not content verification.
- **This repository:** raw infrastructure docs and the sanitization key never go
  in it. The fail-closed `.gitignore` stays.

---

## 6. Hermes Agent profiles (workstation)

| Profile | Model route | Tools | Drive |
|---|---|---|---|
| **default** | configured for the private cloud-GPU tunnel, with local providers (Ollama, both llama.cpp paths) also defined; session notes indicate it may be pointed at a local model while the GPU VM hibernates — verify live | normal | read-only (search + read), **only while its model is verified to run on the workstation or the private GPU** |
| **third-party proxy** | a third-party model proxy | locked to clarify, memory, session search, todo — terminal, file, code, browser, web and delegation all **disabled**; re-enabling any is a finding | read-only, **owner approves every call** (*Allow Once* only), non-private files only |
| **offensive-security lab** | local llama.cpp (Vulkan), 64K context | user-scope recon tools; scope discipline in its prompt | **removed** |

- **Intended configuration:** no Telegram gateway on the workstation — Telegram
  stays on the VPS, because two `getUpdates` readers on one bot conflict. A
  runtime observation on 2026-12-27 didn't match this and is open for review;
  intended configuration and observed runtime state are tracked separately.
- Hermes **refuses providers with < 64K real context.** Symptom: an instant
  client-side "conversation too long" with no request reaching the server.
- **Practice range:** a DVWA container on `127.0.0.1:4280`, security level low.
  Targets are owner-authorized only.
- Never run `hermes update` with a live chat open — it touches all profiles.

---

## 7. VoiceLab — offline speech synthesis

A native PyQt6 app in `~/VoiceLab` (mode 0700), no web server. Everything runs
locally; no paid APIs or uploads.

- **Engines:** Qwen3-TTS (0.6B/1.7B Base for reference-audio cloning, 1.7B
  VoiceDesign from a written description, 1.7B CustomVoice presets), F5-TTS v1
  Base with Vocos, and Chatterbox on CPU — each in its own venv.
- **Features:** voice profiles (model, seed, speed, pitch, pauses), history with
  A/B comparison and ratings (ratings do not train the model), WAV tempo/pitch
  adjustment through FFmpeg Rubber Band that always saves a new copy.
- **Dataset preparation:** 24 kHz mono copies, offline Faster-Whisper
  transcripts (Small or Large-v3), optional noise reduction, per-clip transcript
  review, export for both engines. `bin/finetune` validates by default; `--train`
  starts CPU training.
- **GPU:** experimental. An isolated ROCm runtime with a GFX override set in the
  worker process only generated speech on the RX 6700 XT; GPU training is
  unverified.
- Rule: always work from original clips — never feed generated or adjusted WAVs
  back in.
- **Reference clips:** a hard-cut 30-second clip that ends mid-sentence makes a
  poor cloning reference; a clean 10–15 second complete sentence is the target.
  Dataset export uses the first clip alphabetically as the reference, so name
  clips with that in mind.
- **Backups:** the pre-upgrade VoiceLab backup sits on the same filesystem —
  fine for undoing an upgrade, no protection against a disk failure.
- **Fine-tuning finding (2026-12-28/29), kept in three parts:**
  - *Symptom:* a longer CPU fine-tune produced scrambled speech
    (operator-reported). Its test renders also ran to the generation token
    limit (observed), unlike the earlier checkpoint the owner judged good.
  - *Code findings (inspected, read-only):* four alignment bugs in the training
    script — a projection layer never applied (its weights never changed
    across epochs), labels shifted twice, sub-codebook targets shifted, and a
    hidden-state slice that doesn't match what inference uses — plus a learning
    rate with no decay.
  - *Planned remedy (not yet done):* patch the script, dry-run it, retrain at a
    lower learning rate. Needs approval; no corrected retrain has run yet.

---

## 8. Quick read-only discovery commands

```bash
cat /etc/fedora-release
```
```bash
podman ps -a
```
```bash
systemctl is-active ollama tailscaled
```
```bash
systemctl --user status ollama-tailnet-proxy.service morphe-backup.timer
```
```bash
ss -tln
```
```bash
findmnt -T / ; findmnt -T /mnt/storage
```

Interactive sudo only: `sudo ss -tlnp` · `sudo btrfs device stats /`.

---

## 9. Lessons recorded since v17

| Date | What happened | Rule it produced |
|---|---|---|
| 2026-08 | Root Btrfs went read-only | Recovery order (§3): read-only rescue mount → verified backup → diagnose → targeted fix only on evidence; `--repair` is a last resort with data-loss risk |
| — | Ollama returned 403 to tailnet requests | Multi-label Host headers are rejected; fix with a Host-rewriting proxy, not `OLLAMA_ORIGINS` |
| — | `pkill -f` nearly matched the system Ollama | Kill by exact PID near systemd services |
| 2026-12-11 | The login ClamAV scan reported success while scanning 0 files | An SELinux boolean was required; check the file count, not the exit status |
| 2026-12-23 | Device names recorded in the notes no longer matched after a reboot | NVMe names can swap; confirm with `findmnt`/`lsblk -f` before any disk command |
| 2026-12-24 | RKHunter raised 19 warnings: 18 for files replaced by normal package updates, 1 for a tracing library's shared-memory files | Each of the 18 files was checked against its package with `rpm -V` before the inode check was relaxed, the 1 was traced to its source and allow-listed by exact name, and the trade-off is documented |
| 2026-12-27 | A third-party-proxy profile was given Drive access by hand; on its first run it read four private docs (hostnames, tailnet IPs, file paths, task history) through the proxy before failing its own route check | Drive on that profile now requires per-call approval, trust is set to *untrusted*, and private docs remain off proxy routes |
| 2026-12-27 | Saving an app's settings rewrote a global instruction file | Re-check instruction files after changing desktop-app settings |

---

## 10. Changes from v17 (2026-08-08 → 2026-12-29)

- **OS:** Fedora 44 → 45; kernel 7.3.11.
- **Containers:** Docker retired; rootless Podman only.
- **New:** Tailscale and the Ollama tailnet proxy; private cloud-GPU tunnel;
  native Vulkan llama.cpp; Hermes with three profiles and a DVWA practice range;
  VoiceLab; Codex Desktop, Grok Bot and Antigravity; split login/weekly malware
  scans; Wake-on-LAN; weekly Pixel APK backup to the VPS.
- **Removed:** NordVPN client (replaced by a browser-only extension); global
  provider overrides in `~/.zshrc`.
- **Changed:** Claude Desktop now comes from a community RPM with daily updates;
  instruction files across all assistants carry one shared wording.
- **Not carried forward (status not recorded in the current Profile):** Open
  Notebook (v17 §6.7) and the default-browser fix (v17 §6.4).

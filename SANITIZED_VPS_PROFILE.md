# VPS PROFILE — CONTABO (ROCKY LINUX 10)

> **PUBLIC / SANITIZED EDITION.** A condensed, reorganized public edition
> derived from the maintained *VPS Profile* and its session notes in the private
> My Tech Docs set, current as of **2026-12-29**. Public IPs use RFC 5737
> documentation ranges (`198.51.100.x`, `192.0.2.x`, `203.0.113.x`), the domain is
> rewritten to `.example`, Tailscale addresses are replaced with placeholder
> `100.64.0.x` values, and the tailnet name, account emails, chat IDs, cloud
> project/instance IDs, key fingerprints and file hashes are removed. Internal
> RFC 1918 / Docker-bridge addressing, hostnames, paths and ports are kept.
> Some current-state details — open security follow-ups, the exact tool access
> of AI routes, and backup locations — are generalized; the architecture and
> the rules behind them are kept.
>
> This document replaces the VPS half of
> [SANITIZED_BASELINE_v17.md](./SANITIZED_BASELINE_v17.md) (2026-08-08), which is
> kept unchanged as a historical snapshot.

**Owner:** Matthew Thompson
**Status labels used below:** *verified live (date)* = confirmed by command output
on that date; *operator-reported* = reported by the owner, not independently
checked; *historical* = recorded earlier, verify live before relying on it.

---

## 1. Machine identity, timezone and accounts

| Item | Value |
|---|---|
| Provider / plan | Contabo Cloud VPS (6 vCPU · 12 GB RAM · ~100 GB NVMe, historical) |
| OS | Rocky Linux 10.3, kernel 6.12.0-264.29.1.el10_3 — updated, rebooted and verified live 2026-12-25 |
| Hostname | `contabo-vps` |
| Public IPv4 | `198.51.100.20` (never published in DNS) |
| Tailscale | `contabo-vps` · `100.64.0.3` |
| Repos | baseos, appstream, extras, EPEL |

🚨 **Timezone trap.** The system clock runs **Europe/Berlin**, normally seven
hours ahead of the owner's US Central (six hours for the few weeks each spring
and autumn when the two regions change their clocks on different dates). Journals, `last`/`lastb` and cron use Berlin time; the
Contabo panel shows US Central. Always label time zones when mixing VPS and
workstation timestamps.

**Accounts**

- **minncore** — normal operator (wheel + docker). Runs the host Claude Code.
- **root** — used only when approved and required.
- **hermes** (uid 1001) — dedicated, unprivileged account for the Hermes agent
  (no wheel, no docker, linger on). See §6.
- Command labels used in every runbook: `[FEDORA]`, `[VPS MINNCORE]`,
  `[VPS ROOT]`. Confirm host and account before any write.

**How the workstation connects**

| Alias | Lands as | Path |
|---|---|---|
| `ssh contabo` | root | public IP, key-only |
| `ssh contabo-vps` | minncore | Tailscale (MagicDNS), `IdentitiesOnly yes` |

### Tailnet (since Nov 2026)

Exactly three nodes are expected: `minn-corp-workstation`, `pixel-9-pro-xl` and
`contabo-vps`. **Any other node is a finding.** Two have already been removed:

- 2026-11-22 — an unexpected third-party agent node was found on the tailnet and
  removed.
- 2026-12-09 — a stale node from a retired cloud-GPU experiment was removed;
  verified only the three expected nodes remained.

Pixel access: the Termux SSH key was replaced after a Termux reinstall wiped the
old one. `minncore`'s `authorized_keys` holds exactly two lines (workstation +
Pixel).

---

## 2. Network posture

**Layers:** Contabo cloud firewall → firewalld (public zone: `ssh` +
`dhcpv6-client` only) → fail2ban dynamic bans → loopback-only container
publishes.

🚨 **The only public listener is SSH on port 22.** Any other `0.0.0.0` or `[::]`
listener is a finding.

| Port | Bind | Process | Notes |
|---|---|---|---|
| 22 | `0.0.0.0` / `[::]` | sshd | key-only |
| 80 | `127.0.0.1` | nginx default server | rebound from `0.0.0.0` on 2026-12-09 (see §9) |
| 3000 | `127.0.0.1` | docker-proxy → Open WebUI | |
| 8001, 11435 | `172.17.0.1` | nginx | **stale** proxies to old workstation paths — verify before chasing 502s |
| 8002 | `172.17.0.1` | SSH tunnel | → private cloud-GPU vLLM (§7) |
| 443 | `tailscale0` | Tailscale Serve | single tailnet-only route → `127.0.0.1:3000` (since 2026-11-29, for a Pixel client) |

**Must be absent** (any listener is a finding): 8642 / 9119 (old Hermes API and
dashboard), 8765 (decommissioned app), 8799 (retired container), 9090 (Cockpit),
25 (exim). Any Tailscale **Funnel** or second Serve route is a finding.
Rollback for Serve: `tailscale serve reset`.

**Cloudflare Zero Trust:** cloudflared is token-managed. Ingress:
`ssh.minn-corp.example → localhost:22` and `web.minn-corp.example → localhost:3000`
(verified 2026-12-09). Nothing routes to nginx's default server.

---

## 3. Host services and guardrails

Core services: nginx · cloudflared · firewalld · fail2ban · docker · tailscaled.
SELinux enforcing.

### fail2ban

- `banaction = firewallcmd-ipset` is deliberate. Service status alone proves
  nothing. `ipset list -n` showing `f2b-sshd` is the next check, but it only
  shows the set exists — not which process created it, whether the active
  firewall references it, or that traffic is blocked. Confirming enforcement
  also needs `fail2ban-client status sshd`, the firewall rule that references the
  set, and ideally a ban observed taking effect.
- 🚨 **Never remove `fail2ban-sendmail`.** On this box that removal resolves to a
  ~70-package transaction that takes the `fail2ban` meta-package with it. Leave
  the dormant, disabled exim alone.
- `ignoreip` stays narrow — never exempt shared corporate NAT or VPN exit IPs.
- An **ignoreip drift checker** now runs nightly from root's cron (closes v17
  open item #6). Home addresses are dynamic, so exemptions drift; the checker
  exists to surface that, and every exemption change still needs approval.

### SSH and out-of-band recovery

- Key-only everywhere. Before touching SSH, firewall, routing, cloudflared or
  services: read-only checks first, and keep a verified recovery path.
- **VNC posture decided** (closes v17 item #5): the Contabo console refuses
  connections after ~6 h idle until a panel reboot; **reboot-on-demand is
  accepted**. Test it only from an external machine, never from the VPS or over
  a VPN.
- **Key lifecycle rule:** when a device is re-keyed, its old key must be retired
  from *every* account's `authorized_keys`, not only the one that received the
  new key. Each account's key count is part of the health audit.

### Non-TTY sudo boundary

Host Claude Code has no controlling TTY, so interactive sudo cannot work.
`/etc/sudoers.d/minncore-readonly` (0440, edited only with `visudo -f`, checked
with `visudo -c`) still permits exactly three locked, read-only commands:

```
/usr/sbin/ss -tlnp
/usr/bin/firewall-cmd --list-all
/usr/bin/lastb
```

Do not broaden it. Privileged automation belongs in root's crontab.

---

## 4. AI agents on the host

| Agent | Account | How it runs |
|---|---|---|
| Claude Code | minncore | Interactive over SSH, plus two **Remote Control** user services (below). Permission mode `default` (ask-first), restored 2026-12-14 and verified in a fresh process. `--dangerously-skip-permissions` is banned. |
| Codex | root | Has its own instruction file and a short route check. No systemd unit starts it; a root `codex app-server` was seen running ~26 s after the 2026-12-25 reboot, but what launches it is unverified without root. Its commands are labelled `[VPS ROOT]`. |
| Hermes Agent | hermes | Telegram gateway, §6. |

**Claude Code Remote Control** (verified 2026-12-25): two boot-enabled systemd
user services under minncore with lingering on —
`claude-remote-control.service` (working dir `~/scripts`) and
`claude-remote-control-docs.service` (working dir `~/docs`), both with default
permission prompts. After the 2026-12-25 reboot both started ~16 s into boot with
zero restarts (observed in the service logs). Both folders appeared in the
workstation client (checked directly) and in the phone app (operator-confirmed).
If the user bus
is unavailable over SSH, `systemctl --user --machine=minncore@.host` reaches the
running user manager.

**Instruction files:** Claude Code reads `~/.claude/CLAUDE.md` (the duplicate
`~/CLAUDE.md` was removed 2026-12-20); root Codex reads `/root/.codex/AGENTS.md`.
Both carry the shared *Global Instructions* wording (rev 11, installed
2026-12-27 and read back byte-for-byte). See the README for the document system.

---

## 5. Open WebUI and Docker

- Container `open-webui`, image `ghcr.io/open-webui/open-webui:main`, published
  **`127.0.0.1:3000:8080`**, data volume `ai-stack_open-webui-data`.
- Version 0.14.0 (verified 2026-12-12). Public URL `https://web.minn-corp.example`
  behind Cloudflare Access.
- `WEBUI_SECRET_KEY_FILE` points at a 0600 file on the data volume, so the
  encryption key survives container recreation (verified 2026-12-18).

🚨 **Recreate ban.** The original `docker run`/Compose definition was never
captured. The only sanctioned launcher is `/usr/local/bin/update-open-webui`.
**Never invent a `docker run` or Compose command to recreate this container.**
Inspect the live container (redact secrets locally) and back up the volume before
any maintenance.

### Automatic updates (since 2026-12-24)

`update-open-webui.timer` runs nightly (≤1 h random delay) and recreates the
container **only when a new image exists**. Before replacing it, the script:

1. stops the app and writes a checked backup of the data volume to
   `/var/backups/open-webui` (root-only, newest 3 kept);
2. tags the old image `open-webui-rollback:previous`;
3. on any backup failure, skips the update and restarts the old container.

Failures are logged to `/var/log/update-open-webui.log` and sent as a Telegram
alert; success is only logged. `update-open-webui --test-alert` sends a real
test message and performs no update. There is no automatic rollback, and no real
update has exercised the new path yet.

**Container rules (both hosts):** publish ports to `127.0.0.1` only — never
`0.0.0.0`; never mount `/var/run/docker.sock` into a container; host networking
or elevated capabilities need an explicit, stated reason from the owner.

### Google Drive integration

- **Drive Picker:** reads its settings from a root-only env file (0600, never
  printed). OAuth web client in *Testing* mode with a single test user; Picker
  API key restricted by referrer.
- **Google Drive MCP connector** (2026-12-12): Streamable HTTP to Google's
  official Drive MCP endpoint, OAuth 2.1 (static client), scope
  **`drive.readonly`** only. Re-registering the client does not grant consent.
- **Prompt-level guard.** Open WebUI's system prompt carries the shared Global
  Instructions plus a Drive add-on: read nothing unless the user states that the
  chat's model runs on the owner's own workstation or private GPU server; refuse
  outright on any company-hosted model or third-party proxy; never write, save or
  run device steps. It is an instruction, not a lock — keep the Drive tool off in
  chats that use another company's model.
- Treat any third-party API proxy configured in Open WebUI as **untrusted
  transit**: no infrastructure docs, credentials or personal data.

---

## 6. Hermes Agent (reinstalled 2026-12-09)

Hermes was decommissioned in July (see v17 §1). It was reinstalled on
2026-12-09 with a different trust model:

- Runs as the dedicated, unprivileged `hermes` user — no wheel, no docker.
- Secrets in `~hermes/.hermes/.env` (0600, never printed).
- **Default profile:** model served by the private cloud-GPU vLLM over the
  `172.17.0.1:8002` tunnel (§7), 256K context. It only works while the GPU VM is
  active.
- Terminal backend runs locally as `hermes`; approvals in the default *smart*
  mode; browser and computer-use add-ons skipped; unused chat-platform plugins
  disabled.
- **Gateway:** systemd user unit `hermes-gateway`, Telegram **polling** mode, no
  inbound port. Its only listener is a `127.0.0.1` ephemeral port — any public
  Hermes listener is a finding.
- 🚨 **One Telegram bot, one reader.** Hermes uses its own bot. Never reuse the
  alerting bot: the GPU watchdog reads that bot's messages with `getUpdates`, and
  two readers on one bot conflict.

**Second profile (third-party proxy).** A separate profile with its own bot and
key routes to a third-party model proxy. It has a deliberately scoped tool set
under approvals, and unattended or scheduled runs are denied. Its instruction
file sends private work to an approved route. The rule stands: **nothing private
— documents, credentials, project context or sensitive tool output — goes
through that proxy, even read-only.** A tool record says what is available, not
what may be sent.

The default profile's private-startup policy is still undecided (task blocked).

---

## 7. Private cloud GPU (on-demand)

| Item | Value |
|---|---|
| Provider / region | Hyperstack, Canada |
| VM | 1× NVIDIA L40 48 GB, 28 vCPU, 58 GB RAM, Ubuntu 24.04 |
| Public IP | `192.0.2.80` |
| Serving | `vllm.service` — Qwen3.6-35B-A3B (AWQ), 256K max context |

🚨 **Billing rule: never *Shutoff*.** Shutoff keeps billing at the full hourly
rate. Use **Hibernate** (cents per hour; preserves `/`, wipes `/ephemeral`) or
**Delete**.

**Triple lockdown:** vLLM binds `127.0.0.1:8000` with bearer auth (401 without
it); the provider's cloud firewall **and** the VM's `ufw` both allow TCP 22 only.
Nothing is added to the tailnet.

**Tunnels**

- **VPS:** a dedicated tunnel key, restricted on the GPU side with
  `restrict,port-forwarding,permitopen="127.0.0.1:8000"`. `restrict` turns off
  PTY, agent and X11 forwarding; `port-forwarding` re-enables forwarding; and
  `permitopen` limits *local* forwards to that one destination. It does not by
  itself block command execution or every forwarding direction. A minncore cron
  job keeps the tunnel up (`172.17.0.1:8002 → GPU 127.0.0.1:8000`) for Open
  WebUI and VPS Hermes.
- **Workstation:** user unit `hyperstack-vllm-tunnel.service` forwards
  `127.0.0.1:8002` for workstation Hermes, with back-off so it retries every
  10 min while the VM hibernates.

**Hibernate watchdog:** a cron job every 5 min stays silent while the VM is
hibernated and sends a Telegram reminder every 30 min while it is running.
Replies `snooze`, `snooze 2h`, `unsnooze` and `status` are handled through
outbound `getUpdates` — zero open ports.

---

## 8. Scheduled jobs, alerting and backups

**Five jobs share one Telegram bot credential** (a 0600 file, never printed).
Four only send; the GPU watchdog is the bot's **one authorized message reader**
(it reads replies through `getUpdates`). If the token changes, recheck all five:

| Job | Schedule | Runs as |
|---|---|---|
| ASUS router firmware monitor | 03:00 Berlin (20:00 Central) | minncore cron |
| fail2ban `ignoreip` drift checker | 04:00 Berlin | root cron |
| GPU hibernate watchdog | every 5 min | minncore cron |
| Open WebUI update alert | nightly timer | root |
| Nightly backup alert | 02:00 Berlin | root |

All five send to the same private chat (recipient last checked 2026-12-27).

### Nightly backup — `backup-minn-corp` (rebuilt 2026-12-25)

- `/etc/cron.d/backup-minn-corp` runs as root at 02:00 Berlin.
- Briefly stops Open WebUI (~1 min) and the Hermes gateway (~10 s), backs up
  both to a root-only directory (newest 7 each), **reads every backup in full**,
  restarts both apps even after a failure, prunes old backups **only after a
  good one**, and alerts only on problems.
- Backups contain secrets: root-only, never shared.
- Hermes backups hold data only; restoring needs a Hermes reinstall first (the
  log records the version).
- `--check` changes nothing; `--test-alert` sends a real test message and backs
  nothing up.
- **What was tested:** 19/19 and then 20/20 simulated failure cases passed; a
  live run had 0 problems; test restores of every database reported `ok`, and
  the restored settings and key files matched the live ones; the first scheduled
  run (2026-12-25) finished with 0 problems.
- **What was not tested:** a full Hermes reinstall-and-restore, or any complete
  disaster-recovery exercise. Individual restore checks are not a DR test.
- ⚠️ **Single-disk risk.** The backups live on the VPS's own disk, so they would
  not survive losing it. An automatic, encrypted off-host copy is an open
  decision.

**Pixel APK backups:** a VPS folder receives a weekly rsync from the workstation
over Tailscale, run **without `--delete`** so files removed on the phone are not
removed here. That alone does not keep older versions — a file with the same
name is overwritten. A successful run shows transfer, not freshness or
recoverability. Do not prune casually.

---

## 9. Lessons recorded since v17

| Date | What happened | Rule it produced |
|---|---|---|
| 2026-11-22 | An unexpected agent node was found on the tailnet | The expected node list is documented; any other node is a finding |
| 2026-11-22 | A small self-hosted app published tailnet-only through Tailscale Serve was no longer needed | Decommissioned fully: service disabled, Serve reset, its API key revoked **and the revocation verified (401)** |
| 2026-12-09 | nginx's stock default server was still on `0.0.0.0:80` | Rebinding a listen address needs a full **restart** — a reload kept the old socket |
| 2026-12-09 to 12-11 | An unused container was published on `0.0.0.0` and mounted the host `tailscaled.sock` | Retired 2026-12-09, then its volume, files and backups were removed everywhere on 2026-12-11; socket mounts stay banned |
| 2026-12-24 | Open WebUI updates could replace the container with no backup | Back up first, keep a rollback image tag, abort the update on backup failure, alert on any failure |
| 2026-12-25 | The five Hermes backups written by the old job (2026-12-21 to 12-25) were 80 bytes each — too small to hold any data | The job was rebuilt: it reads every backup in full after writing, and prunes old backups only after a verified new one. A backup that isn't read back is unverified. |

---

## 10. Quick read-only discovery commands

```bash
cat /etc/rocky-release
```
```bash
docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}'
```
```bash
systemctl is-active nginx cloudflared fail2ban tailscaled
```
```bash
ss -tln
```
```bash
df -h /
```

Root only: `ipset list -n` · `fail2ban-client status sshd`.

---

## 11. Changes from v17 (2026-08-08 → 2026-12-29)

- **OS:** Rocky 10.2 → 10.3; kernel moved to 264.29.1.
- **New:** Tailscale tailnet; private cloud GPU with tunnels and a watchdog;
  Hermes reinstalled under a dedicated user; root Codex; Claude Code Remote
  Control services; Open WebUI auto-updater with pre-update backups; nightly
  verified backups; Drive Picker and read-only Drive MCP in Open WebUI.
- **Changed:** nginx default server now loopback-only, so SSH is the only public
  listener; Open WebUI 0.14.0 with a persistent secret key file; five Telegram
  jobs instead of one.
- **Closed v17 items:** #5 VNC posture (reboot-on-demand accepted); #6 ignoreip
  drift detection (nightly root checker). **Partly addressed:** #7 settings
  drift — the VPS permission mode was restored to `default` after drifting to
  `auto`, and the settings-drift-check skill now expects `default`.
- **Not re-verified since v17:** Cloudflare Access application and policy list;
  the `/root/salvage/` directory; Contabo Auto Backup restore capability.

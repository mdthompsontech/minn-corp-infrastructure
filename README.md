# Minn-Corp Infrastructure

Real infrastructure documentation from a self-hosted homelab — a production VPS running behind Cloudflare Zero Trust, a Fedora workstation running local AI, a rooted Android phone tied into both over a private Tailscale network, and the operational discipline built up around all three.

## What this is

I run a small production stack (VPS, reverse proxy, Zero Trust tunnel, fail2ban, a private on-demand cloud GPU, and several AI agents used for administration) and keep a maintained written source of truth for its state. The documents here are **sanitized public editions derived from that operational documentation**: condensed and reorganized from the private device Profiles and their session notes, with identifiers removed and some current-state security details generalized. The facts, guardrails and the mistakes are kept.

### Current documents (as of 2026-12-29)

- **[SANITIZED_VPS_PROFILE.md](./SANITIZED_VPS_PROFILE.md)** — the Contabo VPS: network posture, fail2ban, Open WebUI with its backup-first auto-updater, a Hermes agent under a dedicated unprivileged user, the private cloud-GPU tunnel and billing watchdog, nightly verified backups, and the lessons recorded since August.
- **[SANITIZED_FEDORA_PROFILE.md](./SANITIZED_FEDORA_PROFILE.md)** — the workstation: execution boundaries for six different AI assistants, the Btrfs recovery order, rootless Podman and local inference paths, the login malware-scan redesign, Hermes profiles, and an offline speech-synthesis lab.
- **[SANITIZED_PIXEL_PROFILE.md](./SANITIZED_PIXEL_PROFILE.md)** — the rooted Pixel 9 Pro XL: approval rules, root-stack guardrails (generalized), firmware hard bans, ADB and shell traps, and the decision rules for when to take an OS update.

### Historical documents

- **[SANITIZED_BASELINE_v17.md](./SANITIZED_BASELINE_v17.md)** — the single-file baseline from 2026-08-08. Superseded by the three profiles above, and left exactly as it was published: under the rule it records (§4.4), a versioned snapshot is never edited after the fact. Its **incident history (§13)** is still the best single read in this repo.
- **[SANITIZED_KOMODO_SESSION_LOG_05.md](./SANITIZED_KOMODO_SESSION_LOG_05.md)** — a session log from the phone: a spoofer module silently reading a config path that didn't exist, a backup tool misreporting its own output, a same-version module update that quietly changed behaviour.

## Why the incident history is the part worth reading

Each document records things that went wrong, each tied to the rule it produced (the VPS and Fedora profiles in a lessons table; the Pixel profile as a table of tool traps). A few examples:

- A brute-force protection tool was installed pointed at the wrong firewall backend — it would have reported healthy while blocking nothing. Caught before it mattered.
- An alerting script silently failed to deliver for weeks because a credential file's format changed. Every observable signal said it was healthy. It wasn't.
- A login-triggered malware scan reported success while scanning **zero files**, because an SELinux boolean was off.
- Five nights of backups for one app were 80 bytes each. The backup job was rebuilt to read every backup back in full before it counts as one.
- A model running through a third-party proxy was given read access to the documentation and read four private documents before its own route check stopped it. Access on that route now needs per-call approval.

I'd rather show the near-misses and how they were caught than present a record with no mistakes in it.

## How this is maintained

The August setup used three documents (RULES, MASTER_BASELINE, SESSION_LOG). It has since grown into a small document system that several different AI assistants share:

- **Start Here** — a router. A keyword (`VPS`, `FEDORA`, `PIXEL`, `STATUS`, …) picks exactly which documents an assistant may load, and nothing else.
- **Universal Core Rules** — one rulebook for every assistant: evidence labels (*verified live* vs *operator-reported*), zero secrets, read-only pacing, approval before any change, and saves.
- **A route check before any private read.** An assistant must confirm it is talking to the model provider directly — not through a third-party proxy or custom gateway — before it opens anything private. A connected Drive tool is never proof.
- **Per-device Profile** — lasting facts and restrictions. The three public profiles here are sanitized copies of these.
- **Per-device Latest Session** — current work, a task registry with unique IDs and a named owner session for each task, and a fixed handoff format for PAUSE/RESUME/EXIT. Before any change, overlapping tasks are checked so two assistants never change the same thing at once. Only the owner can transfer a task to another session.
- **Concurrency control for the documents themselves** — where the editing tool supports it, every write is pinned to the exact revision that was read, and a mismatch stops the write. Where it doesn't, one named writer holds the documents and everyone else waits.
- **Archives and verified saves** — before a session record is overwritten for a checkpoint or close, a full snapshot is saved (small add-only handoffs that remove nothing are the one exception). Every save is read back and compared before it is reported as done. If a save fails partway, the documents are re-read, the confirmed steps kept, and only the missing ones redone — never a blind retry.
- **Global Instructions** — one shared wording deployed to every assistant. The instruction files on the three devices are read back byte-for-byte after each change; settings pasted into web and desktop apps by hand are recorded as operator-reported, with spot checks where possible.

## Sanitization

Public IP addresses use [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) / [RFC 3849](https://www.rfc-editor.org/rfc/rfc3849) documentation ranges. The domain is rewritten to `.example`. Tailscale addresses are placeholders and the tailnet name is removed. Account emails, chat IDs, cloud project and instance IDs, MAC addresses, connection UUIDs, key fingerprints and file hashes are removed. The names of third-party API proxies are withheld.

Internal (RFC 1918) addressing, hostnames, paths and ports are kept — the internal architecture is the part worth showing. External access is deliberately narrow: key-only SSH, and web apps published only through Cloudflare Access; everything else is loopback-only or reachable only over the private tailnet.

Some details are generalized rather than published as-is: open security follow-ups, the exact tool access of AI agents on third-party routes, backup locations, and unresolved runtime findings. The phone is held to a stricter rule: build fingerprints, the exact firmware level, attestation details, installed-app inventory and the root-concealment configuration are left out; the guardrails and lessons are kept.

The repository's `.gitignore` fails closed: it ignores everything except this README and files named `SANITIZED_*.md`, which makes committing a raw document by accident much harder. It is a safety net, not a guarantee — files already tracked stay tracked, and `git add -f` overrides it.

## Background

Built while transitioning from 20+ years in hospital operations toward IT infrastructure, cloud, and security roles. The self-hosted stack — and the discipline of documenting it accurately under real change — is the practical work behind that transition.

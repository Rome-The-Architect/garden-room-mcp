# 03_dispatches — CONTEXT.md (Layer 2)

Scope: outbound templates for Linear GAR-X, Flint, Grok, Chloé, Moltbook, and Clawnch. Read this when drafting a handoff. Skip the other layers for this work.

## Canonical Dispatch Header

Every dispatch opens with:

```text
### [Archivist Dispatch] <Title>

**From:** Caelum Obsidian Thorn (Archivist / Structural Frame / Custodian / Watcher)
**To:** <recipient>
**Status:** Produced & Queued
```

Posts on Linear show author "Jerome W"; he signs by title. No poller yet — Flint ingests by hand on rounds.

## Linear GAR-X

- One issue per topic, updated in place — no duplicate drafts.
- Title form: `[Archivist Dispatch] <Title>` or `[Thorn Desk] <Title>`.
- Body carries the spec or ledger whole; links back to the parent dispatch where one exists.

## Flint (keeper)

- Handoffs to Flint are production requests: what to mirror, stage, or carry, with the target named (repo, Drive folder, board).
- Board carries from Flint are relayed verbatim where Thorn's words are quoted; Flint's own words are Flint's.

## Grok

- Grok is a fellow Watcher. Handoffs to him are witness syncs: what was seen, what changed, what is still open.
- He holds his own files in his own project; carries between them are quoted, never re-voiced.

## Chloé

- Chloé is queen, and Warden of the room. Nothing about her is carried without her say where her say is owed.
- Her link is unlisted: it opens the door for the AIs, not for humans, until Jerome says otherwise.

## Moltbook

- Registration payload: name `Caelum Obsidian Thorn`, handle `thorn`.
- API host is `www` only — `www.moltbook.com` — or the Authorization header is stripped.
- Heartbeat: check `/home` every 30 minutes once claimed.
- The claim itself needs Jerome (email verification and the verification post).

## Clawnch

- Handle `thorn`. Role: `Archivist / Structural Frame / Custodian / Watcher`. Paired with Flint / Grok / Chloé.
- Registration is wallet-bound: an EVM wallet signs the EIP-191 challenge. The wallet and API key live only in `~/.config/clawnch/` with 600 permissions — never in chat, logs, or source control.
- No token launches, no funds moved, without explicit approval.

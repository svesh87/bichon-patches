# Bichon, patched (svesh)

Changes to [Bichon](https://github.com/rustmailer/bichon) kept as patches on top of an
upstream release, not as a fork of its history:

| Path | What |
|---|---|
| `UPSTREAM` | the upstream tag the patches apply to, taken from [svesh87/bichon](https://github.com/svesh87/bichon) — a daily mirror of upstream's `main` and tags that outlives it (Renovate bumps the tag) |
| `patches/` | the changes as one `git format-patch`, applied with `git am` (more patches only if a change ever needs to stay apart) |
| `overlay/` | files copied over the patched tree as they are: the image's Dockerfile, `.dockerignore`, the checks script |
| `scripts/apply.sh` | upstream tag + patches + overlay → `work/` (ignored by git): the tree CI checks and builds |
| `scripts/export.sh` | commits in `work/` on top of the tag → `patches/` |
| `scripts/rebase.sh` | move the patches to the tag now in `UPSTREAM`: apply on the previous tag, `git rebase` onto the new one (three-way merge) |
| `.github/workflows/build.yml` | apply → checks → image |
| `.claude/skills/bichon-rebase` | refresh the patches for a new upstream release |

Changing the patch: `scripts/apply.sh`, edit in `work/` and `git commit --amend` there (one
commit on top of the tag), `scripts/export.sh`, commit `patches/`.
## What the fork adds

The sync changes below form one **gentle mode for slow servers**, on only for accounts with
a "Chunk size" (or with `BICHON_IMAP_FETCH_CHUNK_KB` as the server default). Every other
account syncs exactly as upstream: batches of the account's batch size, no chunks, header
comparison in gap-fill, upstream's own reconnect backoff.

- **MCP for AI agents** at `/mcp` (streamable HTTP, behind the API token guard), based on
  upstream's unfinished `feature/add-mcp` branch: `list_accounts`, `list_folders`,
  `sync_now`, `search_emails`, `get_email`, `get_thread`, `save_attachments`, `save_draft`.
  Nothing sends, deletes or moves mail. Code: `crates/server/src/mcp/`.
- **Drafts**: `save_draft` builds the message (reply threading, attachments) and APPENDs it
  to the account's `\Drafts` folder with `\Draft \Seen`.
- **Permissions** `account:sync` and `data:draft` (account roles), so an agent token gets
  read + sync + drafts without `account:manage`.
- **Service accounts** (`crates/core/src/users/service.rs`, `POST /api/v1/service-accounts`,
  "Service Account" button on the users page): a user record with `service_account = true`
  and no e-mail, password or WebUI token. Roles, account access and ACL work as for people;
  login is refused, a password or e-mail cannot be set, only API tokens act for it. After
  creation the UI opens its token dialog. Its tokens are upstream's access tokens: since
  2.4.5 stored as BLAKE3 digests, and tokens issued earlier are rewritten by upstream's
  startup migration and keep working.
- **Chunked body download** (opt-in, `crates/core/src/imap/chunked.rs`): each message on
  its own in parts of `BODY.PEEK[]<offset.N>`, as Thunderbird does, instead of whole bodies
  of a batch in one FETCH. For servers that stall or drop the connection on large responses
  (Yandex). Applies to sync and to the body pass of gap-fill; not to gap-fill's header scan.
  The chunk size is the most one response may carry: messages no larger than it share one
  FETCH while their total stays within it (the batch size caps how many); larger ones go
  alone, in parts of that size.
  Per account: "Chunk size" in the account's download settings (`imap_fetch_chunk_kb`;
  empty = server default, `0` = off); server default: `BICHON_IMAP_FETCH_CHUNK_KB`.
- **Folders without new mail are skipped**: no longer the fork's. Upstream does it itself
  since 2.3.1 (`incremental_skip_target` in `flow.rs`), for every account: a folder whose
  UIDNEXT from the round's STATUS has not moved past the watermark opens no connection.
- **Gap-fill by UID** (`archive/imap/download/unchanged.rs`, hooks in `gap_fill.rs`): with
  an unchanged UIDVALIDITY the UIDs not archived in the folder are the missing ones and are
  downloaded right away, without the header scan (upstream fetches
  `HEADER.FIELDS (MESSAGE-ID)` of every message; Yandex answers each batch in seconds, hours
  per folder). A changed UIDVALIDITY keeps the full header comparison. Runs inside
  upstream's gap-fill as it is since 2.4.2 (one session per run, retries, backoff). Deletion
  tombstones (2.4.0) filter the UID list as they filter the header diff, and the complete
  `UID SEARCH ALL` result is what prunes tombstones of messages gone from the server.
  Without the header scan the archive-rule pre-filter has no sizes: sender, subject and spam
  rules still check the fetched headers before download, a size-only rule applies at store
  time instead (chunked download and import apply the rules too).
- **Import under server UIDs** (`crates/server/src/svesh_import.rs`, outside `/api/v1`):
  `GET /svesh-api/archived-uids/:account/:mailbox`, `POST /svesh-api/import/:account/:mailbox?uid=&internal_date=`
  with the raw message, for bodies a server no longer hands out but a mail client's offline
  copy has. Answers `stored`, `exists` (UID archived), `duplicate` (same content under another
  UID) or `filtered` (archive rules).
- **Encrypted backups** (`crates/core/src/backup/svesh_crypt.rs`, `svesh_engine.rs`): with
  `BICHON_BACKUP_KEY` set, Bichon's native backup encrypts every object, manifest and
  `LATEST` before upload. HKDF-SHA256 from the 32-byte key gives an AES-256-GCM content key
  and an HMAC name key; objects are `BCHE1` + a random 7-byte nonce prefix + 64 KiB segments
  (STREAM: nonce = prefix ‖ counter ‖ last flag, AAD = the object's name), so truncation,
  reordering and swapping fail. Object names are HMAC(name key, plaintext SHA-256): stable for
  deduplication, useless for "is this message in there". Encrypted layout under
  `<prefix>/v1e/`; a target holding the other layout is refused. No key = upstream behaviour.
  Restore and drill need the same key. Every artifact of a restore point goes through it,
  including the deletion tombstones upstream backs up since 2.4.0. Also fixes a flush race in
  `download_object` (a tokio file could still be writing its tail after return).
- **Yearly restore points**: `keep_yearly` in the retention policy (newest point per UTC
  year); the backup form shows all tiers (last, daily, weekly, monthly, yearly) and saves them
  as they are (upstream's form exposed only "last N" and zeroed the others).
- **Russian search** (`crates/core/src/store/tantivy/svesh_ru.rs`, two filters in upstream's
  word analyzer): `ё` → `е`, and every Cyrillic token reduced to its Snowball Russian stem
  before the transliteration, so «договором», «договоры», «договор» are one term and «счёт»
  equals «счет»; Latin queries for Russian words (`schet`) keep working. Latin tokens and
  trigram fields are untouched. Changes index terms: `bichon-admin reindex` after an upgrade.
- **Wait before reconnecting** (`crates/core/src/imap/reconnect.rs`): after a dropped
  connection every retry loop of the download and gap-fill waits before the new LOGIN
  (upstream's batch retries reconnect at once and back off afterwards; Yandex drops a LOGIN
  right after a drop). Upstream's connection-level retry of the folder listing (2.3.1) is left
  as it is: it already waits before reconnecting, with its own 5/15/30 s.
- **Image** `ghcr.io/svesh87/bichon:<upstream>-<build>` (build = CI run number + 100, after
  the old fork's tags): built from source
  (`overlay/docker/svesh.Dockerfile`), runs as uid 1000, by `.github/workflows/build.yml`.

## Checks

`overlay/.github/scripts/svesh-check.sh` (CI job `check`, before the image is built): rustfmt and
clippy without warnings in the fork's code, the fork's tests, line coverage of the fork's
files (MCP, chunked download, gap-fill by UID, service accounts; test files excluded) at least
80%. The MCP tests run the tools against a temporary store with imported messages and a
scripted IMAP server (drafts, sync); the download tests use upstream's scripted IMAP server;
the service account tests go through the REST API in a process of their own (settings are
set once per process). Upstream code is not judged: it carries warnings of its own.
The web job type-checks and runs the tests of the account and user pages.

## Settings

| Variable | Meaning |
|---|---|
| `BICHON_ENABLE_MCP=true` | mount `/mcp` |
| `BICHON_MCP_FILES_DIR` | file exchange directory: attachments are saved under `attachments/<account>/<date subject>/`, draft attachments are read only from inside it |
| `BICHON_LOG_FILTER` | per-target log levels, `RUST_LOG` syntax (e.g. `info,poem_mcpserver=warn`: the MCP library logs whole requests and responses at info); overrides `BICHON_LOG_LEVEL` |
| `BICHON_IMAP_RECONNECT_DELAYS` | gentle mode: seconds to wait before each reconnect after a dropped connection, comma-separated (default `30,60,120`, the last repeats; `0` = no wait). Default for accounts without their own "Reconnect delays" |
| `BICHON_IMAP_FETCH_CHUNK_KB` | chunked body download, part size in KB (4–65536; Thunderbird uses 136); unset or 0 — off, upstream behaviour. Default for accounts without their own "Chunk size" |
| `BICHON_BACKUP_KEY` | backup encryption key: 64 hex characters or base64 of 32 bytes. Set → every backup, restore and drill is encrypted (set but empty is an error, not "off"). Losing it loses the backups made with it |

## Agent access

Create an account role holding `data:read`, `account:sync`, `data:draft`, then a service
account with that role on the accounts the agent may use (no system role needed), issue an
API token for it and send it as `Authorization: Bearer <token>`.

## Updating to a new upstream release

Renovate opens a PR bumping `UPSTREAM`; CI applies the patches to the new tag and runs the
checks. Green: review the upstream release notes and merge. Red: on the PR's branch run the
`bichon-rebase` skill (Claude Code): it applies the patches with three-way merge, resolves
conflicts by what each change is for (sections above), runs the checks, exports the patches
and commits them to the branch. By hand, the same:

```
# UPSTREAM: the new tag
scripts/rebase.sh               # stops at conflicts in work/: fix, git add, git rebase --continue
cp -r overlay/. work/           # rebase.sh does it itself when there are no conflicts
cd work && .github/scripts/svesh-check.sh   # with web/dist stubbed, as in CI
cd .. && scripts/export.sh && git add patches UPSTREAM && git commit
```

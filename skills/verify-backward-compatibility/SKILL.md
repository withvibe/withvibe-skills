---
name: verify-backward-compatibility
description: >-
  Check a WithVibe change set for anything that breaks an existing install:
  a self-hoster who upgrades the bundle on top of their Postgres volume and
  .env, somebody still on an old `withvibe` CLI, a published plugin, or an
  installed QA browser extension. Use before cutting a release or merging to
  main, when the user asks whether a change is breaking / safe to ship /
  backward compatible, or when a diff touches schema.prisma, .env.example,
  docker-compose.yml, an API route, or the plugin manifest.
---

# Verify backward compatibility

A change is backward compatible here when **a running install survives the
upgrade without anyone touching it**. Four audiences can be broken, and only
these four count:

| Audience | How they upgrade | What they keep |
| --- | --- | --- |
| Self-hoster | `docker compose pull && docker compose up -d` | their Postgres volume, their `.env`, their env/workspace rows |
| CLI user | whenever npm says so, which is never | `withvibe` from npm (own repo, own version) + `~/.withvibe/config.json` |
| Plugin publisher | not at all | a manifest and an OCI image already in the marketplace |
| QA browser extension | manual reinstall | an extension build talking to the API |

`apps/web` and `apps/api` ship in the same bundle and move together. A change
to a route that only the web app calls is **not** a compatibility problem, and
saying it is wastes the reader's time. Find out which it is before classifying.

## 1. Pin the baseline

Ask what to compare against if the user did not say. Sensible defaults, in
order: the last release tag (`git describe --tags --abbrev=0`, tags look like
`v0.4.9`), `origin/main`, or the merge base of the current branch. State the
baseline you used in the report; every claim below depends on it.

```bash
BASE=$(git describe --tags --abbrev=0)
git diff --stat "$BASE"...HEAD
```

## 2. Walk the surfaces

Only these paths can break somebody. Run each one; skip the rest of the diff.

```bash
# 1. Data model (the big one, see section 3)
git diff "$BASE"...HEAD -- packages/db/prisma/schema.prisma

# 2. Boot configuration
git diff "$BASE"...HEAD -- apps/api/.env.example docker-compose.yml infra/

# 3. HTTP surface
git diff "$BASE"...HEAD -- 'apps/api/src/**/*.controller.ts'

# 4. Plugin contract
git diff "$BASE"...HEAD -- apps/api/src/plugins/manifest.ts

# 5. Anything the sidecars or the extension rely on
git diff "$BASE"...HEAD -- apps/api/src/docker/ apps/qa-browser-extension/
```

## 3. The traps that are specific to this repo

**Schema changes are applied with `prisma db push`, not migrations.**
There is no `packages/db/prisma/migrations/` directory at all; the scripts in
`packages/db/README.md` are `generate`, `db:push` and `db:seed`, and the
hand-written SQL that has been needed lives in `prisma/changes/*.sql`. `db push` reconciles the database to the schema file
*without asking*, so a field deleted from `schema.prisma` is a column dropped
from a production database, and the data goes with it. Renaming a field is a
drop plus an add. Treat every removal or rename in that file as data loss until
proven otherwise, and check `prisma/changes/` and
`prisma/backfill-routing-mode.ts` for how a transition was staged the last time
a column moved: add, copy, drop, as one transaction, in a script that ships
with the change.
in case you can't find a solution add a backward compatibilty step on the relevnt flow to 
clean the relevant tables in the db in runtime to ensure backward compatibility.

Enum values are the quiet version of the same thing. Removing a member of a
Prisma enum fails the push while rows still hold it.

**The CLI is a different repo on its own release cycle.**
It is published to npm as `withvibe` from `withvibe/withvibe-cli`, which means
somebody is always running a version older than the API they are pointed at.
The routes it calls are a public contract; they are greppable:

```bash
# wherever withvibe/withvibe-cli is checked out
grep -rhoE "/api/[a-z0-9/_-]+" ../withvibe-cli/src | sort -u
```

As of writing that includes `/api/cli-auth/initiate`, `/api/health`,
`/api/terminal/`, `/api/git-proxy/`, `/api/runner`, `/api/mcp/`,
`/api/code-server/view/`, `/api/qa-browser/`, `/api/db-viewer/view/` and the
`*-image` endpoints. Changing the shape of any of those breaks installed CLIs
in the field. The CLI also persists `~/.withvibe/config.json` with the device
token: change that file's shape and every user is silently logged out.

**A new required environment variable stops an existing deployment booting.**
A key added to `apps/api/.env.example` is a key a self-hoster does not have.
Trace it into the code: if it is read without a default and the process throws
or a feature silently dies, the change is breaking. Give it a default that
preserves the old behaviour, or gate the feature off when it is absent.

**Compose service and volume names are their disk.**
`postgres-data`, `code-tunnel-data`, `claude-home` and the `withvibe` network
are in `docker-compose.yml`. Rename a volume and the old one is orphaned: the
install comes up empty and looks like data loss, because it is.

**A plugin manifest field that becomes required invalidates published plugins.**
Manifests already in the marketplace cannot be edited by us. New fields are
optional with a default, or the loader keeps accepting manifests without them.

## 4. Verify, do not infer

A diff shows what changed, not who depended on it. For every candidate:

- Grep for the real consumers before calling anything breaking or safe. A route
  nobody outside `apps/web` calls is internal; prove it by grepping the CLI
  repo, `apps/qa-browser-extension/`, and `apps/api/src/docker/` sidecar
  scripts, not by assuming.
- `pnpm -r typecheck` catches breaks *inside* the monorepo. It cannot see an
  old CLI, an old plugin, or a database that still has the column. Never cite a
  green typecheck as evidence of compatibility.
- When the risk is in data rather than types, the repo's own move is an
  executable check next to the code (`packages/db/checks/`, `apps/web/checks/`,
  `apps/api/src/**/*.check.ts`): a script that stands up the real thing and
  asserts on it. Propose one when a migration path needs proving.

## 5. Classify

Three buckets, nothing in between:

- **Safe**: additive, defaulted, or internal to the bundle. Say which.
- **Needs a bridge**: breaking as written, fixable without changing the
  feature: default the new column, keep the old route as an alias, accept both
  manifest shapes for a release, ship a backfill script. Name the bridge.
- **Breaking**: cannot be made compatible. Then it needs a version bump, a
  line in `CHANGELOG.md` under an explicit **BREAKING** heading, and an upgrade
  note telling the operator what to run.

## 6. Report

Lead with the verdict: **safe to ship**, or the count of things that are not.
Then one table, most severe first:

| Change | Who it breaks | Verdict | The bridge |
| --- | --- | --- | --- |
| `Env.routingMode` removed | every self-hoster, on `db push` | breaking | add → copy → drop in one script, see `backfill-routing-mode.ts` |

Then, only if there are findings, the exact edits or the script to write. If
nothing breaks, say so in one line and list the surfaces you checked, so the
reader can see what the answer is based on rather than taking it on faith.

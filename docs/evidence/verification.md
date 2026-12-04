# Verification ledger — sheleg-dev

One row per shipped requirement, with the command that confirmed it and what that
command printed. A row sits at `never` until somebody has watched its check pass on the
**shipped** artifact — not on a branch, not in a plan.

This file exists because its absence read as zero exposure. `sshlg-skills` board row
**B-30** measured this repository returning 0 REQ rows and named the reading that
produces: *"an absent ledger and a clean one are indistinguishable from the number
alone."* An empty ledger and a clean one now differ.

**It starts at the shipped state, not at the repository's history.** Nothing here is
back-filled from a CHANGELOG entry, because a claim restated is not a claim verified.

**Two headings move with every release, and now something checks them.** On 2026-08-20 the
shipped block below was headed `v0.6.0` while `v0.7.0` was tagged and on npm, and 37 rows
under it read *verified locally · unreleased* — four of them closing with *"Nothing was
released: no tag, no publish, no version bump."* All four sentences were false the moment
the tag was cut, and nothing connected either heading to the release. `test/validate.py`
now compares the shipped heading against `git describe --tags` **and** against
`package.json`, and compares the verdict REQ-001 quotes against the line the validator
actually prints. Both were watched refusing a plant; see the SD-05 block.

---

## Shipped state — v0.16.6

Candidate source, 2026-12-04 (order 72185b98, the family's English-docs row). Publication is read on the release
run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| ED-1 | The living system documents are English; a new Russian system line fails the pre-commit hook and the nightly `validate` | `python3 tools/lang/cyrillic_scan.py check .` exit 0 (fabric-workspace counted 34 living lines on 2026-12-03) | observed: exit 0 on candidate source |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.6)` | observed: `python3 test/validate.py` on candidate source |

## Shipped in v0.16.5

Candidate source, 2026-12-02 (owner order relayed by the Fabric CEO). Publication is read on the release
run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| XL-1 | README's link to @sshlg93 points at `https://x.com/sshlg93`, not `x.com/intent/follow`; the visible text is unchanged (owner order of 2026-12-02, relayed by the Fabric CEO) | `git grep -n 'https://x\.com/intent'` prints nothing | implemented |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.5)` | observed: `npm run test:all` exit 0 on candidate source |

## Shipped in v0.16.4

Candidate source, 2026-11-11 (family audit fixes S1 to S7). Publication is read on the release
run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| S1 / B-107 | Stripe pin `2026-10-28.endive` in SKILL, fixtures, fixture README | `docs.stripe.com/upgrades` and `/changelog` read 2026-11-11; `stripe/openapi` `latest/openapi.spec3.json` `info.version` = `2026-10-28.endive`; fixture fields present in that spec | implemented |
| S2 | hook exits before loading its module when no trigger appears | `node test/moneygate_test.js`: TRIGGERS parity, preload probe (SKIPPED / LOADED), every refusal replayed through the hook | implemented |
| S3 | `live-flag` only on payment CLI or host; remedies name the human gate, no em dash | same command: new refuse and allow plants | implemented |
| S4, S7 | duplicate sign-in guide removed; neutral example name | `python3 test/audit_regressions/fix-dv-10.01.py` | implemented |
| S5 | per-rail webhook-signature triggers | hub `test/advertised_check.js --member sheleg-dev`: exit 0 | implemented |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.4)` | observed: `npm run test:all` exit 0 on candidate source |

## Shipped in v0.16.3

Candidate source, 2026-10-27 (hub B-267: product analytics routes to ad-tracking). Publication
is read on the release run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| B-267 | `ad-tracking`'s `## Triggers` advertises "product analytics" and «аналитика продукта»; description unchanged; body 4,748 of 4,750 tokens | `audit_skill.py --house plugins/sheleg-dev/skills/ad-tracking`: 0 GAP, 19 PASS | implemented |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.3)` | observed: `npm test` exit 0 on candidate source |

## Shipped in v0.16.2

Candidate source, 2026-10-25 (hub B-255 (a): descriptions within a 300-character budget). Publication
is read on the release run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| B-255a | Every `description` at most 300 characters, whitespace collapsed (total 2875 to 2078); dropped quoted triggers kept in each body's `## Triggers` | the hub's `node test/advertised_check.js --member sheleg-dev`: 42 routed triggers across 6 skills advertised; `python3 test/negatives.py`: 48 of 48 guards reject their plant | implemented |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.2)` | observed: `npm test` exit 0 on candidate source |

## Shipped in v0.16.1

Candidate source, 2026-10-24 (the family member gate; no skill text changes). Publication is
read on the release run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| FG-1 | `test/family_gate.py`, the hub's canonical member gate with its shared-mechanism declaration, runs in `npm test` with `--self-test` | `python3 test/family_gate.py --self-test`: 3 of 3 plants caught | implemented |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.1)` | observed: `npm test` exit 0 on candidate source |

## Shipped in v0.16.0

Candidate source, 2026-10-22 (hub M2 wave 2: a pause in the cancel path; B-86 closed).
Publication is read on the release run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| M2-G8 | `cancellation-and-retention.md` *A pause instead of a cancellation*: the screen rule, `pause_collection` against the Pause endpoint, the roads to `paused`, four test-matrix lines; `mapStatus` keeps `paused` apart from `canceled` | each Stripe fact cites its `docs.stripe.com` page, read 2026-10-22; `test/validate.py` structure and citation checks | implemented |
| B-86 | Closed with evidence: `assertStripeEnv` and the `stripe-billing` row of `CREDENTIAL_BOUNDARIES` shipped in PR #25 (v0.13.4) | `test/audit_regressions/fw03_credentials.py` exit 0 (18 assertions) | closed |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.16.0)` | observed: `npm test` exit 0 on candidate source |

## Shipped in v0.15.1

Candidate source, 2026-10-20 (context diet: short router descriptions). Publication is
read on the release run and the registry, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| DESC-1020 | Seven descriptions cut to 386-459 chars; removed trigger phrases moved verbatim into each body's `## Triggers` | `test/validate.py` description cap (500); the umbrella's routed triggers checked against each SKILL.md text by a scratch script over the umbrella's routing table: 42 triggers, 0 missing | observed: `npm run test:all` exit 0 on candidate source |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.15.1)` | observed: `npm test` exit 0 on candidate source |

## Shipped in v0.14.0

Published: `npm view @ssheleg/sheleg-dev version` read `0.14.0` on 2026-10-20 and the
annotated tag `v0.14.0` is on the remote. The rows below were written as the candidate.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| R14 | `frontend-performance` tests in WebKit (Safari) first; Lighthouse, PSI, CrUX, CDP traces and the chrome-devtools MCP labelled the stated Chromium exception | `test/audit_regressions/safari-first.py` — 5 checks, watched failing 5 of 5 before the text existed; drop mutations refused | **planted** — text integrity only; no agent run observed |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.14.0)` | observed: `npm test` exit 0 on candidate source |
| Publication | Annotated tag, release run, registry readback and parent pin | not performed during preparation | pending |

## Shipped in v0.13.4

Published: `npm view @ssheleg/sheleg-dev version` read `0.13.4` on 2026-10-16 and the
annotated tag `v0.13.4` is on the remote. The rows below were written as the candidate.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| FW03 source | Credential/source-path fixes in accepted main 9703d5e (PR25) | [FW03 receipt](runs/2026-10-13-fw03-credentials.md), independent review at 764cffb; genuine run 38336515558 passed at 40bf0f1 | observed source and synthetic fixtures; provider/native unobserved |
| Gate | Required candidate validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.13.4)` | observed: `python3 test/validate.py` exit 0 on candidate source |
| Publication | Annotated tag, release run, registry readback and parent pin | not performed during preparation | pending |

## Shipped in v0.13.3

**A lightweight tag cannot publish a release** (umbrella plan 2026-10-10, T5 / REQ-6).
Rows are measured on the candidate tree; the pass on the real annotated `v0.13.3` is
read on its release run, not here.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| REQ-6 | `release.yml` refuses a tag whose `git cat-file -t` is not `tag`, right after checkout and before any gate or publish | the step's `run:` body extracted by YAML parse from `release.yml` (identical bytes in the seven members released 2026-10-10) and replayed in a scratch repository: lightweight `v9.9.9` → `::error::v9.9.9 is a commit, not an annotated tag object…`, exit 1; annotated `v9.9.10` → `v9.9.10 is annotated`, exit 0 | **planted** — the lightweight case watched failing |
| Gate | Observed validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.13.3)` | PASS, `npm test` exit 0 on this tree: structural 28 checks; moneygate 65 fixtures; money fixtures 16 checks; installer 11 cases; audit regressions pass |

## Shipped in v0.13.2

Released 2026-10-10 from a lightweight tag (`git cat-file -t v0.13.2` → `commit`; not
re-cut). Receipt: *HC-4 release receipt — 2026-10-10* below.

| REQ | What changes | Evidence | Status |
|---|---|---|---|
| HC-4 | Error-tracking setup follows actual host capabilities | `plugins/sheleg-dev/skills/error-tracking/SKILL.md` Degradation and `references/setup.md` MCP instructions | reviewed text; runtime NOT_RUN |
| Gate | Observed validator line | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.13.2)` | PASS, `npm test` exit 0: structural 28 checks; moneygate 65 fixtures; money fixtures 16 checks; installer 11 cases; audit regressions pass |

## Shipped in v0.13.1

**A payment bug reaches the billing skill.**

| REQ | What ships | How it was confirmed | Confirmed |
|---|---|---|---|
| SD-route | `stripe-billing` names "payment bug", «баг в оплате» and «оплата» in its first sentence | the description read back through `scalar()`: 965 chars; `audit_skill.py --house plugins/sheleg-dev/skills/stripe-billing` → `0 GAP`; the umbrella's `test/advertised_check.js --member sheleg-dev` → every routed trigger still advertised | **observed** — routing itself is not measured; that needs a model run |
| SD-route-evals | Two positive trigger cases for the symptom-first wording | `q15` (train), `q16` (validation) in `test/evals/triggers.json`; `python3 test/evals_validate.py` → `OK: 16 trigger cases and 6 scenarios validate` | **observed** — data, not a result |
| Gate | The whole suite on this tree | `npm test` EXIT=0; `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.13.1)` | **observed** |

## Shipped in v0.13.0

**The gate exists on one surface, and every skill now says so.**

| REQ | What ships | How it was confirmed | Confirmed |
|---|---|---|---|
| SD-deg | Every skill body states what is lost where the pack's host capability does not exist | `check_degradation_is_written_where_a_host_capability_ships` — a pack shipping `hooks/hooks.json` requires `## Degradation` in every skill body | **planted** — watched failing on ad-tracking, frontend-performance, google-auth and google-signin before they were written |
| SD-measure | The body budget is measured, never estimated | `_measure_tokens` uses tiktoken where installed and DISCLOSES rather than judging where it is not. `crypto-payments`: estimate 4986, measurement 4618 — the estimate's verdict was wrong by 132 tokens of headroom | **observed** — the estimate blocked a change that the measurement passes |
| SD-trigger | `биллинг` no longer matches two packs | narrowed to `биллинг подписок`; `agent-orchestrator` keeps `биллинг LLM`. A cross-pack collision no per-repo validator can see | **observed** |
| Gate | The whole suite on this tree | `npm test` EXIT=0; `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.13.0)` | **observed** |

## Shipped in v0.12.0

**The integration doctrine closes its sherlock audit, and a full disk stops proving a bypass.**

**The first v0.8.0 tag failed its own release, and this is the record of it.** The notice
`install.sh` gained in this version — that the manual gate does not travel with a skills
copy — prints after the summary line, and the CI step asserted the summary by POSITION
(`bash install.sh | tail -1 | grep -q 'Installed 6 skill'`). So the release run went red on
a step about installers while nothing was wrong with the installers, npm kept serving
0.7.0, and no artifact shipped under the tag. The assertion now reads the whole output and
has a second one requiring the notice, so the new behaviour is covered rather than
tolerated; the tag was re-cut at the fix, which is safe precisely because nothing had been
published under it. Run `32313338558`, step *Installers run*, exit 1.

That is the shape the umbrella's `B-78` is about — *a release was tagged, failed its gate
on one step, and nobody noticed*. It was noticed here in under two minutes because the
release was being watched, which is the only difference.


Released: `@ssheleg/sheleg-dev@0.7.0` (npm), tag `v0.7.0` at `6f66255`.

> **This heading has now been wrong twice.** It said `v0.5.0` while npm served `0.5.2`, and
> it said `v0.6.0` for the whole of v0.7.0's life on npm. A ledger describing an artifact
> nobody ships reads green for a version that no longer exists, which is worse than the
> absence it was created to fix. The third time is a guard rather than a note:
> `check_ledger_names_the_shipped_version` in `test/validate.py`.

CI: `validate` run `32293489020` at `6f66255` — the commit the tag names — →
**39 steps, 39 `success`**, including **28 of 28** negative self-tests. That run is what
makes the rows below shipped rather than local: the whole gate ran against the tagged tree.

Seven skills ship: `ad-tracking`, `crypto-payments`, `error-tracking`,
`frontend-performance`, `google-auth`, `google-signin`, `stripe-billing`.

| REQ | Requirement | Verified by | Result | Status |
|---|---|---|---|---|
| 001 | The structural validator passes on the shipped tree | `python3 test/validate.py` | `OK: sheleg-dev structurally valid (28 checks, 7 skill(s), v0.13.0)` — and the check count is now the length of the registry, so adding a check moves it. It used to be `10 + len(skill_dirs)`: adding a **skill** moved the number and adding a check did not, and four rows of this file read it as evidence that a guard had been added. `check_ledger_quotes_the_validator_verdict` compares this quoted string against the line the run prints, so it cannot drift again | **verified** |
| 002 | Every guard has been watched failing against a planted defect | CI run `32293489020` at `6f66255`, step-level conclusions of every `Negative self-test` step | **28 of 28 `success`**, 39 of 39 steps `success`, 0 failed steps in the run. This retires the *"CI has not seen any of this"* limitation that SD-01 through SD-04 each recorded separately: the four blocks below all ran in that one run, against the tagged tree | **verified** |
| 003 | Version is synchronised across every surface | read back from `package.json`, `.claude-plugin/marketplace.json`, `plugins/sheleg-dev/.claude-plugin/plugin.json`, the top `## vX.Y.Z` in `CHANGELOG.md` | all four → `0.7.0` | **verified** |
| 056 | `error-tracking` meets the Agent Skills standard and the house canon | `python3 audit_skill.py plugins/sheleg-dev/skills/error-tracking --house` (make-skill 0.23.0) | `0 GAP, 14 PASS` — description 943/970 chars, body 242 lines / ~2777 tokens against a 500/4750 working limit, every relative link resolves | **verified** |
| 057 | The skill's central claim is a measurement, not a recollection | `python3 -c "from sentry_sdk.scrubber import EventScrubber; e={'message':'postgresql://u:SUPERSECRET@h/db'}; EventScrubber().scrub_event(e); print('SUPERSECRET' in str(e))"` on `sentry-sdk` 2.19.2 | `True` — the default scrubber matches key names and does not inspect string values, so a credential inside a URL survives it. `dsn` and `database_url` are absent from the 32-entry default denylist | **verified** |
| 058 | The 403 the skill documents is an org policy, not an auth failure | `sentry project create sshlg/tg-boutique-bot:python --team sshlg`; `sentry api "/" --json`; `sentry org view sshlg --json` | `Your organization has disabled this feature for members.` with the caller holding `orgRole: owner` and a token carrying `project:admin`/`team:write` but no `org:write`; `allowMemberProjectCreation: false`. `POST /teams/sshlg/sshlg/projects/` fails identically | **verified** |
| 059 | The Sentry MCP is OAuth, so it belongs in an agent config rather than a shared gateway | `curl -si https://mcp.sentry.dev/mcp \| grep -i www-authenticate` | `401` carrying `www-authenticate: Bearer realm="OAuth", …, resource_metadata="https://mcp.sentry.dev/.well-known/oauth-protected-resource/mcp"` — the documented test for OAuth on this machine | **verified** |
| 060 | Every reference file is linked, and every link resolves | the bidirectional check in `test/validate.py` | three references, three links, no orphan and no dangling | **verified** |
| 061 | The skill's Heroku release guidance survives contact with Heroku | `heroku labs -a tg-boutique-bot`; `heroku config:get HEROKU_SLUG_COMMIT`; `heroku run -- printenv HEROKU_SLUG_COMMIT` | `runtime-dyno-metadata` was OFF, so `config.RELEASE` was `None` while Sentry held a release with a deploy — the drift the skill warns about, produced by following the skill. `config:get` prints nothing even when it works; enabling takes effect on the next release, not a restart. `references/releases.md` now names all three | **verified** |
| 062 | A production event arrives scrubbed | a deliberate exception carrying `postgresql://fakeuser:VERIFY_SCRUBBER_0000@fake.rds.amazonaws.com/fakedb`, sent from the production dyno, then read back from Sentry | stored as `postgresql://fakeuser:<redacted>@fake.rds.amazonaws.com:5432/fakedb` — password absent, host and user kept so the event stays debuggable | **verified** |
| 004 | A release cannot publish over a red suite | `grep -c workflow_call .github/workflows/validate.yml`; `grep -n` in `release.yml` | `workflow_call` 2; `uses: ./.github/workflows/validate.yml` at line 29, `needs: validate` at line 32. This is the repository where the failure was observed: v0.4.1 was tagged while its own validate run for that tag failed, and npm served it four minutes later | **verified** |
| 005 | Every reference a skill links resolves, and none is orphaned | walk each `SKILL.md` for `](references/…)` and each `references/*.md` for a mention | **0 unresolved, 0 orphans** across all seven skills; the count moved with `references/provider-concentration.md`, which the check requires to be linked **and** the link to resolve | **verified** |
| 006 | The installer installs every skill into a fresh HOME | `HOME=/tmp/fakehome-local node bin/sheleg-dev.js`, then list `$HOME/.claude/skills/` | seven directories: `ad-tracking crypto-payments error-tracking frontend-performance google-auth google-signin stripe-billing`. The roster is derived from `plugins/sheleg-dev/skills` on both sides now — the CI step named six skills and asserted the number four times, so a seventh broke it, the second release this file failed for a hand-written count | **verified** |
| 007 | A second run skips rather than re-writing | re-run the installer against the same HOME and count `^skip:` | `6` — one per skill, none re-installed | **verified** |
| 008 | Both workflows are parseable by the parser GitHub uses | `yaml.safe_load` over `validate.yml` and `release.yml` | both parse | **verified** |
| 009 | npm serves exactly the version this tree claims | `npm view @ssheleg/sheleg-dev version` | `0.7.0` | **verified** |
| 010 | The tag exists at the released version | `git tag --sort=-v:refname \| head -3`; `git cat-file -t v0.7.0`; `git log -1 --format=%H v0.7.0` | `v0.7.0 v0.6.0 v0.5.2` — newest tag matches, at `6f66255a5ad7ed3df9b2e915f00ef0b1e0a1c2e7`. **But `git cat-file -t v0.7.0` prints `commit`, not `tag`: v0.7.0 is LIGHTWEIGHT where v0.6.0 was annotated.** REQ-010 stated the annotation as a property at v0.6.0 and nothing enforced it, so the property was lost at the next release without anything going red. Filed as **B-98** — the fix is a retag, which is a push and belongs to whoever releases | **verified, with a regression named** |

## Shipped in v0.7.0 — rows SD-01 through SD-04

Four blocks of the cross-repository manifesto-conformance program, written 2026-08-19 and
**released as v0.7.0 the same day**. Until 2026-08-20 they sat under a heading reading
*"Unreleased — verified locally, not yet shipped"* and every row read
*verified locally · unreleased*, while npm served `0.7.0` and the tag existed — so the
ledger described a state the repository had left.

What makes them shipped, stated once rather than per row: **CI run `32293489020` at
`6f66255`, the commit the tag `v0.7.0` names, ran 39 steps and all 39 succeeded**,
including the 28 negative self-tests these blocks added. `npm view` returns `0.7.0`.

**What that run does not cover, named rather than implied.** Some rows below rest on a
reading of a document or a one-off script rather than on a gate step — **016, 017, 018,
022, 023, 026, 034, 035** and the `audit_skill.py` half of **046**. Nothing re-runs those;
they are shipped and unrepeatable, and a row that reads `verified` on that basis is
claiming a measurement was made, not that it is still being made.

Row **SD-01** of the cross-repository manifesto-conformance program, 2026-08-19,
requirements **M-44** (one authoritative home; references resolve) and **M-07** (a claim
points to an address another actor can resolve). Board rows: `docs/evidence/backlog.md`
B-79 through B-84.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 011 | `SECURITY.md` describes THIS pack, and every path it names exists here | `python3 test/validate.py` | `OK: sheleg-dev structurally valid (13 checks, 6 skill(s), v0.6.0)`, exit 0. The six dead references the audit cited — `SECURITY.md:10,11,17,35,54,56` of the old file — are gone; the document now names 29 path tokens and all 29 resolve | 2026-08-19 | **verified · v0.7.0** |
| 012 | Every command in *Verifying for yourself* runs, and prints what the document claims | each command run from the repo root, verbatim | `python3 test/validate.py` → 0; `git ls-files plugins \| wc -l` → `27`; `git ls-files plugins \| grep -v '.md$'` → 1 line, the plugin manifest; the installer I/O grep → `11` lines; the live-key grep → `1` line, the RSA placeholder; `npm pack --dry-run` → `total files: 33`. The old block's second and third commands exited 2 | 2026-08-19 | **verified · v0.7.0** |
| 013 | The guard refuses a recurrence, and has been watched doing it | three plants into `/tmp` copies, then `python3 test/validate.py` in each | all three refused with exit 1: a dead path (`SECURITY.md:58 names 'scripts/page_audit.py', which this repository has nowhere`), a citation past the end of a file (`cites install.sh:9001, but that file has 32 lines`), and a stale exemption (`FOREIGN_BY_DESIGN carries 'benchmarks.md' … but the document no longer names it`). It also refused the **real** defect before anything was fixed — 8 failures, the audit's 6 plus 2 it found itself | 2026-08-19 | **verified · v0.7.0** |
| 014 | The guard is bounded, not blanket — no false positive on the current tree | count the tokens it inspects and the exemptions it uses | 67 path tokens across the four self-describing documents, 10 of them `file:line` citations, 0 failures; 5 `FOREIGN_BY_DESIGN` entries and every one still matched by its document. The 41 reader-project paths inside the skill payload (`next.config.ts`, `src/lib/heleket.ts`, `web/auth.py`) are outside the corpus by design — board B-82 | 2026-08-19 | **verified · v0.7.0** |
| 015 | The two dead references in `.github/PULL_REQUEST_TEMPLATE.md` are gone | `python3 test/validate.py`; read the file | the evidence block is one command, `python3 test/validate.py`; the `cursor/rules/*.mdc` checklist item is replaced by the `references/` ↔ `SKILL.md` rule the validator actually enforces | 2026-08-19 | **verified · v0.7.0** |

**What is NOT verified in this block.** ~~The three new negative self-tests have not been
run by CI.~~ **Retired 2026-08-20:** CI run `32293489020` at `6f66255` ran all 28 as steps
and all 28 succeeded, so the step-level conclusions REQ-002 reads now exist for them.
~~Nothing here was released.~~ It shipped as v0.7.0.

Row **SD-02** of the same program, 2026-08-19, requirement **M-06** (a credential that
cannot reach production is stronger than a sentence saying not to use it there, because
the last control still works after context loss). Board rows: `docs/evidence/backlog.md`
B-85 through B-87.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 016 | The provider's real credential model is established from the document, not assumed | read `references/heleket-provider.md` §1, §3, §7, §15 | **Heleket offers no separate test credential.** One key per merchant (`:62`), which is *also* the webhook signing secret (`:126`); one host, `api.heleket.com` (`:60`, `:376`); no environment marker in the key, so the Stripe-style prefix read is unavailable; "test mode" is a toggle in merchant settings (`:1155`), a property of the **account** over the same key. The brief's imagined fix — assert the key's declared environment against the key itself — was therefore not buildable as written | 2026-08-19 | **verified · v0.7.0** |
| 017 | The boundary is built on what the provider actually exposes | read the shipped `assertHeleketEnv()` | it compares the declared `HELEKET_ENV` against the two **non-secret** discriminators Heleket does give: the merchant UUID pinned as `HELEKET_LIVE_MERCHANT_ID`, and a 12-hex SHA-256 prefix of the live key as `HELEKET_LIVE_KEY_FINGERPRINT`. Same shape as the house pattern at `plugins/sheleg-dev/skills/stripe-billing/references/price-integrity.md:62-64` — a declaration separate from the secret — with a different comparand because the key carries no mode | 2026-08-19 | **verified · v0.7.0** |
| 018 | Both mismatches are refused, and the logic has been run | the shipped snippet transliterated to JS with types stripped, control flow unchanged, driven over 11 cases | **11/11.** A live credential declared test is refused by UUID *and* by fingerprint alone (`HELEKET_ENV_TEST_HOLDS_LIVE_CREDENTIAL`); a test credential declared live is refused (`HELEKET_ENV_LIVE_HOLDS_TEST_CREDENTIAL`); unset refuses rather than defaults; an unpinned *test* run refuses because it cannot prove it is not live; `SKIP_BILLING=true` with `HELEKET_ENV=production` refuses; and the two correct configurations pass — a boundary that refuses everything is switched off within a day | 2026-08-19 | **verified · v0.7.0** |
| 019 | The control is a snippet and a check, not a paragraph | `python3 test/validate.py`; `npm test` | both exit **0**, `OK: sheleg-dev structurally valid (14 checks, 6 skill(s), v0.6.0)` — the count moved 13 → 14 with `check_credential_boundary()`, which requires that every copyable block assigning `HELEKET_API_KEY` also assigns `HELEKET_ENV`, that `assertHeleketEnv` exists to be copied, that both refusal codes are present, and that the residual exposure is written down | 2026-08-19 | **verified · v0.7.0** |
| 020 | The new guard has been watched failing, in both directions and on the original defect | three plants into `/tmp` copies, then `python3 test/validate.py` in each | all three refused with exit 1: the live-declared-test code renamed (`the boot assertion cannot refuse HELEKET_ENV_TEST_HOLDS_LIVE_CREDENTIAL`), the test-declared-live code renamed (`… HELEKET_ENV_LIVE_HOLDS_TEST_CREDENTIAL`), and the environment deleted from the Option B block (`heleket-provider.md:1362 — a copyable block sets HELEKET_API_KEY without HELEKET_ENV`). It also refused the **real** defect before anything was fixed: 6 failures on the unmodified tree, naming both credential-handover blocks at `:135` and `:1137` | 2026-08-19 | **verified · v0.7.0** |
| 021 | The twelve pre-existing negatives still refuse their plants | every `Negative self-test` step extracted from `validate.yml` and run as a process from the repo root | **15/15 refused.** The three new ones plus the twelve SD-01 left, none broken by edits to `test/validate.py` or `crypto-payments/SKILL.md` | 2026-08-19 | **verified · v0.7.0** |
| 022 | The new cross-references resolve | slugify every heading, then resolve every in-page and relative link in the two edited files | **0 broken** — 15 in-page links against 17 headings in `SKILL.md`, 27 against 37 in `heleket-provider.md`, and both relative links, including the new one to `stripe-billing/references/price-integrity.md` | 2026-08-19 | **verified · v0.7.0** |

**What is NOT verified in this SD-02 block.**

- **Nothing was checked against Heleket.** No network call was made to any payment or auth
  provider, by constraint. Every statement about the credential model above is a reading of
  `references/heleket-provider.md`, not of the vendor's current documentation — the same
  vendor-drift exposure the section below names as this repository's largest.
- **Whether a second Heleket merchant account is actually available.** The strongest control
  in the shipped advice — a sandbox merchant, so the dev credential authorises nothing live —
  is written as *"check whether your account permits one"* precisely because the document
  does not establish that it does, and confirming it would mean logging into a dashboard.
- **The assertion has not been run as TypeScript.** REQ-018 ran a transliteration with types
  stripped; there is no TS toolchain in this repository and adding one to type-check a
  snippet in a markdown reference is not a trade this row made.
- ~~**CI has not seen the three new negatives.**~~ **Retired 2026-08-20** by CI run
  `32293489020` at `6f66255`: 28 of 28 negative self-tests `success`, 39 of 39 steps
  `success`. The gap SD-01 opened and SD-02, SD-03 and SD-04 each re-recorded was one gap
  recorded four times, and one run closed all four.
- **`stripe-billing` is untouched and still has the same defect** (B-86), and the other three
  credential-holding skills were not looked at (B-87). Enforcing `CREDENTIAL_BOUNDARIES`
  over `stripe-billing` in this change would have turned the gate red for work this row did
  not do.
- **The reference this row grew is a size outlier** — 1696 lines / ~18.8k tokens against a
  next-largest reference of ~4.8k. `audit_skill.py` returns `0 GAP` and the 5000-token budget
  is a `SKILL.md` rule, so nothing is violated; it is filed as B-88 rather than left as an
  unmeasured consequence, and the fix is a split rather than a trim.
- ~~**Nothing was released**: no tag, no publish, no version bump.~~ **False from
  2026-08-19 21:31 onward**, and it stayed in this file for a day: it shipped as v0.7.0,
  tag `6f66255`, npm `0.7.0`. A sentence about the absence of a release has a shelf life of
  hours, and nothing here measured it — which is the whole reason
  `check_ledger_names_the_shipped_version` exists.

**Noted for the sibling row SD-03**, which owns the `PreToolUse` hook: the boundary shipped
here is a boot assertion *in the reader's project*, and it cannot see a shell that merely
exports a live key. A hook refusing a Bash command that sets a production merchant
credential in a run declaring `test` is the missing half, and it belongs there rather than
here — the same argument that keeps `sk_live_` out of an agent's hands.

Row **SD-03** of the same program, 2026-08-19, requirement **M-30** (the manual gate: ambiguity,
external publication, irreversible action, money movement, production access, destructive
operations and changes of scope are the authorised person's to decide — `manifesto.md:204` — and
`:200`, a precondition is stronger than a warning). Board rows: `docs/evidence/backlog.md`
B-89 through B-93.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 023 | The defect is what the audit said it was, and the pack shipped no gate of any kind | `git ls-tree -r --name-only 00285e7 plugins` | **27 files, 26 markdown and one manifest — no `hooks/`, no `hooks.json`, no permission list.** The two prose sites were `crypto-payments/SKILL.md:310` ("Never auto-refund from the webhook. Route holds and refunds to a queue a human can see") and `stripe-billing/references/webhook-events.md:170` ("route it to a human — evidence has a deadline"). SD-02's `assertHeleketEnv()` was the one real control and it runs inside the reader's application, so a shell that merely exports the live merchant credential never reaches it | 2026-08-19 | **verified · v0.7.0** |
| 024 | The gate refuses everything the row requires, and each refusal has been watched | `node test/moneygate_test.js` | **65 fixtures, exit 0** — 27 deny-plants, 25 allow-plants and 13 direct checks of the lexer, the environment reading and the category table. The deny-plants cover all eight categories: a live-shaped `sk_live_`/`rk_live_` key (three shapes, including inside `bash -c '…'`), `HELEKET_API_KEY` exported in a test-declaring run / with nothing declared / through `env(1)` / in a heredoc fed to `bash`, `stripe refunds create` (bare, quoted, via `npx`), a `…/v1/refunds` POST, `stripe payouts create`, `stripe transfers create`, a Heleket `…/v1/payout` POST, `stripe disputes close`, a `…/v1/disputes/…/close` POST, the `create_refund` MCP tool by name, `--live`, `--live-mode`, a command setting the gate's own switch, and `SKIP_BILLING=true` in production | 2026-08-19 | **verified · v0.7.0** |
| 025 | It does NOT refuse correct input — the direction that decides whether it stays switched on | same command; the allow-plants | **25 allow-plants, all allowed.** Every one is a command this repository or its readers actually run: `SECURITY.md:155`'s own sweep for `sk_live_[A-Za-z0-9]` verbatim; reading and grepping the two references that quote `sk_live_…`; a secret scanner given the bare prefix as its pattern; a `.env` heredoc fed to `cat`; a refund line inside a heredoc fed to `python3`; two whole-line comments; a bare `/v1/refunds` path in a grep and in a route-audit script; `HELEKET_API_KEY=` as an argument to grep; `echo --live`; `stripe refunds list`; the non-secret `HELEKET_LIVE_MERCHANT_ID` pin `assertHeleketEnv()` *requires* in a test run; a `sk_test_` key; `SKIP_BILLING=true` in development; a `Write` tool whose content is a live-shaped key; and an authorised refund in a production-declaring run, because a gate that cannot be passed is a gate that gets removed | 2026-08-19 | **verified · v0.7.0** |
| 026 | The fixtures can actually see a broken gate — they were mutation-tested | ten targeted mutations of `hooks/lib/moneygate.js`, `node test/moneygate_test.js` in each | **10/10 caught, after two rounds.** The first round caught 8: narrowing `LIVE_KEY` to the bare prefix and deleting the reader denylist both passed, because every prefix allow-plant was leaning on the denylist while every reader allow-plant was leaning on the key's shape — **two overlapping mechanisms, neither individually proven.** Three fixtures were added to isolate them (a non-reader scanner given the prefix; a reader given a full endpoint URL; a non-reader given a bare path) and all ten mutations then failed the suite | 2026-08-19 | **verified · v0.7.0** |
| 027 | The hook is a byte-mover, fails silent, and exits 0 on every path | five payload shapes driven through `plugins/sheleg-dev/hooks/money-gate.js` as a real process | **exit 0 in all five.** A refund payload → one JSON line, `permissionDecision: "deny"`, the reason naming `refunds create`; an ordinary `npm test` payload → empty stdout; garbage stdin → empty stdout **and empty stderr**; empty stdin → nothing; a payload with no `tool_input` → nothing. `node --check` passes on both files. The decision module `require`s nothing at all and the hook `require`s `path` plus the module — measured, and `child_process`, `fetch`, `http`, `fs`, `spawn`, `writeFile` return **no lines** across both | 2026-08-19 | **verified · v0.7.0** |
| 028 | The three umbrella invariants are enforced by the gate rather than by intention | `python3 test/validate.py`; `npm test` | both exit **0**, `OK: sheleg-dev structurally valid (15 checks, 6 skill(s), v0.6.0)` — the count moved 14 → 15 with `check_manual_gate()`, which requires a `PreToolUse` entry running `money-gate.js`, a `Bash` matcher, **no `if` key anywhere in the manifest**, the `require` of the pure module, a `catch` and a `process.exit(0)`, every category present in both module and fixtures, allow-plants at least half the deny-plants, `npm test` and CI both running the fixtures, and the two prose sites naming the mechanism | 2026-08-19 | **verified · v0.7.0** |
| 029 | The new guard has been watched failing, in eight ways | eight plants into `/tmp` copies, then the gate in each | **all eight refused.** Five against the shipped shape — the hook moved to `PostToolUse` ("a gate that can only report after the money moved"), an `if` filter reintroduced, the `require` renamed, `process.exit(0)` removed, the allow-plants deleted — and three against the decision module, which require the *fixtures* to go red: `LIVE_KEY` narrowed to the prefix, the heredoc rule inverted, and `allowedFor` letting a test-declaring run be authorised. **One escaped first**: the require check was satisfied by the hook's own doc comment, which names the module four times, so it read prose; it now reads the `require` expression | 2026-08-19 | **verified · v0.7.0** |
| 030 | The 15 pre-existing negatives still refuse their plants | every `Negative self-test` step extracted from `validate.yml` and run as a process from the repo root | **23/23 refused.** The eight new ones plus the fifteen SD-01 and SD-02 left, none broken by the edits to `test/validate.py`, `package.json`, `CONTRIBUTING.md`, `SECURITY.md`, `README.md` or the two skill documents | 2026-08-19 | **verified · v0.7.0** |
| 031 | The registration shape is the one Claude Code accepts | `claude plugin validate . --strict`; `claude plugin validate plugins/sheleg-dev --strict`; then two plants into a copy | both **`✔ Validation passed`**. And the validator genuinely reads the file: a truncated `hooks.json` → `Invalid JSON syntax … At runtime this breaks the entire plugin load`; a valid-JSON manifest declaring `NotAnEvent` → `hooks.NotAnEvent: Invalid key in record`. So `PreToolUse` + `matcher` + `command` + `statusMessage` + `timeout` as written are schema-valid, not merely plausible | 2026-08-19 | **verified · v0.7.0** |
| 032 | Nothing about the installers regressed, and the new notice does not break their contracts | the CI installer block run verbatim against `HOME=/tmp/fakehome-sd03` | six skills installed; second run `6` `^skip:` lines; `--force` `6` `^Installed` lines; `--wat` refused; `install.sh` last line still `Installed 6 skill(s). Restart your agent — skills load at session start.` The gate notice prints after the six install lines and matches neither grep | 2026-08-19 | **verified · v0.7.0** |
| 033 | `SECURITY.md`'s moved numbers are computed, not restated | each command in *Verifying for yourself* run from the repo root, verbatim | `git ls-files plugins` → **30** (27 + three gate files); `\| grep -v '.md$'` → **4** lines, the manifest and the three; the `require` grep → **2** lines, both in the hook, `0` in the decision module; the unreachable-API grep → **no output, exit 1**; the installer I/O grep → **11** lines, unchanged; the live-key sweep → **1** line, still the RSA placeholder at `adc-and-service-accounts.md:236`; `npm pack --dry-run` → `total files: 36`. Every key-shaped string in the new fixtures spells `PLACEHOLDER` in its body | 2026-08-19 | **verified · v0.7.0** |

**What is NOT verified in this SD-03 block.**

- ~~**The hook has never fired in a live session.**~~ **Two of the three claims closed
  2026-08-20.** In a live Claude Code session with the plugin enabled the hook fired twice
  and both times the tool call was refused, not merely reported: once on a command carrying
  a live-key shape, and once on a command exporting `SHELEG_DEV_LIVE_AUTHORISED` — the
  `self-authorisation` category, which is the one refusal that can never be authorised. So
  a plugin `PreToolUse` hook does fire on `Bash` when the plugin is enabled, and a `deny`
  decision does block the tool. **The residual is that nothing recorded either firing**: the
  observation is a session transcript, not an artifact, and B-92 stays open for that reason
  alone. The third claim — that a variable exported *inside* a tool call cannot reach the
  hook's environment — is untested still, and the `self-authorisation` refusal exists so the
  gate holds at the payload layer if it is wrong.
- **No network call was made to any payment or auth provider**, by constraint. Every claim
  about a Stripe or Heleket endpoint shape is a reading of this pack's own references.
- **The gate knows two providers.** `google-auth`, `google-signin` and `ad-tracking` hand
  the reader service-account keys, OAuth client secrets and CAPI tokens and have **no row**
  in `NO_TEST_VARIANT` — so exporting a production service-account key in a test-declaring
  run is not refused. Filed as **B-91**; each row needs the provider's credential model
  established from the documentation first, the way SD-02 did for Heleket.
- **Two bounded gaps in the rules, chosen rather than missed.** A money endpoint on
  `localhost` is allowed (it is the reader's own test server, and refusing it would refuse
  the sad-path testing the pack asks for). And a live-shaped key inside a reading command
  IS refused, including in a `git grep` — deliberate, because a real key in a shell history
  is an incident, and the shape rule is what keeps `SECURITY.md`'s own sweep passing.
- **The copy install channels carry no hook and nothing enforces registering one** (B-90).
  A printed reminder is a warning, which is the thing M-30 calls weaker than a precondition.
  Writing to `~/.claude/settings.json` was not done and must not be.
- ~~**CI has not seen any of this.**~~ **Retired 2026-08-20** by CI run `32293489020` —
  the eight negatives this block added and the gate-fixture step all ran and succeeded.
- ~~**Nothing was released**: no tag, no publish, no version bump.~~ **False from
  2026-08-19 21:31 onward**, and it stayed in this file for a day: it shipped as v0.7.0,
  tag `6f66255`, npm `0.7.0`. A sentence about the absence of a release has a shelf life of
  hours, and nothing here measured it — which is the whole reason
  `check_ledger_names_the_shipped_version` exists.

Row **SD-04** of the same program, 2026-08-19, requirements **M-29** (a test is stronger than
an instruction — `manifesto.md:200`) and **M-40** (evidence proves no more than it observed —
`:289`, "the one green dashboards routinely lose"). Board rows: `docs/evidence/backlog.md`
B-94 through B-97.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 034 | The defect is what the audit said it was: four money invariants, stated and unproven | `git show 90e9621:` over the two cited files | **all four stated, none tested.** `ad-tracking/SKILL.md:264` ("carry the SAME `event_id` / `transaction_id`, or both are counted"), `:268` ("**A purchase is not a browser event…**"), `stripe-billing/references/webhook-events.md:163` ("`amount_refunded` is **cumulative**"), `:183` ("**Never derive state from arrival order.**"). And the giveaway at `testing-and-local-dev.md:157` — a section titled *Mutation testing — the only proof that counts* whose method was the sentence "For every guard, delete it and re-run", closing at `:172` with "Skip it and you have a green build". No fixture file existed anywhere in the payload | 2026-08-19 | **verified · v0.7.0** |
| 035 | Real provider payloads ship, shaped the way the provider sends them | `ls plugins/sheleg-dev/skills/*/fixtures/*.json`; read each against the pack's own references | **12 payloads**, 9 Stripe event bodies and 3 Meta ones. The Stripe bodies carry the period on the invoice **line** (not the top-level field the reference warns returns `undefined`), the subscription id under `parent.subscription_details` as `references/webhook-events.md:97-108` describes, `amount_refunded` cumulative, minor units throughout, and `billing_reason` on every invoice. The Meta pair is the four `fbq` arguments and the CAPI request body; the third is the body a thank-you-page-sourced emitter produces, kept as the payload that must never exist | 2026-08-19 | **verified · v0.7.0** |
| 036 | The four named invariants each have a fixture, and each fails a wrong handler | `node assert-money-invariants.mjs`; `node assert-dedup-contract.mjs` | **12 + 6 = 18 assertions, both exit 0.** The four the row names: the proration `invoice.paid` (`proration-invoice-grants-nothing`), the duplicate `evt_` (`sequential-redelivery-grants-once` and `concurrent-redelivery-grants-once`), the two-step cumulative refund (`refund-total-is-cumulative`), the out-of-order pair (`out-of-order-pair-does-not-rewind-state`). Plus the ones the references demand and the row did not enumerate: the unpaid async session and its failure, the positive control that keeps a refuse-everything handler from passing it, the reconciliation re-grant, the conversion id read out of subscription metadata, the `event_name` half of the Meta contract, the browser event kept, and hashed identifiers | 2026-08-19 | **verified · v0.7.0** |
| 037 | Every assertion has been watched failing, against a handler with exactly one rule removed | `node assert-money-invariants.mjs --self-test`; the same for the ad-tracking pack | **both exit 0**, printing `12 assertions, each watched failing; 9 rules, each isolated by a fixture` and `6 assertions … 5 rules, each isolated`. The wrong handler is the reference handler with a named rule deleted — `fixtures/README.md` → *What each mutant deletes* shows the code each flag removes. The self-test fails if the measured break set differs from the declared one **in either direction**, so a mutant that stops breaking an assertion and an assertion that starts breaking under an extra rule are both failures | 2026-08-19 | **verified · v0.7.0** |
| 038 | The masking pairs are measured, not assumed — SD-03's lesson applied | the `invariant x mutant` matrix printed by `--self-test` | **two pairs found, both by the tool rather than by inspection, and both changed the design.** (1) *the event claim and the per-period grant marker*: a redelivery judged by the grant count alone is refused by either, so the pack's first version declared `breaks: ['cumulative-refund']` for a fixture that measured **nothing** — `--self-test` printed `no mutant breaks it`. Multi-rule mutants were added, the fixture now declares `claim+grant-marker`, and the claim's real isolator is the **concurrent** delivery (the marker reads before it writes; a read is a round trip) while the marker's is the **reconciliation** entry point, which has no event id. (2) *the claim and the refund compare-and-swap*: `duplicate-refund-claws-back-once` declares `claim+cumulative-refund` for the same reason, and the arithmetic is measured by the two-step pair, whose events carry different ids | 2026-08-19 | **verified · v0.7.0** |
| 039 | A third masking pair was found in ad-tracking and closed by moving the boundary | the same matrix, first run of the ad-tracking pack | **`keep-browser-event` was masking both id rules.** Reading the pixel side out of the same emitter meant deleting the browser event turned `pixel-and-capi-carry-one-event-id` and `pixel-and-capi-carry-one-event-name` red as well, so neither the id rule nor the name rule was proven alone — the matrix said so in the words `no fixture isolates shared-event-id`. Fixed by comparing the server's output against the **shipped fixture** rather than against the emitter's own pixel call: the browser contract is now held at a boundary the server does not control, which is also M-40's preference for evidence further from the component that produced the claim | 2026-08-19 | **verified · v0.7.0** |
| 040 | The fixtures cannot rot: the claim, the fixture and the pointer are checked in both directions | `python3 test/validate.py` | exit **0**, `OK: sheleg-dev structurally valid (16 checks, 6 skill(s), v0.6.0)` — the count moved 15 → 16 with `check_money_fixtures()`. It reads each `fixtures/manifest.json` (the single home, shipped to the reader) and requires: both skills ship a `fixtures/`, the manifest's assertion pack / reference handler / runbook exist, the manifest and the pack declare the **same** invariant ids, every fixture a row names exists and parses, every `*.json` beside the manifest is claimed by a row, every claiming document still carries its recorded phrase **and** names the invariant id **and** names a path under `fixtures/`, every `fixtures/…` token in the skill's markdown resolves, the runbook names every fixture and every invariant, the pack is findable from the skill's own markdown, and `npm test` plus CI both run the suite | 2026-08-19 | **verified · v0.7.0** |
| 041 | The new guard has been watched failing, in both directions the row asked for and three more | five plants into `/tmp` copies, then the gate in each | **all five refused.** A claimed invariant whose fixture is deleted (`manifest.json: refund-total-is-cumulative claims …/charge-refunded-remainder.json, which does not exist`); a fixture no invariant claims (`…/nobody-claims-me.json is claimed by no invariant`); a reference pointing at a fixture that is not there (`webhook-events.md:… points at fixtures/charge-refunded-renamed.json, which is not there`); a claim reworded away from its fixture (`no longer says '**Never derive state from arrival order.**'`); and an assertion neutered so it can no longer fail, which the *fixture suite* rejects rather than the validator. It also refused the **real** state before the pointers were written — the first run of the guard named the orphan `checkout-session-completed-paid.json`, which is why `paid-session-grants-once` exists | 2026-08-19 | **verified · v0.7.0** |
| 042 | `--self-test` can itself fail — the check one level up | `node test/fixtures_test.js` | exit **0**, `13 checks (both packs, both modes, 3 neutered-assertion plants)`. The three plants: the by-count-alone assertion replaced with `assert.ok(true)` (its `breaks` list then measures empty and the pack reports `no mutant breaks it`), the ad-tracking shared-id assertion compared against itself, and the `grant-marker` guard wired in unconditionally so the rule can no longer be removed. Each requires `--self-test` to exit non-zero. Without this, `--self-test` could be a print statement — the defect SD-03 caught when a `require` check turned out to be reading a doc comment | 2026-08-19 | **verified · v0.7.0** |
| 043 | The packs are safe to run: they read the fixtures beside them and nothing else | `grep -rnE` over the four `*.mjs` for network, spawn, write and env access | **no output, grep exits 1.** No `child_process`, no `fetch`, no `http`/`net`/`dns`/`tls` require, no `spawn`, no `execFile`, no `writeFileSync`/`appendFileSync`/`unlinkSync`, and **no `process.env.` read at all**. The only I/O is `readFileSync` of the JSON beside them. Asserted in `test/fixtures_test.js` by name, not just measured once, because a reader is being asked to execute these | 2026-08-19 | **verified · v0.7.0** |
| 044 | No credential, token or real id is anywhere in the payload | the `SECURITY.md` live-key sweep over `plugins`; the per-fixture shape sweep in both the validator and the suite | **1 line, unchanged** — still the RSA placeholder at `google-auth/references/adc-and-service-accounts.md:236`. Every id in the fixtures spells `PLACEHOLDER`; the one 64-hex string is the SHA-256 of `placeholder@example.invalid`, recomputed here; the IP is `203.0.113.10` from the documentation range. Four shapes are refused by name in two places (`sk_/rk_/pk_` live or test, `whsec_`, a PEM header, a Meta `EAA…` token) so a future fixture cannot quietly carry one | 2026-08-19 | **verified · v0.7.0** |
| 045 | The 23 pre-existing negatives still refuse their plants | every `Negative self-test` step extracted from `validate.yml` and run as a process from the repo root | **28/28 refused.** The five new ones plus the twenty-three SD-01, SD-02 and SD-03 left, none broken by the edits to `test/validate.py`, `package.json`, `README.md`, `SECURITY.md`, `CONTRIBUTING.md` or the five skill documents | 2026-08-19 | **verified · v0.7.0** |
| 046 | Nothing about the shipped artifact regressed | `claude plugin validate . --strict` and on the plugin; `audit_skill.py --house` on all six skills; both installers against fake HOMEs | both validations **`✔ Validation passed`**. Five skills `0 GAP, 14 PASS`; `crypto-payments` `1 GAP` on `BODY_HEADROOM` and **pre-existing** (`git diff HEAD` for that directory is empty in this change), filed as B-95. `stripe-billing/SKILL.md` is ~4747 tokens against a 4750 working limit — one token *lower* than before, because the routing row was reworded three characters shorter rather than grown; `ad-tracking/SKILL.md` moved 4643 → 4727. Both installers install six skills, the `fixtures/` directories travel (13 and 7 files), the packs run from the installed copy, the rerun still prints `6` `^skip:` lines and `install.sh`'s last line is unchanged | 2026-08-19 | **verified · v0.7.0** |
| 047 | `SECURITY.md`'s counted numbers were recomputed, and one of its claims was falsified | every command in *Verifying for yourself* run from the repo root, verbatim | `git ls-files plugins` → **50** (30 + 20 fixture files); `\| grep -v '.md$'` → **22**; `npm pack --dry-run` → `total files: 56`. And the sentence *"There is still no runtime code inside the six skills"* became **false** with this change — two skills now ship runnable `.mjs`. It is replaced by a statement of what that code does and by the grep that proves the boundary, rather than deleted | 2026-08-19 | **verified · v0.7.0** |

**What is NOT verified in this SD-04 block.**

- **No network call was made to any payment or auth provider**, by constraint. Every payload
  is shaped from this pack's own references, not from a live Stripe or Meta response, and
  **no fixture was captured from a real account** — which is precisely what
  `references/testing-and-local-dev.md` recommends doing ("run the flow once against test
  mode, copy the event JSON out of the Dashboard"). So the fixtures are faithful to the
  *documented* shapes and unverified against the current API. The pack's largest standing
  exposure, vendor drift, applies to them exactly as it applies to the prose.
- **The reference handler is not the reader's handler.** REQ-036 and REQ-037 measure a
  40-line in-memory model, not a Prisma schema or a Next.js route. What is proven is that the
  *assertions* discriminate; whether they can be pointed at a real handler unchanged is
  claimed in the README and not measured here.
- **A new invariant claimed in a reference with no fixture cannot be caught** (B-96). The
  guard is bounded by the manifest's enumeration, the same way `FOREIGN_BY_DESIGN` is: it
  refuses a *recorded* claim losing its fixture and a fixture losing its claim, and it cannot
  decide that a new paragraph states a fifth money invariant.
- **The two runners are duplicated** (B-97), deliberately — a reader installs one skill — and
  the stripe one has already grown multi-rule mutant support the ad-tracking one lacks.
- ~~**CI has not seen any of this.**~~ **Retired 2026-08-20** by CI run `32293489020` —
  the five negatives this block added and the fixture-suite step all ran and succeeded.
- **`crypto-payments` ships no fixtures**, and it is the other skill whose subject is taking
  money. Its own invariants — under-payment, duplicate webhooks, rate drift — are the same
  class and were not in this row's scope. Not filed as a new row: it is the natural next
  step of B-94 rather than a separate defect, and its SKILL.md is over the working limit
  (B-95), so the pointers cannot be written until the split happens.
- ~~**Nothing was released**: no tag, no publish, no version bump.~~ **False from
  2026-08-19 21:31 onward**, and it stayed in this file for a day: it shipped as v0.7.0,
  tag `6f66255`, npm `0.7.0`. A sentence about the absence of a release has a shelf life of
  hours, and nothing here measured it — which is the whole reason
  `check_ledger_names_the_shipped_version` exists.

## Unreleased — verified locally, not yet shipped

Row **SD-05**, 2026-08-20. Not a manifesto-program row: a defect sweep over what the four
program rows left, starting from the one that mattered most — **the money-invariant
self-test was measuring break/no-break per INVARIANT while claiming it per ASSERTION.**
Board rows: `docs/evidence/backlog.md` B-84, B-86, B-90, B-92, B-93, B-95, B-98, B-99.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 048 | The headline defect is what it was measured to be | the shipped v0.7.0 pack, restored from `git show HEAD:…`, with three assertions replaced by `assert.ok(true)` | **`--self-test` exit 0**, printing `OK: 12 assertions, each watched failing; 9 rules, each isolated by a fixture`, and `node assert-money-invariants.mjs` exit 0 with it. The three: the `clawbacks.map` deepEqual, the `mirror.periodEnd` equality, and the `response.body` deepEqual. The cause is two lines — `runOne` returned on the first throw (`:281-289`) and the matrix compared one row per invariant (`:352-362`) — so an invariant went red as a unit and any assertion that was not the sole discriminator could be neutered undetected. Twelve invariants carried **45** `assert.` calls, and the verdict called them twelve assertions | 2026-08-20 | **verified locally · unreleased** |
| 049 | The same hole existed in the ad-tracking pack, in the assertion a reference advertises by name | the same neutering, applied to the PII guard | **`--self-test` exit 0** with `assert.ok(!JSON.stringify(userData).includes('@'))` replaced by `assert.ok(true)`. `references/meta-linkedin.md` names that assertion — *"refuses anything with an `@` in it"* — in the section about the one way a tracking integration breaches Meta's terms by accident. The `assert.match` above it discriminated the same mutant, so the invariant stayed red and nothing noticed | 2026-08-20 | **verified locally · unreleased** |
| 050 | The measurement is now per assertion, and the printed claim is what it measures | `node assert-money-invariants.mjs --self-test`; the same for the ad-tracking pack | **both exit 0.** Stripe: `12 invariants over 45 assertions — 37 watched failing ONE CALL SITE AT A TIME against 11 mutants; 8 declared unmutated and measured unbreakable; 9 rules, each isolated by a fixture`. Ad-tracking: `6 invariants over 12 assertions — 12 watched failing …; 0 declared unmutated`. The `assert` an invariant receives is a recorder: a failure is remembered rather than thrown, so the assertions after it still run, and each call site is identified by its line via `Error.captureStackTrace` | 2026-08-20 | **verified locally · unreleased** |
| 051 | The eight assertions no mutant can break are declared, not hidden — and four more became measurable rather than being declared away | the per-assertion matrix `--self-test` prints | **14 of 45 were broken by no mutant on the first measurement; six of those were reachable and are now measured.** `mirror.periodStart`/`periodEnd` and the four `conversion.*` field assertions were being pre-empted by a `TypeError` on the line above them — the run aborted before the assertion was reached, so no mutant had ever been watched breaking them. `|| {}` and `[conversion = {}]` make them fail instead of throw, and `grant-on-renewal` now breaks all six. The remaining **8** are `assert.unmutated.*`: two response envelopes, three `status`/`body` shape assertions, and three about conversions a session-sourced handler never emits — each with the reason at the call site | 2026-08-20 | **verified locally · unreleased** |
| 052 | The escape hatch is checked in both directions | the same run, plus a plant | **a discriminating assertion moved onto `assert.unmutated` is a failure**, not a silence: `refund-total-is-cumulative :197 is declared assert.unmutated and [cumulative-refund] breaks it`. Without that direction, `unmutated` would be the bypass the fix installed — an assertion parked there stops being counted as evidence and nothing would object | 2026-08-20 | **verified locally · unreleased** |
| 053 | The new plants have been watched refusing | `node test/fixtures_test.js` | exit **0**, `16 checks (both packs, both modes, 6 plants: neutered assertions, an unremovable rule, and a live discriminator parked in the unmutated escape hatch)`. Three plants are new and all three require a non-zero `--self-test`: the third-of-three `clawbacks.map` deepEqual neutered (`refund-total-is-cumulative :197 is broken by no mutant`), the second-of-two PII guard neutered (`identifiers-reach-the-server-hashed :152 is broken by no mutant`), and a live discriminator declared `unmutated`. Each was watched at exit **1** before being written into the suite | 2026-08-20 | **verified locally · unreleased** |
| 054 | The validator's check count counts checks | `python3 test/validate.py`; a plant that registers one more | `OK: sheleg-dev structurally valid (23 checks, 6 skill(s), v0.7.0)`. It was `checks = 10 + len(skill_dirs)` at `test/validate.py:1101` — so adding a **skill** moved the number and adding a check did not, and REQ-001, 011, 019, 028 and 040 all read that number as evidence that a guard had arrived. Every check is now registered in `CHECKS`; the plant appends one and the run goes red because the ledger's quoted verdict no longer matches | 2026-08-20 | **verified locally · unreleased** |
| 055 | The ledger describes the artifact that ships | `python3 test/validate.py`; `git describe --tags`; `npm view` | the shipped block was headed **v0.6.0** while `git describe --tags` printed **v0.7.0** and npm served `0.7.0`, and 37 rows read *verified locally · unreleased* with four blocks closing *"Nothing was released: no tag, no publish, no version bump."* `check_ledger_names_the_shipped_version` compares the heading against `git describe --tags` **and** against `package.json` — two comparands because git cannot look from a `/tmp` copy of a submodule checkout, and a plant has to be refused there too. `check_ledger_quotes_the_validator_verdict` compares REQ-001's quoted string against the printed line, scoped to the shipped block so the dated readings below it (13, 14, 15, 16 checks) are not rewritten to keep a checker quiet | 2026-08-20 | **verified locally · unreleased** |
| 056 | Every counted number in the two measuring documents is recomputed | `python3 test/validate.py`; `git ls-files plugins`; `npm pack --dry-run` | **seven numbers, all computed.** `SECURITY.md`: 52 files under `plugins/`, 30 markdown, 22 non-markdown, 22 references, 58 in the tarball — the four B-93 named were correct on the day they were written and three of them moved with this change. `docs/evals/stripe-billing.md` said `4994` tokens / `441` lines / `0 GAP, 13 PASS` against a measured 4747 / 409 / `0 GAP, 14 PASS`: three of four restated numbers wrong, in the document whose subject is measurement. The tarball count is derived from `package.json` → `files` rather than by shelling out, because `npm test` must run offline — **verified set-identical to `npm pack --dry-run --json`**, 56 paths at the time of the check and 58 after the split | 2026-08-20 | **verified locally · unreleased** |
| 057 | Both doors of the manual gate are required, and the copy channel gets the same gate | `python3 test/validate.py`; two plants | the `mcp__.*` half of `hooks/hooks.json:17` had **no guard**: deleting that entry left `validate.py`, `test/moneygate_test.js` and `test/fixtures_test.js` all at exit 0, while `hooks/lib/moneygate.js` does refuse `mcp__plugin_stripe_stripe__create_refund` by name. And `README.md:166`'s copy-channel snippet registered **one** matcher against the plugin's two, so a reader who followed the document could not refuse the `create_refund` tool the same README advertises at `:130`. Both are now checked — the second by matcher SET rather than by text — and both plants were watched at exit 1 | 2026-08-20 | **verified locally · unreleased** |
| 058 | `docs/` is inside the checked corpus, and every document in it is classified | `python3 test/validate.py`; a plant | `docs/AGENT_SYNC.md` named **six** paths this repository does not have (`agent_sync.py` plus five `references/*.md`, all the agent-sync skill's) and `docs/` was outside the corpus at `test/validate.py:399-404`. The two live documents joined it with explicit `FOREIGN_BY_DESIGN` entries; the three dated records are declared in `DATED_RECORDS` for the same reason `CHANGELOG.md` is excluded — a record has to be able to quote the dead path that was the defect. `check_docs_are_classified` requires every `docs/**/*.md` to be in exactly one list, and the plant drops an unclassified document in | 2026-08-20 | **verified locally · unreleased** |
| 059 | A document that SHIPS resolves against the tarball, not only against a clone | `python3 test/validate.py`; a plant | `SECURITY.md:143-144` sent a reader to `docs/evidence/verification.md` and `CONTRIBUTING.md`; `npm pack --dry-run` contains neither, and the existing path guard passed because it resolved against the clone. The paragraph now says where they live, and `NOT_IN_THE_TARBALL` enumerates the eleven clone-only paths the two shipped documents name — with the stale-exemption rule that applies to `FOREIGN_BY_DESIGN`. The sweep also found the `install.sh` table row describing a file the tarball does not carry | 2026-08-20 | **verified locally · unreleased** |
| 060 | The coordination config points at things that exist | `python3 test/validate.py`; two plants | `mergeLog.file` named `docs/MERGES.md`, which did not exist — a configured destination nothing could write to, in the file whose job is keeping two agents from overwriting each other — and `guardedFiles` claimed `docs/evidence/verification.md` while omitting `docs/evidence/backlog.md`, the board it cross-references by row id. The file now exists and the board is guarded; every path in the config is resolved, globs as globs | 2026-08-20 | **verified locally · unreleased** |
| 061 | The documents that describe the gate describe the whole gate | `python3 test/validate.py`; a plant | `CONTRIBUTING.md:74` called `npm test` two suites and it runs three — `test/fixtures_test.js`, 16 checks, was missing — and `.github/PULL_REQUEST_TEMPLATE.md:10` asked a contributor for `python3 test/validate.py` alone, one third of the gate. Both now name all three, derived from `package.json` → `scripts.test`, so a fourth suite fails the documents rather than passing them | 2026-08-20 | **verified locally · unreleased** |
| 062 | Both install channels say the gate does not travel with them | `HOME=/tmp/fakehome-notice bash install.sh`; `python3 test/validate.py` | `install.sh` — `rm -rf "$dest"` then `cp -R` per skill, the destructive channel — printed nothing about the hook while `bin/sheleg-dev.js:107-112` did. It now prints the same four-line notice, ending in `Nothing enforces this step.`, and the check requires both files to say `manual gate` and to name a document a reader can register it from. B-90 stays open: a printed reminder is a warning, and M-30 calls a warning weaker than a precondition — but printing in one channel and not the other was not a position | 2026-08-20 | **verified locally · unreleased** |
| 063 | The body budget is measured HERE, and every skill is inside it | `python3 test/validate.py`; `audit_skill.py --house` on all six | this repository's gate measured **no** body budget (`test/validate.py:170-185` was front matter only), so `crypto-payments/SKILL.md` sat at ~4894 tokens — `1 GAP` on `BODY_HEADROOM` — and was found by running another repository's auditor. `check_body_budget` reimplements both thresholds (5000/500 hard, 4750 house, `len(body)/3.9`) and `crypto-payments` was split rather than trimmed: `references/callback-route-hardening.md` and `references/testing-and-local-dev.md`, body **4894 → 4387** tokens, 439 → 376 lines. All six skills now `0 GAP, 14 PASS`. `stripe-billing` passes at ~4747 of 4750 and the failure message prints the distance, because a gate set below a value the tree already holds is a gate nobody can pass | 2026-08-20 | **verified locally · unreleased** |
| 064 | All 42 negatives refuse their plants, on a GREEN tree | every `Negative self-test` step extracted from `validate.yml` and run as a process | **42/42 refused, 0 broken steps.** Fourteen are new. Run twice on purpose: the first sweep happened while the tree was still red on the ledger heading, which makes every plant pass vacuously — a plant against a failing base measures nothing. Re-run after `python3 test/validate.py` reached exit 0 | 2026-08-20 | **verified locally · unreleased** |
| 065 | Nothing about the shipped artifact regressed | `npm test`; `claude plugin validate . --strict` and on the plugin; both installers against fake HOMEs; `npm pack --dry-run` | `npm test` exit **0** — `23 checks`, `65 fixtures`, `16 checks`. Both validations **`✔ Validation passed`**. `node bin/sheleg-dev.js` installs six skills into a fresh HOME, the rerun prints `6` `^skip:` lines, `install.sh`'s last install line is unchanged and the notice follows it; the two new `crypto-payments` references travel with the copy, and both assertion packs run from the installed copy (`45 assertions`, `37 watched failing`). `npm pack --dry-run` → `total files: 58` | 2026-08-20 | **verified locally · unreleased** |

**What is NOT verified in this SD-05 block.**

- **CI has not seen the fourteen new negatives, or the per-assertion self-test.** They were
  run locally as processes against real copies (REQ-064). Same gap the four blocks above
  recorded and one release closed; this one is a day old rather than four blocks deep, and
  it is named once here rather than repeated per row.
- **The eight `assert.unmutated` sites are not evidence, and the verdict says so.** Three of
  them state a rule this reference handler cannot break because it emits conversions on
  `invoice.paid` only — a reader whose handler reports from a checkout session WOULD be
  discriminated by them. So the honest reading is "unmeasured here", not "unnecessary", and
  the call sites say which.
- **Deletion is not neutering.** A plant that removes an assertion outright drops the call
  site from the census rather than leaving one no mutant breaks, and the count in the verdict
  line moves without failing. The claim is bounded to *"37 of the 45 assertions that RUN
  have been watched failing"*, which is what the line prints.
- **`git describe` cannot look from a `/tmp` copy** of a submodule checkout — `.git` is a
  gitlink file with a relative path. The version comparison against `package.json` is what
  refuses the plant locally; the tag comparison is what refuses it in CI, where `.git` is a
  real directory. Both were watched.
- **v0.7.0 is a lightweight tag** (`git cat-file -t v0.7.0` → `commit`), where v0.6.0 was
  annotated and REQ-010 stated the annotation as a property. Filed as **B-98**. The fix is a
  retag, which is a push, and this run neither tags nor pushes.
- **B-92's residual.** The hook has now been observed firing twice in a live session and
  refusing both calls, which closes two of that row's three claims. Nothing recorded either
  firing — the observation is a transcript, not an artifact — so the row stays open on that
  alone, and the third claim (a variable exported inside a tool call cannot reach the hook's
  environment) is still untested.
- **B-86's citation was stale and is now right, and nothing checks it.** The phrase
  *"something asserts they agree"* moved from `testing-and-local-dev.md:210` to `:246` when
  SD-04 grew the file. The board row and `test/validate.py`'s `CREDENTIAL_BOUNDARIES` comment
  are corrected; the skill payload's markdown is still outside the citation guard's corpus
  (board **B-82**), so the next drift will be found the same way this one was — by reading.
- **Nothing was released**: no tag, no publish, no version bump. Written knowing what
  happened to the last four copies of this sentence: it is true at this commit and has a
  shelf life of hours, and `check_ledger_names_the_shipped_version` is what notices when it
  expires.

Rows **066 through 070**, 2026-08-25. The cancel-flow save offer — Cursor's
*"Before you go… 50% off your next invoice"* — and the two ways it leaks money. Every
Stripe claim below was read from the OpenAPI spec at `2026-07-29.dahlia` or from a
documentation page, never recalled.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 066 | The offer on that page is `flow_data[subscription_cancel][retention]`, and it exists only per session | the Stripe OpenAPI spec (`info.version` → `2026-07-29.dahlia`, matching `docs.stripe.com/changelog` for latest); `docs.stripe.com/customer-management/portal-deep-links.md`; `.../cancellation-page.md` | `POST /v1/billing_portal/sessions` carries `flow_data.subscription_cancel.retention` (`retention_param`, required `["coupon_offer","type"]`, `type` enum `["coupon_offer"]`, `coupon_offer.coupon` required). The portal **configuration**'s `features.subscription_cancel` holds only `cancellation_reason`, `enabled`, `mode`, `proration_behavior` — **no `retention`** — so per-customer targeting exists on the session and nowhere else. The deep-links guide lists all four flow types and never mentions `retention`: it is in the spec and not in the page, which is why the spec was read | 2026-08-25 | **verified locally · unreleased** |
| 067 | A `duration=once` save offer can be taken every cycle, and Stripe cannot stop it | `docs.stripe.com/billing/subscriptions/coupons.md`; the spec's `coupon` schema | Stripe: *"the coupon is considered used after the invoice finalizes and is removed from the subscription's `discounts` array… a subscription may appear to have no discount even though a coupon was applied."* The `coupon` schema has `max_redemptions` — a total across **all** customers, shared with its promotion codes — `times_redeemed`, `redeem_by`, and no per-customer field of any kind. Stripe's own comparison marks *restrict to a specific customer*, *first purchase only* and *minimum spend* ❌ for coupons and ✓ for promotion codes, and `retention.coupon_offer` takes a **coupon**. Eligibility is therefore inexpressible in Stripe and has to be a row you own | 2026-08-25 | **verified locally · unreleased** |
| 068 | Flexible billing mode records a portal cancellation in a different field | `docs.stripe.com/billing/subscriptions/billing-mode/compare.md` → *Cancellations in the Customer Portal* | classic: `cancel_at_period_end: true`, `cancel_at` set to `current_period_end` and **following** it when it moves. Flexible: `cancel_at` set to the maximum `current_period_end` across items, `cancel_at_period_end` **false**, and `cancel_at` does not follow. `billing_mode` cannot be migrated back, so an established account holds both shapes at once and code reading the boolean is wrong for the customers who have paid longest | 2026-08-25 | **verified locally · unreleased** |
| 069 | Both defects are invariants with a mutant each, watched failing one assertion at a time | `node plugins/sheleg-dev/skills/stripe-billing/fixtures/assert-money-invariants.mjs --self-test`; `npm run test:all` | `OK: 14 invariants over 57 assertions — 43 watched failing ONE CALL SITE AT A TIME against 13 mutants; 14 declared unmutated and measured unbreakable; 11 rules, each isolated by a fixture`, and `PASS: all 42 guards provably reject their planted defect`. The first measurement of `retention-offer-is-consumed-once` reported **three assertions broken by no mutant** (`:302`, `:308`, `:311`) — the `retention-eligibility` mutant was gating only the ledger *reads*. Making it remove the whole ledger, the row included, turned all three into evidence and left the first-offer assertion as the declared positive control | 2026-08-25 | **verified locally · unreleased** |
| 070 | The split that made room for it, and every count that moved with it | `python3 test/validate.py` | `stripe-billing/SKILL.md` **4747 → 4683** tokens, **409 → 381** lines, against a 4750 working limit that had three tokens of headroom. Cancellation moved to `references/cancellation-and-retention.md`; three body code blocks with a second home in `references/subscription-lifecycle.md` (get-or-create, the seat update, the refund compare-and-swap) now live only there. `SECURITY.md` was restating **56** payload files (61), **34** markdown (35), **22** non-markdown (26), **25** references (26), **62** tarball files (67), and `SKILL.md`, one per skill` = **6** for seven skills. `package.json`'s npm description still began *"Six integration skills"* and omitted `error-tracking`, which has shipped since v0.9.0. The skill's own description sat at **967 of the 970 house working limit**, so the four new triggers (`cancel subscription`, `retention coupon`, `скидка при отмене`, and the cancel step in the opening sentence) were paid for rather than appended: `963` chars, `0 GAP, 14 PASS` under `audit_skill.py --house` (make-skill 0.23.1) | 2026-08-25 | **verified locally · unreleased** |
| 071 | Both installers refuse to write beside the installed plugin, and the refusal was watched failing first | `node test/installer_test.js` — 11 cases over both channels against throwaway HOMEs | `PASS: installer — 11 case(s)`, `residue: this run left nothing`. Run against the **pre-refusal** installers first: **7 of 11 cases red, exit 1**, each red case showing the seven plain copies landing at exit 0 beside a declared plugin — the shadow this row exists to refuse. The refusal keys on `~/.claude/plugins/installed_plugins.json` (the record of what is installed; the remedy carries the real spec from it, `sheleg-dev@sshlg-skills` included), keeps the `marketplaces/` dir only as a fallback signal, exits 3 with the plugin-channel commands and the family-launcher line, offers `--force` as the explicit override, and reads an absent or corrupt registry as "no plugin" — fail open, never crash. Wired into `npm test` (fourth suite, derived into `CONTRIBUTING.md` and the PR template by `check_gate_commands_agree`) and into `validate.yml` as its own step | 2026-08-29 | **verified locally · unreleased** |
| 072 | No shipped surface hand-counts the skills wrong, and both success paths say how the next version arrives | `python3 test/validate.py`; `grep -c '"description"' .claude-plugin/marketplace.json`; both installers against a fresh HOME | `.claude-plugin/marketplace.json` opened with *"Six integration skills"* while the validator counts **7** and README/SECURITY say seven — the same class as the v0.8.0 release failure and the REQ-070 npm description, a hand-written count beside a computed one. It now says seven and names error tracking. Both installers end their success path with the update line (`npx --yes sshlg-skills@latest update` and the channel's own rerun), asserted in `test/installer_test.js` for both channels, because an install that never says how the next version arrives is how a frozen copy gets mistaken for the current one | 2026-08-29 | **verified locally · unreleased** |

Rows **073 through 076**, 2026-08-30. The 2026-08-29 skill audit (rows DEV-01 through
DEV-05 of its evidence file) — a trigger collision between the two Google skills, a
weaker duplicate of the sign-in contract, three undated external facts, and the social
card the umbrella compares pixels against.

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 073 | A quoted trigger literal has one home, and the guard was watched failing in both directions | `python3 test/validate.py`; two plants against `/tmp` copies; `python3 test/negatives.py` | Before the fix, `google-auth` and `google-signin` shared `"google login"`, `"GIS"`, `"Sign In with Google"` and «вход через Google» — measured by extracting the quoted literals of every `Triggers -` segment and intersecting pairwise (audit DEV-01). The end-user set is stripped from `google-auth`; `check_trigger_literals_have_one_home` now refuses a collision, and both directions were watched: re-planting `"google login", "GIS"` → exit 1 naming both literals; deleting `webhook signature` from `crypto-payments` → exit 1 on the stale `TRIGGERS_SHARED_BY_DESIGN` entry (the one deliberate share — the umbrella's `lib/triggers.js` routes that phrase to `stripe-billing`). CI negative added; `MIN_EXPECTED` 42 → 43; verdict 23 → 24 checks | 2026-08-30 | **verified locally · unreleased** |
| 074 | `google-auth` no longer re-teaches the sign-in verification with a weaker contract | reading both skills side by side (audit DEV-02); `python3 test/validate.py` | The old section 3 taught end-user ID-token verification omitting the `nonce` binding and `email_verified` — the two checks `google-signin` requires above the library call — so the weaker copy was the one a host loading `google-auth` would follow. Cut to the bare `verifyIdToken` / `verify_oauth2_token` call plus an explicit "checks signature, `aud`, `exp`, `iss` — and nothing else" and the pointer to `google-signin` as the one home for the sign-in checklist; the partial `g_csrf_token` bullet in Security Best Practices is now the same pointer. `references/` resolve both ways after the cut | 2026-08-30 | **verified locally · unreleased** |
| 075 | Every external fact this release touched carries the date it was checked and what the source said | `docs.stripe.com/changelog` read 2026-08-30; `support.google.com/google-ads/answer/9888145` and `…/13258081` read 2026-08-30; provider webhook docs | Stripe: `2026-08-26.dahlia` is current, so the skill's `2026-07-29.dahlia` pin was already one release behind an undated claim in a document that says the API moves monthly (DEV-03) — both pin sites now dated. Crypto: the `sign()` block is labeled as Heleket's `md5(base64(json)+apiKey)` alone; Coinbase Commerce HMAC-SHA256, NOWPayments HMAC-SHA512, BTCPay HMAC-SHA256 (DEV-04). Ads: `allow_enhanced_conversions` belongs on the `AW-` config, never `G-` — and Google's current setup docs no longer document the flag at all, which the step now states rather than pretending the flag is the mechanism (DEV-05) | 2026-08-30 | **verified locally · unreleased** |
| 076 | The committed social card is the one the umbrella will generate from the role cell that includes `errors` | `node` against the umbrella's `scripts/og-card.js`; `python3 test/social_preview.py`; pixel scan of the result | The umbrella's `site_test.js` compares `docs/assets/social-preview.png` byte-for-byte against `og.card({eyebrow: role, …})`. Invocation proven first: regenerating with the OLD cell (`integrations: money in, tracking, sign-in, speed`) reproduced the committed PNG **byte-identically**. Then regenerated with the cell the umbrella adopts — `integrations: money in, tracking, errors, sign-in, speed` — 1200×630, 8966 bytes, PNG checks green. Measured while doing it: at the chosen scale 3 the eyebrow paints to x=1198 (right margin **1 px**), because `fitScale` (`og-card.js:216`) measures `textWidth` without the `tracking` that `drawText` adds — nothing truncated, fix belongs upstream (board B-105) | 2026-08-30 | **verified locally · unreleased** |

Rows **077 through 081**, 2026-08-31. The audit's four remaining tails (rows DEV-06
through DEV-08 and DEV-10 of its evidence file) — the last undated vendor facts, an
unresolvable reference-implementation pointer, an unpinned library major, and an eval
suite whose own RESULTS.md said "authored, never executed" — plus a dead `$schema`
address a sibling repository's run surfaced (row 081, shipped as v0.11.2).

| REQ | Requirement | Verified by | Result | Observed at | Status |
|---|---|---|---|---|---|
| 077 | The behavioral evals cover all seven skills and stay schema-valid | `python3 test/evals_validate.py`; `python3 test/evals_validate.py --self-test` | Three scenarios authored for the uncovered skills — `crypto-payments` (s04, crediting under hostile deliveries), `error-tracking` (s05, scrubbing layers and release parity), `frontend-performance` (s06, vitals moved and proven) — matching the existing three's shape. `OK: 14 trigger cases and 6 scenarios validate`; the planted invalid trigger class still caught | 2026-08-31 | **verified locally · unreleased** |
| 078 | Every eval has a dated executed run, with the method stated | `test/evals/RESULTS.md`, rows dated 2026-08-31 | 84 trigger probes (14 queries × 3 fresh subagent sessions × 2 models via the Agent tool: haiku, sonnet) and all 24 scenario lines scored against fresh sonnet implementation designs. Haiku: train 23/24, validation 15/18. Sonnet: train 23/24, validation 16/18; scenario lines 23/24 (s01 lacks a refund-path test in its design). Two findings recorded rather than tuned away: q13 ("Explain what LCP means") false-triggers `frontend-performance` in 5 of 6 runs across both models, and one sonnet run routed q02 to `task-pipeline` — coexistence changes routing, as the README warns. The Method section states the limits: harness probes and scored designs, not interactive user sessions | 2026-08-31 | **verified locally · unreleased** |
| 079 | `ad-tracking`'s remaining external facts carry their dates, and were re-verified rather than stamped | `support.google.com/google-ads/answer/13258081` read 2026-08-31; cookie mechanics cross-checked against conversion-linker documentation; `python3 test/validate.py` (body budget) | The console step said `Tools → Conversions → …`, the pre-redesign path — corrected to **Goals → Conversions → Settings → Enhanced conversions** with its date, so DEV-06 closed with a fix rather than a date on a stale claim. `_gcl_aw` was true but incomplete: now dated with the ~90-day default life and the Safari ITP caveat (JS-set cookies capped at 7 days, 24 hours after a link-decorated navigation — which a gclid landing is). Body ~4726 tokens of the 4750 house limit | 2026-08-31 | **verified locally · unreleased** |
| 080 | Every address a skill hands the reader resolves, and the library floor is stated where the examples need it | `grep -rn 0xDEV plugins/` (SKILL.md hit gone); npm registry + `google-auth-library-nodejs` CHANGELOG read 2026-08-31 | `google-signin/SKILL.md` no longer points at the private Prowl repo; the shipped `references/full-guide.md` skeleton is named as the reference implementation (DEV-07 / B-102). `google-auth`'s install block now states that the `client.fetch()` examples require **≥ 10.1.0** — the fetch-compatible API landed in 10.1.0 (2025-06-12, PR #1939), `client.request()` is the 9.x form and survives in 11.x, latest 11.0.2 (DEV-08 / B-101) | 2026-08-31 | **verified locally · unreleased** |
| 081 | Both manifests declare a `$schema` address that resolves, and each names its own contract | `curl -sL -o /dev/null -w '%{http_code}'` against all three schemastore URLs, 2026-08-31 | The declared `claude-code-plugin.json` redirects to a **404** (found by agent-stack's wave-3 run, re-measured here before changing anything); `claude-code-plugin-manifest.json` and `claude-code-marketplace.json` return **200**. `plugin.json` now declares the manifest schema and `marketplace.json` the marketplace schema — the latter had been pointing at the plugin schema even before the address died. Nothing fetches the URL at validate time, which is why every gate stayed green over a dead address | 2026-08-31 | **verified locally · unreleased** |
| 082 | The `$schema` a manifest declares is read at the document ROOT, and a guard refuses the inert position that shipped | `python3 test/validate.py` (check 25); `python3 test/check_schemas.py`; four planted defects via `python3 test/negatives.py` | Row 081 fixed the schema NAME and left the declaration inside `plugins[0]`, where nothing reads it: `json.load(open('.claude-plugin/marketplace.json')).get('$schema')` returned **None** — the marketplace had no effective declaration at all, and the release that closed the defect read exactly like the release that closed it. Root keys before: `['name', 'owner', 'description', 'plugins']`; after: `['$schema', 'name', 'owner', 'description', 'plugins']`, nested copy removed. Both documents now fetch and validate: marketplace → 200 `'Claude Code Plugin Marketplace'`, manifest → 200 `'Claude Code Plugin Manifest'`, `OK: 2 declared schema(s) resolve and validate what declares them`. **Measured while doing it, and it is why the guard pins rather than validates:** the served marketplace schema lists `$schema` among the permitted properties of a plugins[] entry, so the inert declaration was schema-LEGAL and no conformance run could ever have rejected it; and this repository's marketplace checked against the *manifest* schema raises **0** errors (that schema requires only `name`, and neither root sets `additionalProperties: false`), while the manifest against the *marketplace* schema raises **2** ('owner', 'plugins' required) — the wrong schema is silent in the direction that mattered here. Guard shape adopted from `telegram-dev`'s check 14 and `test/check_schemas.py` (its 0263b89, 2026-08-31), whose family-wide sweep found this. `test/validate.py`'s verdict block is now under `if __name__ == '__main__'` so the address map has one home both halves import. Four plants watched failing by name, each the SOLE failure on the copy (`FAIL: 1 problem(s)`) — the first sweep ran while the tree was still red on the unwritten CHANGELOG entry, which makes every plant pass vacuously, so it was re-run after `python3 test/validate.py` reached exit 0; row 064's lesson, re-paid and re-caught. `MIN_EXPECTED` 43 → 47, the value taken from `python3 test/negatives.py --list` rather than typed; verdict 24 → 25 checks. `npm run test:schemas` is the online half's entry point | 2026-08-31 | **verified locally · unreleased** |



## What these checks do not cover

Named rather than left to be inferred, because a ledger that lists only its successes
reads as coverage it does not have.

- **The retention flow has not been walked against a live Stripe sandbox.** Rows 066–068
  are read from the OpenAPI spec and the documentation, which is stronger than
  recollection and weaker than a run. Two things neither source states: the order in
  which `customer.discount.created` and `customer.subscription.updated` arrive when the
  offer is redeemed, and whether redeeming abandons the cancellation entirely (no
  `cancel_at`, no `cancel_at_period_end`). `references/cancellation-and-retention.md`
  marks both as unverified and carries the `stripe listen` commands that answer them, so
  the gap is in the reader's hands rather than hidden.
- **Whether the integration advice is correct against the live vendors.** These seven
  skills describe Stripe, Heleket/BTCPay, Google Sign-In, Workload Identity, ad networks
  and web performance. Every row above measures the *artifact*: valid, linked, budgeted,
  released. Nothing here re-checks a vendor's current API against the page describing
  it, and vendor drift is this repository's largest untested exposure.
- **`--force` and the bad-argument path.** CI exercises both against a fake HOME; REQ-006
  and REQ-007 cover the fresh and rerun-skip paths locally and stop there.
- **The negatives, one by one, on the shipped tree.** REQ-002 reads their step
  conclusions from CI run `32293489020`, which ran the 28 that existed at that tag. The
  suite is 43 as of v0.11.0 (the trigger-collision plant is the newest); every addition
  since has been run locally as processes (`python3 test/negatives.py`, 43/43 refused)
  and by CI on pull requests, but no post-v0.7.0 tagged run's step conclusions have been
  read back into a REQ row — the same gap, honestly aged rather than hidden.

---

## HC-4 host compatibility handoff — 2026-10-09

Status: **NOT_RELEASED**. Candidate version `0.13.2` on
`codex/host-compat-20261009`, based on `3c16c9c`. This is a bounded documentation
and skill-instruction change; no host configuration was modified.

### Objective and completed work

Error-tracking now selects CLI, SDK and MCP setup by actual client capabilities; non-Claude host names no longer imply absent MCP, slash commands or a shell. The Claude MCP command is explicitly host-specific. A skills-only installation does not register plugin commands, MCP servers or hooks.
Version manifests, changelog, README, skill card and the
verification ledger above describe the same candidate.

Shared task and contract context:
[HC plan](https://github.com/ssheleg/sshlg-skills/blob/6415e3e/docs/evidence/host-compat/README.md),
[primary-source research](https://github.com/ssheleg/sshlg-skills/blob/46f983f/docs/evidence/host-compat/research/README.md).
The research distinguishes installer destinations from native host acceptance.

### Checks actually run

`npm test` exited 0: structural validation (28 checks, 7 skills), moneygate (65 fixtures), money fixtures (16 checks), installer (11 cases) and audit regressions.
`git diff --check` passed. The first structural run correctly rejected stale
version receipts; the receipts were updated before the passing complete run.
No new behavioral test was added for these reversible prose changes.
Client/model/provider execution is **NOT_RUN**: local checks do not establish
native loading or runtime acceptance. Umbrella routing checks belong to the
integrating hub change and were not run from this owner repository.

### Open work and exact next task

The integrating reviewer should inspect the bounded skill diff and this
candidate's check receipt, then follow `CONTRIBUTING.md` for review, merge and
release. No tag, npm publication, installed-skill update or umbrella pin change
is part of this branch. Parent hub integration must reference the reviewed owner
commit and keep release/installation acceptance separate from these local checks.

---

## HC-4 release receipt — 2026-10-10

This receipt supersedes the candidate-only status above. PR #21 merged after
required checks passed; the merge tree equals the independently reviewed tree.
Tag `v0.13.2` and `origin/main` resolved to the source commit below at release.
The release workflow passed validation, strict Claude plugin conformance,
installer smoke and npm publication; no manual full-CI dispatch was used.

Readback fetched the exact registry version and tarball without executing it,
checked registry SHA512/SHA1, and compared every published file byte-for-byte
with `git show <gitHead>:<path>`. The canonical manifest is SHA256 over UTF-8
compact JSON (sorted keys) of path-sorted `{path, sha256, bytes}` file rows.
Native skill loading remains separate from this artifact check.

```json
{
  "as_of": "2026-10-09T22:05:15.608281+00:00",
  "package": "@ssheleg/sheleg-dev",
  "version": "0.13.2",
  "gitHead": "d15b0603105753a3d26737d77fc955c9b29bf7d0",
  "registry": "https://registry.npmjs.org/%40ssheleg%2Fsheleg-dev/0.13.2",
  "tarball": "https://registry.npmjs.org/@ssheleg/sheleg-dev/-/sheleg-dev-0.13.2.tgz",
  "integrity": "sha512-+87E74SUGdqglc8G+wleDIlg//1zPBdj67xXM2zNxv1rSZgTRC//O/8NrOLBZ5sflFAYrpDxhmVqlwk7pYZUnw==",
  "tarball_sha256": "4af434b687095c649c25a9b7e3bda0274d4514d1db0dc3c435b3b7dfd10efd5f",
  "all_published_files_equal_release_source": true,
  "published_files": 67,
  "canonical_manifest_sha256": "a597abb1fa6f14c44c1aa2dee8bf29acf1877b6085492dafcb4e2fbf833fd12b",
  "release_run": "37996862249",
  "runtime_acceptance": "NOT_RUN",
  "release_workflow_conclusion": "success"
}
```

Public release: https://github.com/ssheleg/sheleg-dev/releases/tag/v0.13.2
Workflow: https://github.com/ssheleg/sheleg-dev/actions/runs/37996862249

Next task belongs to the hub integrator: update the family version/submodule
pin, refresh authorized installations, and retain separate native acceptance
status. No owner payload work remains for HC-4. This follow-up changes only
the evidence ledger and requires no additional package release.

---

## REQ-6 release receipt — 2026-10-10

This receipt closes the `v0.13.3` shipped-state block above. PR #23 merged after its
required checks passed (squash `59e64dc79ecf9d0c0bb9d501312ad5aaaa64cb79`, tip subject carries `(#23)`). Tag
`v0.13.3` is annotated (`git cat-file -t v0.13.3` → `tag`) and dereferences to that
commit. Release run 38075408303 concluded `success` — validate, house audit, release and
publish all ran — and its new step printed `v0.13.3 is annotated`: the pass case of the
REQ-6 gate observed on a real tag, beside the planted lightweight refusal above.

Readback fetched the exact registry version and tarball without executing it, checked
registry SHA512/SHA1, and compared every published file byte-for-byte with
`git show <gitHead>:<path>` (same canonical manifest as the HC-4 receipt).

```json
{
  "as_of": "2026-10-10T18:34:56.149883+00:00",
  "package": "@ssheleg/sheleg-dev",
  "version": "0.13.3",
  "gitHead": "59e64dc79ecf9d0c0bb9d501312ad5aaaa64cb79",
  "registry": "https://registry.npmjs.org/@ssheleg%2Fsheleg-dev/0.13.3",
  "tarball": "https://registry.npmjs.org/@ssheleg/sheleg-dev/-/sheleg-dev-0.13.3.tgz",
  "integrity": "sha512-AnNDTKQGmEE4Gn55jPlqidz1Df/BH3M1iJVW4nZHsnHioZ/F69kMCqE+mBIthhiNgt8ITAO/+sqEYAjvwNuf8w==",
  "shasum": "20c0a687f5adbe10c6e66b852c49b49c1b9e3351",
  "tarball_sha256": "92fd3bc93a5c217269a844030e31f5868081811a81138102f5b6226988e5fb4d",
  "all_published_files_equal_release_source": true,
  "published_files": 67,
  "canonical_manifest_sha256": "fabd96938e3f99b10d66b4434c42be2077dd3c64b7fa6b0ee037c73787006e84",
  "provenance": true,
  "release_run": "38075408303",
  "release_workflow_conclusion": "success",
  "runtime_acceptance": "NOT_RUN"
}
```

Public release: https://github.com/ssheleg/sheleg-dev/releases/tag/v0.13.3
Workflow: https://github.com/ssheleg/sheleg-dev/actions/runs/38075408303

# Development Log

## 2026-12-30

- Update minimatch to resolve production audit findings (#70)

## 2026-12-29

- Fix audited Vite and unzipper dependencies (#68)

## 2026-12-28

- Update minimatch to resolve production audit advisories (#62)

## 2026-11-11

- Record current-record migrations and hosting discovery
- Merge pending esiid-search source work into current main

## 2026-11-10

- Enforce quota before address suggestions and coalesce typing (#45)

## 2026-11-10

- Update trusted staging smoke for metered address suggestions (#55)

## 2026-11-01

- Resolve dependency security advisories (#48)

## 2026-10-06

- Fix newly disclosed dependency vulnerabilities (#44)

## 2026-09-30

- Serve unfiltered search counts from maintained dataset statistics (#41)

## 2026-09-30

- Fix brace-expansion security audit (#40)

## 2026-09-28

- Optimize city queries and add database workload and backup monitoring (#38)

## 2026-09-15

- Rate limit password setup mutations (#33)

## 2026-09-15

- Rate limit API key revocations (#32)

## 2026-09-15

- Rate limit team search sharing (#31)

## 2026-09-15

- Rate limit export preference updates (#30)

## 2026-09-15

- Rate limit saved list mutations (#29)

## 2026-09-06

- Fix security boundaries and simplify metered workflows (#28)

## 2026-09-06

- Update qs to patched 6.16.0 (#27)

## 2026-08-28

- Harden staged production releases (#18)

## 2026-08-28

- Bump typescript from 6.0.3 to 7.0.2 (#6)

## 2026-08-28

- Bump @types/node from 25.9.5 to 26.2.0 (#7)

## 2026-08-28

- Bound paid plan usage limits (#14)

## 2026-08-28

- Strengthen pull request CI gates (#17)

## 2026-08-28

- Add SaaS legal and consent safeguards

## 2026-08-28

- Add auditable SMS OTP consent flow

## 2026-08-28

- Isolate staging users on shared data

## 2026-08-28

- Monitor authentication delivery failures

## 2026-08-28

- Restore compatible device login flow

## 2026-08-27

- Simplify importer utilities (#15)

## 2026-08-27

- Run security review daily (#13)

## 2026-08-27

- Document gated Codex auto-patch flow (#12)

## 2026-08-27

- Bump actions/checkout from 4.4.0 to 7.0.1 (#5)

## 2026-08-27

- Add production monitoring and hourly security reviews (#9)

## 2026-08-27

- Switch Codex reviews to subscription-backed cloud (#8)

## 2026-08-26

- Harden production and add guarded AI issue fixes (#3)

## 2026-07-25

- Reposition landing page and simplify pricing

## 2026-06-27

- Update hot address search in-mem caching: removed address file and kept only token index

## 2026-06-26

- Add lambda functions for ercot import, postgres upsert, and s3 historical upsert

## 2026-06-26

- Update tab caching, search queries

## 2026-06-19

- Make daily SQLite refresh current-only
- Guard daily refresh from artifact publish
- Recover stale post-daily refresh locks
- Keep daily refresh off heavy SQLite cleanup

## 2026-06-19

- Show new device verification prompt

## 2026-06-19

- Harden S3 SQLite artifact publishing
- Slim current record replica artifacts
- Finalize S3 ERCOT import pipeline

## 2026-06-18

- Move ERCOT artifacts to S3-only flow
- Harden ERCOT v2 production flow
- Remove stale GCS deployment notes
- Fix ERCOT daily function health path
- Allow web startup without S3 artifacts
- Keep health endpoint responsive during address startup
- Make web health independent of address startup
- Defer address memory warmup until after listen
- Avoid blocking web startup on warmups
- Add production user testing runbook
- Guard SQLite search fallback

## 2026-06-09

- Deploy

## 2026-06-09

- Fix fanout again

## 2026-06-09

- Fix fanout import

## 2026-06-08

- Update var ref

## 2026-06-08

- Fix subscription boundary bug for users

## 2026-06-06

- Update error messages and logs

## 2026-06-05

- Update subscription details
- package.json updates yay

## 2026-06-04

- Redesign UI

## 2026-05-27

- Update billing page details + stripe subs
- Update pricing, adjust frontend, add more rigorous deployment process
- Degrade gracefully when address artifact is missing
- Update sub

## 2026-05-26

- Rebase on main + add new subscriptions, team based steats, and improved phone device auth
- Add expiration directly into phone auth code for quick verification on frontend

## 2026-05-24

- Reduce search roundtrip with a generous limit assumption:

## 2026-05-24

- Update direct esi id search path, store full current records in mem with bit references to mapped premises, meter, status and tdu vals

## 2026-05-22

- Update de-energized status from green to orange

## 2026-05-22

- Add range search + additional login links

## 2026-05-22

- Add provider login map + button

## 2026-05-22

- Fix map bugs add arrow key + enter on address hot search dropdown

## 2026-05-22

- Add event trigger for sqlite refresh post daily import job

## 2026-05-22

- Add full binary address->token->index pairing load into memory + hot search

## 2026-05-21

- Review staging PRs before main

## 2026-05-21

- Add automated dev PR review

## 2026-05-15 to 2026-05-21

This week focused on making ESI/address lookup faster, more reliable, and easier to operate in production.

### Search performance

- Added a deploy-time binary token index for address candidate matching.
- Moved the hot address suggestion path onto the in-memory token index so typeahead can avoid expensive database scans.
- Added startup warmup logic so the address index and database paths are ready before users hit the search flow.
- Improved search-button behavior so exact ESIID retrieval can bypass slower comparison work when an ESIID is available.
- Kept fuzzy address search separate from the token index path so fuzzy matching can still use ranking-oriented search.

### Address reliability

- Added regression coverage for address edge cases discovered during testing, including directional streets, aliases, padded house numbers, and partial address inputs.
- Improved handling for address suggestions so selecting a recommended address can populate the ESIID field for faster follow-up searches.
- Added logic to avoid stale suggestion-filled ESIIDs affecting later manual address edits.
- Added diagnostics around zero-result address searches to make production misses easier to investigate.

### Production readiness

- Added database and address-index artifact integrity checks for deployment validation.
- Improved database warmup behavior for production startup.
- Adjusted artifact loading and deployment behavior so large generated search assets can live outside git.
- Continued tuning Railway deployment behavior around startup, health checks, and persistent data.

### Product and UI

- Updated search methods and search page layout.
- Improved dropdown behavior, including click-off handling.
- Refined homepage and legal-page presentation for production launch.
- Updated README and public project materials.

### Public build log

- Added the workflow that can publish sanitized private development updates into this public devlog.

### Source commits summarized

- `2026-05-21` `901f394` Add public devlog publishing workflow
- `2026-05-21` `4b01932` Add tokenization binary file, hot searching, and warmup logic
- `2026-05-20` `505beb6` Add db warmup
- `2026-05-20` `0b77248` Add additional logic for capturing edge cases
- `2026-05-20` `b32d5e2` Fix address search and add FTS bm25 ranking
- `2026-05-20` `5cb7fc9` Update layouts
- `2026-05-20` `9f56d19` Update search methods
- `2026-05-20` `13de69f` Enable click-off of dropdowns in search
- `2026-05-20` `7140f90` Updates to ignore files, switch to non restore on start
- `2026-05-19` `0221e7f` Update readme
- `2026-05-19` `495582e` Build new
- `2026-05-15` `08a7df3` Adjust legal page, fix home page for production launch
- `2026-05-15` `ac9f304` Update search, adjust daily load scripts, add staging env in blob storage

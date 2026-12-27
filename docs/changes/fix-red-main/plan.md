# Plan: Make the CI workflow on main green again

Author: Claude (for Etienne van Delden). Status: accepted (2026-12-27). Type: chore. Delivery: autonomous. Codex: no.

## Problem

The CI workflow on `main` is red. Its newest run (run 45596482121, 2026-11-25, commit `4a46284`) fails in the `scan_ruby` job. The step `bin/brakeman --no-pager` exits with code 5 and prints `Brakeman 8.0.6 is not the latest version 8.1.1`. The `lint` and `scan_js` jobs pass.

`bin/brakeman` always adds `--ensure-latest`. With that flag, Brakeman fails when the locked version is older than the newest release. `Gemfile.lock` locks `brakeman (8.0.6)`. Brakeman 8.1.0 (2026-09-30) and 8.1.1 (2026-11-20) are out.

The newest Brakeman finds a second problem. Brakeman 8.1.1 run against this app reports one high-confidence `EOLRails` warning, "Support for Rails 8.0.5.1 ended on 2026-11-07", and exits 3. A dry run with Rails 8.0.5.2, the newest 8.0 patch, gives the same warning. A dry run with Rails 8.1.4.1 gives 0 warnings. So `scan_ruby` turns green only with Brakeman 8.1.1 and Rails 8.1 together.

A local run on Ruby 3.4.13 reproduces the CI failure: `bin/brakeman --no-pager -q` exits 5 with the same message. Locally, `bin/importmap audit` exits 0, `bin/rubocop` reports no offenses, and `bundle exec rspec` passes (2 examples, 0 failures, 1 pending).

The gem advisory check is red too. CI does not run it, but playbook §4 and §7a ask for it before a push. On 2026-12-19, `bundler-audit check` reports advisories against these locked gems: the Rails 8.0.5.1 components (actionmailbox, actionpack, actionview, activestorage, activesupport), puma 8.0.2, rack 3.2.7, nokogiri 1.19.4, loofah 2.25.2, crass 1.0.7, rails-html-sanitizer 1.7.1, sqlite3 2.9.6, websocket-driver 0.8.2 and websocket-extensions 0.1.5. Two are critical (activestorage and websocket-driver) and several are high. On 2026-12-24, a new advisory pair against rdoc 8.0.0 (two medium, fixed in 8.2.0) shows up too. rdoc is an indirect dependency through irb.

One Dependabot pull request is open and conflicts with `main`: #12 "Bump importmap-rails from 2.1.0 to 2.2.0" (opened 2025-07-23). It predates the 2025-07-29 change that pointed `.github/dependabot.yml` at `mix`, so it is the only Dependabot bump of this repository. Its lockfile diff is stale and also moves bigdecimal, erb, io-console and nokogiri from an old base.

## Proposed outcome

The security scan in CI runs the newest Brakeman on a supported Rails, finds no warnings and exits 0. All three CI jobs (`scan_ruby`, `scan_js`, `lint`) pass on the pull request. The gem advisory check reports no vulnerabilities. The app still boots and its specs pass. The branch also carries the open Dependabot bump, so Etienne can close PR #12 after the merge. The same commits then turn `main` green once Etienne merges; agents never merge, so this change does not verify the post-merge run on `main`.

## Affected users and systems

- The GitHub Actions CI workflow `.github/workflows/ci.yml`, job `scan_ruby`.
- `Gemfile` (the Rails constraint) and `Gemfile.lock`.
- The running application. Rails, puma, rack, nokogiri and sqlite3 are runtime gems. The app is small: one health check route (`/up`) and two models with specs. `config/application.rb` does not load Active Storage, Action Cable, Action Mailer, Action Mailbox, Action Text or the test_unit railtie. So websocket-driver, websocket-extensions and the unloaded frameworks change only in the lockfile and never load at runtime.
- The Rails config files that `bin/rails app:update` touches for 8.1.
- importmap-rails, which serves `config/importmap.rb` through `javascript_importmap_tags` in `app/views/layouts/application.html.erb` and runs `bin/importmap audit` in the `scan_js` job.
- Dependabot pull request #12, which this branch replaces. Etienne closes it himself.
- The shared lefthook pre-push hook. Its Brakeman and Bundler Audit commands use the glob `Gemfile`, and this branch changes `Gemfile`, so both run on push. They pass once the branch holds Rails 8.1 and the security updates.

## Constraints

- Fix the cause in the code or the dependencies. Never skip a test, disable a linter cop, ignore a Brakeman warning or an advisory, or weaken the workflow. Keep `--ensure-latest` in `bin/brakeman`.
- Update one named gem at a time with `bundle lock --update <gem> --conservative`, then install with `bi`. Never run a full `bundle update`.
- Each advisory gem stays within its locked major version. Etienne treats a 0.x minor bump, such as websocket-driver 0.8 → 0.9 or websocket-extensions 0.1 → 0.3, as non-major.
- A real major bump, a new gem or a removed gem needs Etienne's approval (rule 11). The Rails 8.1 move adds `action_text-trix` and removes `benchmark` from the lockfile; Etienne approved it on 2026-12-19 (see Decisions).
- `BUNDLED WITH` stays 2.6.9, the `PLATFORMS` list stays as it is, and the `rubocop-eirvandelden` git revision stays as locked.
- Run Bundler from the worktree, where `.ruby-version` selects Ruby 3.4.13 and Bundler 2.6.9. A dry run from a folder without `.ruby-version` picked Bundler 4.1.1, rewrote `BUNDLED WITH` and added `mini_portile2` and ruby-platform entries.
- The Rails upgrade follows the `rails-upgrade` skill: green baseline first, the 8.0 → 8.1 config diff, `bin/rails app:update` reviewed hunk by hunk.
- No deploy or workflow file changes (rule 13). If `app:update` proposes one, revert it.
- Approved permissions: the advisory updates within their majors, and the Rails 8.1.4.1 move with `gem "rails", "~> 8.1"`, `action_text-trix` added and `benchmark` removed (Etienne, 2026-12-19). Folding every open Dependabot bump into this branch (Etienne, 2026-12-23).
- Agents never close, merge or comment on a Dependabot pull request (rule 6). Etienne closes the replaced ones himself. So no commit message, `deliver.md` or pull request body uses a GitHub closing keyword (close, fix, resolve, in any form) before a replaced pull request number; they write "Replaces Dependabot PR #12".

## In scope

- Move Rails from 8.0.5.1 to 8.1.4.1: change `gem "rails", "~> 8.0.2"` to `gem "rails", "~> 8.1"` (major.minor, as the `dependencies` skill says). This also moves every Rails component to 8.1.4.1, adds `action_text-trix` 2.1.21 (a new Action Text dependency) and removes `benchmark` 0.5.0 (no longer required by Rails; no app code uses it). It also takes loofah 2.25.3, rails-html-sanitizer 1.7.2 and nokogiri 1.19.7, which Rails 8.1 requires.
- Apply `bin/rails app:update` for 8.1, under the per-file rules in step 7. Keep `config.load_defaults 8.0`; keep the generated `config/initializers/new_framework_defaults_8_1.rb` with every line commented out.
- Take the remaining security updates. A dry run on 2026-12-19 resolved: puma 8.0.2 → 8.2.0, rack 3.2.7 → 3.2.9, crass 1.0.7 → 1.0.10, sqlite3 2.9.6 → 2.10.2 (all eight platform entries), websocket-driver 0.8.2 → 0.9.2, websocket-extensions 0.1.5 → 0.3.0. A dry run on 2026-12-24 adds rdoc 8.0.0 → 8.2.0 for the new rdoc advisories.
- Fold in every open Dependabot bump, as Dependabot would apply it today: `bundle lock --update <gem> --conservative`, then `bi`. On 2026-12-24 that is one pull request. A dry run resolves importmap-rails 2.1.0 → 2.2.3 and moves nothing else.
- Replaced Dependabot pull requests:
  - #12 "Bump importmap-rails from 2.1.0 to 2.2.0".
- Move Brakeman from 8.0.6 to the newest release (8.1.1 at planning time), as the last commit.
- If an update breaks a spec, the boot, a linter or the scan, fix the code, not the check.

## Out of scope

- Any workflow other than CI: Dependabot Updates, Ruby EOL Check and others, even when red. The open Dependabot bumps themselves are in scope (Decisions, 2026-12-23).
- Closing, merging or commenting on PR #12 or any other Dependabot pull request. Etienne closes the replaced ones.
- A Dependabot pull request that is not a dependency bump. None is open on 2026-12-24.
- The stale extra moves in PR #12's lockfile diff (bigdecimal, erb, io-console, nokogiri). They come from its 2025 base, not from the bump.
- `.github/workflows/ci.yml` itself, including the Node.js 20 deprecation warning for `actions/checkout@v4`, and adding a Bundler Audit step to CI.
- `bin/brakeman` and its `--ensure-latest` flag.
- Flipping `config.load_defaults` to 8.1. Follow-up change: `rails-8-1-defaults`.
- `config/environments/production.rb` (rule 13). The 8.1 template would comment out `assume_ssl` and `force_ssl`, because `app:update` does not know this app has no Kamal; every hunk there is reverted.
- The `bin/ci` and `config/ci.rb` that `app:update` adds. They define a second local CI without a spec step, because the test_unit railtie is not loaded. They are deleted.
- A `bundler-audit` gem in the Gemfile or a `bin/bundler-audit` binstub. Both need a new gem; the check runs through the globally installed `bundler-audit`.
- `.github/dependabot.yml`. It names the `mix` ecosystem, not `bundler`, so Dependabot never proposes gem updates. Follow-up change: `dependabot-watch-bundler`.
- The Gemfile source (`rubygems.org` instead of the personal `gem.coop`).
- Any gem update that no advisory, no Brakeman release, no Rails 8.1 requirement and no open Dependabot pull request asks for.

## Acceptance criteria

- The security scan passes: on the branch, `bin/brakeman --no-pager` prints no "not the latest version" line, reports no warnings (no `EOLRails` either) and exits 0.
- The gem advisory check passes: `bundler-audit check --update` prints "No vulnerabilities found" and exits 0.
- Only the named gems moved: `git diff origin/main -- Gemfile.lock` changes only the gems under In scope (or newer releases within the same series, if one ships before the work). It adds only `action_text-trix`, removes only `benchmark`, and keeps `BUNDLED WITH 2.6.9` and the `PLATFORMS` list.
- Every replaced Dependabot bump is on the branch: `Gemfile.lock` locks importmap-rails at 2.2.0 or newer within major 2, and `deliver.md` and the pull request body list PR #12 as replaced.
- The app still starts on Rails 8.1: in development, `bin/rails server` boots and `GET /up` answers 200.
- Nothing else broke: `bin/rubocop` reports no offenses, `bin/importmap audit` finds no vulnerable packages and `bundle exec rspec` has 0 failures.
- CI is green: the CI run on the pull request shows `scan_ruby`, `scan_js` and `lint` as successful.

## Decisions

- This is a chore: make the CI workflow on main green again. Change type chore, slug and branch fix-red-main — settled with the coordinator in the campaign brainstorm.
- Scope is the CI workflow only; Dependabot Updates, Ruby EOL Check and other non-CI workflow failures stay out of scope, even when red — keeps the change to one concern. Widened on 2026-12-23 for the open Dependabot bumps (below).
- Delivery is autonomous, Codex no: a fresh Claude critic reads the plan — settled in the campaign brainstorm.
- Find the cause from the newest failed CI run on main and from a local run of the same checks; fix it in the code or the dependencies, never by skipping a test, disabling a cop or weakening the workflow — a green CI must mean the checks pass.
- Adding, removing or major-upgrading a dependency needs Etienne's approval — playbook rule 11.
- Etienne scoped the Bundler Audit advisories into this change: after the Brakeman bump, the advisory check must report no vulnerabilities too — agreed with Etienne through the coordinator on 2026-12-19, after the first draft flagged them; no reason given.
- Update each flagged gem to a safe version within its locked major, conservatively (`bundle lock --update <gem> --conservative`, then `bi`) — Etienne's instruction; keeps each step small and the lockfile reviewable.
- 0.x minor bumps such as websocket-driver 0.8 → 0.9 and websocket-extensions 0.1 → 0.3 count as non-major — Etienne's decision; no reason given.
- A fix that needs a real major bump, a new gem or a removed gem goes to Etienne as a decision — keeps rule 11 in force.
- The `dependabot-watch-bundler` follow-up stays out of scope — Etienne's decision; no reason given.
- Etienne approves option A: move to Rails 8.1.4.1 in this change, Gemfile `~> 8.1`, with `action_text-trix` added and `benchmark` removed — agreed with Etienne through the coordinator on 2026-12-19; Brakeman 8.1.1 flags Rails 8.0 as end of life even at 8.0.5.2, and neither half passes CI alone. The rejected option B split the Rails upgrade into its own stacked plan.
- Etienne widens the scope: fold every open Dependabot bump of this repository into this branch and list each replaced pull request by number and title — agreed with Etienne through the coordinator on 2026-12-23 ("bump dependencies to get them mergable"); one pull request and one CI run per repository instead of one fix per Dependabot pull request.
- Apply each bump as Dependabot would, `bundle lock --update <gem> --conservative` then `bi`, in small commits with one logical change each; a major bump still goes to Etienne as `Decision needed:`; a Dependabot pull request that is not a dependency bump stays out of scope — Etienne's decision of 2026-12-23.
- Etienne closes the replaced Dependabot pull requests himself; agents never close or comment on them — Etienne's decision of 2026-12-23.

## Open questions

None.

## Design

### Domain terms

Not affected: no domain object changes. The repository has no glossary.

### Diagrams

Not affected: no object, table or flow changes.

### Signatures

Not affected: no Ruby method changes. Config files from `app:update` may change.

### Complexity

Not affected: no request path changes.

### Invariants

Not affected: no model or data rule changes.

### Rails upgrade report (rails-upgrade steps 0 to 5)

- Environment: Rails 8.0.5.1 → 8.1.4.1 (newest 8.1 patch on 2026-12-19). Ruby 3.4.13, compatible (8.1 needs 3.2+). `config.load_defaults 8.0`, no `new_framework_defaults_*.rb` from an earlier upgrade. Test baseline: 2 examples, 0 failures, 1 pending. One hop; no dual boot.
- Active Storage / libvips gate: not applicable. `config/application.rb` does not load Active Storage.
- Config diff (railsdiff `v8.0.5.1...v8.1.4.1`, new-app template): `.github/dependabot.yml`, `.github/workflows/ci.yml`, `.gitignore`, `Dockerfile`, `Gemfile`, `app/controllers/application_controller.rb`, `app/views/layouts/application.html.erb`, `bin/docker-entrypoint`, `bin/rubocop`, `bin/setup`, `config/application.rb`, `config/database.yml`, `config/environments/development.rb`, `config/environments/production.rb`, `config/initializers/content_security_policy.rb`, `config/puma.rb`, `config/storage.yml` and the five `public/*.html` pages change; `bin/bundler-audit`, `bin/ci`, `config/bundler-audit.yml` and `config/ci.rb` are new. `app:update` touches only the files this app has, under the step 7 rules.
- Code detection (8.0 → 8.1 patterns in `references/detection-patterns.md`): no match in `app/`, `lib/`, `config/`, `spec/` or `Gemfile` for order-dependent finders, path-relative redirects, SuckerPunch, the built-in Sidekiq adapter, Azure storage, `mb_chars` or `variant_processor`. The finder-order and redirect changes only apply under `load_defaults 8.1`, which stays out of scope.
- Must fix before the bump: nothing. Must fix after the bump: nothing known; the specs and the boot check confirm it.
- Gem updates: `action_text-trix` added and `benchmark` removed by Rails 8.1 itself; loofah, rails-html-sanitizer and nokogiri move as Rails 8.1 requires. rspec-rails 8.0.0, factory_bot_rails 6.4.4, importmap-rails, turbo-rails, stimulus-rails, propshaft and jbuilder resolve against 8.1.4.1 without a change.
- Approach: direct upgrade. Etienne approved the Rails 8.1 move (see Decisions); his "accepted" on this plan is the approval the skill's step 6 requires.

### Alternatives

1. Chosen (option A, approved by Etienne): Rails 8.1.4.1, then the remaining advisory gems with `bundle lock --update <gem> --conservative`, then Brakeman as the last commit. It fixes all three causes and keeps every check strict.
2. Rejected: stay on Rails 8.0.5.2 and ignore the `EOLRails` warning in `config/brakeman.ignore`. It hides a real finding, which the decisions forbid.
3. Rejected: remove `--ensure-latest` from `bin/brakeman`, or ignore advisories in `config/bundler-audit.yml`. Both weaken a check.
4. Rejected: rebase Dependabot PR #12 and merge it on its own. It needs its own CI run and review, and its stale lockfile diff moves gems this plan does not name.
5. Rejected: pin each gem to its exact first safe version (for example puma 8.0.4 instead of 8.2.0) with `--strict`. Etienne named the conservative update command, and the newest release in the major also carries later fixes.

## Design decisions

- The design gate's architect pass was skipped: a dependency-only change has no object design to compare. The alternatives above stand in for it.
- The change updates dependencies and config, so it has no tests of its own (configuration has no tests). The checks in `## Proof`, the existing specs and a boot check prove it.
- `config.load_defaults` stays 8.0. Flipping the 8.1 defaults is a behaviour change of its own; the generated `new_framework_defaults_8_1.rb` stays fully commented for the follow-up.
- The Rails constraint becomes `~> 8.1` (major.minor, no upper bound beyond that), as the `dependencies` skill says.
- `bundle lock --update <gem> --conservative` takes the newest version that the Gemfile allows, not the first safe one. For puma that is 8.2.0 where 8.0.4 is the first safe version. Both are within major 8.
- importmap-rails takes 2.2.3, not the 2.2.0 that PR #12 names. Dependabot would propose the newest release today, and 2.2.3 contains 2.2.0. Since 2.2.2, Subresource Integrity is opt-in through `enable_integrity!` in `config/importmap.rb` (verified in the 2.2.3 source), so the import map JSON gets no `integrity` key for this app.
- The importmap-rails bump is its own commit, after the security updates and before Brakeman. It is a Dependabot bump, not an advisory fix.
- Brakeman goes last. With Brakeman 8.1.1 locked on Rails 8.0, `scan_ruby` fails on `EOLRails`; with Rails 8.1 and Brakeman 8.0.6, it fails on `--ensure-latest`. So only the final commit turns `scan_ruby` green, and the Brakeman commit is the one to redo if a newer Brakeman ships. One exception: a Dependabot bump that opens after step 13 lands on top of the Brakeman commit in step 17; it does not move Brakeman, so every commit from the Brakeman commit on passes `scan_ruby`.
- Commits, one logical change each (rule 18): Rails 8.1 version move; Rails 8.1 config from `app:update`; the remaining security updates; the importmap-rails Dependabot bump; Brakeman.
- The boot check uses a copy of the main checkout's development database (`using-sqlite-worktrees` skill), not `db:migrate`. A migrate would dump `db/schema.rb`, and the Rails 8.1 dump format can differ, which leaves a stray change and makes `delivery-evidence` demand migration evidence.
- Escalation: the `implement` stage writes a `Decision needed:` line in its report. The coordinator escalates it by its own rules, which for a campaign worker means a `Question:` to the campaign coordinator, never Etienne directly.

## Integration points

- GitHub Actions CI, job `scan_ruby`, which runs `bin/brakeman --no-pager` after `ruby/setup-ruby` with `bundler-cache: true`. The cache key includes the `Gemfile.lock` hash, so the new lockfile installs the new gems on the first run.
- The `delivery-evidence` and `deliver` scripts. `deliver` requires an `audit` entry because `Gemfile.lock` names `brakeman`; the Brakeman and Bundler Audit runs supply them. `deliver` refuses on uncommitted changes, so every file the work touches is committed or reverted.
- websocket-driver and websocket-extensions belong to Action Cable, which `config/application.rb` does not load. They change only in the lockfile.
- rspec-rails 8.0.0 and factory_bot_rails resolve against Rails 8.1.4.1 in the dry run; the specs prove they run.
- The shared lefthook pre-push hook runs the global `brakeman` (without `--ensure-latest`) and `bundler-audit check --update` on push, because the branch changes `Gemfile`. A push before step 15 can fail there on `EOLRails` or an advisory, and step 17 can still change the Brakeman commit; the first push comes only after step 17 passes.
- The `scan_js` job runs `bin/importmap audit`, which importmap-rails provides. Step 13 runs it after the bump.
- Dependabot pull request #12 stays open and conflicting until Etienne closes it. `deliver.md` and the pull request body name it as replaced.

## Files that change

- `Gemfile` — the Rails constraint becomes `~> 8.1`.
- `Gemfile.lock` — Rails 8.1.4.1 and its components, `action_text-trix` added, `benchmark` removed; the remaining advisory gems, rdoc included; importmap-rails (replaces PR #12); Brakeman.
- Files `bin/rails app:update` changes for 8.1 that step 7 keeps: config and `bin/` files that match the 8.1 template, the five `public/*.html` pages, and `config/initializers/new_framework_defaults_8_1.rb` (all commented). Never `config/environments/production.rb`, `bin/ci` or `config/ci.rb`.
- Application files broken by an update or named by a new Brakeman warning, only if one appears (see Risks).

## Order of work

The coordinator runs step 1 and steps 17 to 18. The `implement` stage runs steps 2 to 16.

1. The coordinator runs `delivery-preflight` before costly work and keeps its progress note `deliver-fix-red-main.md`, as `references/autonomous-delivery.md` in the `plan` skill says.
2. Run `git fetch origin && git rebase origin/main` (playbook rule 20). Confirm that `bundle -v` prints 2.6.9 in the worktree. Run `bundle exec rspec` and record the green baseline (`rails-upgrade` step 1).
3. Re-run the 8.0 → 8.1 detection patterns from the upgrade report on the rebased code. A must-fix item the report does not list: stop and report `Decision needed:`.
4. Change the Rails line in `Gemfile` to `gem "rails", "~> 8.1"`. Run `bundle lock --update rails --conservative`, then `bi`.
5. Check the lockfile diff: Rails and its components at 8.1.4.1 (or a newer 8.1 patch), `action_text-trix` added, `benchmark` removed, loofah, rails-html-sanitizer and nokogiri moved as Rails 8.1 requires, nothing else; `BUNDLED WITH` and `PLATFORMS` unchanged. Anything more: stop, restore `Gemfile` and `Gemfile.lock`, and report `Decision needed:`.
6. Run `bundle exec rspec` and `bin/rubocop`. Fix any failure in the code. Commit `Gemfile` and `Gemfile.lock`: `chore: move to Rails 8.1, whose support has not ended`.
7. Run `bin/rails app:update` (read `bin/rails app:update --help` first for how to run it without prompts). Then apply these rules to `git status` and `git diff`:
   - `config/environments/production.rb`: revert every hunk. `git diff origin/main -- config/environments/production.rb` must be empty (rule 13; the template would comment out `assume_ssl` and `force_ssl`).
   - `bin/ci` and `config/ci.rb`: delete. Also delete `bin/bundler-audit`, `config/bundler-audit.yml`, a `Dockerfile`, `bin/docker-entrypoint` or anything under `.github/` if the update creates or changes them.
   - `bin/brakeman`: keep `--ensure-latest`; revert any hunk that drops it.
   - `config/application.rb`: keep `config.load_defaults 8.0` and every commented-out framework `require`.
   - `config/initializers/new_framework_defaults_8_1.rb`: keep it, with every line commented out.
   - `public/*.html`: keep the 8.1 pages. They are the stock pages from the initial commit, with no local edits.
   - Every other file: keep a hunk only when it matches the 8.1 template and drops no local setting; revert the rest.
   - `git status --porcelain` then shows no untracked file outside this list.
8. Run `bundle exec rspec` and `bin/rubocop`. Commit the reviewed files: `chore: take the Rails 8.1 config from app:update`.
9. For each gem in this order, run `bundle lock --update <gem> --conservative`: puma, rack, crass, sqlite3, websocket-driver, websocket-extensions, rdoc. Then run `bi`.
10. Check the lockfile diff against In scope: only those gems moved, each within its major; no gem added or removed; `BUNDLED WITH`, `PLATFORMS` and the `rubocop-eirvandelden` revision unchanged.
11. Run `bundler-audit check --update`. It must print "No vulnerabilities found". A remaining advisory within a major: take it the same way. One that needs a major bump, a new gem or a removed gem: stop and report `Decision needed:`.
12. Run `bundle exec rspec` and `bin/rubocop`. Commit the lockfile alone: `fix: take the puma, rack, crass, sqlite3, rdoc and WebSocket security updates`.
13. Fold in the Dependabot bumps. Run `gh pr list --state open --author app/dependabot --json number,title` and compare with the replaced list under In scope. A new dependency bump within its major: take it the same way, as its own commit with the subject `chore: take <gem> <version>, replacing Dependabot PR #<n>`, and add it to the `deliver.md` list; a major bump: stop and report `Decision needed:`; a pull request that is not a dependency bump: leave it. For #12, run `bundle lock --update importmap-rails --conservative`, then `bi`. Check that the lockfile diff moves only importmap-rails, to 2.2.0 or newer within major 2. Run `bin/importmap audit`, `bundle exec rspec` and `bin/rubocop`. Commit the lockfile alone: `chore: take importmap-rails 2.2, replacing Dependabot PR #12`. Never close or comment on the Dependabot pull request.
14. Run `bundle lock --update brakeman --conservative`, then `bi`. Check that the lockfile diff moves only Brakeman.
15. Run `bin/brakeman --no-pager`. It must exit 0 with no warnings. A new warning: fix its cause in the named file with a failing regression test first, as its own commit before the Brakeman commit (restore the lockfile, commit the fix, redo step 14). Commit the lockfile alone: `chore: take Brakeman 8.1.1 so the scan passes again`.
16. Boot check: copy the main checkout's `storage/development.sqlite3` into the worktree, as the `using-sqlite-worktrees` skill says. Run `bin/rails db:migrate:status`; every migration must be `up`. Start `bin/rails server -p 3999`, check that `curl -fsS -o /dev/null -w '%{http_code}' http://localhost:3999/up` prints 200, then stop that server. Run `bin/rails runner 'puts Rails.application.importmap.to_json(resolver: ActionController::Base.helpers)'`; it must print the import map with the `application` and `@hotwired/*` pins and no `integrity` keys. Confirm that `git status --porcelain` shows no change outside the committed files; revert any `db/schema.rb` change. Run `bin/importmap audit`.
17. The coordinator, before the push: check `gem search -r '^brakeman$'` for a release newer than the locked one, run `bundler-audit check --update` again, and rerun the Dependabot list from step 13. A newer Brakeman: rebase, redo step 14, and amend the Brakeman commit if it is unpushed, or add a new Brakeman commit if it is pushed. A new Dependabot bump within its major: apply it as step 13, as its own commit on top of the Brakeman commit. A conservative update of another gem leaves Brakeman locked, so that commit and the head still pass `scan_ruby`; check that the lockfile diff of the bump commit does not move Brakeman. A major bump: stop and report `Decision needed:`. Then rerun step 15 and the evidence below. The first push comes only after this step passes. Record the evidence against the final content: `delivery-evidence run --kind audit --name brakeman -- bin/brakeman --no-pager`, `delivery-evidence run --kind audit --name bundler-audit -- bundler-audit check --update`, `delivery-evidence run --kind audit --name importmap -- bin/importmap audit`, `delivery-evidence run --kind lint --name rubocop -- bin/rubocop` and `delivery-evidence run --kind tests --name rspec -- bundle exec rspec`. Record the boot check with `delivery-evidence record --kind check --name boot --status pass --scenario <what was run> --result <what was seen> --paths Gemfile,Gemfile.lock`. Record `note --limitation` that the post-merge CI run on `main` is not verified and that `load_defaults` stays 8.0, and `note --delivered` with the delivered behaviour and the replaced Dependabot pull requests.
18. The coordinator then runs the rest of autonomous delivery from that reference: the `reviewer` round, the `docs/changes/fix-red-main/deliver.md` account committed alone (it lists each replaced Dependabot pull request by number and title, for Etienne to close), `deliver` to open the draft pull request with a body from the repository template that lists the same pull requests as "Replaces Dependabot PR #<n> (<title>)" and uses no closing keyword, and `finish` in auto mode to mark it ready and wait for CI. Confirm that the CI run on that pull request shows all three jobs green.

## Risks

- Rails 8.0 → 8.1 is a framework minor upgrade with deprecations and config changes. The app is tiny, and the `rails-upgrade` skill rates 8.0 → 8.1 as easy, but the specs cover only two models. Step 16 adds a boot and health-check run.
- `app:update` can overwrite local settings, comment out production SSL in `config/environments/production.rb`, and add `bin/ci` and `config/ci.rb`. Step 7 names each of these and reverts or deletes them.
- Brakeman 8.1.x adds checks (validation regexes in non-ActiveRecord models, a Ruby2shell CVE check, positional enum SQL injection). The dry run on Rails 8.1.4.1 reports 0 warnings; step 15 confirms it on the real branch.
- importmap-rails 2.1 → 2.2 adds Subresource Integrity, opt-in since 2.2.2. No route renders the layout (`/up` uses Rails' own health controller), so the specs and `GET /up` do not exercise `javascript_importmap_tags`. Step 16 resolves the import map with `bin/rails runner`, and `scan_js` runs `bin/importmap audit`.
- A new Dependabot pull request or advisory can open before the push. Steps 13 and 17 list the open Dependabot pull requests again.
- puma 8.0 → 8.2 and sqlite3 2.9 → 2.10 are minor bumps with new behaviour. The specs (sqlite3) and the boot check (puma) cover what this app uses. websocket-driver 0.8 → 0.9 never loads, because Action Cable is not loaded.
- Intermediate commits do not pass `scan_ruby`: only the final Brakeman commit turns it green. The pull request is judged on its head.
- A new advisory or Brakeman release can ship before the push. Step 17 checks both. The rdoc advisories of 2026-12-24 are an example.
- The failure comes back at the next Brakeman release, because `--ensure-latest` stays and Dependabot does not watch `bundler`. The Dependabot fix is out of scope.
- Running Bundler outside the worktree's Ruby picks Bundler 4.1.1 and rewrites the lockfile in ways this plan does not allow. Step 2 checks the Bundler version; steps 5 and 10 check `BUNDLED WITH`.
- The boot check never runs `db:drop`, `db:reset` or `db:schema:load` (rule 9), and works on a copy of the development database.

## Proof

- The security scan passes → check: `delivery-evidence run --kind audit --name brakeman -- bin/brakeman --no-pager` passes, with no "not the latest version" line and no warnings.
- The gem advisory check passes → check: `delivery-evidence run --kind audit --name bundler-audit -- bundler-audit check --update` passes with "No vulnerabilities found".
- Only the named gems moved → check: `git diff origin/main -- Gemfile.lock` matches In scope, adds only `action_text-trix`, removes only `benchmark`, and keeps `BUNDLED WITH 2.6.9` and `PLATFORMS`.
- Every replaced Dependabot bump is on the branch → check: `grep importmap-rails Gemfile.lock` shows 2.2.0 or newer, and `deliver.md` lists PR #12 as replaced. `git log --oneline origin/main..HEAD` shows one commit per replaced Dependabot pull request, and `git log origin/main..HEAD` plus the pull request body hold no closing keyword before a replaced pull request number.
- The app still starts on Rails 8.1 → check: `bin/rails server -p 3999` boots and `GET /up` answers 200, recorded with `delivery-evidence record --kind check --name boot`.
- Nothing else broke → check: `delivery-evidence run --kind lint --name rubocop -- bin/rubocop` (no offenses), `delivery-evidence run --kind audit --name importmap -- bin/importmap audit` (no vulnerable packages), `delivery-evidence run --kind tests --name rspec -- bundle exec rspec` (0 failures).
- CI is green on the pull request → check: `gh pr checks` on the pull request shows `scan_ruby`, `scan_js` and `lint` passing. The post-merge run on `main` is a recorded limitation.

Per changed file, the unit tests expected:
- `Gemfile`, `Gemfile.lock` and the `app:update` config files: none; configuration has no tests. The existing specs in `spec/models/` run unchanged.

Test setup: none.

---
Domain skills applied: dependencies, brakeman, rails-upgrade.

## Critique

### Round 1 (Claude, claude -p --model opus)

- The plan says the pre-push check runs `bin/brakeman` and refuses pushes; the shared lefthook hook runs the global `brakeman` without `--ensure-latest` → fixed (Affected users and systems now says the hook is not affected; the pre-push hook is gone from Integration points)
- The checks leave out Bundler Audit, which playbook §4 and §7a require before a push → fixed (verified: `bundler-audit check` reports advisories in Rails 8.0.5.1, puma, rack, nokogiri and others; recorded under Flagged concerns with the chosen side, kept out of scope per the CI-only decision, follow-up `take-security-updates` named, a Proof line records the audit result as a limitation, and the report raises it as a decision for Etienne)
- Order of work stops at commit and CI; autonomous delivery also needs evidence, the reviewer round, `deliver` and `finish` → fixed (step 9 names those stages from `references/autonomous-delivery.md` and waits for CI on the pull request `deliver` opens)
- No fetch-and-rebase step before the push (rule 20), although a newer Brakeman can ship meanwhile → fixed (step 1 rebases on `origin/main`; step 8 checks for a newer Brakeman before the push and repeats from step 2)
- A fix for a new Brakeman warning would land in the lockfile commit, against rule 18 → fixed (step 6 commits the lockfile alone; step 7 commits any warning fix separately, regression test first)
- The claim that no `architect` agent type exists is false → fixed (Design decisions now says the architect pass was skipped because a lockfile-only change has no object design)
- The cause of the recurring drift (Dependabot watches `mix`, not `bundler`) has no named follow-up → fixed (Out of scope names the follow-up change `dependabot-watch-bundler`)

### Round 2 (Claude, claude -p --model opus)

- Integration points still listed the pre-push hook that runs Brakeman, against the round-1 fix → fixed (replaced with a "Not triggered" line: the hook's glob is `Gemfile`, so a lockfile-only push skips it)
- Proof did not name the `delivery-evidence` commands that `deliver` enforces; `deliver` requires an `audit` entry because `Gemfile.lock` names `brakeman` → fixed (verified in `deliver/scripts/deliver`; step 10 and Proof now record Brakeman and importmap as `--kind audit`, RuboCop as `--kind lint`, RSpec as `--kind tests`, without `; echo $?`)
- The Bundler Audit risk was a hedge; a failed `--kind audit` entry would refuse delivery → fixed (Risks now states that Brakeman supplies the audit entry and Bundler Audit goes only into `note --limitation`)
- Risks named step 3 for the Brakeman run, which is step 4 → fixed (renumbered; Risks now names step 5, the Brakeman run in the new order)
- Acceptance criteria and Proof hard-coded 8.1.1 although step 8 may move to a newer release → fixed (criteria, scope, files and alternatives say the newest released Brakeman, 8.1.1 at planning time)
- The outcome promised a green `main` after the merge, which no agent can verify → fixed (outcome limited to the pull request; step 10 records the post-merge run as a limitation)
- Committing the bump before a warning fix leaves a red `scan_ruby` commit → fixed (step 6 restores the lockfile, commits the code fix first, then redoes the bump, so every commit stays green)
- Step 9 left out the preflight, the progress note, `note --delivered` and the `deliver.md` account → fixed (step 1 runs the preflight and keeps the progress note; step 10 adds `note --delivered`; step 11 commits the `deliver.md` account before `deliver`)

### Round 3 (Claude, claude -p --model opus)

- Brakeman 8.1.1 reports `EOLRails` for Rails 8.0.5.1 and 8.0.5.2 and exits 3, so the Brakeman bump alone cannot turn `scan_ruby` green → fixed (verified with `brakeman _8.1.1_` on the branch and on dry-run copies; Rails 8.1.4.1 gives 0 warnings; Problem states it, Open questions holds the Rails 8.1 choice, and the plan follows the recommended option A)
- Clearing the warning needs Rails 8.1, which changes the Gemfile, adds `action_text-trix`, removes `benchmark` and falls under the `rails-upgrade` skill → fixed (verified by a dry run; Open questions asks Etienne for option A or B, the report raises it as `Decision needed:`, and In scope, Files that change, Acceptance and Order of work follow the `rails-upgrade` skill for option A)
- The Brakeman commit came first and was called the one that turns CI green, but it stays red on Rails 8.0 → fixed (order is now Rails 8.1, its config, the remaining advisories, and Brakeman last as the only commit that turns `scan_ruby` green)
- `db:migrate` in development dumps `db/schema.rb`, which can leave a stray change and trigger migration evidence → fixed (step 15 copies the main checkout's development database with `using-sqlite-worktrees`, checks `db:migrate:status` only, and requires a clean `git status`)
- Escalation went to Etienne directly, and the steps did not say which stage runs them → fixed (Design decisions names the channel through the coordinator; Order of work maps step 1 and steps 16 to 17 to the coordinator and steps 2 to 15 to `implement`)
- The repeat instruction for a newer Brakeman was vague and would redo the advisory steps → fixed (step 16 redoes step 13 only, amends or adds the Brakeman commit, then reruns step 14 and the evidence)
- Problem understated the critical advisories as one → fixed (Problem now says two critical, in activestorage and websocket-driver)
- The planned commit subjects repeated `893736b` and `eebd449` → fixed (subjects now name what moved: Rails 8.1, its config, the puma, rack, crass, sqlite3 and WebSocket updates, and Brakeman 8.1.1)

### Round 4 (Claude, claude -p --model opus)

- `app:update` would comment out `assume_ssl` and `force_ssl` in `config/environments/production.rb`, because it never sets `skip_kamal`, and rule 13 needs approval for that file → fixed (verified in railties 8.1.4.1; step 7 reverts every hunk there and requires an empty diff, and Out of scope and Risks name the file)
- `app:update` adds `bin/ci` and `config/ci.rb` and replaces the `public/*.html` pages, and the plan did not decide on them → fixed (step 7 deletes `bin/ci` and `config/ci.rb`, keeps the stock 8.1 `public/` pages, and requires no stray untracked file)
- The `rails-upgrade` hard gates, a written upgrade report and approval before changes, were not met → fixed (Design now holds the upgrade report from skill steps 0 to 5; Etienne's "accepted" with option A is the approval; step 3 re-runs the detection and raises `Decision needed:` for any new must-fix item)
- The plan said the WebSocket gems must load at boot, but `config/application.rb` does not load Action Cable → fixed (Affected users, Integration points and Risks now say they change only in the lockfile)

### Round 5 (Claude, claude -p --model sonnet)

- The pre-push note said to push after step 15, but step 17 can still change the Brakeman commit and the audit → fixed (Integration points and step 17 now say the first push comes only after step 17 passes)
- Step 17 reran the Dependabot list but had no remedy for a bump found there, and the Brakeman-last rule left no place for it → fixed (step 17 applies such a bump as its own commit on top, checks that it does not move Brakeman, and Design decisions names this as the one exception, since every commit from the Brakeman commit on still passes `scan_ruby`)
- The pull request body was not tied to the replaced list, and a closing keyword such as "Closes #12" would let GitHub close the Dependabot pull request against the decision that Etienne closes it → fixed (Constraints forbid closing keywords in commits, `deliver.md` and the body; step 18 builds the body from the template with a "Replaces Dependabot PR #<n>" line and its title; Proof checks the log and the body)
- Step 13 gave a commit rule only for #12, not for a further bump the list finds → fixed (step 13 gives one commit per bumped gem with the subject `chore: take <gem> <version>, replacing Dependabot PR #<n>`; Proof checks one commit per replaced pull request)

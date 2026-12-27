# Delivery account: fix-red-main

## Behaviour delivered

The `scan_ruby` job of the CI workflow passes again. The branch moves Rails to 8.1.4.1, takes the pending security updates and Brakeman 8.1.1, and takes the open Dependabot bump.

## Replaced Dependabot pull requests

Etienne closes these himself.

- #12 "Bump importmap-rails from 2.1.0 to 2.2.0". The branch locks importmap-rails 2.2.3.

## Locked versions

- Rails and its components 8.1.4.1, `action_text-trix` 2.1.21 added, `benchmark` removed.
- Security updates: puma 8.2.1, rack 3.2.9, crass 1.0.10, sqlite3 2.12.0, websocket-driver 0.9.2, websocket-extensions 0.3.0, rdoc 8.2.0.
- nokogiri 1.20.0 (plan named 1.19.7; Rails 8.1 needs 1.19.5 or newer). puma, sqlite3 and nokogiri are newer than the planning dry run; all stay within their majors.
- Brakeman 8.1.1.
- `BUNDLED WITH 2.6.9` and `PLATFORMS` are unchanged.

## Evidence

- RSpec: 2 examples, 0 failures, 1 pending.
- RuboCop: no offenses.
- Brakeman: no warnings.
- Bundler Audit: no vulnerabilities found.
- `bin/importmap audit`: no vulnerable packages.
- Boot check on Ruby 3.4.13: `GET /up` answers 200; the import map has no `integrity` keys.

## Review outcome

Round 1 raised one nit (newer minor versions than the plan named). It is fixed by recording the versions above.

## Limitations

- The post-merge CI run on `main` is not verified.
- `config.load_defaults` stays 8.0.

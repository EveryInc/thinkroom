# Contributing to Thinkroom

Contributions are welcome through issues and pull requests. Please keep each
change focused, explain the user-facing outcome, and include tests for behavior
changes. Agents: read `welcome` in [compound.yaml](compound.yaml) first.

## Local setup

Install the Ruby version pinned in [`.ruby-version`](.ruby-version), Node 22,
SQLite, and libvips. From the repository root, check that your active Ruby
matches the project before running setup:

```bash
cat .ruby-version
ruby -e 'puts RUBY_VERSION'
```

If the versions differ, switch to the pinned version with your Ruby version
manager. Then run:

```bash
bin/setup
bin/dev
```

The application is available at <http://localhost:3000>.

## Before opening a pull request

Run the checks relevant to your change. The complete CI-equivalent set is:

```bash
npm run check
npm audit --omit=dev --audit-level=moderate
bin/vite build --mode test
bin/rails db:test:prepare test
bin/rubocop
bin/brakeman --no-pager
bin/bundler-audit
```

Never commit credentials, private keys, production data, local SQLite files,
uploads, or feedback recordings. Report security problems privately according
to [SECURITY.md](SECURITY.md).

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

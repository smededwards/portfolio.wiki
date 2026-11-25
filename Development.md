# Development

The site is developed locally with Docker and four neighbouring repositories.

- Run the shared Traefik proxy before starting the local site.
- Use the Makefile for setup, package linking, asset builds, checks and database work.
- WP-CLI reads the shared `wp-cli.yml` through `WP_CLI_CONFIG_PATH`, so package commands can run without repeating `--path`.
- Inside the tools container, Flux commands can be run from a package directory with `wp aeon flux status` and `wp aeon flux pull <local-id> <remote-id>`.
- From the Mac terminal, use `make wp ARGS='aeon flux status'` (or the equivalent Docker tools command); the host-installed `wp` binary cannot resolve Docker's private `db` hostname.
- A project-local wrapper is available as `./scripts/wp`, so `./scripts/wp aeon flux status` and `./scripts/wp aeon flux pull <local-id> <remote-id>` keep the command syntax short. A temporary `alias wp='./scripts/wp'` can provide the bare spelling while working from the Portfolio root.
- Use `./scripts/wp aeon flux status --prod` to verify the signed connection to the configured Production URL before a sync.
- Keep local Composer overrides separate from production Composer files.
- Use Mailpit for local contact-form delivery checks.
- Treat production as a separate environment and release packages by immutable tags.
- Review release milestones, labels, changelog entries and README feature lists before publishing.

The repository README and AGENTS.md contain the authoritative commands and workflow rules.

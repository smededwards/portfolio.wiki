# Development

The site is developed locally with Docker and four neighbouring repositories.

- Run the shared Traefik proxy before starting the local site.
- Use the Makefile for setup, package linking, asset builds, checks and database work.
- Keep local Composer overrides separate from production Composer files.
- Use Mailpit for local contact-form delivery checks.
- Treat production as a separate environment and release packages by immutable tags.
- Review release milestones, labels, changelog entries and README feature lists before publishing.

The repository README and AGENTS.md contain the authoritative commands and workflow rules.
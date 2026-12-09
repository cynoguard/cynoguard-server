# Contributing to CynoGuard Server

Thanks for your interest in improving CynoGuard. This guide explains how to set up the project, propose changes, and get them merged.

## Before you start

- Read the [README](README.md) and [architecture notes](docs/architecture.md).
- For anything larger than a small fix, open an issue first so the approach can be discussed.
- Never commit credentials, tokens, database URLs, private keys, or customer data.

## Development setup

Requirements: Node.js 20 or newer (CI uses Node 24), npm, and PostgreSQL.

```bash
git clone https://github.com/cynoguard/cynoguard-server.git
cd cynoguard-server
npm install
npm run dev
```

The API listens on `http://localhost:4000`. Swagger UI is available at `http://localhost:4000/docs`.

Before connecting a local checkout to any database, read [Configuration](docs/architecture.md#8-configuration). This snapshot still contains deployment-specific configuration in source; do not run it against production data.

Useful commands:

```bash
npm run build      # compile TypeScript to dist/
npm start          # run the compiled server
npm test           # run the test suite
npm run generate   # regenerate the Prisma client
npm run db:seed    # seed development data
```

## Branching

- Branch from `main`.
- Use a descriptive prefix: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, or `test/`.
- Keep one logical change per branch and pull request.

## Commits

- Write the subject in the imperative mood: `add domain scan retry`.
- Keep the subject short; put context and reasoning in the body when it helps.
- Do not add generated attribution trailers.

## Pull requests

Before opening a PR:

- Rebase or merge the latest `main`.
- Run `npm run build` and `npm test`.
- Update the README or `docs/` when behaviour, configuration, or APIs change.
- Describe what changed, why, and how you tested it.
- Link the related issue, if there is one.

Pull requests need review from a maintainer before merging.

## Code style

- Match the existing structure: route registration in `src/routes`, business logic in `src/services`, shared helpers in `src/lib`.
- Use TypeScript and the existing ESM import style (`.js` extensions in relative imports).
- Keep handlers thin; put reusable logic in services.
- Do not add a runtime dependency without discussing it in an issue first.

## Reporting bugs

Open an issue with:

- Steps to reproduce
- Expected and actual behaviour
- Relevant logs or error messages (with secrets removed)
- Node and PostgreSQL versions

## Security

Do not report security vulnerabilities in a public issue. Use the repository's **Security** tab and open a private advisory. If a credential has been exposed, rotate it immediately and tell the maintainers.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

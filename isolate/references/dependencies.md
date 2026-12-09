# Installing dependencies

Install from the lockfile, so the worktree gets exactly the versions the repo pins. Use the first row whose lockfile is at the worktree's root. In a monorepo, install at the root only; workspace tools link the packages.

| Lockfile | Command |
|---|---|
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `package-lock.json` | `npm ci` |
| `yarn.lock` | `yarn install --immutable` (Yarn 2+) or `yarn install --frozen-lockfile` (Yarn 1) |
| `bun.lock` or `bun.lockb` | `bun install --frozen-lockfile` |
| `uv.lock` | `uv sync` |
| `poetry.lock` | `poetry install` |
| `Gemfile.lock` | `bundle install` |
| `go.sum` | `go mod download` |
| `Cargo.lock` | nothing: `cargo` fetches on the first build |

If the command fails, stop and report its error. Leave the lockfile as it is: a changed lockfile belongs in a task of its own.

If the package manager isn't installed, report which one is missing and carry on without installing.

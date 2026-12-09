# Installing dependencies

Install from the lockfile, so the worktree gets exactly the versions the repo pins and the lockfile stays unchanged. Use the first row whose lockfile is at the worktree's root. In a monorepo, install at the root only; workspace tools link the packages.

| Lockfile | Command |
|---|---|
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `package-lock.json` | `npm ci` |
| `yarn.lock` | `yarn install --immutable` (Yarn 2+) or `yarn install --frozen-lockfile` (Yarn 1) |
| `bun.lock` or `bun.lockb` | `bun install --frozen-lockfile` |
| `uv.lock` | `uv sync --locked` |
| `poetry.lock` | `poetry install` |
| `Gemfile.lock` | `BUNDLE_FROZEN=true bundle install` |
| `go.sum` | `go mod download` |
| `Cargo.lock` | nothing: `cargo` fetches on the first build |

A failed install, including a package manager that isn't installed, is a failed step: stop and report it. The worktree stays, and the report says the dependencies aren't installed.

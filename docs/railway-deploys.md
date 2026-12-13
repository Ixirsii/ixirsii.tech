# Railway deployments

Railway builds and deploys this site from the GitHub mirror,
[`Ixirsii/ixirsii.tech`](https://github.com/Ixirsii/ixirsii.tech). Forgejo
Actions run checks and security scans only; they no longer deploy, and
Railway does not wait for them.

## Environments

| Railway environment | Branch       | Domain              | Database           |
| ------------------- | ------------ | ------------------- | ------------------ |
| `staging`           | `main`       | `beta.ixirsii.tech` | `Postgres-staging` |
| `production`        | `production` | `ixirsii.tech`      | `Postgres`         |

PR environments are based on `staging`. Each pull request opened on GitHub gets
its own environment and an empty copy of the database service; the pre-deploy
migration creates the schema.

## Service settings

Set these on the `ixirsii.tech` service in every environment:

- **Source:** the GitHub repository above, on the branch from the table.
- **Builder:** Railpack. `railpack.json` installs the pinned Tailwind CLI
  (4.3.5), which `build.rs` needs.
- **Build command:** `cargo build --release --locked && cp target/release/ixirsii-tech ixirsii-tech`
- **Start command:** `./ixirsii-tech`
- **Pre-deploy command:** `./ixirsii-tech migrate`
- **Healthcheck:** `/health` with a 300-second timeout; restart on failure.
- **Variables:** `SQLX_OFFLINE=true` so the build uses the committed `.sqlx/`
  metadata instead of connecting to `DATABASE_URL`, and
  `AUTH_CLIENT_IP_MODE=railway`. Keep `DATABASE_URL` and the other
  environment-specific variables on the service.

## Releasing

Merging to `main` deploys staging. To release to production, tag the commit on
`main` as before, then move the `production` branch to that tag:

```sh
git push origin v1.2.3^{commit}:refs/heads/production
```

## Migrations

Railway runs `./ixirsii-tech migrate` before each deployment takes traffic. If
it fails, the deployment stops and the previous release keeps serving. Startup
still checks that the applied migration history matches the executable.

Migrations already applied stay in place if a later step fails. Design them for
the previous binary as well as the new one; redeploying an older release does
not revert the schema. A fresh replica of an older release refuses to start
against a newer history, so roll forward with a fix instead.

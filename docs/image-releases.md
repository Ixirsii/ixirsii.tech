# Image releases

Release jobs run on the `railway/trixie/amd64` runner label, a trusted, disposable **Linux amd64 Debian Trixie** job container using the `railway:trixie` image from [ci-images](https://git.9dev.tech/9-Developers/ci-images). It builds on the Forgejo host; Railway runs only the Trixie slim runtime image. No container socket or nested Podman/Docker is needed. Checks run on `rust/freebsd/amd64`, security scans on `security/freebsd/amd64`, and production tag validation on `node-24/freebsd/amd64`.

## Provision once

- The `railway:trixie` image provides rustup (Rust is selected by `rust-toolchain.toml`), native C/C++ build tools, Node 26, Git, Bash, GNU tar/coreutils, CA certificates, curl, OpenSSH client/agent, `setsid`, `psql`, SQLx CLI 0.9.0 with PostgreSQL support, Tailwind CLI 4.3.5 (`tailwindcss`), Railway CLI with `connect --tunnel-only` (5.74.1 or newer), and `crane` with `mutate --append`. Builds use the native `x86_64-unknown-linux-gnu` target. Add missing tools to the image in ci-images rather than installing them on each release.
- Set Forgejo repository variable `RAILWAY_PROJECT_ID`. Keep `RAILWAY_SERVICE` (the app, not Postgres), `RAILWAY_STAGING_TOKEN` and `RAILWAY_TOKEN` (environment-scoped project tokens for deployment). Database service names are `Postgres-staging` in `staging` and `Postgres` in `production`. Set the app's runtime `DATABASE_URL` from its database's private URL.
- For tunnels, provision `TUNNEL_API_TOKEN` (a Railway account/workspace API token with access to both targets and its registered SSH keys) and `TUNNEL_SSH_KEY` (the corresponding multiline OpenSSH private key, usable noninteractively). Register the public key with Railway first. The release script loads the key into a temporary SSH agent. Its tunnel log contains credentials and is deleted without being printed. No database public endpoint or stored database password is needed.
- Set `REGISTRY_USER` and `REGISTRY_TOKEN` for Forgejo container and generic package read/write access in the repository owner's namespace. Give Railway separate **read-only** registry credentials for a private image (requires Railway Pro); ensure the registry is reachable from Railway. Keep the image manifests/layers and staging receipts for as long as releases can be promoted or rolled back. Do not overwrite or delete receipts.
- Scope deployment and package secrets to trusted workflows. Leave automatic image updates off. The deployment script sets the image source on the target service **instance**, `/app/ixirsii-tech` as its command, `/health` with a 300-second timeout, and restart-on-failure. The image sets `AUTH_CLIENT_IP_MODE=railway`. Keep environment-specific variables on the Railway service.

## Verify before the first release

The Linux runner also needs `pkg-config` and Trixie's `libssl-dev` to
build the telemetry exporter. Image packaging includes the matching
`libssl.so.3` and `libcrypto.so.3` runtime libraries alongside the CA bundle.

1. Dispatch **Linux image smoke test** from a trusted ref. It compiles on the actual release runner against disposable PostgreSQL, packages the binary with `crane`, and starts the published image as a Linux service alongside another disposable database. `/health` verifies that the binary loads, starts, and can query PostgreSQL. No Railway environment is involved.
2. Run a staging deployment to verify unattended SSH authentication and Railway's ability to pull a digest-qualified image from the registry. The workflow fails if Railway rejects the reference or the deployment fails health checks. Do not substitute `latest`.
3. After a successful staging run, Forgejo stores the commit and image digest in a generic package named `<repository>-staging`, versioned by staging run ID. A production tag resolves the successful run for that exact commit, reads its receipt and checks the image before touching production. Missing receipts (including commits staged only by the old workflow) require a successful new staging run.

## Release ordering

A staging retry checks for a receipt from the same run before building. If one exists, it validates the commit and registry digest, checks the live schema, and redeploys that exact image through the health check. This also recovers an upload that Forgejo accepted before the runner lost the response.

Both jobs run migrations before compiling against a live schema. Staging publishes and deploys a release binary; production runs `cargo check --release --locked`, then deploys the recorded digest without rebuilding. Failed checks stop deployment. Migrations already applied remain in place. Design migrations for the previous binary as well as the new one; reverting an image does not revert the schema.

An already-running replica can keep serving after a compatible migration. A
fresh replica checks for an exact migration history before listening, so even an
additive migration prevents restarting the previous image. If a release fails
after migrating, roll forward with an image matching the applied history. Use
an image-only rollback only when both images expect the same history.

# xcode27-runner-check

GitHub Actions workflow (`.github/workflows/check.yml`) that runs on the
GitHub-hosted **`xcode-27`** runner label and reports the runner's CPU
and RAM:

- CPU brand (`machdep.cpu.brand_string`), core counts
  (`hw.ncpu`, `hw.physicalcpu`, `hw.logicalcpu`), architecture
- RAM (`hw.memsize`, converted to GiB), `vm_stat`, `top` memory line
- OS version, default Xcode version, and a summary table in the
  workflow "Summary" section of the run page

There is no `macos-27` label; the Xcode 27 image is selected with
`runs-on: xcode-27`.

## Sunshine & Tailscale (`sunshine-tailscale.yml`, manual dispatch)

On `xcode-27` (Apple M1 virtual, 3 cores, 7 GiB RAM): debloats macOS
(disables animations/transparency/Spotlight indexing, `purge`), creates
a BetterDisplay virtual display at **1200x720@60**, installs Sunshine,
fixes the Sunshine **CSRF** checks by adding the Tailscale IP/FQDN
`:47990` origins to `csrf_allowed_origins`, connects to Tailscale, and
keeps Sunshine streaming until the 120-minute job timeout (cancel the
run when done).

Requires repo Actions secrets `TAILSCALE_AUTHKEY` and
`SUNSHINE_PASSWORD` (Web UI user `runner`). Connection details are in
the run summary and the `sunshine-connection-info` artifact.

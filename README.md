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

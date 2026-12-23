# KAL baseline

## GitHub Actions environment

- Route: B (AnTT)
- Run 51341975236 (`gate=build`): success
- Run 51344606655 (`gate=landing`): landing gate failed
- Run 51348693679 (`gate=landing`, corrected `pipefail`): failure
- Run 51388733124 (`gate=landing`, with stand-in fixes): interrupted by exit 143 during later Cargo compilation
- Run 51450871049 (`gate=landing`): interrupted by exit 143 during later Cargo compilation
- Run 51458252604 (`gate=tooling`): success; AnTT build and both B2 tooling self-cases passed
- Runner: `ubuntu-latest`
- CPU: 4 cores
- Memory: 16,759,402,496 bytes (free reported before build)
- AVX2: available
- Rust: 1.100.1
- Cargo: 1.100.1
- Commit: `86eab647188af31e22195a2347335b18de8a0173`

## Cargo release build

Command:

```sh
cd antt
/usr/bin/time -v cargo build --release -p antt -p antt-core
```

- Result: success
- Wall time: 12:19.95
- Maximum resident set size: 6,297,412 KiB
- Run: https://github.com/thewoldaa/rattle-kal/actions/runs/51341975236
- Artifact: `kal-antt-baseline`

## Landing gate

Command:

```sh
cd antt
/usr/bin/time -v ./devloop.sh --landing
```

- Result: failed
- Exit status: 1
- Corrected rerun wall time: 0:48.10
- Corrected rerun maximum resident set size: 589,852 KiB
- Failing step: `tools/paste-back/paste_back.py --cases`
- Failure: 2 cases wrong
- Known output: `paste-back` reported both the first and second programs as having exit status 0.
- Initial run: https://github.com/thewoldaa/rattle-kal/actions/runs/51344606655
- Corrected rerun: https://github.com/thewoldaa/rattle-kal/actions/runs/51348693679

No AnTT source or gate thresholds were changed to make this baseline pass.

## Reproduction

Open **Actions** and run **KAL baseline** with `gate=build` or `gate=landing`.
Download the `kal-antt-baseline` artifact for the environment and timing logs.

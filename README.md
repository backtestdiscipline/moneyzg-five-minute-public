# MoneyZG five-minute study · source companion

An independent implementation of a mechanical interpretation of a discretionary
tutorial. Not the creator's performance or an endorsement. The frozen holdout
**was evaluated**. The exploratory code is not the final study. No claim that
these tests reproduce the historical result.

- `study` contains the holdout evaluator, inference and semantic checks.
- `ohlcv` supplies modeling and inference routines. `explore` and
  `cmd/development` describe earlier work, not new confirmations.
- The synthetic tests exercise, among other things, batch arithmetic,
  funding syntax and rejection of an intentionally corrupted modeled ledger.

## Offline checks

Use Linux, Git, GNU `sha256sum` and Go **1.27.2**. The compatible release is
[Research Platform v0.1.0-rc.1](https://github.com/backtestdiscipline/research-platform/tree/16457f08597af508d9055e09ecb147b87345f14c).
Its production identity is `943b08a2e91e963948b77e193d318cf7098ef9d1520085057d19bef8a1df1947`.

From the study root, clone the platform once into a **new sibling directory**:

```sh
git clone --branch v0.1.0-rc.1 --single-branch https://github.com/backtestdiscipline/research-platform.git ../research-platform
```

In a clean copy without provider inputs, inspect the scripts and run these
checks offline. Use the same checks if the sibling checkout already exists:

```sh
set -e
test "$(git -C ../research-platform rev-parse HEAD)" = 16457f08597af508d9055e09ecb147b87345f14c
sha256sum -c SHA256SUMS
(cd ../research-platform && sha256sum -c SHA256SUMS && sh check.sh)
sh ../research-platform/test-study.sh
```

The full check compiles and tests the code in a temporary Go workspace without
changing `go.mod`. It cannot verify the historical figures.

Without the platform, a narrower check of three packages is possible:

```sh
GOTOOLCHAIN=local GOWORK=off GOPROXY=off GOSUMDB=off go test -count=1 ./explore ./ohlcv ./cmd/development
```

The original study implementation digest, excluding tests but including
`go.mod` and the Go version, is
`93b249c8059a64835ca4fef4899a77c47c7a05398169b83ed81a6484e2d151f5`.
This fresh source companion is not the historical Git repository. The command
that seals a run is not a reproduction recipe. The original freeze, complete
platform records, input files, historical outputs, ledgers, narrative reports,
video, captions and third-party material are not supplied. Data permissions
for archived bars and keyless funding responses must be evaluated separately.
No external data redistribution or general permission to reproduce results
is implied. See [NOTICE](NOTICE) and [code licence](LICENSE).

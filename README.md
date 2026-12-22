# light-testdata

Large test fixtures for [Light](https://github.com/sushvibez/light): tiny
random-weight models, reference outputs and inputs that Light's tests compare
against. Light mounts this repo as a git submodule at `testdata/full`, with the
same layout (`models/testdata/...`, `diffusion/testdata/...`, `ops/testdata/...`).

From a Light checkout:

```bash
git submodule update --init testdata/full
go test ./...
```

Without it, the tests that need these fixtures skip. `LIGHT_TESTDATA` can point
at a checkout elsewhere.

The scripts that generate the fixtures are in Light's `scripts/verify/`.

This repo was Light's main repository until the code moved to a new repo
without these files; its history keeps Light's code up to that point.

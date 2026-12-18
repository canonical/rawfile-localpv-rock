# rawfile-localpv-rock

A ROCK for [OpenEBS Rawfile LocalPV](https://github.com/openebs/rawfile-localpv).

Each `<version>/` directory holds a `rockcraft.yaml` that pulls upstream `openebs/rawfile-localpv` at `v<version>` along with its exported `requirements.txt`. See `docs/fips.md` for FIPS build requirements.

The one exception is `0.8.3/`, which builds from our [canonical/rawfile-localpv](https://github.com/canonical/rawfile-localpv) fork (upstream 0.8.0 plus our patches) at a pinned commit. Canonical Kubernetes releases up to 1.37 still ship this version.

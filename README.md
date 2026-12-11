# mw-explorer

Explore predicted AM radio reception on every broadcast channel (530–1700 kHz) across North America
and the Caribbean, hour by hour. Compare stations at your location and see how a loop antenna's
null affects interference.

**Live site:** [mw.emilio2601.dev](https://mw.emilio2601.dev)

![mw-explorer propagation map and station comparison](docs/screenshot.png)

## How it works

- **Stations:** FCC AM Query (US licenses and foreign notifications), cross-checked against
  [ISED](https://www.ic.gc.ca/engineering/BC_DBF_FILES/baserad.zip) (Canada) and the
  [CRT registry](https://rpc.crt.gob.mx/vrpc/visor/downloads) (Mexico), plus FCC ULS data for
  travelers’ information stations. Manual corrections live in `station_overrides.json`.
- **Antennas:** Licensed day/night directional patterns using the FCC standard pattern
  (47 CFR 73.150/73.160).
- **Propagation:** Skywave models ITU-R P.1147 from sunspot number, geomagnetic latitude and solar
  hour at the path midpoint; groundwave uses a Norton model with curvature loss. Relative
  comparisons between stations on the same channel are more reliable than absolute dBµV/m values.
- **Live correction:** For the current hour, WSPR 630 m/160 m paths similar to each station's path
  are compared against their nighttime baseline and the median shift adjusts skywave.

## Running locally

Requires Python 3.9+ with no third-party packages.

```bash
python3 -m mw_explorer build          # build station database + 48 hours of coverage grids
python3 -m mw_explorer serve --open   # http://127.0.0.1:8766/
python3 -m mw_explorer report --freq 540 --home 40.71,-74.01 --target XEWA --wspr
python3 -m unittest
```

The first build downloads source data and computes coverage for every channel (several hundred MB,
stored in `./data/` or `MW_DATA_DIR`). Pass `--freq 540` to build a single channel; run
`python3 -m mw_explorer build --help` for all options.

## Hosting

A `Dockerfile`, `Procfile`, and `app.json` are included. Mount persistent storage at `/data`, set
`PORT` if needed (default `8766`), and run `python3 -m mw_explorer build` daily against the same
data directory.

# SkyPal data

Release assets for the [SkyPal](https://github.com/Plnda) iOS app: EU drone
geozone vector tiles and per-country basemaps, published as GitHub Release
assets.

- `manifest.json` — plaintext index: release id, per-country status,
  freshness, attribution, artifact checksums.
- `*.pmtiles.enc` — AES-256-CTR-encrypted PMTiles archives consumed by the
  SkyPal app (zone tiles, per-country street-level basemaps, Europe seed).

Basemaps are derived from OpenStreetMap via Protomaps.
© OpenStreetMap contributors (ODbL). Geozone data: official ED-269
publications of the respective national aviation authorities — see
`manifest.json` for per-country attribution and licenses.

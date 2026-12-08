# MovieBrowser offline data

Catalog data and images for the MovieBrowser offline Android app.
Published from the live catalog; do not edit by hand.

- `manifest.json` — version, counts, per-file sha256/size, image shard map.
- `data/*.json` — movies / actors / genres shards (gzip over the wire).
- `images/<set>-<NN>.zip` — WebP images in 64 zip shards per set
  (`posters342`, `posters500`, `actors185`). The shard holding a filename
  is `int(sha256(filename)[:8], 16) % 64`; zip entries are bare filenames.

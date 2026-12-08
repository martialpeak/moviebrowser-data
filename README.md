# MovieBrowser offline data

Catalog data and images for the MovieBrowser offline Android app.
Published from the live catalog; do not edit by hand.

- `manifest.json` — version, counts, per-file sha256/size, image shard map.
- `data/*.json` — movies / actors / genres shards (gzip over the wire).
- `images/<set>-<idx>.zip` — WebP images in locality zip shards
  (`posters342`, `posters500`, `actors185`); zip entries are bare filenames.
  Poster shard = `movie_id // 18` (grid order). Actor-photo shard =
  `bisect_right(boundaries, actor_name)` with the name boundaries and the
  shared-file `exceptions` map carried in `manifest.json` (schema 3).

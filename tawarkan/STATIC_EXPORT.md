# Rebuild TawarKan Pages demo

Published at **https://arthursetiawan.github.io/tawarkan/**

From [arthursetiawan/tawarkan](https://github.com/arthursetiawan/tawarkan) on `main`:

```bash
npm ci
# Portfolio canonical path uses basePath /tawarkan (app default is /demos/tawarkan for demos/ copy)
sed -i 's|/demos/tawarkan|/tawarkan|g' next.config.ts
STATIC_EXPORT=1 npm run build
# replace this directory with contents of `out/`
rsync -a --delete out/ path/to/arthursetiawan.github.io/tawarkan/
```

`STATIC_EXPORT=1` sets `output: "export"`, `basePath` / `assetPrefix` `/tawarkan`, `trailingSlash: true`, `images.unoptimized`.

Source commit when last synced: `b267a755fea25e72fca3acefbf7e88e702705ea6` (DS lifecycle iter 2 — buyer re-counter / EDA suggestion UI).
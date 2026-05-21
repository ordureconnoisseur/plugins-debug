# plugins-debug

Separate plugin source for **debug builds** of plugins from the
[ordureconnoisseur](https://github.com/ordureconnoisseur) namespace.
Kept off the main [`ordureconnoisseur/plugins`](https://github.com/ordureconnoisseur/plugins)
index so debug forks never surface as updates to regular users.

## Source URL

Add this in **Stash → Settings → Plugins → Available Sources**:

```
https://ordureconnoisseur.github.io/plugins-debug/main/index.yml
```

## Plugins

- `refract-debug` — fork of [stash-refract](https://github.com/ordureconnoisseur/stash-refract)
  with the v1.11.0 Scrape Results modal CSS removed.

## Adding a debug plugin

1. Drop the plugin's files under `plugins/<id>/` with a `<id>.yml` manifest.
2. Push to `main` — the deploy workflow rebuilds `index.yml` and republishes
   the GitHub Pages site.

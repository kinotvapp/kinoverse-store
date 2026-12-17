# Kino Verse

The built-in plugin store of Kino Verse, the Google Play build of Kino: a short, hand-reviewed list of utility,
subtitle and theme plugins. It is an ordinary Kino plugin with the single capability `pluginStore` (apiVersion 15,
a local store) and ships inside the app; this repository holds its built, signed files.

- `list.json`: the list shipped with the plugin (`schema`, `plugins`, plus an integer `apiVersion` per entry; an entry
  above the running Kino's apiVersion is not listed; `alsoCommunity: true` also shows a row under "De la comunidad").
- After its first start the store re-reads `kinoverse-store.json` from `kinotvapp/kino-plugins` (raw GitHub, then
  jsDelivr) at most once an hour.
- Hosts: `raw.githubusercontent.com` and `cdn.jsdelivr.net` only.

`plugin.js` is generated; never edit it by hand. Its signature in `kino-plugin.json` covers its exact bytes.

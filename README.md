# cctally-pricing

This repository holds the model prices that [cctally](https://github.com/omrikais/cctally) downloads in the background. A new model or a changed price reaches an installed copy this way, without a new release of cctally.

The prices are in one file, `v1/pack.json`: the prices of all Claude, Codex and Antigravity models that cctally knows, with their dates. It is data only and holds nothing that cctally runs.

- **When it is used.** cctally checks the complete file before it uses it. It ignores a file that is damaged, older than its own prices or made for a newer version, and keeps the last good prices.
- **What is sent.** The download is a plain request for this one file. It carries nothing about you, your usage or your installation. Like every web server, GitHub sees the address it comes from.
- **How to turn it off.** Run `cctally config set pricing.auto_update false`, or set `CCTALLY_DISABLE_PRICING_UPDATES=1`.

The file is generated from the price tables in cctally, so changes made here by hand are replaced. If a price is wrong, please [open an issue in cctally](https://github.com/omrikais/cctally/issues).

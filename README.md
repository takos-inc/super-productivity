# Super Productivity (Takosumi / Takoform Edge)

Offline-first task manager, Kanban board, daily planner, Pomodoro focus timer, and time tracker running entirely in the browser.

This repository packages the upstream [super-productivity/super-productivity](https://github.com/super-productivity/super-productivity) client-side web application built from source for one-click deployment on **Takosumi** and **Takoform Edge** using a **static-only `WorkerVersion`** (`handlers = []`, zero Worker code bundles, zero WfP scripts).

## Upstream Attribution & License

- **Upstream project**: [super-productivity/super-productivity](https://github.com/super-productivity/super-productivity)
- **Upstream author**: Johannes Millan
- **License**: `MIT` (see the upstream `LICENSE` file in this repository)

## Deployment Architecture

The OpenTofu module under [`deploy/takoform-edge-v1/`](deploy/takoform-edge-v1/) provisions a pure static-asset Edge Worker using `registry.opentofu.org/takos-inc/edge` (`v1.0.1`):

- `edge_module_worker.app`
- `edge_static_asset_bundle.assets` (immutable `StaticAssetBundle/1.0.0` pinned by Git commit SHA and SHA-256 digest)
- `edge_worker_version.app` (`handlers = []`, `run_worker_first = false`, `not_found_handling = "single_page_application"`, zero Worker scripts)
- `edge_worker_deployment.app` (`weight = 10000`)
- `edge_worker_endpoint.app`

## Build Notes

Built from upstream Angular source via `ts-patch install`, `npm run prebuild`, and `ng build --configuration productionWeb --source-map=false --service-worker=false`, followed by `ngsw-config` regeneration. Legacy `.woff` duplicates (matching upstream `removeWOFF1`) and non-`en`/`ja` translation files inside `assets/bundled-plugins/*/i18n/` were pruned to stay within `StaticAssetBundle/1.0.0` (`<= 512` files) while preserving all 28 core UI languages and all bundled plugins.

## Validation

```sh
cd deploy/takoform-edge-v1
tofu init -backend=false
tofu validate
```

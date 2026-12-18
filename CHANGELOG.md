# Changelog

Keyed to the default `TWIGEX_IMAGE_TAG` in `.env.example`. Newest first.

## [0.19.0] - 2026-12-18
- App image 0.18.0 → 0.19.0.

## [0.18.0] - 2026-11-20
- App image 0.17.3 → 0.18.0.
- Removed the Cube.js analytics stack (`cube-router`, `cube-worker-1`,
  `cube-api`, `cube.js`, `CUBE_IMAGE_TAG`, `CUBESTORE_IMAGE_TAG`,
  `TWIGEX_COLLIMATO_CUBE_*`): the 0.18.0 image ships analytics in-app
  as Datasets (`TWIGEX_FEATURE_TWIGEX_DATA`, `TWIGEX_DB_DATASOURCE`)
  and no longer reads any `TWIGEX_COLLIMATO_CUBE_*` variable.

## [0.17.3] - 2026-11-20
- App image 0.17.0 → 0.17.3.

## [0.17.0] - 2026-11-06
- App image 0.16.0 → 0.17.0.
- Non-root: the image runs as uid/gid 1000; new `twigex-vol-init`
  service chowns the twigex volumes at startup, and the `twigex`
  service enforces `user: 1000:1000` even on older root-running images.

## [0.16.0] - 2026-10-15
- App image 0.15.0 → 0.16.0.
- `cube.js`: SSL/TLS for workspace DB connections (`ssl_mode`/`ssl_ca`,
  `require`/`verify-ca`/`verify-full`), bounded connect timeout
  (`CUBE_DB_CONNECT_TIMEOUT_MS`, default 15000), port cast to number.

## [0.15.0] - 2026-10-09
- First release.
- All image tags `.env`-configurable; `TWIGEX_SMTP_ENABLED` toggle.


# bjk.ai deployment

`compose.override.yaml` binds the workspace to `127.0.0.1:8031` behind the host's reverse proxy and turns on account sign-in. Copy it to the repository root as `compose.override.yaml` before `docker compose up -d --build`.

## Office license

The bundled Univer development license and Univer's free license cover only `localhost`, `127.*`, `10.*`, `172.*` and `192.*`. On a public domain such as `openworkspace.bjk.ai` the editors show "This domain is not authorized by the License". This fork does not change or bypass that check. Either open the workspace through a covered address (for example an SSH tunnel to `localhost:8031`), or install a license issued for the domain with `pnpm license:set FILE` or Admin › Apps › Univer Office settings ([guide](../../docs/guides/installation.md#configure-an-office-multi-node-license)).

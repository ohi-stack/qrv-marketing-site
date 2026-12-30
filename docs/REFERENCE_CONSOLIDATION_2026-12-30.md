# QR-V source archive reconciliation

This reference-only merge preserves two previously open review branches without creating a new runtime.

- PR #5: exact October 10 historical trust-framework content is preserved byte-for-byte. Its original wording is source history, not evidence of a current live capability or separate approval.
- PR #6: the complete 71-file source snapshot remains byte-for-byte immutable. The machine-verified November 15 source inventory actually points to `173d8403784a24b5ed23e4ad4c6d4cac325cd3b4` (saved Sites version 15; source not ahead), not the older November 14 version-14 metadata in the outer manifest. Both earlier and current metadata are preserved as distinct records. Neither indicates the live Node production revision.
- The single site manifest now records current snapshot and historical content provenance separately.
- `qrv.network` continues to run only `ohi-stack/qrv-node`; `api.qrv.network` continues to run only `ohi-stack/qrv-api`. The archived D1 schema, protected dashboards and API handlers are not production substitutes and must not be deployed or activated.

`npm run check` validates the source inventory, file hashes, historical content integrity and that starting this repository without explicit local preview opt-in fails closed. Do not interpret source checks as live verification, issuance, signing or payment evidence. This is a source preservation step, not a production build or release.

Fresh validation: the archive check and its 71 source SHA-256 entries passed; historical source hash and source-only startup denial passed; three isolated analytics tests passed. The optional archived dashboard integration test could not load `sites/current-source/dist/server/index.js`, since generated distributions are intentionally excluded. Its production behavior remains unverified; no archived application was built or started.

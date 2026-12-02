# Controlled production release

The original Personal Style Blueprint Site now serves the owner-approved editorial application as **Site version 5**. This is the same application release approved in integration-preview version 4; the version number differs because Sites numbers each Site independently.

- Production: https://inherfashion-personal-style-blueprint.fabulousloon.chatgpt.site
- Separate private integration preview, unchanged: https://inherfashion-integration-review.fabulousloon.chatgpt.site
- Native deployment completed: 2026-12-02T22:50:22.523557+00:00 (23:50 Africa/Lagos).
- Outcome: all performed preflight and postflight checks passed. Verification limits appear below.

## Exact release and provenance

| Item | Identity |
| --- | --- |
| Approved application source | `f4fa8bb87b14a18490309ca930dc78f5dcb140e5` |
| Approved preview native source | `dc6ff1034500872491d4c24ad2b95d492a2470e6` |
| Promoted production native source | `98418bc55cb86eb5feaaa746b781514a8e8a5046` |
| Application release ID | `cbd8544a229504e96ba5465a4b4a4b7945ef2c7026694f6664ce844cefaafd80` |
| Selection protocol | `2` |
| Production Site | `appgprj_6afa9195551481919741c9b0e12d0878` |
| Production saved version | `appgprj_6afa9195551481919741c9b0e12d0878~appgver_0f00fbcb86c48191b98ed20470b3cf60` |
| Production deployment | `appgdep_6b10a09f405c819184874fee7df02260` |

The approved Worker was reused byte for byte rather than rebuilt. The outer deployment manifest retains the original production Site ID and its existing logical `DB` and `BUCKET` bindings. All migration files and the migration journal are byte-identical to production version 4; no new migration was introduced. Production source was pushed before the native owner-private deployment.

No preview customer records, test photographs, local storage databases or secrets were packaged. This promotion introduces no application features, manuscript changes or further design changes.

### SHA-256 verification

| Artifact | SHA-256 |
| --- | --- |
| Approved and promoted packaged Worker | `befb5467374f52c536ed4966f00be0319d47af58c17d3f68feaff498f45e3efc` |
| Hosted HTML | `dc0160ffe8981bb82e497f5ad05b170eccf7ea54cd44e95da73747073b4ae94e` |
| Hosted `/assets/app-H76SFBYB.js` | `d431e9b783383764c575c68a28f2764fb03b41491d5b182fdf967e13c476213d` |
| Hosted `/assets/app-IINOLC3X.css` | `6726a49e847737c6bdb6eeff20e4e97ba3d017327e63533a7fa429b052450435` |
| Local production deployment gzip archive | `525a148598696ef2eb0d68adcd5c966c5afc5805d1e4e6c2d495b01389c72836` |
| Native saved archive content hash | `e3654fecc8174bf185edccf3c5574af9199d04f83a7fb8d94aec5edce84d1bad` |

The last two identify different archive representations and are not expected to match. The native version records the exact pushed production source. The hosted HTML, JavaScript and CSS each also match the actual accepted private-preview captures byte for byte. Hosted Worker source cannot be downloaded through the static inspection route; its hash above is the packaged Worker verified before upload.

## Configuration and customer-data preservation

Read-only before/after checks confirm:

- Original Site identity, URL, authentication client, owner-private access policy and policy revision 1 are unchanged: one allowed owner, zero groups and zero external visitors.
- Runtime environment revision 0 and its empty entry list are unchanged. Existing application entitlement/payment configuration is unchanged; no payment or access operation was called.
- The original Site-scoped `DB` and `BUCKET` bindings remain in the manifest. Production storage was not replaced with preview storage.
- The database overview and all returned projections match the pre-deployment baseline.
- One progress record has unchanged visible fields, revision and returned document prefix. The large document is truncated by the tool, so this is not a complete document hash.
- All 21 evidence records match in full, including object keys, annotations and ordering metadata. No actual private photo bytes were downloaded.
- The entitlement table remains empty, matching its pre-deployment state.

No hosted customer-record writes or verification uploads were performed. No database reset, record restoration, customer-data copy, destructive migration, access change, payment change or authentication reconfiguration was performed.

## Verification results

**Complete regression suite: 137 passed, 0 failed, 0 skipped.** It ran from the approved source checkout. Relevant integration suites used the pinned Worker; other suites bundle approved source in memory. The separate 15-check probe below exercised the exact supplied Worker/client artifacts. Coverage includes the 68-step journey and approved behaviour including selection limits and six exclusive controls, historical conflicts, confirmations, synthesis, inherited answers and deliberate overrides, partial completion, evidence upload/persistence, recovery and PDF exports.

The first staging attempt lacked ignored generated runtime support files. Those harness prerequisites were supplied from the approved build without changing/rebuilding the pinned Worker; the final complete run passed. No final test failure remains.

**Dedicated isolated upgrade/code-rollback checks: 15 passed, 0 failed.** These used actual embedded old-production and accepted current-client JavaScript with temporary synthetic D1/R2 storage, not production customer storage. They verified:

- An already-loaded original client can save a mixed Step 38/Style Compass patch after upgrade without losing the other fields.
- Historical conflicting choices remain visible for deliberate customer resolution.
- Readable legacy encrypted recovery preserves mixed selections, confirmations and deliberate overrides.
- Saved answers, binding state, confirmation snapshots, evidence metadata and synthetic photo bytes survive the upgrade.
- An already-loaded new client can flush pending edits after a code-only backend rollback.
- Both PDF views still export after that isolated rollback.

**Hosted post-deployment checks passed:**

- `/api/version` reports the exact approved release ID, selection protocol 2, versioned asset paths and SHA-256 values.
- HTML, JavaScript and CSS match the approved preview captures and release manifest.
- HTML, the version endpoint and fixed asset aliases use `no-store`; versioned assets use private immutable caching.
- Fixed aliases serve the current bytes; unrecognised old hashed asset paths redirect to the current corresponding assets.
- Unauthenticated requests to both `/` and `/api/version` return 401 with the sign-in gate.
- Production remains owner-private. Integration preview remains version 4 and owner-private.

An initial anonymous probe returned a transient 403; the repeated probe with an explicit verification user agent reached the Site gate and returned 401 for both paths. The approved authenticated static bytes and native access policy were independently verified.

The post-deployment static verification used documented Site-scoped service access only. It did not supply or fabricate a customer identity.

## Rollback instructions

The original version 4 checkpoint was validated before production changed: a native save-only call reused its existing immutable saved version and original deployment metadata. The original artifact and source are retained.

- Original source: `9e9a76831aa179f84a5680cb2ece06512e935aca`
- Saved rollback version: `appgprj_6afa9195551481919741c9b0e12d0878~appgver_72feee0b42408191969c7ee55b69b674`
- Old packaged Worker SHA-256: `9db237353626f5f0f197b2d2c2a4f79bf6ba0d97fe234e3d5eaa7e31c197d98a`
- Native original archive hash: `00f3774f702fadba112dd78b124770e3fe08011f5693bd2aecc6cea28e5e7444`

For a code-only rollback, use Sites' `deploy_private_site_version` with:

```json
{
  "project_id": "appgprj_6afa9195551481919741c9b0e12d0878",
  "version_id": "appgprj_6afa9195551481919741c9b0e12d0878~appgver_72feee0b42408191969c7ee55b69b674"
}
```

Omit `tunnel_bindings` and leave environment, access policy, D1 and R2 untouched. Poll the returned deployment only if nonterminal, then recheck the original URL, static bytes, authentication/access settings and read-only data revisions. Never reset or restore customer storage as part of this rollback.

Retain already-open new clients so pending saves/uploads can finish; do not force a reload or clear browser storage/recovery. The old frontend has known limitations around unreadable recovery ciphertext and old hashed assets. A full old-client reload with such ciphertext has not been established safe: preserve the protected recovery record before attempting that transition. The validated isolated rollback keeps the new client loaded. A native rollback was not executed on the live Site merely to rehearse it.

No rollback was necessary after this deployment.

## Verification limits and remaining manual checks

- The live progress document is truncated by the database reader; exhaustive before/after hashes of every saved answer are unavailable. Its visible revision/metadata match, the schema/storage are unchanged, and complete preservation was tested with synthetic data.
- Provider physical D1/R2 resource IDs and actual private photo payloads are not exposed by the supported read-only tools used here. Complete evidence metadata matches; live image rendering/byte hashing was not performed.
- No native browser-control tool was available. Gateway sign-in, the actual customer's pending browser work, mobile OS batch picking, file downloads and a live customer journey were not exercised during rollout. The owner already accepted the exact application on mobile and desktop in the separate preview; this report does not label those as production browser tests.
- The rollback checkpoint is natively saved and the code/data path was tested locally. It was not deployed live during verification; the old-client recovery caveat above remains.
- External merchant/payment-provider account state is not exposed by these Site tools. No payment integration or payment operation was performed.

The Site has **not** been made public or commercially launched. The separate private preview remains available.

## Evidence

- [Machine-readable rollout verification](PRODUCTION-RELEASE-VERIFICATION.json)
- [Hosted HTTP and checksum observations](PRODUCTION-HOSTED-VERIFICATION.json)
- [Isolated upgrade and code-rollback checks](PRODUCTION-UPGRADE-ROLLBACK.json)

Workspace raw evidence remains under `/workspace/work/production-rollout/`: `full-regression.log`, `upgrade-rollback.log`, original/approved/candidate archives, before/after hosted asset captures, and isolated fixture scripts. These are evidence files, not public download URLs. Customer records and credentials were not copied into these repository reports.

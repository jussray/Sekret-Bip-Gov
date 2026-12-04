# Sekret-Bip-Gov

The independent Se’kret Bip institutional product for Children and Youth Services (CYS), foster-care organizations, and schools. Gov means government/institutional delivery, not internal governance or cybersecurity. This product direction is confirmed; detailed institutional workflows and production hostname remain unverified.

## Boundaries

- Shared backend/schema authority: jussray/Sekret-Bip. Child-facing experience: jussray/Bip-Jr. Do not create a shadow identity database or grant institutional staff blanket access.
- No live child-data collection, school exports, case management, or institutional account activation in this change. Verified institutional/adult identity, role and purpose-scoped grants, expiry, revocation, tenant isolation, agency restrictions, and legal/child-welfare review are mandatory before activation. Teacher access cannot include Bridge or private child content.
- Follow the main repository's character, world and episode canon separately. Exact approved references are required for character promotion; no child/device tracking.
- The control room observes only allowlisted release metadata. Evidence hashes and proof cookies identify source and evidence, never users or authority.

## Verification

Run `node --test test/institutional-product.test.mjs`. This validates the static contract, not deployed authorization or institutional workflows. See `contracts/institutional-product.json` and `.control-room/repository.manifest.json`.

The historical evidence/ONBOARDING.md classification as CYBERSECURITY is superseded for product identity only. Preserve the historical receipt; do not reinterpret it as runtime proof.

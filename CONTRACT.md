# CONTRACT

This adapter must conform to VATFIX claim/result schemas.

## Required Conformance

- Input: Must accept VATFIX claim schema (`vatfix/VATFIX/schema/claim.schema.json`)
- Output: Must emit VATFIX result schema (`vatfix/VATFIX/schema/result.schema.json`)
- Failure codes: Must use VATFIX failure codes from `vatfix/VATFIX/FAILURE_CODES.json`

## Schema Version Lock

Adapter implementations must pin to specific schema versions:

- Claim schema hash: `12cd84fd03db2c45941f7d044ff567632c09058d25249e859984a48cb5d0de6b`
- Result schema hash: `beb8ddd81bd23ab10b0e47ac02daa51e2e9c1b18c6851e65c4419a95159d486f`

## Non-Compliance

Any deviation from VATFIX schemas invalidates the adapter.

# IMPLEMENTATION CHECKLIST

Adapter implementation must satisfy all items before promotion to REGISTERED.

## Schema Conformance

- [ ] Input accepts `vatfix/VATFIX/schema/claim.schema.json`
- [ ] Output emits `vatfix/VATFIX/schema/result.schema.json`
- [ ] Schema versions pinned in CONTRACT.md

## Attestation Requirements

- [ ] Emits `vatfix-attestations` artifacts for all evaluations
- [ ] Attestations include required fields per `vatfix-attestations` spec

## Audit Logging

- [ ] Appends audit events per `vatfix-audit-log-spec`
- [ ] Events include required fields
- [ ] Chain integrity maintained

## Failure Codes

- [ ] Uses only codes from `vatfix/VATFIX/FAILURE_CODES.json`
- [ ] No custom failure codes

## Non-Compliance

Any deviation invalidates the adapter.

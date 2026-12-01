# ADR-0020: Account deletion with a 30-day grace period

- **Status:** Accepted (Tommaso, 2026-12-01)
- **Date:** 2026-12-01
- **Deciders:** @balditommaso, @lorenzopieri99
- **Related:** aret-app/aret-backend#13 (account deletion), spec §10 (GDPR)

## Context
Until now, deleting an account in the app erased it at once: the Kratos identity was removed and every
service purged the user's data. That is compliant, but leaves no way back after a mistaken tap or when
someone else got hold of the phone.

What GDPR asks (not legal advice; to confirm with whoever writes the privacy policy):
- **Art. 17:** erase "without undue delay" once the person asks.
- **Art. 12(3):** act on a request within **one month**, extendable by two for complex cases. This holds
  however the request arrives: in the app or by email.
- **Art. 12(6):** for a request by email, first make sure it comes from the account owner.
- GDPR doesn't require keeping data for any period after a deletion request. A short delay before the
  final erasure is acceptable as long as:
  - it's disclosed;
  - nothing is shown or used meanwhile;
  - the erasure completes within the month.

## Options considered
1. **Erase at once** (as built): simplest, no undo.
2. **Disable at once, erase after 30 days:** the user can't sign in from the first second, but support
   can restore the account within the 30 days. Common practice; within the one-month limit.
3. **Longer grace periods** (60–90 days): beyond the one-month limit without a reason.

## Decision
**Option 2.**
- **In the app:** `DELETE /v1/account` disables the account at once (Kratos identity `inactive`,
  every session revoked) and answers with `erase_after`, 30 days later. The data stays untouched and
  unused until then.
- **After 30 days:** the existing erasure runs (`user.deleted`, each service purges and confirms,
  identity removed from Kratos).
- **Requests by email:** support checks the request comes from the account owner (e.g. answers only to
  the account's own address and asks for a confirmation), then erases at once with
  `aret-identity admin erase-now`, with no grace period.
- **Restoring:** support runs `aret-identity admin restore` within the 30 days, at the owner's request.

## Consequences
- **Privacy policy:** must say an account is disabled at once and erased with all its data 30 days
  later, that it can be restored by writing to support before then, and that email requests are
  handled within the month (faster in practice).
- **Short-lived tokens:** JWTs already issued work until they expire (up to 10 minutes), so a track
  could still be saved in that window; it is erased with the rest.
- **Backups:** must not bring erased accounts back. Restoring a database backup means erasing again
  the accounts erased since (identity-svc's tombstones list them).
- **A support mailbox** (`privacy@`, ADR-0019) is needed for requests by email.
- **Implementation:** aret-app/aret-backend (identity-svc: migration 0003, catch-up loop, `admin`
  commands; console text; OpenAPI `DeletionScheduled`).

# ADR-0021: Usernames

- **Status:** Accepted (Tommaso, 2026-12-01)
- **Date:** 2026-12-01
- **Deciders:** @balditommaso, @lorenzopieri99
- **Related:** ADR-0008 (Kratos), ADR-0020 (account deletion), spec §10 (GDPR)

## Context
Aret will have a few interactions between hikers (for example shared tracks, ADR-0016). People need a
public name that isn't their email address. Until now an account held only a verified email.

## Decisions (Tommaso, 2026-12-01)
1. **Chosen at registration, required.** Every account has a username from the start, so no feature has
   to handle accounts without one.
2. **Also a login identifier:** log in with the email **or** the username. Kratos treats it as a second
   password identifier and keeps it unique.
3. **Changeable once every 30 days**, with one free change right after registering (for typos). A
   released name, whether renamed away or from an erased account, stays **reserved for 30 days**, so
   nobody can pose as its previous owner.

## Rules
- **Format:** 3–30 lowercase letters, digits, `.` and `_`, starting and ending with a letter or digit.
  Lowercase only, so "Mario" and "mario" can't be two people (apps lowercase what's typed).
- **Reserved words:** `admin`, `aret`, `support`, `privacy`, `moderator`, `official`, `cai`, … (list in
  identity-svc).
- **Where they're enforced:**
  - Kratos (identity schema) enforces presence and uniqueness, and accepts the name at login.
  - identity-svc enforces the format, the reserved words and the two 30-day rules, in a Kratos web hook
    that runs before a name is saved (registration and settings). A refusal shows as a message next to
    the field.
- **History:** identity-svc keeps a `usernames` table (name, account, claimed, released). It is
  reconciled from Kratos by the catch-up loop.

## Consequences
- **Privacy:** a username is a public pseudonym and personal data under GDPR. identity-svc now receives
  it, but never the email. It is erased with the account; only the 30-day reservation of the name
  remains, then the row's name is just history tied to an erased id.
- **Apps:** registration has a username field (lowercased as typed), and login accepts either
  identifier (aret-app/aret-ios#20).
- **Accounts created before** this change log in by email and must add a username at their next profile
  change (no real users yet).
- **Later:** an endpoint to look up public usernames by account id, when the first interaction needs it.

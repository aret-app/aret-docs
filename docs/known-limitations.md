# Known limitations

Limits we know about and accepted for now, each with why and what would remove it. Read this before
reporting one of them as a bug; when one is fixed, remove it here in the same pull request.

## Deleting activities (aret-app#63; aret-backend#110, aret-app#66)

Deleting a hike removes it from the phone and from the account (`DELETE /v1/tracks/{id}`). The server
keeps a minimal tombstone (id, owner, date; 90 days or until the account is deleted), so a late upload
gets **410 Gone** instead of recreating the hike. Without signal the phone copy goes at once and the
server delete waits in a queue (`recording.deletes`) that survives restarts.

### 1. A delete still queued when the hiker switches account
- **What happens:** the queue isn't tied to an account. If the hiker signs out and into another account
  before the queued delete is sent, it goes with the new account's session, gets a harmless 404, and
  the hike **stays on the old account**.
- **Why accepted:** rare: it needs a delete made offline, then an account switch before any signal.
  Nothing is exposed: the new account can't see or touch the old one's tracks.
- **To remove it:** store the account id with each queued delete, and send it only with that account's
  session. Keep it until that account signs in again, or drop it when the account is deleted.

### 2. A delete for a hike the server has never seen leaves no tombstone
- **What happens:** `DELETE` on an id the server doesn't have answers 404 and records nothing. If that
  hike is uploaded later, e.g. by a delayed delivery from the Watch (aret-app#62) or a device that was
  offline, it is **created** on the account.
- **Why accepted:** on purpose. Recording a tombstone for an unknown id would answer differently for
  "unknown" (204) and "someone else's" (404), so anyone could probe whether an id belongs to another
  user. Today the phone's own uploads are covered: a hike deleted on the phone also cancels its
  pending uploads.
- **To remove it:** tie a recording id to its owner before its first upload, e.g. register the id when
  recording starts (`PUT /v1/tracks/{id}` with no points). Then a delete always finds the track and
  leaves a tombstone, without revealing other users' ids. To be decided together with the Watch's
  sync (aret-app#62).

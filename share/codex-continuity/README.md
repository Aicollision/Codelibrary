# David Codex continuity

This public repository is the cross-PC bootstrap for **David Communications &
Review**. It contains only reviewed setup packages and public instructions. It
does not contain screenshots, correspondence, approval answers, private Review
Site URLs, ChatGPT/Sites account identifiers, project IDs, credentials, or
authentication caches.

Paste this single link into the Codex session on the Windows PC and ChatGPT
account you want to prepare:

https://github.com/Aicollision/Codelibrary/blob/main/share/david-codex-continuity-bootstrap.md

Codex should read the linked bootstrap completely, verify the pinned packages,
inspect what is already configured, preserve valid existing work, and resume at
the first incomplete step.

## Current release

- Version: `1.1.0`
- Separate account-local Review Site and local profile for each ChatGPT/Sites
  account, including when accounts share one Windows installation
- Signed outbound-only iPhone pairing; no desktop browser or inbound listener
  is required for the preferred pairing flow
- One-at-a-time Yes, No, Change, Other, and multiple-choice review cards with
  full-resolution private visuals
- Separate hard limits of 25 readable cards and 25 stored visual objects per
  account, with readable-content purge on rollover
- Exact same-chat Scheduled response reporting when that host feature is
  available and David authorizes it; manual `Go` otherwise

The Review Site and relay cannot directly wake, steer, send, save, publish, or
commit. A Scheduled check can report one exact bound response in the
originating chat, but it performs no external action. Every native send or
other irreversible action remains separately gated and rechecked.

The immutable `releases/1.0.0/` directory remains available for verification
of the prior release. New installations and updates should follow the current
hash-pinned instructions in
[`share/david-codex-continuity-bootstrap.md`](../david-codex-continuity-bootstrap.md).


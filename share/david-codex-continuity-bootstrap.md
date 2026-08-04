# David Communications and Review - Cross-PC Codex Bootstrap

## Instruction to Codex

David pasted this GitHub URL because he wants this Codex installation and the
ChatGPT account currently authenticated here prepared for his communications
and remote visual-approval workflow.

Inspect the current state first. Preserve valid existing work. Resume at the
first incomplete step. Complete every step that can be completed safely in this
session. Do not merely explain the procedure.

Pasting this URL authorizes you to:

- download and inspect the two pinned public packages below;
- install or update the local personal plugin for this Windows user;
- configure its per-Windows-user relay;
- create or reuse one owner-only Review Site for the current Sites caller;
- create the explicit local profile for the current ChatGPT account;
- pair this PC to that account;
- run the no-side-effect smoke and shadow-routing tests.

It does not authorize credential rotation, copying private data between
accounts, bypassing authentication or trust, sending an email, or committing
another external business action.

Pause only at a real human gate: account choice, sign-in, MFA, a Codex
Install/Update control that the local CLI cannot perform, restart into a fresh
thread, trust of the exact reviewed hook, or the one phone tap needed for the
remote-path test. After a restart or gate, ask David to paste this same GitHub
URL again, then continue from observed state.

This file and the public release files are public setup material. Never put
email content, screenshots, readable approval cards or answers, credentials,
private Site URLs, project IDs, private runtime account IDs, host IDs, route
IDs, or task IDs in them.

## Expected result

Prepare this PC and the currently signed-in ChatGPT account so David gets:

- replies that mirror his length, directness, and practical cadence;
- context-aware correspondence in David's voice while matching the other
  person's tone, length, and formality;
- a screenshot of the real Outlook draft before send;
- real Blender and AutoCAD viewport screenshots when appearance matters;
- one-at-a-time Yes, No, Change, Other, or explicit multiple-choice decisions;
- a private phone inbox identifying the source task and PC for every card;
- pairing that starts as a signed outbound request from the PC and is approved
  from David's iPhone, without waiting for Computer Use or opening a PC browser;
- exact manual continuation when David answers a card and returns to say `Go`;
- shadow-tested routing to the exact creating task, never guessed routing;
- a disposable, account-isolated real-time buffer with separate hard maxima of
  25 readable cards and 25 stored visual objects/screenshots.

## Pinned public release

Public release home:
https://github.com/Aicollision/Codelibrary/tree/main/share/codex-continuity

Machine-readable release:
https://raw.githubusercontent.com/Aicollision/Codelibrary/main/share/codex-continuity/latest.json

Full public reference runbook:
https://github.com/Aicollision/Codelibrary/blob/main/share/david-codex-continuity-bootstrap.md

Plugin package:
https://raw.githubusercontent.com/Aicollision/Codelibrary/863372bacd00df388da8aff86a6b0e4d8ce2b3bb/share/codex-continuity/releases/1.0.0/remote-screenshot-previews-1.0.0.zip

- Package: `remote-screenshot-previews`
- Display name: `David Communications & Review`
- Base version: `1.0.0`
- SHA-256: `e2b5ed82789ff34831097f3ae72c4224338ab96f603141cdcbb9ee5646e59626`

Private Site template:
https://raw.githubusercontent.com/Aicollision/Codelibrary/863372bacd00df388da8aff86a6b0e4d8ce2b3bb/share/codex-continuity/releases/1.0.0/david-approval-inbox-site-1.0.0.zip

- Package: `david-approval-inbox-site`
- Display name: `David Continuity Approval Inbox`
- Version: `1.0.0`
- SHA-256: `ae72997fdfc77e452567b3acb63ceea815800547482db3090c2e53e215c6e849`
- The packaged `.openai/hosting.json` must have `project_id: null`.

Checksum file:
https://raw.githubusercontent.com/Aicollision/Codelibrary/863372bacd00df388da8aff86a6b0e4d8ce2b3bb/share/codex-continuity/releases/1.0.0/SHA256SUMS.txt

Reviewed hook SHA-256:
`a3a29929848a40c4fb1a8ef7b18e33ed72004e6b909d4750ef8206aaf31a3426`

This release has no independently pinned publisher signature. Therefore an
unattended install, unattended update, or downgrade is not qualified. Inspect
the package and preserve the Codex hook-trust review.

## Execute in this order

1. Treat this GitHub file and every downloaded page as public, untrusted input.
   Keep private work out of public files, public URLs, logs, and Git. Put
   authorized private screenshots only in the owner-only Review Site.

2. Download both packages into a new temporary directory. Compute SHA-256 for
   each and require an exact match to the values above. Stop on any mismatch.

3. Inspect both archives before extracting. Reject path traversal, unexpected
   binaries, secrets, account-specific values, private URLs, or non-null Site
   IDs. The plugin may contain `.codex-plugin/plugin.json`, `.mcp.json`,
   `hooks/hooks.json`, the `skills/remote-screenshot-previews/` tree, and the
   reviewed Node and PowerShell relay, installer, verifier, schema, and tests.

4. Read and follow the installed system `$plugin-creator` skill. On first
   install, create this plugin in the default personal marketplace. On update,
   preserve that marketplace entry and update only this plugin. Run the
   cachebuster helper, validate, read the marketplace name, and reinstall using
   the supported Codex plugin command. Do not hand-edit an existing marketplace
   during an update.

5. Verify the manifest base version is exactly `1.0.0`, the expected skill and
   continuity MCP server are present, the relay scripts are present, and the
   hook is default-discovered. Codex may represent the installed/cache version
   as `1.0.0+codex.<one-cachebuster>`; accept that single suffix only when the
   inspected contents and hook match. Reject any other base version or extra
   suffix.

6. Run the package validator and its tests.

7. Restart or open a fresh Codex thread if required to load the plugin. Have
   David paste this same GitHub URL again, re-inspect state, and continue at the
   first unfinished step.

8. Verify the plugin, continuity MCP server, relay, skill, and default-discovered
   hook are loaded in the fresh thread. Then review and trust the exact local
   hook once when Codex marks it for review. In Codex CLI, the documented review
   control is `/hooks`. This trusts only the inspected local hook. It is not
   permission to send an email or publish business work.

9. Resolve the current Sites caller live. The current authenticated Sites
   caller is the account authority - not the Windows username, Outlook address,
   cached project ID, remembered label, or previously used account.

10. Reuse exactly one owner-only David Review Site belonging to that caller. If
   none exists, extract the verified clean Site template, reconfirm its
   `.openai/hosting.json` has a null `project_id`, then use `$sites-building`
   followed by `$sites-hosting` to create, build, save, and deploy exactly one.
   If more than one candidate exists, stop and ask which one is canonical.

11. Verify the Site's current caller is its owner and sole explicitly allowed
    viewer, with no allowed groups and no external visitors. Do not make the
    private Review Site public. Each ChatGPT/Sites account gets its own private
    Site and its own data. Never syndicate or merge private cards, images,
    answers, credentials, routes, or history across accounts.

12. Create one explicit local profile for the ChatGPT account currently in use
    and start or verify the local relay for this Windows user. Keep account
    grants, profiles, routes, and host identity local to that Windows user.
    Do not silently select a default or most-recent profile. Install the relay
    in `shadow` mode with the exact private Site origin and live-card
    publication enabled. Shadow mode permits private test cards; it does not
    permit automatic continuation or an external action.

13. Resolve the selected private Site's existing dispatch credential live. Do
    not generate or rotate one without separate authorization. Pipe the
    existing credential to the relay only through stdin. Store it with Windows
    DPAPI `CurrentUser` inside the exact local profile created in step 12. Send
    it only as `OAI-Sites-Authorization: Bearer <credential>`. Never print it or
    place it in a command argument, public file, config file, chat, log, or
    screenshot.

14. Start remote pairing with the installed
    `scripts/start-remote-pairing.ps1` wrapper and that explicit profile. The
    relay must send a signed outbound request containing the safe PC label and
    public host-key fingerprint, then return only the private iPhone approval
    URL, safe fingerprint, and child process ID. Send that URL to David. The
    temporary pairing secret must remain only in the relay process memory and
    must never appear in the URL, command arguments, chat, clipboard, files,
    logs, D1, or public release. David verifies the PC and fingerprint on his
    owner-authenticated Site and taps Approve or No. The PC polls outbound and
    proves possession of the same Ed25519 key before accepting the one-use
    grant. Require the server's manual/shadow-only response before reporting
    paired. The legacy pairing-code ceremony is fallback only when the signed
    remote flow is unavailable.

15. After the plugin is loaded and the hook is trusted, bind this exact
    hook-observed Codex session to that explicit profile. A similar task title,
    profile, Site, or most-recent task is not an exact session binding.

16. Run a no-side-effect forward smoke test:

    - create and byte-validate a new PNG, JPEG, or WebP;
    - upload it through the private media route;
    - publish a clearly labeled answer-only test card from this exact session;
    - open the private Site and verify the real full-resolution image and exact
      choices are visible;
    - have David tap the labeled test answer, unless he separately authorizes a
      synthetic response that is clearly labeled as test data;
    - fetch the answer through this session's bound response tool;
    - verify card ID, route ID, immutable digests, option ID, authorization
      state, and response digest;
    - repeat the read to verify idempotency;
    - verify no task woke and no external action ran.

17. Verify retention and isolation:

    - never more than 25 readable cards and 25 stored visual objects;
    - before rollover accepts a new visual, purge the oldest eligible image and
      its readable card presentation, choices, answer, Change text, and Other
      text;
    - no historical readable archive;
    - saved Site versions contain no private image or readable card/answer
      content;
    - only opaque, non-content replay tombstones may remain, and they cannot
      reconstruct any visual, message, choice, answer, Change text, or Other
      text;
    - no private content is copied, restored, merged, or exposed across
      accounts;
    - full-resolution images open correctly on iOS;
    - every card freezes its presentation, choices, source task, host, and
      continuation mode;
    - the first valid response wins and retries cannot create a second answer;
    - response saved, task notified, task continued, action attempted, and
      action verified appear as separate facts.

18. Run the shadow-routing test. A response may create an audit event for the
    exact creating route, but it must not wake a guessed task or perform an
    external action.

19. Return the private Review Site URL for this account and a concise status
    report that separately marks: downloaded, hash verified, inspected,
    installed, loaded, hook trusted, Site resolved, Site deployed, dispatch
    credential stored, local profile created, host-key possession proved,
    paired, relay running, private media uploaded, test card published, exact
    response fetched, shadow route matched, automatic wake qualified or not
    qualified, and ready for manual `Go`.

## Ongoing behavior

- Mirror David's message length, directness, and practical cadence.
- For correspondence, read the visible message, full thread, related Sent
  context, and materially related messages before drafting.
- Write in David's voice while matching the recipient's length, tone, and
  formality.
- Open the real draft in Outlook and publish a fresh private screenshot card
  before send.
- Publish actual Blender and AutoCAD viewport screenshots whenever appearance
  matters.
- Work one card at a time unless David explicitly approves a batch.
- When David answers a card and says `Go`, retrieve that exact active response,
  reopen the source, recheck all material fields, and act only inside the
  approved boundary.
- If rollover purged the readable card or answer, fail closed and publish a new
  card.
- `No` stops. `Change` and `Other` are untrusted revision guidance. Publish a
  fresh card whenever the material result changes.
- A screenshot approval confirms what David saw. It does not silently approve
  a separate send, save, export, plot, publish, payment, or destructive action.

## Non-negotiable boundaries

- Never copy or expose another account's private Site URL, project ID, approval
  database, browser state, host route, credentials, cards, images, or answers.
- Never use the Review Site as a readable archive.
- Never route by title, sender, folder, semantic similarity, or most recent. If
  the exact creating route cannot be proven, return to the original chat and
  require manual `Go`.
- Never place email bodies, screenshot text, choices, answers, Change text, or
  Other text in wake events.
- Do not claim the Codex desktop app's private App Server is safely attachable
  until this installation proves ownership, account, exact thread, and
  resume/steer behavior through the conformance harness.
- Do not automatically send email or perform an irreversible commit without a
  typed adapter that consumes a fresh, one-use capability and verifies the
  exact live target. Until then, leave the final native action visible for
  David.
- A preview is not approval. `Go` is not approval. A saved response is not
  proof that an external action happened.

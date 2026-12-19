# Project memory

## Product intent & audience

- Family screen-time app: kids earn and redeem minutes (e.g. 15/30/60) via a kid-facing redemption flow; parents review redemptions in a Parent Portal with history (e.g. who redeemed what, e.g. "Muaz redeemed 30 min").
- Audience: parents managing kids' device/screen-time allowances; likely multi-user (parent + child roles).
- User explored integrating with Google Family Link; learned it's impossible (no public API) — bonus time must be applied manually by the parent inside Family Link.

## Brand personality & voice

- Friendly, family-oriented, practical; assistant guidance is honest about limitations and offers pragmatic alternatives.

## Visual design & UX direction

- Parent Portal includes a redemption history feed; redemption states exist (pending/approved implied).
- Desired pattern (proposed, not yet built): after approving a redemption, show a reminder card with child name, minutes, and a shortcut/link to open the Family Link app so the parent manually adds bonus time.
- Prefer lightweight nudges over heavy flows for the parent-side manual step.

## Decisions, constraints & rationale

- No Family Link integration possible: Google provides no public API; unofficial reverse-engineered approaches rejected (fragile, ToS-violating, requires storing parent Google credentials — incompatible with a family app).
- Chosen architecture: app tracks redemption as source of truth; actual device unlock happens manually in Family Link. Avoid storing any Google credentials or tokens anywhere.

## Open questions & assumptions

- Whether to build the "redemption approved → Family Link reminder with shortcut" feature in the Parent Portal (proposed, awaiting user confirmation).
- Assumed roles: parent approval workflow exists; redemption history is already surfaced to parents.
- Stack/platform details (web vs mobile, backend) not yet established.
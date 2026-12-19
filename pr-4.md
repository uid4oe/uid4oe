# Update profile card image and link to match website copy

## Project test proof

- **Unavailable** · No shared project workspace is configured.

## Compared revisions

- Change head · `5ffe04719d26d755e952380f09dcef345c324612`
- Change base · `b195e1ddd112a10301fe8f8b6dc9c443487712dc`
- Test policy revision · Unrecorded

2 files changed, 2 insertions(+), 2 deletions(-)

## Reported acceptance

Matches compared revisions

3 passed

## Cold review

Matches compared revisions

APPROVE

## Browser proof

- Browser tested commit · `5ffe04719d26d755e952380f09dcef345c324612`

1 passed

## Reported outcome

Replace the outdated two-bubble profile card image on uid4oe/uid4oe with a transparent 2x Retina blue glass card matching the updated website copy, and link to the canonical https&#58;//uid4oe.dev domain.

README.md links to https&#58;//uid4oe.dev with accessible alt text and renders a transparent 1000x564 2x Retina blue glass card displaying the updated website copy cleanly on GitHub Light and Dark themes.

## Passing reported checks

Matches compared revisions

- **passed** · RGBA border alpha check<br>**Result** · Verified 1000x564 RGBA hi.png reaches alpha=0 along top, bottom, left, and right outer edges.
- **passed** · GitHub Light and Dark visual preview<br>**Result** · Verified transparent card legibility, unclipped shadow fade, and copy parity at width=480 on \#ffffff and \#0d1117 backgrounds.
- **passed** · Canonical URL and diff hygiene<br>**Result** · Verified https&#58;//uid4oe.dev returns HTTP/2 200 and git diff --check passed cleanly with Recent Projects untouched.

## Passing browser checks

- Browser tested commit · `5ffe04719d26d755e952380f09dcef345c324612`

- **passed** · s1: Zero-clipping transparent 2x profile card on GitHub Light and GitHub Dark backgrounds<br>**Result** · 1000x564 RGBA PNG has max\_alpha=0 on top, bottom, left, and right edges; floats seamlessly on both \#ffffff and \#0d1117 with exact website copy and zero shadow clipping. \[screenshots: /private/tmp/uid4oe-profile.iFif93/github-preview.png\]

## Review findings and dispositions

Matches compared revisions

- Round 1 cold review found bottom and side drop-shadow clipping \(alpha=7/255 at y=447\) on light backgrounds and a straight apostrophe in the README alt text.<br>**Disposition** · Fixed in 5ffe047 by expanding transparent canvas padding to 1000x564 \(max\_alpha=0 on all four edges\), matching the typographic apostrophe in README.md, re-verifying the light/dark preview, and passing a fresh post-fix cold review \(APPROVE\).

## Implementation

- Replaced hi.png with a 1000x564 transparent RGBA PNG rendered from the site&#39;s blue glass card design and updated copy.
- Updated README.md to link to https&#58;//uid4oe.dev, display the card at width=480, and include matching alt text while keeping the Recent Projects table untouched.

### Before

README.md linked to https&#58;//hi.uid4oe.dev and rendered an outdated two-bubble hi.png with legacy role and stack pills and no alt text.

### Approach and trade-offs

Used a transparent RGBA PNG with sufficient drop-shadow margin so a single image floats cleanly on both GitHub Light and GitHub Dark without adding theme-specific image files.

### Scope and decisions

- Expanded the transparent canvas to 1000x564 so all four outer borders decay completely to alpha=0 with no visible shadow cutoff.

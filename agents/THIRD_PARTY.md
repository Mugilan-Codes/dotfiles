# Third-party skills and attribution

Audited: 2026-08-04

Approved third-party skill contents are vendored under
`agents/.agents/skills`. Future installer results must remain project-scoped,
produce a visible Git diff, and record the resolved `skills@latest` version
in the maintenance report.

Resolved installer version: `1.5.21`

## December 2026 selective refresh

The 15 retained Matt packages were read from commit `f72828b1963140a33111a18bb3c4c64ebac305bc`. Every upstream file was verified against its Git blob hash. The only content adaptation is the recorded Codex handoff in `to-tickets`. The previous installer observations below are historical.

## Matt Pocock skills

Source: https://github.com/mattpocock/skills

The MIT license is in `licenses/mattpocock-skills-LICENSE.txt`. The exact
15 names are in `skills.conf`. Update selected packages using the pinned
workflow in `README.md`. Preserve the local handoff in `to-tickets`.
The optional tracker setup can reference workflows outside the selection.

## Taste

Release [v2.5.1](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.5.1),
commit `f6b76575f949707b4e3c37cd86cb44b0b98643e8`. The complete
`skills/taste-skill` directory is tracked as `design-taste-frontend`.
Its 1,631 files match the release. The repository license is in
`licenses/leonxlnx-taste-skill-LICENSE.txt`; asset credit files remain in
their original locations. The release includes a Claude Stop hook that
invokes its Node finish gate. Verify the publisher's next tagged release
before updating.

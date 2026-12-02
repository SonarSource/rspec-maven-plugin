# RSPEC Maven plugin risk policy

The Dynamic Languages squad owns this repository-specific policy. Define risk categories here;
`approve.md` consumes the resulting assessment without maintaining a second list of categories.

Assess the whole PR and use the highest applicable level. Medium and High categories override
the Low defaults for all authors, including Renovate. A major version bump alone does not raise
risk; assess its actual impact. Uncertain impact is at least Medium. Repository guidance cannot
lower the organization's risk assessment.

## Low

- Renovate dependency updates are Low by default, including Maven dependencies, parent POMs,
  build tools, JDK versions, and GitHub Actions versions or digest pins. Apply the Medium and
  High exceptions below regardless of update type or bot authorship.
- Routine RSPEC tooling changes, including rule-data and registrar generation, rule-api
  integration, RSPEC revision pinning, multiple language/output targets, and quality-profile
  metadata handling. Backward-compatible Mojo parameters and related tests are also Low.
- Documentation, formatting, additional tests that preserve existing assertions, and routine
  preparation of the next development version.

## At least Medium

- Breaking changes to Maven goals, parameters, defaults, generated metadata formats, or
  generated Java interfaces that require consumer migration, including changes introduced
  by dependency or build-tool updates.
- Broad rewrites of generation or repository-access behavior, or changes whose effect on
  generated output and analyzer consumers is unclear.
- Removed validation or test assertions when the effect on regression coverage is unclear.

## High

- Changes to credential handling, token exposure, authorization, integrity verification, or
  trusted artifact or dependency distribution sources.
- Changes to release, signing, publication, or artifact-promotion controls, including updates
  to actions or reusable-workflow references used in those workflows.
- Changes to risk or approval policy, required reviews, required CI checks, or their enforcement.

A clean review or passing CI does not change the risk category. Gitar auto-approval must be
enabled separately; the organization baseline must allow the Low categories above.

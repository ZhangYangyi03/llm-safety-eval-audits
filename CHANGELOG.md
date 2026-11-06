# Changelog

All notable changes are documented here. This file starts with the 2026-11
GitHub portfolio audit and is itemised so a reviewer can verify each entry
against the commit.

## [Unreleased] — 2026-11 portfolio audit fixes

- Added a status note to `README.md`: the submission identifiers are author-recorded, no editorial correspondence is stored here, and no paper in this repository has been accepted or peer-reviewed.
- Added `CITATION.cff` with the correct CC BY 4.0 license (matching `LICENSE`).
- Added `CONTRIBUTING.md` with the one-command, standard-library-only reproduction path.
- Added the "Independent reproduction" issue template and a link to the portfolio's external-validation status.
- Added this changelog.

## Audit context

- Full portfolio assessment: `GitHub-项目综合评价.md` (overall 6.8/10; external validation 1.5/10).
- Related methodology conflict: `benign-rag-trap` used a rule classifier for all headline rates while this repository reports that instrument at 53% accuracy / kappa 0.115. That repository now labels its rates as rule-labeler outputs and gates human validation at kappa >= 0.6.
- Canonical maintainer identity: `ZhangYangyi03` / Yangyi Zhang.
- Nothing here claims external validation. The reproduction template is an invitation, not a result.

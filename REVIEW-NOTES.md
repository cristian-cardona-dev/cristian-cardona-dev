# Findings to address in the existing Professional Evolution Portfolio

These are follow-up items found while reviewing the public repository. They are separate from the profile README package.

1. **Canonical-owner drift:** `site/site-config.json` still maps several repositories to the old `HunterProX` owner, while the repository is now under `cristian-cardona-dev`. Update those links to the current canonical owner and add a validation test that rejects stale owner URLs.
2. **Activity snapshot metadata mismatch:** `github-activity/snapshot.json` reports `source.mode: "checked_in_fixture"` while its message says activity came from the GitHub REST API. The refresh core currently preserves the prior `source.mode`; set it to `build_snapshot` after successful live collection and test the transition.
3. **Snapshot scope must be labelled accurately:** the current schema captures a small number of recent commits per allowlisted public repository, open-PR counts, and latest release information. It is not a complete account contribution ledger and excludes private repositories. Keep that boundary visible beside any chart.
4. **Evolution timeline curation:** the current data includes curated and Git-derived milestones together. A 2026-10-09 curated launch item is still marked `in-progress`, and other items remain planned. Review those statuses and separate verified releases from roadmap entries before using milestone totals as headline metrics.
5. **Current project status:** review each public project's maturity label and case study before promoting it as featured work. Keep synthetic demonstrations clearly labelled.

## Metrics worth adding later

- Project maturity distribution: live / prototype / lab / planned, derived from `data/projects.json` and labelled with its capture date.
- Evolution timeline: shipped milestones versus planned milestones, with curated and Git-derived events visually distinct.
- Public activity trend: commits, PRs, and releases over time, excluding automation-generated commits and showing the snapshot freshness timestamp.
- Delivery health: activity-refresh success ratio from `github-activity/health.json`, with the time window and denominator displayed.

Avoid turning these into a single “productivity score”. They describe repository activity and project state, not personal performance.

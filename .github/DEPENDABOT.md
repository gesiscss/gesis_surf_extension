# Dependency updates

Dependabot targets `dev`. Minor and patch updates are grouped separately from
major updates. Major updates require manual merge; existing open PRs must be
reviewed separately and are not assumed to be refreshed by this configuration.

## Auto-merge

The auto-merge workflow queues only non-draft Dependabot PRs targeting `dev`
whose metadata classifies them as minor or patch updates. It does not approve
PRs, bypass rules, or promote changes to `main`.

Required reviews and required status checks still apply. Currently `dev` requires
one approving review and the Chrome and Firefox build checks. Tests and Sonar are
not independent required checks; making them required is a separate ruleset
decision.

Before enabling the repository's **Allow auto-merge** setting, merge and review
the restricted workflow and ensure eligible branches do not retain the old,
unrestricted workflow. The setting is repository-wide, not a dev-only switch.
Enabling it alone does not enforce this policy.

Branch rules currently prohibit force-pushes on all branches, including
Dependabot branches. Auto-merge does not resolve conflicts or give Dependabot
permission to rebase protected branches. Do not weaken rules as part of this
change.

## Sonar access for Dependabot

Actions secrets and Dependabot secrets are separate. A successful trusted push
scan does not establish that a Dependabot PR has access to `SONAR_TOKEN`.

In repository **Settings > Secrets and variables > Dependabot**, create
`SONAR_TOKEN` using the intended Sonar analysis token. Enter the token only in
GitHub's secret input, never in code, comments, logs, or chat. If the original
token is unavailable, create an appropriately scoped analysis token in Sonar
without revoking the existing Actions token.

Verify access with a fresh Dependabot PR scan. A human-authored replacement PR
uses the normal Actions secret and does not prove Dependabot secret provisioning.

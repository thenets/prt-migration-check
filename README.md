# prt-migration-check

Throwaway test harness to validate a GitHub Actions trigger migration:
`pull_request_target` -> `pull_request` + `workflow_run` finishers.

Mirrors the trigger/token/artifact mechanics of three workflows. Backend-specific
build steps and a team-membership API lookup are stubbed; triggers, tokens, and
the artifact data-flow are unchanged so the security behaviour is faithful.

Delete after use.

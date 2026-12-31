# gha-exp-generated-action-lock

Experiment for qualcomm/actions#91: does **Require lockfile** run a `./` action
that a remote action writes into the workspace at runtime? Kept as a regression
reference. Results are added below after the runs.

The provider is `test-sshedge-org/gha-exp-generated-action-provider` at
`c15c553`. `gh actions-lock` v0.5.1 gives each `g*` workflow one `local-action`
warning ("cannot follow workspace-local action ... used by <remote action>")
and records only the remote action under the workflow.

Run on 2026-12-31 at `80644c9`, with the lockfile policy active:

| Workflow | What runs | Run | Result |
| --- | --- | --- | --- |
| `c0-unlisted.yml` | `run:` only; not in the lockfile | 52930965033 | `startup_failure` (control) |
| `g1-docker.yml` | remote action writes a `./` Docker action (`docker://alpine:3.20`) and runs it | 52930984546 | success; "generated docker action ran" |
| `g2-remote.yml` | remote action writes a `./` composite that uses `actions/github-script`, not in the entry | 52931034442 | failure at that step: `lockfile missing pin for actions/github-script@3a2844b…` |
| `g3-remote-declared.yml` | as G2, with `github-script` also in a step that never runs, so it is in the entry | 52931073104 | success; "generated remote child ran" |
| `g4-pypa.yml` | `pypa/gh-action-pypi-publish@7245906` (v1.14.3), empty `dist/` | 52931110685 | the generated Docker action ran (image pulled, container started); the job then failed on "Trusted publishing exchange failure", as expected without `id-token: write` |

Every `g*` run logged "Using locked action versions from the workflow's
lockfile": the entry lists the remote action, so GitHub checks the generated
action's remote actions against it.

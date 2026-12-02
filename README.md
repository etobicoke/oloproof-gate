# Oloproof gate

A GitHub Action that runs an Oloproof project's suite on a pull request, decides the release on its
`release.yaml`, and posts the decision on the pull request: PASS, FAIL, INSUFFICIENT_EVIDENCE or
MANUAL_REVIEW, with an HTML report as an artifact.

```yaml
on: pull_request
permissions: { contents: read, pull-requests: write }
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: etobicoke/oloproof-gate@v1
        with:
          export-key: ${{ secrets.OLOPROOF_EXPORT_KEY }}
```

Inputs: `export-key`, `advisory` (`true` makes a rule that cannot decide yet warn instead of
block), `version` (the pinned `oloproof` release), `python-version` and `github-token`. Output:
`run`, the id of the run decided. A fork's pull request is decided under a throwaway key and keeps
nothing.

The exit code is the gate's: 0 to merge, 1 for FAIL, 3 when the evidence cannot decide yet, 4 for
manual review, 5 when no case produced an output or the run did not complete, 6 when the policy requires people to approve, 2 for a configuration error.

This repository is published from the Oloproof project, where `action.yml` is generated; changes
are made there. Apache-2.0.

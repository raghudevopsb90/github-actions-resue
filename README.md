# github-actions-resue

Reusable Roboshop pipeline. App repositories call it and pass the service name and language.

```yaml
jobs:
  pipeline:
    uses: raghudevopsb90/github-actions-resue/.github/workflows/pipeline.yml@main
    with:
      component: cart
      language: node
```

`language` is one of `node`, `node-build`, `go`, `java`, or `python`.

Pull requests call `pull-request.yml`, which runs compile and unit tests only.

```yaml
jobs:
  checks:
    uses: raghudevopsb90/github-actions-resue/.github/workflows/pull-request.yml@main
    with:
      component: cart
      language: node
```

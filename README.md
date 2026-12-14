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

Set `release: false` to run only compile and unit tests. Image build, push, and deploy are skipped.

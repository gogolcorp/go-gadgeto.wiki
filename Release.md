# Release Action

> File: `.github/workflows/release.yml`

Used to create a new release with 2 inputs:

- branch
- release tag

The used GitHub Action works with 2 steps:

- go build + go test
- generate release with :

  - release name
  - tag name
  - body containing changelogs
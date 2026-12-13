# Contributing

Thanks for helping improve zerohttp. This document describes the common
workflow for all zerohttp-dev repositories. Repository READMEs and Makefiles
list any additional checks for a specific module.

## Before you start

- Search existing issues and pull requests before opening a new one.
- Open an issue to discuss a large change or a public API change before
  writing the implementation. Small fixes and documentation corrections can go
  straight to a pull request.
- Security reports must follow [SECURITY.md](SECURITY.md), not the public
  issue tracker.

## Development

Go 1.27 or newer is required.

Common commands, where the repository provides them:

```bash
make test        # go test -race -count=1 ./...
make lint        # golangci-lint
make pre-commit  # repository hygiene checks
```

Contrib adapters and integration tests use Redis. Some tests run only with
`-tags=integration`; set `REDIS_ADDR`, and for the cluster tests
`REDIS_CLUSTER_ADDR`, to run them. The contrib Makefile also provides
`make workspace`, which wires the modules to a local zerohttp checkout.

Core `zerohttp` keeps the standard library only. New runtime dependencies need
a clear justification and normally belong in `contrib` rather than core.

## Tests

- Add or update tests for every behavior change.
- Run the race detector: `go test -race -count=1 ./...`.
- Cover the success and failure paths for security-relevant changes.
- Keep tests deterministic. Use the existing test helpers rather than sleeps
  where a synchronization mechanism exists.

## Commits and pull requests

- Create a feature branch from `master`; do not commit directly to `master`.
- Keep each commit focused. Write the subject in the imperative mood, for
  example `fix: bound replay memory`, and explain the reason in the body.
- Sign off every commit with `git commit -s`. The sign-off certifies the
  [Developer Certificate of Origin](https://developercertificate.org/); pull
  requests with unsigned commits are not merged.
- Sign every commit with a verified GPG or SSH signature. Branch protection on
  `master` requires verified signatures, so unverified commits cannot be
  merged. GitHub signs commits created through the web interface and by
  Dependabot.
- Open one pull request per logical change. Describe what changed, why, how it
  was tested, and any behavior or API impact.
- Make sure all required CI checks pass. Maintainers merge pull requests after
  review.
- Update documentation, examples, and `doc.go` comments when behavior changes.

## License

Contributions are licensed under the repository's license, MIT unless the
repository says otherwise.

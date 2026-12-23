# Contributing

## Supported Mattermost versions

- **Latest release**: we port to it ourselves, about once a month.
- **Extended Support Releases (ESR)**: we don't port to these, but we gladly accept patches for any ESR line Mattermost still supports.
- **Other older versions**: not accepted. Upgrade to the latest release or an ESR.

## Contributing an ESR patch

1. Generate `patches/mattermost-vX.Y.Z.patch` as described in [Step 1 of the porting guide](docs/porting.md#step-1--regenerate-the-patch-it-will-fail-to-apply-cleanly). Skip the later steps: the Dockerfile, `go.mod` and the rest of the docs keep targeting the latest release.
2. Add a row to the [Compatibility](README.md#compatibility) table, with the Go version from the `go` directive in that tag's `server/go.mod`.
3. Build it with `docker build --build-arg MM_VERSION=X.Y.Z -t mattermost-oidc .` and log in through your identity provider.
4. In the PR, say which identity provider you tested with.

The patch has to build with the current `openid/` module. We don't retest ESR patches when the module changes; if a change breaks one, the README will point to the last commit that builds it.

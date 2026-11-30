# Changelog

## [Unreleased]

### Breaking Changes

- **Moved from the Python `localstack` CLI to [`lstk`](https://github.com/localstack/lstk).** The action installs `lstk` (via npm, or Homebrew as a fallback) instead of `pip install localstack`, and uses it to start LocalStack and to save/load state. The `localstack` command is no longer installed; replace later `localstack pod ...` / `localstack state ...` calls with `lstk save`/`lstk load`/`lstk snapshot`, or install the Python CLI yourself.
- **Local state artifacts are now `<state-name>.snapshot`** instead of `<state-name>.zip`. Loading still accepts `.zip` artifacts saved by earlier versions.
- **`awslocal` is no longer installed.** Use `lstk aws ...` instead of `awslocal ...`; it runs the `aws` CLI (preinstalled on GitHub-hosted runners) against LocalStack and honours `AWS_ENDPOINT_URL`, e.g. for Ephemeral Instances.
- **The startup step writes the `lstk` config file** (`lstk config path`) to pass the image and `configuration` variables to the container. On self-hosted runners this replaces any existing `lstk` config for the runner user.

### Deprecated

- **`install-awslocal` has no effect.** See above.
- **`skip-pull` has no effect.** `lstk start` always checks the registry and falls back to a locally present image if the pull fails.

## [0.3.2]

### Notes

- **First immutable release.** This is the first release published with [GitHub Immutable Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-immutable-releases) enabled on the repository. The `v0.3.2` tag and its assets cannot be modified or deleted, and the release carries a signed attestation. Users are encouraged to pin to `v0.3.2` (or later) for supply-chain hardening.

## [0.3.1]

- Only show `use-pro` deprecation message on top action input ([#67](https://github.com/LocalStack/setup-localstack/pull/67)).

## [0.3.0]

### Breaking Changes

- **`use-pro` now defaults to `true`.** The action will use the `localstack/localstack-pro` image by default. Workflows that relied on the community image without setting `use-pro` will now get the Pro image, which requires a `LOCALSTACK_AUTH_TOKEN`. Set `use-pro: 'false'` explicitly if you need the community image. For newer versions of LocalStack these images are equivalent.

### Deprecated

- **`use-pro` input will be removed in a future release as we are consolidating our docker images**.


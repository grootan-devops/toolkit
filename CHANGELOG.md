# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.6.0] - 2026-12-25

### Added

- Added Python `3.14` next to `3.12`, as `python3.14`. `python` and `python3` stay on `3.12`. `uv` uses it without a
  download for a project whose `.python-version` or `requires-python` asks for `3.14`.

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.6.11` to `2.6.12`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.6.11&to=2.6.12)
- Updated [`adoptium/temurin25-binaries`](https://github.com/adoptium/temurin25-binaries) from [`25.0.4.1+1` to `25.0.5.1+2`](https://github.com/adoptium/temurin25-binaries/releases/tag/jdk-25.0.5.1%2B2)
- Updated [`astral-sh/uv`](https://github.com/astral-sh/uv) from [`0.13.15` to `0.14.0`](https://github.com/astral-sh/uv/releases/tag/0.14.0)
- Updated [`aws/aws-cli`](https://github.com/aws/aws-cli) from [`2.43.3` to `2.44.8`](https://github.com/aws/aws-cli/tree/2.44.8)
- Updated [`betterleaks/betterleaks`](https://github.com/betterleaks/betterleaks) from [`1.10.1` to `2.0.3`](https://github.com/betterleaks/betterleaks/releases/tag/v2.0.3). Its options and config format changed ([guide](https://github.com/betterleaks/betterleaks/blob/v2.0.3/docs/v2_migration.md)): `gitlab-ci-library` and `github-ci-library` need `2.1.0` or later with this image
- Updated [`hadolint/hadolint`](https://github.com/hadolint/hadolint) from [`2.16.1` to `2.17.0`](https://github.com/hadolint/hadolint/releases/tag/v2.17.0)
- Updated [`nodejs/node`](https://github.com/nodejs/node) from [`26.15.0` to `26.15.1`](https://github.com/nodejs/node/releases/tag/v26.15.1)
- Updated [`norwoodj/helm-docs`](https://github.com/norwoodj/helm-docs) from [`1.15.1` to `1.16.1`](https://github.com/norwoodj/helm-docs/releases/tag/v1.16.1)
- Updated [`opentofu/opentofu`](https://github.com/opentofu/opentofu) from [`1.13.11` to `1.13.13`](https://github.com/opentofu/opentofu/releases/tag/v1.13.13)
- Updated `redhat/ubi9-minimal` from `9.9-1796881798` to `9.9-1798010985`
- Updated [`securego/gosec`](https://github.com/securego/gosec) from [`2.30.0` to `2.31.0`](https://github.com/securego/gosec/releases/tag/v2.31.0)
- CI calls the `github-ci-library` `2.0.0` reusable workflows instead of `1.6.0`

## [2.5.0] - 2026-12-14

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.6.9` to `2.6.11`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.6.9&to=2.6.11)
- Updated [`apache/maven`](https://github.com/apache/maven) from [`3.10.2` to `3.10.3`](https://github.com/apache/maven/releases/tag/3.10.3)
- Updated [`aquasecurity/trivy`](https://github.com/aquasecurity/trivy) from [`0.76.2` to `0.77.0`](https://github.com/aquasecurity/trivy/releases/tag/0.77.0)
- Updated [`astral-sh/uv`](https://github.com/astral-sh/uv) from [`0.13.10` to `0.13.15`](https://github.com/astral-sh/uv/releases/tag/0.13.15)
- Updated [`corepack`](https://github.com/nodejs/corepack) from [`0.36.0` to `0.37.0`](https://app.renovatebot.com/package-diff?name=corepack&from=0.36.0&to=0.37.0)
- Updated [`golang/go`](https://github.com/golang/go) from [`1.27.4` to `1.27.5`](https://github.com/golang/go/releases/tag/1.27.5)
- Updated [`golangci/golangci-lint`](https://github.com/golangci/golangci-lint) from [`2.15.0` to `2.16.0`](https://github.com/golangci/golangci-lint/releases/tag/2.16.0)
- Updated [`hadolint/hadolint`](https://github.com/hadolint/hadolint) from [`2.15.1` to `2.16.1`](https://github.com/hadolint/hadolint/releases/tag/2.16.1)
- Updated [`hashicorp/terraform`](https://github.com/hashicorp/terraform) from [`1.17.2` to `1.17.3`](https://github.com/hashicorp/terraform/releases/tag/1.17.3)
- Updated [`helm/helm`](https://github.com/helm/helm) from [`4.3.2` to `4.3.3`](https://github.com/helm/helm/releases/tag/4.3.3)
- Updated [`koalaman/shellcheck`](https://github.com/koalaman/shellcheck) from [`0.11.0` to `0.12.0`](https://github.com/koalaman/shellcheck/releases/tag/0.12.0)
- Updated [`mikefarah/yq`](https://github.com/mikefarah/yq) from [`4.54.3` to `4.55.1`](https://github.com/mikefarah/yq/releases/tag/4.55.1)
- Updated [`nodejs/node`](https://github.com/nodejs/node) from [`26.13.1` to `26.15.0`](https://github.com/nodejs/node/releases/tag/26.15.0)
- Updated [`norwoodj/helm-docs`](https://github.com/norwoodj/helm-docs) from [`1.14.2` to `1.15.1`](https://github.com/norwoodj/helm-docs/releases/tag/1.15.1)
- Updated [`opentofu/opentofu`](https://github.com/opentofu/opentofu) from [`1.13.10` to `1.13.11`](https://github.com/opentofu/opentofu/releases/tag/1.13.11)
- Updated `redhat/ubi9-minimal` from `9.9-1795198179` to `9.9-1796881798`

## [2.4.0] - 2026-12-07

### Added

- Added `aws/aws-cli` `2.43.3`

## [2.3.0] - 2026-11-30

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.6.8` to `2.6.9`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.6.8&to=2.6.9)
- Updated [`apache/maven`](https://github.com/apache/maven) from [`3.10.1` to `3.10.2`](https://github.com/apache/maven/releases/tag/3.10.2)
- Updated [`astral-sh/uv`](https://github.com/astral-sh/uv) from [`0.13.9` to `0.13.10`](https://github.com/astral-sh/uv/releases/tag/0.13.10)
- Updated [`docker/buildx-bin`](https://github.com/docker/buildx) from `0.39.0` to `0.39.1`
- Updated [`helm-unittest/helm-unittest`](https://github.com/helm-unittest/helm-unittest) from [`1.2.1` to `1.3.0`](https://github.com/helm-unittest/helm-unittest/releases/tag/1.3.0)
- Updated [`opentofu/opentofu`](https://github.com/opentofu/opentofu) from [`1.13.9` to `1.13.10`](https://github.com/opentofu/opentofu/releases/tag/1.13.10)
- Updated `redhat/ubi9-minimal` from `9.9-1795001629` to `9.9-1795198179`

## [2.2.0] - 2026-11-19

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.6.6` to `2.6.8`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.6.6&to=2.6.8)
- Updated [`apache/maven`](https://github.com/apache/maven) from [`3.10.0` to `3.10.1`](https://github.com/apache/maven/releases/tag/3.10.1)
- Updated [`astral-sh/uv`](https://github.com/astral-sh/uv) from [`0.13.7` to `0.13.9`](https://github.com/astral-sh/uv/releases/tag/0.13.9)
- Updated [`betterleaks/betterleaks`](https://github.com/betterleaks/betterleaks) from [`1.10.0` to `1.10.1`](https://github.com/betterleaks/betterleaks/releases/tag/1.10.1)
- Updated [`docker/buildx-bin`](https://github.com/docker/buildx) from `0.38.2` to `0.39.0`
- Updated [`golang/go`](https://github.com/golang/go) from [`1.27.3` to `1.27.4`](https://github.com/golang/go/releases/tag/1.27.4)
- Updated [`hashicorp/terraform`](https://github.com/hashicorp/terraform) from [`1.17.1` to `1.17.2`](https://github.com/hashicorp/terraform/releases/tag/1.17.2)
- Updated [`helm/helm`](https://github.com/helm/helm) from [`4.3.1` to `4.3.2`](https://github.com/helm/helm/releases/tag/4.3.2)
- Updated [`mikefarah/yq`](https://github.com/mikefarah/yq) from [`4.54.2` to `4.54.3`](https://github.com/mikefarah/yq/releases/tag/4.54.3)
- Updated [`nodejs/node`](https://github.com/nodejs/node) from [`26.13.0` to `26.13.1`](https://github.com/nodejs/node/releases/tag/26.13.1)
- Updated [`npm`](https://github.com/npm/cli) from [`12.2.2` to `12.2.3`](https://app.renovatebot.com/package-diff?name=npm&from=12.2.2&to=12.2.3)
- Updated `redhat/ubi9-minimal` from `9.8-1793862054` to `9.9-1795001629`
- Updated [`terraform-docs/terraform-docs`](https://github.com/terraform-docs/terraform-docs) from [`0.24.0` to `0.25.1`](https://github.com/terraform-docs/terraform-docs/releases/tag/0.25.1)
- Updated [`terraform-linters/tflint`](https://github.com/terraform-linters/tflint) from [`0.65.0` to `0.66.0`](https://github.com/terraform-linters/tflint/releases/tag/0.66.0)

## [2.1.0] - 2026-11-07

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.6.3` to `2.6.6`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.6.3&to=2.6.6)
- Updated [`aquasecurity/trivy`](https://github.com/aquasecurity/trivy) from [`0.76.1` to `0.76.2`](https://github.com/aquasecurity/trivy/releases/tag/0.76.2)
- Updated [`astral-sh/uv`](https://github.com/astral-sh/uv) from [`0.13.5` to `0.13.7`](https://github.com/astral-sh/uv/releases/tag/0.13.7)
- Updated [`betterleaks/betterleaks`](https://github.com/betterleaks/betterleaks) from [`1.9.0` to `1.10.0`](https://github.com/betterleaks/betterleaks/releases/tag/1.10.0)
- Updated [`docker/buildx-bin`](https://github.com/docker/buildx) from `0.38.1` to `0.38.2`
- Updated [`hashicorp/terraform`](https://github.com/hashicorp/terraform) from [`1.17.0` to `1.17.1`](https://github.com/hashicorp/terraform/releases/tag/1.17.1)
- Updated [`mikefarah/yq`](https://github.com/mikefarah/yq) from [`4.54.1` to `4.54.2`](https://github.com/mikefarah/yq/releases/tag/4.54.2)
- Updated [`nodejs/node`](https://github.com/nodejs/node) from [`26.12.1` to `26.13.0`](https://github.com/nodejs/node/releases/tag/26.13.0)
- Updated [`npm`](https://github.com/npm/cli) from [`12.2.1` to `12.2.2`](https://app.renovatebot.com/package-diff?name=npm&from=12.2.1&to=12.2.2)
- Updated [`opentofu/opentofu`](https://github.com/opentofu/opentofu) from [`1.13.2` to `1.13.9`](https://github.com/opentofu/opentofu/releases/tag/1.13.9)
- Updated `redhat/ubi9-minimal` from `9.8-1792742033` to `9.8-1793862054`

## [2.0.1] - 2026-10-24

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.6.2` to `2.6.3`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.6.2&to=2.6.3)
- Updated `redhat/ubi9-minimal` from `9.8-1791898448` to `9.8-1792742033`

## [2.0.0] - 2026-10-23

### Changed

- Updated [`@biomejs/biome`](https://github.com/biomejs/biome) from [`2.5.14` to `2.6.2`](https://app.renovatebot.com/package-diff?name=%40biomejs%2Fbiome&from=2.5.14&to=2.6.2)
- Updated [`apache/maven`](https://github.com/apache/maven) from [`3.9.16` to `3.10.0`](https://github.com/apache/maven/releases/tag/3.10.0)
- Updated [`aquasecurity/trivy`](https://github.com/aquasecurity/trivy) from [`0.74.0` to `0.76.1`](https://github.com/aquasecurity/trivy/releases/tag/0.76.1)
- Updated [`astral-sh/uv`](https://github.com/astral-sh/uv) from [`0.12.17` to `0.13.5`](https://github.com/astral-sh/uv/releases/tag/0.13.5)
- Updated [`betterleaks/betterleaks`](https://github.com/betterleaks/betterleaks) from [`1.8.1` to `1.9.0`](https://github.com/betterleaks/betterleaks/releases/tag/1.9.0)
- Updated [`docker/buildx-bin`](https://github.com/docker/buildx) from `0.37.1` to `0.38.1`
- Updated [`golang/go`](https://github.com/golang/go) from [`1.27.1` to `1.27.3`](https://github.com/golang/go/releases/tag/1.27.3)
- Updated [`golangci/golangci-lint`](https://github.com/golangci/golangci-lint) from [`2.13.2` to `2.15.0`](https://github.com/golangci/golangci-lint/releases/tag/2.15.0)
- Updated [`hashicorp/terraform`](https://github.com/hashicorp/terraform) from [`1.16.3` to `1.17.0`](https://github.com/hashicorp/terraform/releases/tag/1.17.0)
- Updated [`helm-unittest/helm-unittest`](https://github.com/helm-unittest/helm-unittest) from [`1.1.2` to `1.2.1`](https://github.com/helm-unittest/helm-unittest/releases/tag/1.2.1)
- Updated [`helm/helm`](https://github.com/helm/helm) from [`4.3.0` to `4.3.1`](https://github.com/helm/helm/releases/tag/4.3.1)
- Updated [`mikefarah/yq`](https://github.com/mikefarah/yq) from [`4.53.6` to `4.54.1`](https://github.com/mikefarah/yq/releases/tag/4.54.1)
- Updated [`nodejs/node`](https://github.com/nodejs/node) from [`24.21.0` to `26.12.1`](https://github.com/nodejs/node/releases/tag/26.12.1)
- Updated [`npm`](https://github.com/npm/cli) from [`12.0.2` to `12.2.1`](https://app.renovatebot.com/package-diff?name=npm&from=12.0.2&to=12.2.1)
- Updated [`opentofu/opentofu`](https://github.com/opentofu/opentofu) from [`1.12.6` to `1.13.2`](https://github.com/opentofu/opentofu/releases/tag/1.13.2)
- Updated `redhat/ubi9-minimal` from `9.8-1789546276` to `9.8-1791898448`
- Updated [`securego/gosec`](https://github.com/securego/gosec) from [`2.29.0` to `2.30.0`](https://github.com/securego/gosec/releases/tag/2.30.0)
- Updated [`terraform-linters/tflint`](https://github.com/terraform-linters/tflint) from [`0.64.0` to `0.65.0`](https://github.com/terraform-linters/tflint/releases/tag/0.65.0)

## [1.2.0] - 2026-10-22

### Changed

- Updated CI library to `1.6.0`

## [1.1.0] - 2026-09-22

### Changed

- Pinned the GitHub Actions build, verification, and release workflows to `github-ci-library` 1.0.0.
- Prepared the 1.1.0 release metadata for the Docker E2E toolkit.

## [1.0.0] - 2026-09-19

### Added

- Initial toolkit Docker E2E project.

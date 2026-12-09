<div align="center">
  <h1>cloudformation-docker</h1>
  <p>CloudFormation tooling Docker image for development and CI/CD.</p>
  <p>
    <!-- CI -->
    <a href="https://github.com/hansohn/cloudformation-docker/actions/workflows/docker.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/hansohn/cloudformation-docker/docker.yml?branch=main&label=CI&style=for-the-badge"></a>
    <!-- Tag -->
    <a href="https://github.com/hansohn/cloudformation-docker/tags"><img alt="Tag" src="https://img.shields.io/github/v/tag/hansohn/cloudformation-docker?sort=semver&style=for-the-badge"></a>
    <!-- Docker Pulls -->
    <a href="https://hub.docker.com/r/hansohn/cloudformation"><img alt="Docker Pulls" src="https://img.shields.io/docker/pulls/hansohn/cloudformation.svg?style=for-the-badge"></a>
    <!-- Docker Image Size -->
    <a href="https://hub.docker.com/r/hansohn/cloudformation"><img alt="Image Size" src="https://img.shields.io/docker/image-size/hansohn/cloudformation/latest.svg?style=for-the-badge"></a>
    <!-- License -->
    <a href="https://github.com/hansohn/cloudformation-docker/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/hansohn/cloudformation-docker?style=for-the-badge"></a>
  </p>
  <p>
    <a href="#quick-start">Quick Start</a> •
    <a href="#usage">Usage</a> •
    <a href="#development">Development</a> •
    <a href="#contributing">Contributing</a>
  </p>
</div>

## Overview

A small, multi-arch Docker image with the tooling needed to lint, validate and
deploy AWS CloudFormation. It is the CloudFormation counterpart to
[`terraform-aws`](https://github.com/hansohn/terraform-aws-docker). Use it for
local development (`make dev`) and in CI. Tool versions are pinned in the
Dockerfile and kept current through dependency-update PRs. The image is rebuilt
and published to Docker Hub weekly to pick up base-image security patches.

## Highlights

- **[AWS CLI v2](https://docs.aws.amazon.com/cli/)** // Deploy stacks and StackSets, and run `validate-template`
- **[cfn-lint](https://github.com/aws-cloudformation/cfn-lint)** // Lint CloudFormation templates
- **[rain](https://github.com/aws-cloudformation/rain)** // CloudFormation CLI and formatter (`rain fmt`, `rain deploy`)
- **[cfn-guard](https://github.com/aws-cloudformation/cloudformation-guard)** // Policy-as-code validation (`cfn-guard validate`)
- **Everyday tools** // `git`, `jq`, `bash` and `vim` for scripts and CI
- **Multi-platform** // `linux/amd64` and `linux/arm64`, with provenance attestations and an SBOM

The AWS CLI installer is PGP-verified against the AWS CLI Team key at build
time. `cfn-guard` is bundled on `amd64` and `arm64`, and skipped on
architectures without a published binary, so multi-arch builds still pass.

## Prerequisites

- Docker 20.10 or later
- Docker Buildx with BuildKit (required for multi-platform builds and the
  automatic platform args the Dockerfile relies on)
- For `make lint` only: [yamllint](https://yamllint.readthedocs.io/),
  [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://docs.zizmor.sh/)

## Quick Start

```bash
# Pull and run the latest version
docker pull hansohn/cloudformation:latest
docker run -it --rm hansohn/cloudformation:latest aws --version

# Run with your templates mounted
docker run -it --rm -v $(pwd):/workspace -w /workspace hansohn/cloudformation:latest cfn-lint templates/*.yaml
```

## Usage

Run a shell in the latest published image:

```bash
docker run -it --rm hansohn/cloudformation:latest /bin/bash
```

### Tags

Docker images are tagged based on the pinned version of the AWS CLI they
include. The other bundled tools (`cfn-lint`, `rain`, `cfn-guard`) are pinned
independently. A bump to one of those does not change the version; it
republishes the existing tags with the newer tool inside.

```
# tag formats (for a pinned AWS CLI version of e.g. 2.36.40)
hansohn/cloudformation:latest    the currently published release
hansohn/cloudformation:2         the 2.x.x line
hansohn/cloudformation:2.36      the 2.36.x line
hansohn/cloudformation:2.36.40   the exact version
```

For reproducibility, pin by digest (`hansohn/cloudformation@sha256:...`); every
image ships provenance attestations and an SBOM bound to that digest.

### Platform Support

This image supports multiple platforms:

- `linux/amd64` (x86_64)
- `linux/arm64` (ARM64/Apple Silicon)

Docker will automatically pull the correct architecture for your system.

### Examples

#### Lint Templates

```bash
docker run -it --rm -v $(pwd):/workspace -w /workspace \
  hansohn/cloudformation:latest cfn-lint templates/*.yaml
```

#### Validate Against the CloudFormation API

Needs AWS credentials:

```bash
docker run -it --rm -v $(pwd):/workspace -w /workspace -v ~/.aws:/root/.aws \
  hansohn/cloudformation:latest \
  aws cloudformation validate-template --template-body file://templates/stack.yaml
```

#### Format Templates

```bash
docker run -it --rm -v $(pwd):/workspace -w /workspace \
  hansohn/cloudformation:latest rain fmt --write templates/stack.yaml
```

#### Validate Policy Rules

```bash
docker run -it --rm -v $(pwd):/workspace -w /workspace \
  hansohn/cloudformation:latest \
  cfn-guard validate --data templates/ --rules rules/
```

## Configuration

Tool versions are pinned in the [Dockerfile](Dockerfile) and kept current
through automated dependency-update PRs. For a local build you can override any
of them on the command line to target a specific version:

- AWSCLI_VERSION
- CFN_LINT_VERSION
- RAIN_VERSION
- CFN_GUARD_VERSION

```bash
# build against a specific cfn-lint version
CFN_LINT_VERSION=1.20.0 make docker/build

# build for several platforms
DOCKER_PLATFORMS=linux/amd64,linux/arm64 make docker/build
```

> **Note:** Builds require BuildKit (the default in modern Docker). The Dockerfile uses
> BuildKit's automatic `TARGETARCH` arg, so `DOCKER_BUILDKIT=0` is not
> supported.

Further CloudFormation tools can be added to the Dockerfile with the same
pinned-ARG and Renovate pattern, for example
[`cfn-nag`](https://github.com/stelligent/cfn_nag) for security linting.

## Development

```bash
make         # hadolint, build and run the local image (same as make dev)
make lint    # run yamllint, actionlint and zizmor
make help    # list targets
```

```bash
Available targets:

  clean                               Clean everything
  dev                                 Initialize development environment
  docker/build                        Docker build image
  docker/check                        Check if Docker daemon is running
  docker/clean                        Docker clean build images
  docker/lint                         Lint Dockerfile
  docker/push                         Docker push image
  docker/run                          Docker run image
  help                                Help screen
  help/all                            Display help for all targets
  help/short                          This help short screen
  lint                                Run all linters
  lint/actions                        Lint and audit GitHub Actions workflows
  lint/yaml                           Lint YAML files
```

> **Tip:** Add a `## Help text` comment above a target to list it in `make help`.

### Build & Refresh Schedule

Images are automatically:

- **Built and linted** on every push, including `main` (multi-platform, without publishing)
- **Published** when a version tag is pushed
- **Refreshed** every Monday at 07:17 UTC, rebuilding `main` so merged dependency updates and base-image security patches reach Docker Hub

Pushes to `main` are built for verification but not published. Merged
dependency updates ship on the next weekly refresh, or immediately if you cut
a release tag.

## Security

To report a vulnerability, see the [Security Policy](https://github.com/hansohn/.github/blob/HEAD/SECURITY.md).
Do not open a public issue.

- Images include provenance attestations and an SBOM (Software Bill of Materials)
- Published images are scanned for vulnerabilities with Trivy
- The AWS CLI installer signature is verified at build time

## Related Images

This image is one of a family of infrastructure-tooling images built from
the same Makefile, workflow and Renovate pattern. `terraform-docker` and
`cloudformation-docker` each build directly from Debian; the four
cloud-specific Terraform images layer on top of `hansohn/terraform`.

| Provider | Repo | Image |
| :------: | ---- | ----- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" alt="Terraform" width="20" height="20"> | [terraform-docker](https://github.com/hansohn/terraform-docker) | [`hansohn/terraform`](https://hub.docker.com/r/hansohn/terraform) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-plain.svg" alt="AWS" width="20" height="20"> | [terraform-aws-docker](https://github.com/hansohn/terraform-aws-docker) | [`hansohn/terraform-aws`](https://hub.docker.com/r/hansohn/terraform-aws) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" alt="Azure" width="20" height="20"> | [terraform-azure-docker](https://github.com/hansohn/terraform-azure-docker) | [`hansohn/terraform-azure`](https://hub.docker.com/r/hansohn/terraform-azure) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/digitalocean/digitalocean-original.svg" alt="DigitalOcean" width="20" height="20"> | [terraform-digitalocean-docker](https://github.com/hansohn/terraform-digitalocean-docker) | [`hansohn/terraform-digitalocean`](https://hub.docker.com/r/hansohn/terraform-digitalocean) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" width="20" height="20"> | [terraform-google-docker](https://github.com/hansohn/terraform-google-docker) | [`hansohn/terraform-google`](https://hub.docker.com/r/hansohn/terraform-google) |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-plain.svg" alt="AWS" width="20" height="20"> | [cloudformation-docker](https://github.com/hansohn/cloudformation-docker) | [`hansohn/cloudformation`](https://hub.docker.com/r/hansohn/cloudformation) |

## Contributing

Contributions are welcome. See the [Contributing Guide](.github/CONTRIBUTING.md)
for the full workflow. Use Conventional Commit PR titles, which CI checks.

- Report bugs via [Bug Reports](https://github.com/hansohn/cloudformation-docker/issues/new?template=bug-report.yml)
- Request features via [Feature Requests](https://github.com/hansohn/cloudformation-docker/issues/new?template=feature-request.yml)
- Ask for help via [Support Requests](https://github.com/hansohn/cloudformation-docker/issues/new?template=support-request.yml)
- Follow the [Code of Conduct](https://github.com/hansohn/.github/blob/HEAD/CODE_OF_CONDUCT.md)

## License

Apache-2.0. See [LICENSE](LICENSE).

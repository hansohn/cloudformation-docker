# Contributing to cloudformation-docker

Thank you for your interest in contributing to cloudformation-docker! This document provides guidelines and instructions for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Reporting Issues](#reporting-issues)

## Code of Conduct

This project adheres to a [Code of Conduct](https://github.com/hansohn/.github/blob/HEAD/CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [conduct@hansohn.io](mailto:conduct@hansohn.io).

## Getting Started

Before you begin contributing, please:

1. Read the [README.md](../README.md) to understand the project
2. Check existing [issues](https://github.com/hansohn/cloudformation-docker/issues) and [pull requests](https://github.com/hansohn/cloudformation-docker/pulls)
3. Ask questions with a [Support Request](https://github.com/hansohn/cloudformation-docker/issues/new?template=support-request.yml)

## Development Setup

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed and running
- [Make](https://www.gnu.org/software/make/) installed
- [Git](https://git-scm.com/) for version control
- [yamllint](https://yamllint.readthedocs.io/), [actionlint](https://github.com/rhysd/actionlint)
  and [zizmor](https://docs.zizmor.sh/) for `make lint`

### Local Development

1. **Fork and clone the repository:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/cloudformation-docker.git
   cd cloudformation-docker
   ```

2. **Lint the repository:**
   ```bash
   make help   # list targets
   make lint   # yamllint, actionlint and zizmor
   ```

3. **Lint, build and run the image:**
   ```bash
   make dev    # docker/lint, docker/build and docker/run
   ```

## How to Contribute

### Types of Contributions

We welcome various types of contributions:

- **Bug fixes**: Fix issues or unexpected behavior
- **Feature additions**: Add new utilities or capabilities
- **Documentation improvements**: Enhance or clarify documentation
- **CI/CD improvements**: Optimize workflows and automation
- **Testing**: Add or improve test coverage

### Workflow

1. Create a new branch from `main`:
   ```bash
   git checkout -b <type>/<short-description>   # e.g. feat/add-cfn-nag
   ```

2. Make your changes following our [coding standards](#coding-standards)

3. Test your changes locally:
   ```bash
   make lint
   make dev
   ```

4. Commit your changes using [Conventional Commits](https://www.conventionalcommits.org/):
   ```bash
   git commit -m "feat: add cfn-nag"
   ```

5. Push to your fork and submit a pull request

## Coding Standards

### Dockerfile Best Practices

- Pin versions for all installed packages when possible
- Use multi-stage builds to minimize image size
- Follow [Docker best practices](https://docs.docker.com/develop/dev-best-practices/)
- Add comments to explain complex commands
- Group related commands using `&&` to reduce layers

### Makefile Conventions

- Use descriptive target names
- Add comments for complex targets
- Include help text using `## Help text` format
- Maintain consistent formatting and indentation

### GitHub Actions Workflows

- Pin actions by commit SHA, with the version in a comment (Renovate keeps them current)
- Set `persist-credentials: false` on checkouts and keep permissions minimal
- Add timeout protection to jobs
- Include descriptive job and step names
- Use caching where appropriate

## Testing

### Local Testing

Before submitting a PR, ensure:

1. **YAML and workflows pass linting:**
   ```bash
   make lint
   ```

2. **Dockerfile passes linting:**
   ```bash
   make docker/lint
   ```

3. **Image builds successfully:**
   ```bash
   make docker/build
   ```

4. **All utilities are accessible:**
   ```bash
   make docker/run
   # Inside container:
   aws --version
   cfn-lint --version
   rain --version
   cfn-guard --version
   ```

5. **Check for security vulnerabilities** (if possible)

### CI/CD Testing

Every branch push automatically runs:
- yamllint, actionlint and zizmor on YAML and workflows
- Dockerfile linting with hadolint
- Multi-platform builds (linux/amd64, linux/arm64), with provenance attestations and SBOM generation

Pull requests also get a Conventional Commits check on the PR title.

Published images (on tagged releases and scheduled refreshes) additionally get:
- A Trivy vulnerability scan of the pushed image

## Pull Request Process

1. **Before submitting:**
   - Ensure your code follows the coding standards
   - Test your changes locally
   - Update documentation if needed

2. **PR Title and Description:**
   - Use a [Conventional Commits](https://www.conventionalcommits.org/) title (e.g. `feat: add cfn-nag`). CI checks it.
   - Follow the PR template structure (what, why, references)
   - Link related issues using `closes #123` or `relates to #456`

3. **PR Checklist:**
   - [ ] My code follows the project's style guidelines
   - [ ] I have tested my changes locally
   - [ ] I have updated documentation if needed
   - [ ] All CI checks are passing
   - [ ] I have added comments to complex code sections

4. **Review Process:**
   - Maintainers will review your PR
   - Address any feedback or requested changes
   - Once approved, a maintainer will merge your PR

5. **After Merge:**
   - Your changes ship in the next scheduled build, or sooner if a release tag is pushed
   - Images are refreshed every Monday at 07:17 UTC

## Reporting Issues

### Bug Reports

Use the [Bug Report template](https://github.com/hansohn/cloudformation-docker/issues/new?template=bug-report.yml) and include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Docker version, image tag)
- Relevant logs or error messages

### Feature Requests

Use the [Feature Request template](https://github.com/hansohn/cloudformation-docker/issues/new?template=feature-request.yml) and describe:
- The problem or use case
- Proposed solution
- Alternative approaches considered
- Additional context or examples

### Support Requests

Use the [Support Request template](https://github.com/hansohn/cloudformation-docker/issues/new?template=support-request.yml) for:
- Questions about usage
- Help with configuration
- General inquiries

## Security

If you discover a security vulnerability, please follow our [Security Policy](https://github.com/hansohn/.github/blob/HEAD/SECURITY.md) and report it to [security@hansohn.io](mailto:security@hansohn.io). Do not create a public issue.

## License

By contributing to this project, you agree that your contributions will be licensed under the same license as the project (see [LICENSE](../LICENSE)).

## Questions?

- Open a [Support Request](https://github.com/hansohn/cloudformation-docker/issues/new?template=support-request.yml)
- Check existing [Issues](https://github.com/hansohn/cloudformation-docker/issues)
- Review the [README](../README.md)

Thank you for contributing! 🎉

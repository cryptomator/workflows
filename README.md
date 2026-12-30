# Workflows

Reusable GitHub Actions workflows for Cryptomator.

## Maven Release

[`maven-release.yml`](.github/workflows/maven-release.yml) releases a Maven library when a version tag is pushed:

1. Check that the version in the `pom.xml` matches the tag, build and test it, and calculate the checksums of its jars.
2. Wait for approval.
3. Attest the checksums.
4. In parallel, deploy to Maven Central and GitHub Packages. Each job first checks that its own build produces the attested jars, and publishes nothing if it does not.
5. Create a GitHub prerelease.

The workflow never changes the version. Set it in the `pom.xml` before tagging, including pre-release suffixes: the tag `1.2.0-beta1` needs the project version `1.2.0-beta1`.

### Usage

First create the environment `release` in the library's repository (Settings → Environments):

- Required reviewers: the people or teams that may approve a release.
- Deployment branches and tags: "Selected branches and tags" with a single rule of type **tag**, pattern `*`.

The workflow fails if the environment is missing or has no required reviewers. It does not check the tag rule.

The environment contains no secrets. The release secrets are organization secrets, passed on by the calling workflow.

Then add `.github/workflows/release.yml` to the library:

```yaml
name: Release
on:
  push:
    tags:
      - '*'

jobs:
  release:
    uses: cryptomator/workflows/.github/workflows/maven-release.yml@<commit SHA> # <version>
    permissions:
      contents: read
      actions: read
      packages: write
      id-token: write
      attestations: write
      artifact-metadata: write
    with:
      java-version: '25'
    secrets:
      MAVEN_CENTRAL_USERNAME: ${{ secrets.MAVEN_CENTRAL_USERNAME }}
      MAVEN_CENTRAL_PASSWORD: ${{ secrets.MAVEN_CENTRAL_PASSWORD }}
      RELEASES_GPG_PASSPHRASE: ${{ secrets.RELEASES_GPG_PASSPHRASE }}
      RELEASES_GPG_PRIVATE_KEY: ${{ secrets.RELEASES_GPG_PRIVATE_KEY }}
      CRYPTOBOT_RELEASE_TOKEN: ${{ secrets.CRYPTOBOT_RELEASE_TOKEN }}
```

Always pin the workflow to a commit SHA, because it receives the release secrets.

Then remove the release job and the tag handling from the library's existing build workflow and restrict its `push` trigger to branches (`branches: ['**']`). Otherwise both workflows publish the same version.

To run further tests before a release, e.g. on other operating systems, put them into a job of the calling workflow and add `needs: [<that job>]` to the `release` job. If they cover everything, set `skip-tests: true`.

### Inputs

| Input | Default | Description |
|---|---|---|
| `java-version` | (required) | Temurin JDK version |
| `runner` | `ubuntu-latest` | Runner for the jobs that run Maven |
| `jars` | `target/*.jar` | Globs of the published jars; multi-module projects list one per published module |
| `skip-tests` | `false` | Skip the tests in the build job |
| `artifact-id` | repository name | artifactId shown in the release notes |

### Requirements

- The Maven wrapper is checked in and uses Maven 3.10 or newer.
- The POM has the profiles `sign`, `deploy-central` and `deploy-github`.
- The build is reproducible: given the same `project.build.outputTimestamp`, two builds produce identical jars.
- The organization variable `RELEASES_GPG_KEY_FINGERPRINT` is available to the library.

### Verifying an artifact

The attestation is signed by the shared workflow, not by the library's repository, so the signer has to be named:

```shell
gh attestation verify <jar> --repo cryptomator/<library> --signer-repo cryptomator/workflows
```

## Dependency Check

[`dependency-check.yml`](.github/workflows/dependency-check.yml) checks the dependencies of a Maven project for known vulnerabilities with [OWASP Dependency-Check](https://github.com/dependency-check/DependencyCheck). If it finds any, it uploads a report. The run itself only fails if it was triggered by a push, e.g. to a release branch.

### Usage

Add `.github/workflows/dependency-check.yml` to the project:

```yaml
name: OWASP Maven Dependency Check
on:
  schedule:
    - cron: '0 10 * * 0'
  push:
    branches:
      - 'release/**'
      - 'hotfix/**'
  workflow_dispatch:

jobs:
  check-dependencies:
    permissions:
      contents: read
    uses: cryptomator/workflows/.github/workflows/dependency-check.yml@<commit SHA> # <version>
    with:
      java-version: 25
    secrets:
      nvd-api-key: ${{ secrets.NVD_API_KEY }}
      sonatype-guide-pat: ${{ secrets.SONATYPE_GUIDE_PAT }}
```

A `suppression.xml` in the root of the project is used automatically. For a different file, set `suppression-path`; the run fails if that file does not exist. All inputs are described in the workflow file.

### Plugin updates

[`update-dependency-check.yml`](.github/workflows/update-dependency-check.yml) looks for a new version of the plugin once a month and opens a pull request for it.

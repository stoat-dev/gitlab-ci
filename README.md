# Stoat CI

Stoat provides GitLab CI/CD components for tracking and reporting artifacts across your pipeline. Automatically generate a summary table of build artifacts with links and status indicators, posted as comments on merge requests or commits.

## Installation

### 1. Add Components to Your Pipeline

Include the components in `.gitlab-ci.yml`, and add a `report` stage:

```yaml
include:
  - component: gitlab.com/stoat-dev/ci/collect@main
  - component: gitlab.com/stoat-dev/ci/report@main
    inputs:
      api_token: $GITLAB_API_TOKEN

stages:
  # ...
  - report
```

### 2. Create a GitLab Access Token

1. Go to your project's **Settings → Access Tokens**
2. Create a new token with `api` scope.
3. Copy the generated token.
4. Go to **Settings → CI/CD → Variables**
5. Add a new variable:
  - **Key**: `GITLAB_API_TOKEN`
  - **Value**: [paste your token]
  - **Type**: Variable
  - **Flags**: **DO NOT** check "Protect variable" (unless you only want it to run on protected branches)
  - **Flags**: Check "Mask variable" to hide it in logs

### 4. Track Your Artifacts

For each job that produces artifacts you want to track, extend `.stoat-collect` and set the required variables:

```yaml
build-frontend:
  stage: build
  extends: .stoat-collect
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
  variables:
    ARTIFACT_NAME: "Frontend Build"
    ARTIFACT_PATH: "dist/index.html"

build-backend:
  stage: build
  extends: .stoat-collect
  script:
    - go build
  artifacts:
    paths:
      - bin/
  variables:
    ARTIFACT_NAME: "Backend Binary"
    ARTIFACT_PATH: "bin/server"
```

## Configuration

### Reporter Options

Customize the reporter behavior with inputs:

```yaml
include:
  - component: gitlab.com/stoat-dev/ci/report@main
    inputs:
      api_token: $GITLAB_API_TOKEN
      job-name: "artifact-report"          # Custom job name (default: "stoat-report")
      stage: report                        # Stage to run in (default: "report")
      mr_comment: true                     # Post to MR (default: true)
      commit_comment: false                # Post to commit (default: false)
```

**Note:** If both `mr_comment` and `commit_comment` are enabled, the commit comment will be skipped when running in an MR context to avoid duplicates.

### Collector Variables

Each job using `.stoat-collect` requires:

- `ARTIFACT_NAME`: Display name for the artifact in the report
- `ARTIFACT_PATH`: Path to the artifact file (used to generate the link)

## Example Output

The reporter generates a comment like this on your merge request:

### Artifacts

| Name | Commit | Status |
| :---- | :----: | :----: |
| Frontend Build | `a1b2c3d` | ✅ |
| Backend Binary | `a1b2c3d` | ✅ |

Powered by [Stoat ↗︎️](https://stoat.dev)

## Support

- **Issues**: [gitlab.com/stoat-dev/ci/issues](https://gitlab.com/stoat-dev/ci/-/issues)
- **Website**: [stoat.dev](https://stoat.dev)

## License

[MIT](./LICENSE)

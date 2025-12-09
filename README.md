# Stoat CI for GitLab (Alpha)

Stoat provides GitLab CI/CD components for tracking and reporting artifacts across your pipeline. Automatically generate a summary table of build artifacts with links and status indicators, posted as comments on merge requests or commits.

Live demo: [link](https://gitlab.com/stoat-dev/ci/-/merge_requests/4)

Latest version: %{latest_tag}

> [!note]
> Stoat CI for GitLab is in alpha stage. The overall design and interfaces are subject to change based on user feedback.

## Installation

### 1. Add Components to Your Pipeline

Include the components in `.gitlab-ci.yml` and define the artifacts you want to track:

```yaml
include:
  - component: gitlab.com/stoat-dev/ci/collect@%{latest_tag}
    inputs:
      artifacts:
        - name: "Frontend Build"
          path: "dist/index.html"
        - name: "Backend Binary"
          path: "bin/server"
        - name: "Test Coverage"
          path: "coverage/index.html"
  - component: gitlab.com/stoat-dev/ci/report@%{latest_tag}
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

### 3. Track Your Artifacts

For each job that produces artifacts, simply extend `.stoat-collect`:

```yaml
build-frontend:
  stage: build
  extends: .stoat-collect
  script:
    - npm run build
  artifacts:
    paths:
      - dist/

build-backend:
  stage: build
  extends: .stoat-collect
  script:
    - go build
  artifacts:
    paths:
      - bin/

test-suite:
  stage: test
  extends: .stoat-collect
  script:
    - npm test
  artifacts:
    paths:
      - coverage/
```

**That's it!** Each job automatically reports any artifacts that match the paths you defined in the component inputs.

> [!note]
> The path defined in Stoat collect component points to the entrypoint of the artifact,
> while the job's artifact path should include the entire directory containing all relevant files.
> For example, for test coverage report, the job's artifact path is `coverage/lcov-report`,
> and the Stoat collect path is `coverage/lcov-report/index.html`.

## Configuration

### Artifact Configuration

Define all artifacts you want to track in the `collect` component inputs:

```yaml
include:
  - component: gitlab.com/stoat-dev/ci/collect@%{latest_tag}
    inputs:
      artifacts:
        - name: "Frontend Build"
          path: "dist/index.html"
        - name: "Backend Binary"
          path: "bin/server"
        - name: "Test Coverage"
          path: "coverage/index.html"
        - name: "API Documentation"
          path: "docs/api/index.html"
```

**How it works:**
- Jobs extending `.stoat-collect` check which artifacts exist in their workspace
- Only artifacts that actually exist are reported
- Multiple jobs can produce different artifacts from the same list

### Reporter Options

Customize the reporter behavior with inputs:

```yaml
include:
  - component: gitlab.com/stoat-dev/ci/report@%{latest_tag}
    inputs:
      api_token: $GITLAB_API_TOKEN
      job-name: "artifact-report"          # Custom job name (default: "stoat-report")
      stage: report                        # Stage to run in (default: "report")
      mr_comment: true                     # Post to MR (default: true)
      commit_comment: false                # Post to commit (default: false)
```

> [!note]
> If both `mr_comment` and `commit_comment` are enabled, the commit comment will be skipped when running in an MR context to avoid duplicates.

> [!warning]
> If both `mr_comment` and `commit_comment` are enabled, it is possible that two comments will be posted when an MR is created, one for the MR and one for the commit. The Stoat report component will not run for the commit when an MR is created. However, the commit pipeline may already kick off before an MR is created. To avoid this, you can disable `commit_comment` and only enable `mr_comment`.

## Example Output

The reporter generates a comment like this on your merge request:

### Artifacts

| Job | Name | Commit | Status |
| :---- | :---- | :----: | :----: |
| `build-frontend` | Frontend Build | `a1b2c3d` | ✅ |
| `build-backend` | Backend Binary | `a1b2c3d` | ✅ |
| `test-suite` | Test Coverage | `a1b2c3d` | ✅ |

Powered by [Stoat ↗︎](https://stoat.dev)

- **Job name** links to the job log
- **Artifact name** links to the artifact file
- **Commit hash** links to the commit page

## Support

- **Issues**: [gitlab.com/stoat-dev/ci/issues](https://gitlab.com/stoat-dev/ci/-/issues)
- **Website**: [stoat.dev](https://stoat.dev)

## Tentative Roadmap

- Update the `stoat` CLI to integrate with GitLab CI/CD with one command
- Track runtime metrics (e.g., test duration, memory usage)
  - This may not be necessary given GitLab's built-in metrics dashboard
- Add GitLab app and backend server for smoother integration
  - This should eliminate the necessity to create personal / group access tokens
- Enable users to connect into the runner for real-time debugging

## CHANGELOG

See [CHANGELOG.md](./CHANGELOG.md)

## License

[MIT](./LICENSE)

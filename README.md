# Stoat CI for GitLab (Alpha)

Stoat provides GitLab CI/CD components for tracking and reporting artifacts across your pipeline. Automatically generate a summary table of build artifacts with links and status indicators, posted as comments on merge requests or commits.

Live demo: [link](https://gitlab.com/stoat-dev/ci/-/merge_requests/4)

> [!note]
> Stoat CI for GitLab is in alpha stage. The overall design and interfaces are subject to change based on user feedback.

## Installation

### 1. Add Components to Your Pipeline

Include the Stoat collect and report components in `.gitlab-ci.yml` and add a `report` stage:

```yaml
include:
  - component: $CI_SERVER_FQDN/stoat-dev/ci/collect@<VERSION>
    inputs:
      artifacts:
  - component: $CI_SERVER_FQDN/stoat-dev/ci/report@<VERSION>
    inputs:
      # This token is created in the next step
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
- **Key**: `GITLAB_API_TOKEN` (this variable name must match the one used in the `report` component input above)
- **Value**: [paste your token]
- **Type**: Variable
- **Flags**: **DO NOT** check "Protect variable" (unless you only want it to run on protected branches)
- **Flags**: Check "Mask variable" to hide it in logs

### 3. Track Your Artifacts

For each artifact you want to track, configure job artifact according to [GitLab docs](https://docs.gitlab.com/ci/jobs/job_artifacts/), and extend the job that generates the artifact with `.stoat-collect`:

```yaml
# This is a job that generates a single-file artifact
lint-build:
  stage: build
  # Add this line to extend the Stoat collect job component
  extends: .stoat-collect
  script:
    - npm run lint -- --format json --output-file lint-report.json || true
  # Config job artifact according to GitLab docs
  artifacts:
    when: always
    paths:
      - lint-report.json

# This is a job that generates a directory artifact
test-suite:
  stage: test
  extends: .stoat-collect
  script:
    - npm test
  artifacts:
    paths:
      - coverage/lcov-report
```

And register the entrypoint of the artifact in the collect component:

```yaml
include:
  - component: $CI_SERVER_FQDN/stoat-dev/ci/collect@<VERSION>
    inputs:
      artifacts:
        - name: "Lint Report"
          # For single-file artifact, the path is the file itself
          path: "lint-report.json"
        - name: "Test Coverage"
          # For directory artifact, the path is the entrypoint file,
          # i.e. the file you want the link to point to
          path: "coverage/lcov-report/index.html"
```

**That's it!** Each job automatically reports any artifacts that match the paths you defined in the component inputs.

> [!note]
> The path defined in Stoat collect component points to the entrypoint of the artifact,
> while the job's artifact path should include the entire directory containing all relevant files.
> For example, for test coverage report, the job's artifact path is `coverage/lcov-report`,
> and the Stoat collect path is `coverage/lcov-report/index.html`.

## Configuration

### Report Component Options

Customize the report component behavior with inputs:

```yaml
include:
  - component: $CI_SERVER_FQDN/stoat-dev/ci/report@<VERSION>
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

The report component posts a comment like this on your merge request:

> ### Artifacts
> 
> | Job | Name | Commit | Status |
> | :---- | :---- | :----: | :----: |
> | `build-frontend` | Frontend Build | `a1b2c3d` | ✅ |
> | `build-backend` | Backend Binary | `a1b2c3d` | ✅ |
> | `test-suite` | Test Coverage | `a1b2c3d` | ✅ |
> 
> Powered by [Stoat ↗︎](https://stoat.dev)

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

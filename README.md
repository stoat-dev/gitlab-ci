# Stoat CI for GitLab (Alpha)

Stoat provides GitLab CI/CD components for tracking and reporting artifacts across your pipeline. Automatically generate a summary table of build artifacts with links and status indicators, posted as comments on merge requests or commits.

Live demo: [link](https://gitlab.com/stoat-dev/ci/-/merge_requests/4)

> [!note]
> Stoat CI for GitLab is in alpha stage. The overall design and interfaces are subject to change based on user feedback.

## Artifact Collection and Report Component

### Installation

#### 1. Add Components to Your Pipeline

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

#### 2. Create a GitLab Access Token

- Go to your project's **Settings → Access Tokens**
- Create a new token with `api` scope.
- Copy the generated token.
- Go to **Settings → CI/CD → Variables**
- Add a new variable:
  - **Key**: `GITLAB_API_TOKEN` (this variable name must match the one used in the `report` component input above)
  - **Value**: [paste your token]
  - **Type**: Variable
  - **Flags**: Check "Mask variable" to hide it in logs
  - **Flags**: **DO NOT** check "Protect variable" (unless you only want it to run on protected branches)

#### 3. Track Your Artifacts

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

### Configuration

#### Report Component Options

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

### Example Output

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

## Tailscale Connect Component

The connect component enables remote debugging of CI jobs by installing Tailscale on the runner and providing SSH access. This is particularly useful for debugging flaky jobs that get stuck on different runner types (Mac, Linux, FPGA).

### Prerequisites

#### 1. Create a Tailscale Ephemeral Reusable Auth Key

1. Log in to the [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys)
2. Navigate to **Settings → Keys**
3. Click **Generate auth key**
4. Configure the key:
  - Check **Reusable** (allows the key to be used for multiple runners)
  - Check **Ephemeral** (automatically removes devices when they disconnect)
  - Set an appropriate expiration (e.g., 90 days)
5. Copy the generated auth key

#### 2. Add the Auth Key to GitLab

1. Go to your project's **Settings → CI/CD → Variables**
2. Add a new variable:
  - **Key**: `TAILSCALE_AUTH_KEY`
  - **Value**: [paste your auth key]
  - **Type**: Variable
  - **Flags**: Check "Mask variable" to hide it in logs
  - **Flags**: **DO NOT** check "Protect variable" (unless you only want it to run on protected branches)

#### 3. Set Up SSH Access on Runners

For each runner machine, ensure SSH access is configured:

1. **Install SSH server** (if not already installed):
   ```bash
   # Ubuntu/Debian
   sudo apt install openssh-server

   # RHEL/CentOS/Fedora
   sudo yum install openssh-server
   ```

2. **Add your public SSH key** to the runner user's authorized keys:
   ```bash
   # On your local machine, copy your public key
   cat ~/.ssh/id_rsa.pub

   # On the runner machine, add it to authorized_keys
   # Replace 'gitlab-runner' with your actual runner username
   sudo su - gitlab-runner
   mkdir -p ~/.ssh
   echo "your-public-key-here" >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```

3. **Ensure SSH server is running**:
   ```bash
   sudo systemctl enable ssh
   sudo systemctl start ssh
   ```

### Usage

Include the connect component in your pipeline:

```yaml
include:
  - component: $CI_SERVER_FQDN/stoat-dev/ci/connect@<VERSION>
    inputs:
      tailscale_auth_key: $TAILSCALE_AUTH_KEY
```

Extend jobs that may get stuck with `.stoat-connect`:

```yaml
test-job:
  stage: test
  extends: .stoat-connect
  script:
    - ./run_test.sh
```

### Configuration Options

```yaml
include:
  - component: $CI_SERVER_FQDN/stoat-dev/ci/connect@<VERSION>
    inputs:
      tailscale_auth_key: $TAILSCALE_AUTH_KEY
      ssh_user: "gitlab-runner"           # Optional: SSH username (defaults to current user)
      enabled: true                       # Optional: Enable/disable (defaults to true)
```

### Per-Job Customization

Disable Tailscale for specific jobs using variables:

```yaml
quick-lint-job:
  extends: .stoat-connect
  variables:
    TAILSCALE_ENABLED: "false"  # Skip Tailscale overhead for fast jobs
  script:
    - npm run lint
```

Add custom hostname suffix for easier identification:

```yaml
long-running-job:
  extends: .stoat-connect
  variables:
    TAILSCALE_HOSTNAME_SUFFIX: "fpga-test"
  script:
    - ./fpga_test.sh
```

### Connecting to a Stuck Job

When a job gets stuck:

1. **Find the connection info** in the job logs:
   ```
   ==========================================
   TAILSCALE DEBUG ACCESS
   ==========================================
   Tailscale IPv4:  100.64.123.45
   Tailscale IPv6:  fd7a:115c:a1e0::1234
   SSH Command:     ssh gitlab-runner@100.64.123.45
   Runner Hostname: runner-abc123
   Job:             flaky-mac-test (ID: 98765)
   Pipeline:        12345
   ==========================================
   ```

2. **Connect via SSH**:
   ```bash
   ssh gitlab-runner@100.64.123.45
   ```

3. **Debug the stuck job** on the runner

4. **Connection cleanup**: The Tailscale connection automatically terminates when the job completes or fails

### Limitations

- Currently, connect supports Linux runners only
- MacOS support is planned for future releases
- Multiple jobs running on the same runner simultaneously may cause Tailscale conflicts
  - This is a known issue to be addressed in a future update

## Tentative Roadmap

- CLI
  - Update the `stoat` CLI to integrate with GitLab CI/CD with one command
- Metrics
  - Track runtime metrics (e.g., test duration, memory usage)
  - This may not be necessary given GitLab's built-in metrics dashboard
- App
  - Add GitLab app and backend server for smoother integration
  - This should eliminate the necessity to create personal / group access tokens
- Connect
  - [x] Enable users to connect into the runner for real-time debugging~
  - Add macOS support for the connect component
  - Improve handling of multiple concurrent jobs on the same runner

## Support

- **Issues**: [gitlab.com/stoat-dev/ci/issues](https://gitlab.com/stoat-dev/ci/-/issues)
- **Website**: [stoat.dev](https://stoat.dev)

## CHANGELOG

See [CHANGELOG.md](./CHANGELOG.md)

## License

[MIT](./LICENSE)

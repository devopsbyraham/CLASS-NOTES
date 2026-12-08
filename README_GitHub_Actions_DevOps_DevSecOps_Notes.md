# GitHub Actions — Complete DevOps & DevSecOps Notes

![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Automation-blue)
![DevSecOps](https://img.shields.io/badge/DevSecOps-Security-success)

Beginner-friendly and interview-focused notes covering GitHub Actions fundamentals, workflows, triggers, jobs, steps, runners, artifacts, CodeQL, caching, Dependabot, matrix strategies, conditions, status checks, parallel and sequential execution, self-hosted runners, cost optimization, build optimization, pipeline security, and AWS OIDC.

## Table of Contents

- [Day 1 — GitHub Actions Fundamentals](#day-1--github-actions-fundamentals)
  - [1. GitHub Actions](#1-github-actions)
  - [2. Workflow](#2-workflow)
  - [3. Trigger](#3-trigger)
  - [4. Job](#4-job)
  - [5. Step](#5-step)
  - [6. Runner](#6-runner)
  - [7. Artifact](#7-artifact)
  - [8. CodeQL](#8-codeql)
  - [9. Testing vs CodeQL](#9-testing-vs-codeql)
  - [10. Example: CodeQL workflow](#10-example-codeql-workflow)
- [Day 2 — Cache, Dependabot, Matrix, Conditions](#day-2--cache-dependabot-matrix-conditions)
  - [11. Cache](#11-cache)
  - [12. Dependabot](#12-dependabot)
  - [13. Matrix jobs](#13-matrix-jobs)
  - [14. Conditions](#14-conditions)
  - [15. Status-check functions](#15-status-check-functions)
  - [16. Conditions vs status checks](#16-conditions-vs-status-checks)
  - [17. Example: matrix workflow](#17-example-matrix-workflow)
  - [18. Example: Dependabot configuration](#18-example-dependabot-configuration)
  - [19. Job dependencies](#19-job-dependencies)
- [Day 3 — Execution, Runners and Copilot](#day-3--execution-runners-and-copilot)
  - [20. Parallel builds](#20-parallel-builds)
  - [21. Sequential builds](#21-sequential-builds)
  - [22. Self-hosted runners](#22-self-hosted-runners)
  - [23. GitHub Copilot](#23-github-copilot)
  - [24. Example: self-hosted runner workflow](#24-example-self-hosted-runner-workflow)
- [Cost-Cutting Strategies](#cost-cutting-strategies)
- [Build Optimization Strategies](#build-optimization-strategies)
- [DevSecOps Security Strategies](#devsecops-security-strategies)
- [AWS OIDC Setup](#aws-oidc-setup)
- [Interview Quick Revision](#interview-quick-revision)
- [Important Best Practices](#important-best-practices)

---

# Day 1 — GitHub Actions Fundamentals

## 1. GitHub Actions

**Simple meaning: Automate your software delivery.**

GitHub Actions is a CI/CD automation platform provided by GitHub. It can automatically:

- Build applications.
- Run tests.
- Perform security scans.
- Package applications.
- Deploy applications.

**Interview definition:** GitHub Actions is a CI/CD automation platform used to build, test, scan, and deploy applications based on GitHub events.

## 2. Workflow

**Simple meaning: The automation plan.**

A workflow is a YAML file that defines an automation process. It tells GitHub:

- **When to run:** Triggers.
- **What to run:** Jobs.
- **How to perform tasks:** Steps.

Workflows are normally stored in:

```text
.github/workflows/
```

Example file:

```text
.github/workflows/ci.yml
```

**Interview definition:** A workflow is a YAML file that defines the complete GitHub Actions automation process, including triggers, jobs, and steps.

## 3. Trigger

**Simple meaning: What starts the automation?**

A trigger is an event that starts a workflow.

Common triggers include:

- `push`
- `pull_request`
- `schedule`
- `workflow_dispatch` (manual execution)

Example:

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "Workflow started because code was pushed to main"
```

This workflow starts when code is pushed to the `main` branch.

**Interview definition:** A trigger is an event that starts a GitHub Actions workflow.

## 4. Job

**Simple meaning: A group of tasks.**

A job is a group of steps that execute on a runner.

Example:

```text
Workflow
  |
  +-- Build job
  |     +-- Install dependencies
  |     +-- Compile application
  |
  +-- Security job
  |     +-- Scan source code
  |
  +-- Deploy job
        +-- Deploy application
```

A workflow can contain multiple jobs. Jobs run in parallel by default unless dependencies such as `needs` establish an execution order.

**Interview definition:** A job is a group of related steps that execute together on a runner.

## 5. Step

**Simple meaning: One task inside a job.**

A step is an individual task inside a job.

Examples:

- Check out source code.
- Install dependencies.
- Run tests.
- Build the application.
- Run a security scan.
- Upload an artifact.

**Interview definition:** A step is an individual task inside a job, such as checking out code, installing dependencies, testing, or building an application.

## 6. Runner

**Simple meaning: The machine that runs the job.**

A runner is the machine or execution environment where a GitHub Actions job runs.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

Common GitHub-hosted runner environments include:

- Ubuntu
- Windows
- macOS

**Interview definition:** A runner is the machine or environment that executes GitHub Actions jobs.

## 7. Artifact

**Simple meaning: The output saved by the pipeline.**

An artifact is a file or collection of files generated during a workflow and stored so it can be downloaded or used by later jobs.

Examples:

- Compiled application packages.
- Test reports.
- Build output directories.
- Deployment bundles.

Example:

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/
```

To download an artifact in another job, use `actions/download-artifact`.

**Interview definition:** An artifact is a workflow-generated file or collection of files saved for later use.

## 8. CodeQL

**Simple meaning: Find security problems in source code.**

CodeQL is a code analysis technology used to identify potential vulnerabilities and insecure coding patterns.

Examples of issues it can help detect include:

- SQL injection.
- Cross-site scripting (XSS).
- Command injection.
- Other insecure coding patterns.

Typical flow:

```text
Source code
    |
    v
CodeQL analysis
    |
    v
Potential vulnerabilities identified
    |
    v
Security results
```

CodeQL can be integrated into GitHub Actions to scan code during CI/CD.

**Interview definition:** CodeQL analyzes source code to identify potential security vulnerabilities.

## 9. Testing vs CodeQL

**Testing asks:** Does my application work correctly?

Examples:

- Unit tests.
- Integration tests.
- Functional tests.

**CodeQL asks:** Does my source code contain potential security vulnerabilities?

Examples:

- SQL injection.
- XSS.
- Command injection.

| Testing | CodeQL |
|---|---|
| Checks application behavior | Analyzes source code for security issues |
| Finds functional defects | Finds potential vulnerabilities |
| Asks, “Does it work?” | Asks, “Could this code be insecure?” |

**Interview definition:** Testing validates application functionality, while CodeQL analyzes source code for potential security vulnerabilities.

## 10. Example: CodeQL workflow

The following example demonstrates a JavaScript/TypeScript CodeQL scan and a basic Node.js build. Replace the placeholder test command with your project's real test command.

```yaml
name: Secure DevSecOps Pipeline

on:
  push:
    branches:
      - main
      - master
  pull_request:
    branches:
      - main
      - master
  workflow_dispatch:

permissions:
  contents: read
  security-events: write

jobs:
  codeql:
    name: CodeQL Security Analysis
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        language:
          - javascript-typescript

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: ${{ matrix.language }}

      - name: Perform CodeQL analysis
        uses: github/codeql-action/analyze@v3
        with:
          category: /language:${{ matrix.language }}

  build:
    name: Build and test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/
```

> Note: This is a learning example. Confirm that the Node.js version, build command, test command, and output directory match your application. CodeQL setup can differ by language and build mode.

---

# Day 2 — Cache, Dependabot, Matrix, Conditions

## 11. Cache

**Simple meaning: Don't download the same thing again.**

GitHub Actions cache stores reusable dependencies and files so future workflow runs can execute faster.

Without cache:

```text
Workflow run 1 -> Download dependencies
Workflow run 2 -> Download dependencies again
Workflow run 3 -> Download dependencies again
```

With cache:

```text
First run  -> Download dependencies -> Save cache
Next run   -> Restore cache          -> Faster run
```

Why use caching?

- Reduces workflow execution time.
- Avoids repeatedly downloading unchanged dependencies.
- Can reduce compute usage and CI/CD cost.

Example for npm:

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v4

  - name: Set up Node.js with npm cache
    uses: actions/setup-node@v4
    with:
      node-version: '22'
      cache: npm

  - name: Install dependencies
    run: npm ci
```

`actions/setup-node` can manage npm dependency caching for you.

**Interview definition:** GitHub Actions cache stores reusable dependencies and files so future workflow runs can execute faster.

## 12. Dependabot

**Simple meaning: Automatically check and update dependencies.**

Dependabot checks project dependencies for outdated or vulnerable versions. It can create pull requests so developers can review and merge updates.

Example:

```text
Project uses an old dependency
          |
          v
Newer or security-fixed version is available
          |
          v
Dependabot detects the update
          |
          v
Dependabot opens a pull request
          |
          v
Developer reviews, tests and merges
```

Dependabot can help with:

- Outdated dependencies.
- Vulnerable dependencies.
- Dependency version updates.
- Security updates.

### Example: Dependabot configuration

Create this file:

```text
.github/dependabot.yml
```

```yaml
version: 2

updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 10
    labels:
      - dependencies
      - security
    commit-message:
      prefix: deps
    reviewers:
      - YOUR_GITHUB_USERNAME
```

Replace `YOUR_GITHUB_USERNAME` with the intended GitHub reviewer.

**Interview definition:** Dependabot checks dependencies for updates and vulnerabilities and can create pull requests to update them.

## 13. Matrix jobs

**Simple meaning: Same job, multiple configurations.**

A matrix strategy runs the same job multiple times using different configuration values.

For example, test an application across:

- Multiple operating systems.
- Multiple Node.js versions.
- Different runtime configurations.

Example:

```yaml
name: Matrix Build

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
        node-version:
          - '20'
          - '22'

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

This creates four combinations:

1. Ubuntu + Node.js 20.
2. Ubuntu + Node.js 22.
3. Windows + Node.js 20.
4. Windows + Node.js 22.

**Interview definition:** A matrix strategy runs the same job multiple times with different configurations such as operating systems or programming language versions.

## 14. Conditions

**Simple meaning: Decide whether a job or step should run.**

Conditions control whether a job or step executes based on branch, event, output, or previous execution status.

Example:

```yaml
- name: Deploy
  if: github.ref == 'refs/heads/main'
  run: ./deploy.sh
```

This step runs only when the workflow is running for the `main` branch, subject to the normal status-check behavior.

Conditions are useful for:

- Deploying only from the main branch.
- Running production deployment only after approval.
- Running cleanup after failures.
- Skipping unnecessary jobs.

**Interview definition:** Conditions control whether a job or step should run based on criteria such as branch, event, or previous job status.

## 15. Status-check functions

**Simple meaning: Check what happened before this step.**

GitHub Actions provides status-check functions that can be used in conditions.

| Function | Simple meaning | Example use |
|---|---|---|
| `success()` | Previous steps or required jobs succeeded | Continue normal deployment |
| `failure()` | A previous step or required job failed | Send failure notification |
| `always()` | Run regardless of success or failure | Collect diagnostic information |
| `cancelled()` | The workflow was cancelled | Handle cancellation-specific cleanup |

Examples:

```yaml
- name: Notify on failure
  if: failure()
  run: echo "A previous step failed"

- name: Always collect diagnostics
  if: always()
  run: echo "Collecting diagnostic information"

- name: Handle cancellation
  if: cancelled()
  run: echo "Workflow was cancelled"
```

Use `always()` carefully: it can cause a step to run even after cancellation. For cleanup that should not continue indefinitely, consider the appropriate status function and a timeout.

**Interview definition:** Status-check functions control workflow execution based on whether previous steps or jobs succeeded, failed, or were cancelled.

## 16. Conditions vs status checks

| Conditions | Status-check functions |
|---|---|
| Decide whether something should run | Evaluate previous execution status |
| Can use branch or event information | Include `success()`, `failure()`, `always()`, and `cancelled()` |
| Example: `github.ref == 'refs/heads/main'` | Example: `failure()` |

**Easy memory:** Condition asks, “Should I run?” Status check asks, “What happened before me?”

## 17. Example: matrix workflow with cache and failure handling

```yaml
name: Node.js Matrix CI

on:
  push:
    branches:
      - main
      - master
  pull_request:
    branches:
      - main
      - master
  workflow_dispatch:

jobs:
  build-and-test:
    name: ${{ matrix.os }} / Node ${{ matrix.node-version }}
    runs-on: ${{ matrix.os }}

    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
        node-version:
          - '20'
          - '22'

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js and cache npm
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Test
        run: npm test

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-${{ matrix.os }}-node-${{ matrix.node-version }}
          path: dist/
          if-no-files-found: error

      - name: Report failure
        if: failure()
        run: echo "Build or test failed for this matrix combination"
```

This example demonstrates a matrix, dependency caching, tests, build output, artifact upload, and failure handling. It intentionally does not deploy from every matrix combination.

## 18. Example: Dependabot configuration

The Dependabot configuration is not a workflow file. It belongs at:

```text
.github/dependabot.yml
```

Use the configuration from [Dependabot](#12-dependabot) and replace the reviewer placeholder with a real GitHub username.

## 19. Job dependencies

**Simple meaning: Make one job wait for another job.**

Use `needs` when a job must wait for another job to complete successfully.

Example:

```yaml
name: Build Test Deploy

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: echo "Build completed"

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - name: Test
        run: echo "Tests completed"

  deploy:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - name: Deploy
        run: echo "Deployment completed"
```

Execution order:

```text
Build -> Test -> Deploy
```

In this example, `test` waits for `build`, and `deploy` waits for `test`.

---

# Day 3 — Execution, Runners and Copilot

## 20. Parallel builds

**Simple meaning: Run independent jobs together.**

Parallel builds run independent jobs at the same time instead of waiting for one another.

Example:

```text
             Workflow
                 |
       +---------+---------+
       |         |         |
     Build     Test     Security
       |         |         |
       +---------+---------+
                 |
             All complete
```

Why use parallel execution?

- Reduces total pipeline duration.
- Allows independent tasks to run simultaneously.
- Improves feedback speed.

A workflow can run independent jobs in parallel by default when no `needs` dependency is defined.

## 21. Sequential builds

**Simple meaning: Run jobs one after another.**

Sequential execution is used when one job depends on another job's completion or successful result.

Example:

```text
Build -> Test -> Deploy
```

Use `needs` to define the order.

**Interview definition:** Sequential builds execute dependent jobs one after another using job dependencies such as `needs`.

## 22. Parallel vs sequential builds

| Parallel | Sequential |
|---|---|
| Jobs run at the same time | Jobs run one after another |
| Useful for independent tasks | Useful when tasks depend on one another |
| Can reduce total duration | Provides an explicit execution order |
| No dependency is needed between those jobs | Commonly uses `needs` |
| Example: lint + unit tests + security scan | Example: build → test → deploy |

**Easy memory:**
- Parallel = Run together.
- Sequential = One after another.

## 23. Self-hosted runners

**Simple meaning: Your machine runs the GitHub Actions job.**

A self-hosted runner is a machine managed by your organization that executes GitHub Actions jobs.

Organizations may use self-hosted runners for:

1. Custom software or tools.
2. Private network access.
3. Special hardware.
4. More control over the execution environment.

### GitHub-hosted vs self-hosted runners

| GitHub-hosted runner | Self-hosted runner |
|---|---|
| Infrastructure managed by GitHub | Infrastructure managed by your organization |
| Easier to get started | Requires setup and maintenance |
| Standard runner environments | Can be customized |
| GitHub manages the runner infrastructure | Organization manages the runner infrastructure |
| Good for general workloads | Useful for private or specialized workloads |

Example:

```yaml
jobs:
  build:
    runs-on: self-hosted
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build
        run: echo "Build running on our self-hosted runner"
```

**Interview definition:** A self-hosted runner is a machine managed by an organization that executes GitHub Actions jobs instead of using GitHub-hosted runner infrastructure.

**Important security note:** A self-hosted runner can have access to internal systems. Do not run untrusted pull-request code on a privileged runner. Use isolation, restricted permissions, and ephemeral runners where possible.

## 24. GitHub Copilot

**Simple meaning: An AI assistant for coding.**

GitHub Copilot is an AI-powered coding assistant that can help developers:

- Write YAML workflows.
- Understand existing workflows.
- Create scripts.
- Troubleshoot errors.
- Explain commands.
- Improve code.
- Generate tests.

**Interview definition:** GitHub Copilot is an AI coding assistant that helps developers and DevOps engineers generate, understand, troubleshoot, and improve code and automation.

## 25. Example: self-hosted runner workflow

```yaml
name: Self Hosted CI

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: self-hosted

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build
        run: echo "Build running on self-hosted runner"

      - name: Test
        run: echo "Tests running on self-hosted runner"
```

Before running this workflow, register and configure a runner for the repository, organization, or enterprise. Ensure the runner has the required software installed.

---

# Cost-Cutting Strategies

**Goal: Spend less on CI/CD without reducing required quality or security.**

## 1. Right-size the runners

**Simple meaning: Use the right machine for the job.**

- Small task → Smaller runner.
- Heavy build → More powerful runner, if needed.

Avoid paying for more CPU or memory than the job requires.

## 2. Use caching

**Simple meaning: Don't download or build the same thing repeatedly.**

```text
First run  -> Download dependencies -> Save cache
Next run   -> Restore cache          -> Faster execution
```

Cache dependencies and reusable build outputs where appropriate.

## 3. Make the pipeline change-aware

**Simple meaning: Run only what changed.**

Examples:

- Documentation changed → Skip unrelated application tests.
- Backend changed → Run backend checks.
- Frontend changed → Run frontend checks.

GitHub Actions supports path filters on events and conditional job execution. Design filters carefully so important tests are not skipped.

Example trigger:

```yaml
on:
  push:
    paths:
      - 'backend/**'
      - '.github/workflows/backend-ci.yml'
```

## 4. Optimize Docker builds

**Simple meaning: Build smaller and faster containers.**

Use:

- Multi-stage Docker builds.
- Docker layer caching.
- `.dockerignore`.
- Smaller runtime images.
- BuildKit caching where suitable.

Target:

```text
Large image -> Slow build -> More storage and transfer
Small image -> Faster build -> Less storage and transfer
```

## 5. Optimize testing

**Simple meaning: Run fast tests first; run expensive tests where they add value.**

- Run linting and unit tests early.
- Run independent tests in parallel.
- Run integration and end-to-end tests at the appropriate stages.
- Keep required release checks in place.

---

# Build Optimization Strategies

| Strategy | Memory word | Simple explanation |
|---|---|---|
| Caching | **Reuse** | Reuse dependencies, build outputs, and Docker layers. |
| Parallelization | **Parallel** | Run independent tests, linting, and scans at the same time. |
| Docker optimization | **Layers** | Improve Dockerfile layer order, use multi-stage builds and `.dockerignore`. |
| Runner optimization | **Right-size** | Choose suitable CPU, memory, and I/O capacity. |
| Test optimization | **Feedback** | Run fast, useful tests early and expensive tests at suitable stages. |
| Change-based execution | **Selective** | Run only the jobs affected by a code change. |
| Build once, promote | **Reuse** | Build once, validate the artifact, and promote that same artifact across environments. |

### Build once, promote

```text
Source code
    |
    v
Build artifact once
    |
    v
Test and scan artifact
    |
    v
Promote same artifact
    |
    +----> Staging
    |
    +----> Production
```

This avoids rebuilding separately for each environment and helps ensure the tested artifact is the one deployed.

---

# DevSecOps Security Strategies

**Goal: Protect the pipeline from development through production.**

Remember these five words:

**TRUST → SCAN → PROVE → ISOLATE → GATE**

## 1. Identity and Secrets — TRUST

**Simple meaning: Who is allowed to access?**

Make sure only authorized people and systems can access AWS, servers, repositories, and deployment environments.

Use:

- OIDC.
- Short-lived credentials.
- AWS Secrets Manager or HashiCorp Vault when appropriate.
- Least-privilege IAM permissions.

Avoid placing long-lived cloud credentials directly in workflow files. Prefer workload identity/OIDC and temporary credentials when supported.

**Example:** GitHub Actions requests temporary AWS credentials through OIDC instead of storing permanent AWS access keys in the repository.

**Remember:** Don't share passwords. Give access only to trusted users and systems.

## 2. Code and Dependency Security — SCAN

**Simple meaning: Find problems before deployment.**

Scan application code, libraries, and infrastructure files for security problems.

Use:

- SAST tools such as CodeQL.
- Dependabot for dependency updates.
- Secret scanning.
- IaC scanning.

Set vulnerability severity thresholds and define which findings should block a release.

**Remember:** Check your code and dependencies before sending them to production.

## 3. Artifact Security — PROVE

**Simple meaning: Prove that your software is safe and genuine.**

Verify what went into the application package, where it came from, and whether it has been changed.

Use:

- SBOM: List of software components used by the application.
- Artifact signing: Helps verify authenticity and integrity.
- Provenance: Records where and how the artifact was built.
- Immutable registries: Help prevent published artifacts from being silently overwritten.

**Remember:** Don't just trust the software. Verify where it came from and whether it was changed.

## 4. Pipeline and Runner Security — ISOLATE

**Simple meaning: Protect the machines running your pipeline.**

A runner executes scripts and may access important resources. Protect it from malicious code and unauthorized access.

Use:

- Ephemeral runners that are removed after execution.
- Hardened runner images.
- Isolated networks.
- Protected branches and environments.
- Separate execution for untrusted workloads.

**Remember:** Keep pipeline machines protected and separate from untrusted workloads.

## 5. Policy and Deployment Security — GATE

**Simple meaning: Stop unsafe code from reaching production.**

Before deployment, enforce security rules and approvals.

Use:

- Approval gates.
- Branch protection.
- Policy-as-code.
- Vulnerability thresholds.
- Production deployment controls.

**Remember:** Only deploy when all required security checks and approvals are satisfied.

## Security strategy quick table

| Strategy | One-word meaning | Simple explanation |
|---|---|---|
| Identity and Secrets | **Trust** | Control who gets access. |
| Code and Dependency Security | **Scan** | Find vulnerabilities. |
| Artifact Security | **Prove** | Verify the artifact. |
| Pipeline and Runner Security | **Isolate** | Protect pipeline machines. |
| Policy and Deployment Security | **Gate** | Stop unsafe deployments. |

### Real-world example: Deploying an application to AWS

```text
Developer pushes code
        |
        v
TRUST — GitHub OIDC gets temporary AWS credentials
        |
        v
SCAN — CodeQL and dependency checks scan the code
        |
        v
PROVE — Build artifact is signed and verified
        |
        v
ISOLATE — Pipeline jobs run in protected environments
        |
        v
GATE — Required checks and approvals are verified
        |
        v
Production deployment
```

---

# AWS OIDC Setup

**Simple meaning: Let GitHub Actions access AWS without storing permanent AWS access keys.**

OIDC stands for **OpenID Connect**. It allows GitHub Actions to obtain temporary AWS credentials by assuming an IAM role.

## Authentication flow

```text
GitHub Actions workflow
        |
        v
GitHub OIDC identity token
        |
        v
AWS IAM validates token and trust policy
        |
        v
AWS STS AssumeRoleWithWebIdentity
        |
        v
Temporary AWS credentials
        |
        v
Access permitted AWS services
```

## Step 1: Add GitHub as an OIDC identity provider in AWS

1. Open the AWS Management Console.
2. Navigate to **IAM → Identity providers**.
3. Select **Add provider**.
4. Choose **OpenID Connect**.
5. Enter the provider URL:

```text
https://token.actions.githubusercontent.com
```

6. Enter the audience:

```text
sts.amazonaws.com
```

7. Add the provider.

## Step 2: Create an IAM role

1. Open **IAM → Roles**.
2. Choose **Create role**.
3. Select **Web identity** as the trusted entity.
4. Select the GitHub OIDC identity provider.
5. Set the audience to `sts.amazonaws.com`.
6. Configure a trust policy that restricts which repository, branch, tag, or GitHub Environment can assume the role.
7. Attach only the AWS permissions required by the deployment.
8. Create the role and note its ARN.

### Example trust policy

Replace `YOUR_ORG` and `YOUR_REPOSITORY` with your actual GitHub organization/user and repository.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:YOUR_ORG/YOUR_REPOSITORY:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Replace `123456789012` with your AWS account ID. This example trusts only the `main` branch of the specified repository. If using a GitHub Environment, the `sub` claim format is different and the trust policy must match it.

## Step 3: Configure the GitHub Actions workflow

The workflow needs permission to request an OIDC token. The AWS credentials action uses that token to assume the IAM role.

```yaml
name: Deploy to AWS using OIDC

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsDeployRole
          aws-region: ap-south-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity
```

Replace the example role ARN and AWS region with your own values. The role must have the required permissions for the deployment task.

**Important security points:**

- Grant `id-token: write` only to jobs that need an OIDC token.
- Restrict the IAM trust policy to the intended repository and branch or environment.
- Give the IAM role only the permissions needed for the deployment.
- Do not use a broad trust condition that allows every repository to assume the role.
- Protect the branch or environment trusted by the role.

---

# Interview Quick Revision

| Topic | Short interview answer |
|---|---|
| GitHub Actions | A CI/CD automation platform that builds, tests, scans, and deploys applications based on events. |
| Workflow | A YAML file that defines triggers, jobs, and steps. |
| Trigger | An event that starts a workflow. |
| Job | A group of steps executed on a runner. |
| Step | An individual task inside a job. |
| Runner | The machine or environment that executes a job. |
| Artifact | A workflow-generated file saved for later use. |
| CodeQL | A code analysis tool that identifies potential security vulnerabilities. |
| Cache | Stores reusable files to make future workflow runs faster. |
| Dependabot | Finds dependency updates and vulnerabilities and can open pull requests. |
| Matrix | Runs the same job across multiple configurations. |
| Condition | Controls whether a job or step should execute. |
| Status checks | Functions that evaluate previous execution status. |
| Parallel builds | Run independent jobs at the same time. |
| Sequential builds | Run dependent jobs in a defined order. |
| Self-hosted runner | An organization-managed machine that executes workflow jobs. |
| GitHub Copilot | An AI coding assistant for writing and understanding code and automation. |
| OIDC | Allows a workflow to obtain temporary cloud credentials using federated identity. |

## Important Best Practices

1. Keep workflow permissions as restrictive as possible.
2. Use `npm ci` for reproducible npm installs when a lockfile is committed.
3. Cache dependencies to reduce repeated downloads.
4. Use matrix builds when multiple OS or runtime versions need testing.
5. Use `needs` to define job dependencies clearly.
6. Build an artifact once and promote the same artifact across environments.
7. Use OIDC and short-lived credentials instead of permanent cloud access keys where supported.
8. Pin third-party actions to full commit SHAs for stronger supply-chain security; review and update those pins deliberately.
9. Protect production environments with required approvals and branch restrictions.
10. Treat self-hosted runners as privileged infrastructure and isolate untrusted workloads.
11. Never print secrets in workflow logs.
12. Set timeouts and use concurrency controls where appropriate to avoid unnecessary runs and resource usage.

---

**Final memory trick**

```text
GITHUB ACTIONS = AUTOMATE

CACHE          = REUSE
DEPENDABOT     = UPDATE
MATRIX         = MULTIPLE
CONDITION      = DECIDE
STATUS CHECK   = RESULT
PARALLEL       = TOGETHER
SEQUENTIAL     = ONE BY ONE
SELF-HOSTED    = YOUR MACHINE

DEVSECOPS SECURITY:
TRUST -> SCAN -> PROVE -> ISOLATE -> GATE

OIDC = TEMPORARY CLOUD ACCESS WITHOUT STORED LONG-LIVED KEYS
```

*These notes are designed for learning and interview preparation. Validate action versions, runner availability, and organization-specific security requirements before using examples in production.*

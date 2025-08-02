# Workflow Run Management: Complete Control

## The Core Truth
Every workflow run tells a story. Success, failure, performance, trends - it's all there. Master workflow management to debug faster, optimize better, and ship with confidence.

## The Management Dashboard

### Understanding the Actions Tab

Navigate to Actions tab → See everything:

```
Repository → Actions Tab
├── All workflows (left sidebar)
├── Workflow runs (main area)
│   ├── Status indicators
│   ├── Commit info
│   ├── Duration
│   └── Triggered by
└── Filters and search
```

### Status Indicators

```yaml
✅ Success     - Everything passed
❌ Failure     - Something broke
🟡 In progress - Currently running
⚪ Queued      - Waiting to start
🔵 Cancelled   - Manually stopped
⏭️ Skipped     - Conditions not met
```

## Monitoring Workflow Runs

### Real-Time Visualization

Click any workflow run → See the magic:

```
Workflow Visualization
├── Jobs (parallel/sequential)
├── Steps within jobs
├── Real-time progress
├── Duration per step
└── Status per component
```

### Finding What You Need

```yaml
# Filter runs by:
- Status: success, failure, cancelled
- Branch: main, feature/*, release/*
- Actor: @username
- Event: push, pull_request, schedule

# Search syntax:
status:failure branch:main
actor:octocat event:push
is:pull_request
```

### Workflow Run Details

Every run shows:
- **Summary**: Overall status and duration
- **Jobs**: Individual job statuses
- **Artifacts**: Downloaded files
- **Annotations**: Errors, warnings, notices

## Managing Runs: UI Edition

### Re-running Workflows

Three ways to re-run:

```yaml
# 1. Re-run all jobs
Click "Re-run all jobs" → Starts fresh

# 2. Re-run failed jobs only
Click "Re-run failed jobs" → Saves time

# 3. Re-run specific job
Click job → "Re-run job" → Surgical precision
```

### Enabling Debug on Re-run

```yaml
# When re-running:
✓ Enable debug logging → More details

# This sets:
ACTIONS_RUNNER_DEBUG: true
ACTIONS_STEP_DEBUG: true
```

### Canceling Runs

Stop runaway workflows:

```yaml
# Single run
Workflow run → "Cancel workflow" → Stops all jobs

# Bulk cancel (via CLI)
gh run list --workflow=ci.yml --status=in_progress --json databaseId -q '.[].databaseId' | xargs -n1 gh run cancel
```

### Deleting Workflow Runs

Clean up old runs:

```yaml
# Via UI
Workflow run → ⋯ menu → Delete workflow run

# Via CLI (bulk delete)
# Delete runs older than 30 days
gh run list --limit 1000 --json databaseId,createdAt \
  | jq -r '.[] | select(.createdAt < (now - 86400 * 30 | strftime("%Y-%m-%dT%H:%M:%SZ"))) | .databaseId' \
  | xargs -n1 gh run delete
```

## Workflow Logs Mastery

### Navigating Logs

```yaml
Workflow Run
└── Job 1
    ├── Set up job        # Runner setup
    ├── Checkout code     # Your steps
    ├── Run tests
    └── Complete job      # Cleanup

Click any step → See detailed logs
```

### Searching Logs

Find needles in haystacks:

```yaml
# In the UI
1. Expand steps you want to search
2. Use search box (top right)
3. Navigate with up/down arrows

# Search tips:
- Case insensitive
- Partial matches work
- Only searches expanded steps
```

### Downloading Logs

Keep logs locally:

```yaml
# Via UI
Workflow run → ⋯ → Download log archive

# Via CLI
gh run download RUN_ID --name logs

# Structure:
logs.zip
├── job1/
│   ├── 1_Set up job.txt
│   ├── 2_Checkout.txt
│   └── 3_Build.txt
└── job2/
    └── ...
```

### Log Retention

```yaml
# Default retention
Public repos: 90 days
Private repos: 90 days

# Cannot be changed (GitHub policy)
# Plan accordingly for compliance
```

## Status Badges: Show Your Build Status

### Basic Badge

```markdown
![Workflow Name](https://github.com/USER/REPO/workflows/WORKFLOW_NAME/badge.svg)

# Example:
![CI](https://github.com/octocat/hello-world/workflows/CI/badge.svg)
```

### Advanced Badge Options

```markdown
# Specific branch
![CI](https://github.com/USER/REPO/workflows/CI/badge.svg?branch=develop)

# Specific event
![Deploy](https://github.com/USER/REPO/workflows/Deploy/badge.svg?event=push)

# Both branch and event
![Tests](https://github.com/USER/REPO/workflows/Tests/badge.svg?branch=main&event=push)

# Link to workflow runs
[![CI](https://github.com/USER/REPO/workflows/CI/badge.svg)](https://github.com/USER/REPO/actions/workflows/ci.yml)
```

### Badge Styles

```markdown
# Flat style (default)
![CI](https://github.com/USER/REPO/workflows/CI/badge.svg?style=flat)

# Flat-square style
![CI](https://github.com/USER/REPO/workflows/CI/badge.svg?style=flat-square)

# For-the-badge style
![CI](https://github.com/USER/REPO/workflows/CI/badge.svg?style=for-the-badge)

# Plastic style
![CI](https://github.com/USER/REPO/workflows/CI/badge.svg?style=plastic)

# Social style
![CI](https://github.com/USER/REPO/workflows/CI/badge.svg?style=social)
```

### Dynamic README with Multiple Badges

```markdown
# My Project

## Build Status

| Workflow | Status |
|----------|--------|
| Tests | [![Tests](https://github.com/USER/REPO/workflows/Tests/badge.svg)](https://github.com/USER/REPO/actions/workflows/tests.yml) |
| Security | [![Security](https://github.com/USER/REPO/workflows/Security/badge.svg)](https://github.com/USER/REPO/actions/workflows/security.yml) |
| Deploy | [![Deploy](https://github.com/USER/REPO/workflows/Deploy/badge.svg?branch=main)](https://github.com/USER/REPO/actions/workflows/deploy.yml) |

### Branch Status

- **main**: ![main](https://github.com/USER/REPO/workflows/CI/badge.svg?branch=main)
- **develop**: ![develop](https://github.com/USER/REPO/workflows/CI/badge.svg?branch=develop)
```

## Workflow Run History

### Viewing History

```yaml
Actions tab → Select workflow → See all runs

# Information shown:
- Status and conclusion
- Trigger event and actor  
- Commit SHA and message
- Duration
- Billable time
```

### Analyzing Trends

Look for patterns:

```yaml
# Performance degradation
Duration increasing over time? → Check for:
- Growing test suites
- Larger dependencies
- Cache misses

# Failure patterns
Failures at specific times? → Check for:
- Flaky tests
- External service dependencies
- Resource constraints
```

### History via API

```javascript
// Get workflow run history
const runs = await octokit.rest.actions.listWorkflowRuns({
  owner: 'octocat',
  repo: 'hello-world',
  workflow_id: 'ci.yml',
  per_page: 100
});

// Analyze success rate
const successRate = runs.data.workflow_runs
  .filter(run => run.conclusion === 'success')
  .length / runs.data.total_count;

console.log(`Success rate: ${(successRate * 100).toFixed(2)}%`);

// Find longest running
const longest = runs.data.workflow_runs
  .reduce((max, run) => {
    const duration = new Date(run.updated_at) - new Date(run.created_at);
    return duration > max.duration ? { run, duration } : max;
  }, { duration: 0 });
```

## Skipping Workflow Runs

### Skip Commits

```bash
# Skip all CI
git commit -m "docs: update README [skip ci]"
git commit -m "docs: update README [ci skip]"
git commit -m "docs: update README [no ci]"
git commit -m "docs: update README [skip actions]"
git commit -m "docs: update README [actions skip]"

# Works in PR titles too
"Update dependencies [skip ci]"
```

### Path-Based Skipping

```yaml
on:
  push:
    paths-ignore:
      - '**.md'
      - 'docs/**'
      - '.gitignore'
      - 'LICENSE'
    paths:
      - 'src/**'
      - 'tests/**'
      - 'package.json'
```

### Conditional Skipping

```yaml
jobs:
  check:
    runs-on: ubuntu-latest
    outputs:
      should-run: ${{ steps.check.outputs.should-run }}
    steps:
      - uses: actions/checkout@v4
      - id: check
        run: |
          # Skip if only docs changed
          if git diff --name-only HEAD^ HEAD | grep -qvE '\.(md|txt)$'; then
            echo "should-run=true" >> $GITHUB_OUTPUT
          else
            echo "should-run=false" >> $GITHUB_OUTPUT
          fi
          
  build:
    needs: check
    if: needs.check.outputs.should-run == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."
```

## Fork Workflow Management

### Understanding Fork PRs

PRs from forks need special handling:

```yaml
# Default behavior
- No secrets access
- No write permissions
- Workflows need approval

# First-time contributors
- Always need approval
- See "Approve and run" button
```

### Approval Process

1. **Review the Changes**
   ```yaml
   # Check for:
   - Malicious workflow changes
   - Secret exfiltration attempts
   - Resource abuse (matrix bombs)
   ```

2. **Approve Carefully**
   ```yaml
   # In PR:
   "Approve and run workflows" button
   
   # Approval is for:
   - Current SHA only
   - New commits need re-approval
   ```

### Safe Fork Handling

```yaml
name: Safe Fork PR
on:
  pull_request_target:  # Runs in base context
    types: [opened, synchronize]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          
      - name: Validate PR
        run: |
          # Run safe checks only
          # No secret access
          # No deployments
```

### Fork Settings

Repository Settings → Actions → Fork pull request workflows:

```yaml
# Options:
"Require approval for first-time contributors" (default)
"Require approval for all outside collaborators"
"Never require approval" (dangerous!)
```

## Cache Management UI

### Viewing Caches

```yaml
Actions tab → Caches (left sidebar)

# Shows:
- Cache key
- Size
- Created date
- Last accessed
- Branch scope
```

### Deleting Caches

```yaml
# Manual deletion
Cache list → Select cache → Delete

# Why delete:
- Corrupted cache
- Outdated dependencies
- Free up space
- Force fresh builds
```

### Cache Strategies

```yaml
# Version your cache keys
key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}-v1
                                                                    ↑
                                                        Bump to invalidate

# Set cache limits
- name: Cache dependencies
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
  env:
    SEGMENT_DOWNLOAD_TIMEOUT_MINS: 5  # Timeout for segment downloads
```

## Manual Triggers (workflow_dispatch)

### Rich Input Forms

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        type: choice
        options:
          - development
          - staging
          - production
        required: true
        
      version:
        description: 'Version to deploy'
        type: string
        required: true
        default: 'latest'
        
      debug:
        description: 'Enable debug mode'
        type: boolean
        default: false
        
      log-level:
        description: 'Log level'
        type: choice
        options:
          - info
          - warning
          - debug
        default: 'info'
```

### Triggering via UI

```yaml
Actions tab → Select workflow → Run workflow

# Fill in the form:
- Select branch
- Fill inputs
- Click "Run workflow"
```

### Triggering via CLI

```bash
# Basic trigger
gh workflow run deploy.yml

# With inputs
gh workflow run deploy.yml \
  -f environment=staging \
  -f version=1.2.3 \
  -f debug=true

# On specific branch
gh workflow run deploy.yml \
  --ref develop \
  -f environment=development
```

### Triggering via API

```javascript
await octokit.rest.actions.createWorkflowDispatch({
  owner: 'octocat',
  repo: 'hello-world',
  workflow_id: 'deploy.yml',
  ref: 'main',
  inputs: {
    environment: 'production',
    version: '1.2.3',
    debug: 'false'
  }
});
```

## Best Practices

### 1. Monitoring Strategy

```yaml
# Daily checks:
- Failed workflows
- Long-running jobs
- Queued workflows

# Weekly:
- Success rate trends
- Performance patterns
- Cache hit rates

# Monthly:
- Clean old runs
- Review billable minutes
- Update badges
```

### 2. Efficient Debugging

```yaml
# Start simple:
1. Check workflow visualization
2. Look for red X marks
3. Read error annotations
4. Search logs for "error"
5. Enable debug if needed
```

### 3. Run Hygiene

```yaml
# Keep it clean:
- Delete failed experiment runs
- Archive old deployment logs
- Document run patterns
- Set up alerts for failures
```

### 4. Fork Security

```yaml
# Never auto-approve
# Review workflow changes
# Use pull_request_target carefully
# Limit secrets in fork contexts
```

## Advanced Patterns

### Workflow Run Notifications

```yaml
name: Notify on Failure
on:
  workflow_run:
    workflows: [CI, Deploy]
    types: [completed]

jobs:
  notify:
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    runs-on: ubuntu-latest
    steps:
      - name: Send notification
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -H 'Content-type: application/json' \
            -d '{
              "text": "Workflow failed: ${{ github.event.workflow_run.name }}",
              "attachments": [{
                "color": "danger",
                "fields": [{
                  "title": "Repository",
                  "value": "${{ github.repository }}"
                }, {
                  "title": "Run URL",
                  "value": "${{ github.event.workflow_run.html_url }}"
                }]
              }]
            }'
```

### Bulk Operations Script

```bash
#!/bin/bash
# bulk-workflow-ops.sh

# Cancel all queued runs
cancel_queued() {
  gh run list --status=queued --json databaseId -q '.[].databaseId' | \
    xargs -I {} gh run cancel {}
}

# Delete old runs
delete_old_runs() {
  days=${1:-30}
  gh run list --limit 1000 --json databaseId,createdAt | \
    jq -r ".[] | select(.createdAt < (now - 86400 * $days | strftime(\"%Y-%m-%dT%H:%M:%SZ\"))) | .databaseId" | \
    xargs -I {} gh run delete {}
}

# Re-run all failed
rerun_failed() {
  gh run list --workflow="${1}" --status=failure --limit 10 --json databaseId -q '.[].databaseId' | \
    xargs -I {} gh run rerun {} --failed
}
```

### Performance Dashboard

```yaml
name: Performance Tracking
on:
  workflow_run:
    workflows: [CI]
    types: [completed]

jobs:
  track:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Record metrics
        uses: actions/github-script@v7
        with:
          script: |
            const run = context.payload.workflow_run;
            const duration = new Date(run.updated_at) - new Date(run.created_at);
            
            // Store in issue for tracking
            const body = `
            ## Run Metrics - ${new Date().toISOString()}
            - Duration: ${Math.round(duration / 1000)}s
            - Status: ${run.conclusion}
            - SHA: ${run.head_sha.substr(0, 7)}
            `;
            
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: 1, // Metrics tracking issue
              body
            });
```

## The Command Center

Your workflow runs are your CI/CD heartbeat. Monitor them, manage them, learn from them. Every run tells you something - listen.

Master these tools, and you'll debug faster, ship confidently, and sleep better.
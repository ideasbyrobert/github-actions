# Advanced Triggers: Beyond Push and PR

## The Core Truth
Push and pull_request cover 80% of needs. But the other 20%? That's where the magic happens. Chain workflows, respond to external events, orchestrate complex pipelines. Here's how.

## The Trigger Hierarchy

### Level 1: Basic (You Know These)
```yaml
on:
  push:
  pull_request:
  schedule:
  workflow_dispatch:
```

### Level 2: Advanced (The Power Tools)
```yaml
on:
  workflow_run:      # Chain workflows
  repository_dispatch: # External triggers
  workflow_call:     # Reusable workflows
  release:          # Release events
  deployment:       # Deployment events
  check_run:        # Status checks
```

### Level 3: Exotic (The Secret Weapons)
```yaml
on:
  registry_package:  # Package events
  discussion:       # Discussion events
  milestone:        # Project milestones
  project_card:     # Project board moves
```

## Workflow Chaining: The workflow_run Event

### Basic Chain
```yaml
# First workflow: build.yml
name: Build
on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build

# Second workflow: deploy.yml  
name: Deploy After Build
on:
  workflow_run:
    workflows: [Build]
    types: [completed]

jobs:
  deploy:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build succeeded, deploying..."
```

**The power**: Separate concerns. Build workflow doesn't know about deploy.

### Advanced Chain with Artifacts
```yaml
# build.yml uploads artifacts
- uses: actions/upload-artifact@v4
  with:
    name: build-output
    path: dist/

# deploy.yml downloads from previous workflow
name: Deploy
on:
  workflow_run:
    workflows: [Build]
    types: [completed]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Download artifact from build
        uses: actions/github-script@v7
        with:
          script: |
            // Get the workflow run
            const run = context.payload.workflow_run;
            
            // List artifacts
            const artifacts = await github.rest.actions.listWorkflowRunArtifacts({
              owner: context.repo.owner,
              repo: context.repo.repo,
              run_id: run.id
            });
            
            // Download specific artifact
            const artifact = artifacts.data.artifacts.find(a => a.name === 'build-output');
            const download = await github.rest.actions.downloadArtifact({
              owner: context.repo.owner,
              repo: context.repo.repo,
              artifact_id: artifact.id,
              archive_format: 'zip'
            });
            
            // Save it
            require('fs').writeFileSync('build.zip', Buffer.from(download.data));
            
      - run: unzip build.zip
```

### Multiple Workflow Dependencies
```yaml
name: Integration Tests
on:
  workflow_run:
    workflows: 
      - "Backend Build"
      - "Frontend Build"
    types: [completed]

jobs:
  test:
    if: |
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.workflow_id == 'backend-build.yml'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Running integration tests..."
```

## External Triggers: repository_dispatch

### Basic External Trigger
```yaml
# Workflow that listens
name: External Deploy
on:
  repository_dispatch:
    types: [deploy-prod]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Deploying version ${{ github.event.client_payload.version }}"
          echo "Environment: ${{ github.event.client_payload.environment }}"
```

### Trigger from Outside
```bash
# From external service
curl -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{
    "event_type": "deploy-prod",
    "client_payload": {
      "version": "v1.2.3",
      "environment": "production"
    }
  }'
```

### Multi-Event Dispatcher
```yaml
name: Event Router
on:
  repository_dispatch:

jobs:
  route:
    runs-on: ubuntu-latest
    steps:
      - name: Route to appropriate job
        run: |
          case "${{ github.event.action }}" in
            deploy)
              echo "::notice::Triggering deployment"
              ;;
            rollback)
              echo "::warning::Triggering rollback"
              ;;
            test)
              echo "::notice::Triggering tests"
              ;;
            *)
              echo "::error::Unknown event type"
              exit 1
              ;;
          esac
          
  deploy:
    if: github.event.action == 'deploy'
    needs: route
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh ${{ github.event.client_payload.version }}
      
  rollback:
    if: github.event.action == 'rollback'
    needs: route
    runs-on: ubuntu-latest
    steps:
      - run: ./rollback.sh ${{ github.event.client_payload.version }}
```

## Release Events: Automate Everything

### Complete Release Automation
```yaml
name: Release Pipeline
on:
  release:
    types: [published, edited, prereleased]

jobs:
  process-release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.release.tag_name }}
          
      - name: Determine release type
        id: release-type
        run: |
          if [[ "${{ github.event.release.prerelease }}" == "true" ]]; then
            echo "type=beta" >> $GITHUB_OUTPUT
            echo "channel=beta" >> $GITHUB_OUTPUT
          elif [[ "${{ github.event.release.tag_name }}" =~ ^v[0-9]+\.[0-9]+\.0$ ]]; then
            echo "type=minor" >> $GITHUB_OUTPUT
            echo "channel=stable" >> $GITHUB_OUTPUT
          else
            echo "type=patch" >> $GITHUB_OUTPUT
            echo "channel=stable" >> $GITHUB_OUTPUT
          fi
          
      - name: Build release artifacts
        run: |
          npm ci
          npm run build:${{ steps.release-type.outputs.channel }}
          
      - name: Upload release assets
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const release = context.payload.release;
            
            // Upload each platform build
            for (const platform of ['linux', 'darwin', 'win32']) {
              const filename = `app-${platform}-${{ github.event.release.tag_name }}.zip`;
              
              await github.rest.repos.uploadReleaseAsset({
                owner: context.repo.owner,
                repo: context.repo.repo,
                release_id: release.id,
                name: filename,
                data: fs.readFileSync(filename)
              });
            }
```

## Check Events: Status Integration

### Custom Status Checks
```yaml
name: Custom Check
on:
  check_run:
    types: [created, rerequested]

jobs:
  validate:
    if: github.event.check_run.app.id == 12345  # Your app ID
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.check_run.head_sha }}
          
      - name: Update check status
        uses: actions/github-script@v7
        with:
          script: |
            // Set to in_progress
            await github.rest.checks.update({
              owner: context.repo.owner,
              repo: context.repo.repo,
              check_run_id: context.payload.check_run.id,
              status: 'in_progress',
              started_at: new Date().toISOString()
            });
            
      - name: Run validation
        id: validate
        run: |
          # Your validation logic
          ./validate.sh
          
      - name: Report results
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const conclusion = '${{ steps.validate.outcome }}' === 'success' ? 'success' : 'failure';
            
            await github.rest.checks.update({
              owner: context.repo.owner,
              repo: context.repo.repo,
              check_run_id: context.payload.check_run.id,
              status: 'completed',
              conclusion,
              completed_at: new Date().toISOString(),
              output: {
                title: 'Validation Results',
                summary: `Validation ${conclusion}`,
                text: 'Detailed results here...'
              }
            });
```

## Complex Trigger Patterns

### Multi-Event Coordination
```yaml
name: Smart Deploy
on:
  push:
    branches: [main]
  pull_request:
    types: [closed]
  workflow_dispatch:
    inputs:
      force:
        type: boolean
        default: false
  schedule:
    - cron: '0 2 * * 1'  # Weekly on Monday

jobs:
  decide-action:
    runs-on: ubuntu-latest
    outputs:
      action: ${{ steps.decide.outputs.action }}
    steps:
      - id: decide
        run: |
          if [[ "${{ github.event_name }}" == "schedule" ]]; then
            echo "action=maintenance" >> $GITHUB_OUTPUT
          elif [[ "${{ github.event_name }}" == "workflow_dispatch" ]] && [[ "${{ inputs.force }}" == "true" ]]; then
            echo "action=force-deploy" >> $GITHUB_OUTPUT
          elif [[ "${{ github.event_name }}" == "pull_request" ]] && [[ "${{ github.event.pull_request.merged }}" == "true" ]]; then
            echo "action=deploy" >> $GITHUB_OUTPUT
          elif [[ "${{ github.event_name }}" == "push" ]]; then
            echo "action=deploy" >> $GITHUB_OUTPUT
          else
            echo "action=skip" >> $GITHUB_OUTPUT
          fi
```

### Webhook to Workflow Bridge
```yaml
# Receive any webhook and convert to workflow
name: Webhook Handler
on:
  repository_dispatch:
    types: [webhook]

jobs:
  process:
    runs-on: ubuntu-latest
    steps:
      - name: Parse webhook
        id: parse
        run: |
          PAYLOAD='${{ toJSON(github.event.client_payload) }}'
          
          # Extract webhook type
          HOOK_TYPE=$(echo $PAYLOAD | jq -r .webhook_type)
          
          case $HOOK_TYPE in
            jira)
              echo "source=jira" >> $GITHUB_OUTPUT
              echo "issue=$(echo $PAYLOAD | jq -r .issue.key)" >> $GITHUB_OUTPUT
              ;;
            slack)
              echo "source=slack" >> $GITHUB_OUTPUT
              echo "channel=$(echo $PAYLOAD | jq -r .channel)" >> $GITHUB_OUTPUT
              ;;
            custom)
              echo "source=custom" >> $GITHUB_OUTPUT
              echo "action=$(echo $PAYLOAD | jq -r .action)" >> $GITHUB_OUTPUT
              ;;
          esac
```

### Cross-Repository Orchestration
```yaml
name: Multi-Repo Deploy
on:
  repository_dispatch:
    types: [deploy-all]

jobs:
  trigger-deploys:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        repo: [frontend, backend, api, docs]
    steps:
      - name: Trigger ${{ matrix.repo }} deployment
        run: |
          curl -X POST \
            -H "Authorization: token ${{ secrets.CROSS_REPO_TOKEN }}" \
            -H "Accept: application/vnd.github.v3+json" \
            https://api.github.com/repos/${{ github.repository_owner }}/${{ matrix.repo }}/dispatches \
            -d '{
              "event_type": "deploy",
              "client_payload": {
                "version": "${{ github.event.client_payload.version }}",
                "triggered_by": "${{ github.repository }}"
              }
            }'
```

## Event Filtering Mastery

### Advanced Path Filtering
```yaml
on:
  push:
    paths:
      - 'src/**'
      - '!src/tests/**'  # Exclude tests
      - '*.json'
      - '!package-lock.json'  # Exclude lock file
    paths-ignore:
      - 'docs/**'
      - '**.md'
```

### Tag Pattern Filtering
```yaml
on:
  push:
    tags:
      - 'v[0-9]+.[0-9]+.[0-9]+'  # v1.2.3
      - '!v*-beta*'  # Exclude beta tags
    tags-ignore:
      - 'nightly-*'
```

### Complex Branch Filtering
```yaml
on:
  push:
    branches:
      - main
      - 'releases/**'
      - '!releases/**-beta'
  pull_request:
    branches:
      - main
      - develop
```

## The Ultimate Trigger Reference

```yaml
on:
  # Code triggers
  push:                    # Any push
  pull_request:           # PR opened, updated
  pull_request_target:    # PR from fork (careful!)
  
  # Workflow triggers
  workflow_dispatch:      # Manual button
  workflow_run:          # After another workflow
  workflow_call:         # Reusable workflow
  
  # External triggers
  repository_dispatch:    # API trigger
  
  # Release triggers
  release:               # Release created/published
  
  # Schedule triggers
  schedule:              # Cron schedule
  
  # Issue/PR triggers
  issues:                # Issue opened/closed
  issue_comment:         # Comment on issue/PR
  
  # Project triggers
  project:               # Project board changes
  project_card:          # Card moved
  project_column:        # Column changes
  
  # Other triggers
  create:                # Branch/tag created
  delete:                # Branch/tag deleted
  deployment:            # Deployment created
  deployment_status:     # Deployment status changed
  discussion:            # Discussion events
  fork:                  # Repository forked
  gollum:                # Wiki page updated
  milestone:             # Milestone events
  page_build:           # GitHub Pages built
  public:               # Repo made public
  registry_package:     # Package published
  status:               # Commit status updated
  watch:                # Repo starred
```

Master these triggers. Build workflows that react to everything. Your repository becomes truly alive.
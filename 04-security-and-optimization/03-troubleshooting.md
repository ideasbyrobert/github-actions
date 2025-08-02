# Troubleshooting: When Things Go Wrong

## The Core Truth
Workflows fail. It's not if, it's when. The difference between a 5-minute fix and a 5-hour nightmare is knowing how to debug. Here's your systematic approach to fixing anything.

## The Debug Hierarchy

> **Note**: For comprehensive workflow run management including monitoring, logs, and debugging UI features, see [07-workflow-run-management.md](../02-workflow-mastery/07-workflow-run-management.md)

### Level 1: Enable Debug Logging
```yaml
# Repository Settings → Secrets → Actions
# Add these secrets:
ACTIONS_RUNNER_DEBUG: true  # Runner diagnostic logs
ACTIONS_STEP_DEBUG: true     # Verbose step execution

# Or enable when re-running failed jobs:
# Click "Re-run jobs" → ✓ Enable debug logging
```

Now workflows show EVERYTHING. Use sparingly - logs get huge. Debug logs appear in the `runner-diagnostic-logs/` folder when you download log archives.

### Level 2: Strategic Debugging
```yaml
steps:
  - name: Debug context
    run: |
      echo "Event: ${{ github.event_name }}"
      echo "Ref: ${{ github.ref }}"
      echo "SHA: ${{ github.sha }}"
      echo "Actor: ${{ github.actor }}"
      
  - name: Debug environment
    run: |
      echo "Runner: ${{ runner.os }}"
      echo "Working directory: $(pwd)"
      echo "Files: $(ls -la)"
      
  - name: Debug event payload
    env:
      GITHUB_CONTEXT: ${{ toJSON(github) }}
    run: echo "$GITHUB_CONTEXT"
```

## Common Failures and Fixes

### Problem 1: Workflow Not Triggering
```yaml
# Symptom: Push code, nothing happens

# Debug steps:
1. Check workflow file location
   ✓ .github/workflows/file.yml
   ✗ .github/workflow/file.yml (missing 's')

2. Validate YAML
   - Use yamllint or online validator
   - Check indentation (spaces, not tabs)

3. Check triggers
   on:
     push:
       branches: [main]  # Are you pushing to main?
       paths: ['src/**'] # Did you change src/?

4. Check workflow list
   gh workflow list  # Is it disabled?
```

### Problem 2: Permission Denied
```yaml
# Error: Permission denied, cannot write

# Fix 1: Add permissions
permissions:
  contents: write
  pull-requests: write

# Fix 2: Use GITHUB_TOKEN correctly
- name: Create PR
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: gh pr create --title "Update"

# Fix 3: Check branch protection
# Settings → Branches → Check rules
```

### Problem 3: Secret Not Found
```yaml
# Error: secret.API_KEY is not defined

# Debug process:
- name: Check if secret exists
  run: |
    if [ -z "${{ secrets.API_KEY }}" ]; then
      echo "::error::API_KEY not found in secrets"
      echo "::error::Check: Settings → Secrets → Actions"
      exit 1
    fi

# Common causes:
1. Typo in secret name (API_KEY vs API_TOKEN)
2. Secret in wrong scope (repo vs environment)
3. Environment not specified in job
```

### Problem 4: Cache Not Working
```yaml
# Symptom: Cache always misses

# Debug cache keys:
- uses: actions/cache@v4
  id: cache
  with:
    path: node_modules
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    
- name: Debug cache
  run: |
    echo "Cache hit: ${{ steps.cache.outputs.cache-hit }}"
    echo "Cache key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}"
    echo "Lock file exists: $(test -f package-lock.json && echo 'yes' || echo 'no')"

# Common fixes:
1. Ensure lock file exists
2. Use restore-keys for partial matches
3. Check cache size (< 10GB limit)
```

### Problem 5: Artifact Upload Fails
```yaml
# Error: Artifact not found

# Debug pattern:
- name: Check files before upload
  run: |
    echo "Current directory: $(pwd)"
    echo "Files:"
    find . -name "*.zip" -o -name "dist" -type d
    
- uses: actions/upload-artifact@v4
  with:
    name: my-artifact
    path: |
      dist/
      !dist/**/*.map  # Exclude source maps
    if-no-files-found: error  # Fail explicitly
```

## The Debugging Workflow

### Step 1: Isolate the Problem
```yaml
name: Debug Workflow
on: workflow_dispatch

jobs:
  debug:
    runs-on: ubuntu-latest
    steps:
      # Test individual components
      - name: Test checkout
        uses: actions/checkout@v4
        
      - name: Test secret access
        run: echo "Secret length: ${#SECRET}"
        env:
          SECRET: ${{ secrets.TEST_SECRET }}
          
      - name: Test network
        run: |
          curl -I https://api.github.com
          nslookup github.com
          
      - name: Test tools
        run: |
          node --version
          npm --version
          git --version
```

### Step 2: Reproduce Locally
```bash
# Use act to run workflows locally
brew install act
act -l  # List workflows
act push  # Simulate push event
act -s MY_SECRET=value  # With secrets
```

### Step 3: Binary Search
```yaml
# Comment out half the steps
# If it works, problem is in commented half
# Repeat until you find the culprit

steps:
  - uses: actions/checkout@v4
  - run: npm install
  # - run: npm test  # Start here
  # - run: npm build
  # - run: npm deploy
```

## The Error Patterns

### Pattern 1: Exit Code Debugging
```yaml
- name: Run with error handling
  id: risky-step
  continue-on-error: true
  run: |
    ./might-fail.sh
    echo "exit-code=$?" >> $GITHUB_OUTPUT
    
- name: Handle failure
  if: steps.risky-step.outputs.exit-code != '0'
  run: |
    echo "Step failed with code: ${{ steps.risky-step.outputs.exit-code }}"
    case "${{ steps.risky-step.outputs.exit-code }}" in
      1) echo "General error" ;;
      2) echo "Misuse of shell command" ;;
      126) echo "Command not executable" ;;
      127) echo "Command not found" ;;
      *) echo "Unknown error" ;;
    esac
```

### Pattern 2: Timeout Debugging
```yaml
- name: Long running task
  timeout-minutes: 30
  run: |
    # Add progress indicators
    for i in {1..100}; do
      echo "Progress: $i/100"
      ./process-item.sh $i
    done
    
- name: Debug hanging step
  run: |
    # Set aggressive timeout
    timeout 60s ./might-hang.sh || {
      echo "::error::Command timed out after 60s"
      ps aux | grep might-hang
      exit 1
    }
```

### Pattern 3: Matrix Debugging
```yaml
strategy:
  fail-fast: false  # See all failures
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    
steps:
  - name: OS-specific debug
    run: |
      echo "OS: ${{ matrix.os }}"
      echo "Runner: ${{ runner.os }}"
      
      if [ "${{ runner.os }}" = "Windows" ]; then
        echo "Path separator: \\"
        dir
      else
        echo "Path separator: /"
        ls -la
      fi
```

## The Recovery Patterns

### Re-run Failed Jobs
```yaml
# Add manual re-run trigger
on:
  workflow_dispatch:
    inputs:
      failed-run-id:
        description: 'Run ID to retry'
        required: false

steps:
  - name: Get failed job info
    if: inputs.failed-run-id
    run: |
      gh run view ${{ inputs.failed-run-id }} --json jobs \
        --jq '.jobs[] | select(.conclusion == "failure") | .name'
```

### Self-Healing Workflows
```yaml
- name: Auto-fix common issues
  run: |
    # Clear corrupted cache
    if [ -d node_modules ] && ! npm list; then
      echo "::warning::Corrupted node_modules, clearing"
      rm -rf node_modules
      npm install
    fi
    
    # Fix permissions
    if ! [ -w . ]; then
      echo "::warning::Fixing permissions"
      sudo chown -R $USER:$USER .
    fi
```

## The Diagnostic Commands

### Essential GitHub CLI Commands
```bash
# Workflow debugging
gh workflow list
gh workflow view workflow.yml
gh run list --workflow=workflow.yml
gh run view RUN_ID
gh run view RUN_ID --log
gh run view RUN_ID --log-failed
gh run rerun RUN_ID
gh run rerun RUN_ID --failed

# Secret debugging
gh secret list
gh secret set SECRET_NAME

# API debugging
gh api /repos/OWNER/REPO/actions/runs
gh api /repos/OWNER/REPO/actions/workflows
```

### Workflow Annotations
```yaml
- name: Add annotations
  run: |
    echo "::notice::This is informational"
    echo "::warning::This needs attention"
    echo "::error::This is broken"
    echo "::error file=app.js,line=10::Syntax error"
    
    # Group output
    echo "::group::Detailed logs"
    echo "Line 1"
    echo "Line 2"
    echo "::endgroup::"
```

## The Ultimate Debug Template

```yaml
name: Debug Everything
on:
  workflow_dispatch:
  workflow_call:

jobs:
  debug-context:
    runs-on: ubuntu-latest
    steps:
      - name: Dump contexts
        env:
          GITHUB_CONTEXT: ${{ toJSON(github) }}
          ENV_CONTEXT: ${{ toJSON(env) }}
          JOB_CONTEXT: ${{ toJSON(job) }}
          RUNNER_CONTEXT: ${{ toJSON(runner) }}
          SECRETS_CONTEXT: ${{ toJSON(secrets) }}
        run: |
          echo "::group::GitHub Context"
          echo "$GITHUB_CONTEXT" | jq '.'
          echo "::endgroup::"
          
          echo "::group::Environment"
          printenv | sort
          echo "::endgroup::"
          
          echo "::group::System Info"
          uname -a
          df -h
          free -m
          echo "::endgroup::"
          
          echo "::group::Network"
          ip addr
          netstat -tuln
          echo "::endgroup::"
          
      - name: Test everything
        run: |
          # Test commands exist
          for cmd in git node npm docker; do
            if command -v $cmd &> /dev/null; then
              echo "✓ $cmd: $($cmd --version 2>&1 | head -1)"
            else
              echo "✗ $cmd: not found"
            fi
          done
          
          # Test network
          for host in github.com api.github.com registry.npmjs.org; do
            if ping -c 1 $host &> /dev/null; then
              echo "✓ $host: reachable"
            else
              echo "✗ $host: unreachable"
            fi
          done
```

## The Golden Rules of Debugging

1. **Read the error message** - It usually tells you exactly what's wrong
2. **Check the basics first** - Typos, indentation, file location
3. **Isolate the problem** - Comment out, binary search
4. **Use debug logging** - But turn it off after
5. **Test locally** - Use `act` for complex issues
6. **Check the docs** - The answer is often there
7. **Save your debug workflows** - You'll need them again

When in doubt, add more logging. When really in doubt, start over with a minimal workflow and build up.

Debugging is a skill. Practice it. Master it. Your future self will thank you.
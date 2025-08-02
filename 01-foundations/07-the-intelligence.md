# The Intelligence: Contexts and Expressions

## The Big Picture
Every workflow runs with knowledge. Total knowledge. About the event, the repository, the environment. This knowledge lives in "contexts" - and knowing how to access it is the difference between dumb workflows and smart ones.

## The Six Contexts That Matter

### 1. The `github` Context: Everything About Right Now
```yaml
${{ github.repository }}      # "owner/repo"
${{ github.actor }}          # "who triggered this"
${{ github.event_name }}     # "push", "pull_request", etc.
${{ github.ref }}            # "refs/heads/main"
${{ github.sha }}            # "abc123..." (commit SHA)
${{ github.workflow }}       # "CI" (workflow name)
${{ github.run_number }}     # 42 (increments each run)
${{ github.event }}          # The ENTIRE event payload
```

**The killer use case**:
```yaml
- name: Deploy to Production
  if: github.ref == 'refs/heads/main' && github.actor != 'dependabot[bot]'
  run: ./deploy.sh
```

### 2. The `env` Context: Your Variables
```yaml
env:
  VERSION: 1.2.3

steps:
  - run: echo "Building version ${{ env.VERSION }}"
  
  - run: echo "VERSION=1.2.4" >> $GITHUB_ENV
  - run: echo "Now version is ${{ env.VERSION }}"  # 1.2.4
```

**The insight**: `env` is mutable. You can change it mid-workflow.

### 3. The `secrets` Context: The Vault
```yaml
steps:
  - name: Deploy
    env:
      API_KEY: ${{ secrets.DEPLOY_KEY }}
      TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Always available
    run: ./deploy.sh
```

**The rules**:
- Never echo secrets (GitHub redacts them anyway)
- `GITHUB_TOKEN` is free and automatic
- Other secrets: Settings → Secrets → Actions

### 4. The `steps` Context: Step Communication
```yaml
steps:
  - id: get-version
    run: echo "version=1.2.3" >> $GITHUB_OUTPUT
  
  - id: get-name  
    run: echo "name=MyApp" >> $GITHUB_OUTPUT
  
  - run: |
      echo "Building ${{ steps.get-name.outputs.name }}"
      echo "Version ${{ steps.get-version.outputs.version }}"
```

**The pattern**: Give steps IDs, they can talk to each other.

### 5. The `runner` Context: The Machine
```yaml
${{ runner.os }}           # "Linux", "Windows", "macOS"
${{ runner.temp }}         # Temp directory path
${{ runner.tool_cache }}   # Where tools are cached

steps:
  - run: |
      if [ "${{ runner.os }}" == "Windows" ]; then
        build.bat
      else
        ./build.sh
      fi
```

### 6. The `job` Context: Job State
```yaml
${{ job.status }}          # "success", "failure", "cancelled"
${{ job.container }}       # Container info if using one

steps:
  - if: always()
    run: echo "Job status is ${{ job.status }}"
```

## Expressions: Your Logic Language

### The Basics That Do Everything
```yaml
# Equality
if: github.ref == 'refs/heads/main'
if: github.event_name != 'schedule'

# Logic
if: success() && github.actor != 'bot'
if: failure() || cancelled()

# Existence
if: github.event.pull_request
if: env.DEPLOY_KEY != ''
```

### The Functions That Matter

#### String Functions
```yaml
if: contains(github.ref, 'release/')
if: startsWith(github.ref, 'refs/tags/')
if: endsWith(github.actor, '[bot]')

# Real example
if: contains(github.event.pull_request.labels.*.name, 'urgent')
```

#### The Format Function
```yaml
env:
  MESSAGE: ${{ format('Hello {0} from {1}', github.actor, runner.os) }}
  
# Multiple values
TAG: ${{ format('{0}-{1}', github.run_number, github.sha) }}
```

#### The Join Function
```yaml
# Array to string
env:
  LABELS: ${{ join(github.event.pull_request.labels.*.name, ', ') }}
```

#### The Magic `toJSON` and `fromJSON`
```yaml
# Debug everything
- run: echo '${{ toJSON(github) }}'

# Parse JSON string
- id: parse
  run: echo 'data={"version":"1.2.3"}' >> $GITHUB_OUTPUT
- run: echo "${{ fromJSON(steps.parse.outputs.data).version }}"
```

#### The Cache Key Generator
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
```

## The Event Object: The Hidden Goldmine

Every event type has different data:

### Push Event
```yaml
${{ github.event.commits[0].message }}
${{ github.event.commits[0].author.name }}
${{ github.event.before }}  # Previous commit SHA
${{ github.event.after }}   # New commit SHA
```

### Pull Request Event
```yaml
${{ github.event.pull_request.number }}
${{ github.event.pull_request.title }}
${{ github.event.pull_request.user.login }}
${{ github.event.pull_request.base.ref }}  # Target branch
${{ github.event.pull_request.head.ref }}  # Source branch
```

### Issue Event
```yaml
${{ github.event.issue.number }}
${{ github.event.issue.title }}
${{ github.event.issue.labels[0].name }}
```

## The Power Patterns

### Pattern 1: Smart Deployment
```yaml
- name: Deploy
  if: |
    github.event_name == 'push' &&
    github.ref == 'refs/heads/main' &&
    contains(github.event.commits[0].message, '[deploy]')
  run: ./deploy.sh
```

### Pattern 2: Conditional Matrix
```yaml
strategy:
  matrix:
    include:
      - os: ubuntu-latest
        node: 20
      - os: windows-latest
        node: 20
        experimental: ${{ github.event_name == 'schedule' }}
```

### Pattern 3: Dynamic Secrets
```yaml
- name: Deploy to Environment
  env:
    DEPLOY_KEY: ${{ 
      github.ref == 'refs/heads/main' && 
      secrets.PROD_KEY || 
      secrets.DEV_KEY 
    }}
  run: ./deploy.sh
```

### Pattern 4: Step Outputs Chain
```yaml
- id: changes
  run: |
    if git diff --name-only HEAD^ | grep -q "^src/"; then
      echo "src=true" >> $GITHUB_OUTPUT
    fi

- if: steps.changes.outputs.src == 'true'
  run: npm test
```

## The Debug Superpower

When confused, dump everything:

```yaml
- name: Dump contexts
  env:
    GITHUB_CONTEXT: ${{ toJSON(github) }}
    ENV_CONTEXT: ${{ toJSON(env) }}
    JOB_CONTEXT: ${{ toJSON(job) }}
    STEPS_CONTEXT: ${{ toJSON(steps) }}
    RUNNER_CONTEXT: ${{ toJSON(runner) }}
  run: |
    echo "GitHub: $GITHUB_CONTEXT"
    echo "Env: $ENV_CONTEXT"
    echo "Job: $JOB_CONTEXT"
    echo "Steps: $STEPS_CONTEXT"
    echo "Runner: $RUNNER_CONTEXT"
```

## The Final Wisdom

Contexts and expressions are not complexity - they're intelligence. They let your workflows:
- Know why they're running
- React differently to different triggers
- Share data between steps
- Make decisions based on state

Master these, and your workflows become self-aware. They stop being scripts and start being smart automation.

The difference between a novice and an expert? The novice hardcodes. The expert uses context.
# The Flow: How Actions Actually Execute

## The Timeline of Truth
Here's exactly what happens when you push code, in order, with no mystery.

### Second 0: The Push
```bash
git push origin main
```
Your code leaves your machine.

### Second 1-2: The Detection
GitHub receives the push and asks: "Do any workflows care about this?"

It checks every `.github/workflows/*.yml` file:
```yaml
on: push  # This workflow cares!
```

### Second 3-5: The Decision
For each matching workflow, GitHub creates an execution plan:
- What jobs need to run?
- In what order?
- On what machines?

### Second 6-10: The Provisioning
GitHub spins up fresh virtual machines:
- Ubuntu boots in ~5 seconds
- Clean slate, no leftovers
- Your job owns this machine

### Second 11+: The Execution
Now the real work begins.

## The Step-by-Step Reality

### Phase 1: Job Initialization
```
▶ Set up job
  ✓ Preparing runner
  ✓ Setting up environment variables
  ✓ Preparing workflow directory
```

What's really happening:
- Machine gets assigned to your job
- GitHub clones the workflow file
- Environment variables get set (`GITHUB_*`)

### Phase 2: The Checkout Dance
```yaml
- uses: actions/checkout@v4
```

This ONE line does massive work:
1. Clones your repository
2. Checks out the exact commit that triggered the workflow
3. Sets up Git credentials
4. Positions you in the repo root

Without this? You have no code to work with.

### Phase 3: Your Steps Run
```yaml
- run: npm install
- run: npm test
```

Each step:
1. Starts in the repo root
2. Runs in a shell (bash by default)
3. Inherits environment from previous steps
4. Stops the job if it fails (exit code ≠ 0)

## The Hidden Intelligence

### Environment Variables Flow
```yaml
env:
  NODE_ENV: production  # Workflow level

jobs:
  build:
    env:
      CI: true  # Job level
    steps:
      - run: echo $TOKEN
        env:
          TOKEN: secret  # Step level
```

Variables cascade down: Workflow → Job → Step

### The Working Directory Dance
```yaml
- run: pwd  # /home/runner/work/my-repo/my-repo
- run: cd scripts && ./build.sh  # Works
- run: pwd  # Back to root! Each step resets
```

Each step starts fresh in the repository root. No state carries over unless you explicitly save it.

### The Success/Failure Chain
```yaml
- run: npm test        # Fails
- run: npm run deploy  # Never runs
- if: failure()
  run: npm run cleanup # Runs because previous step failed
```

By default: failure stops everything. Use `if:` conditions to override.

## The Parallel Universe

### Default: Everything Runs at Once
```yaml
jobs:
  test:    # Starts immediately
  lint:    # Starts immediately  
  build:   # Starts immediately
```

Three machines spin up. Three jobs run. No waiting.

### Controlled: Sequential Execution
```yaml
jobs:
  test:
    steps: [...]
  
  build:
    needs: test  # Wait for test
    steps: [...]
  
  deploy:
    needs: build  # Wait for build
    steps: [...]
```

Now it's a pipeline: test → build → deploy

## The Context Flow

At every moment, your workflow knows:
```yaml
- run: |
    echo "Event: ${{ github.event_name }}"
    echo "Branch: ${{ github.ref }}"
    echo "Commit: ${{ github.sha }}"
    echo "Actor: ${{ github.actor }}"
    echo "Repository: ${{ github.repository }}"
```

This context flows everywhere. Use it.

## The State Problem (And Solution)

### Problem: Steps Don't Share State
```yaml
- run: export MY_VAR=hello
- run: echo $MY_VAR  # Empty!
```

### Solution 1: Environment Files
```yaml
- run: echo "MY_VAR=hello" >> $GITHUB_ENV
- run: echo $MY_VAR  # hello
```

### Solution 2: Outputs
```yaml
- id: generate
  run: echo "value=hello" >> $GITHUB_OUTPUT
- run: echo "${{ steps.generate.outputs.value }}"  # hello
```

### Solution 3: Artifacts
```yaml
- run: echo "data" > file.txt
- uses: actions/upload-artifact@v4
  with:
    name: my-data
    path: file.txt
```

## The Performance Truth

### What's Slow:
- Spinning up runners (~10 seconds)
- Installing dependencies (npm install, apt-get)
- Building from scratch

### What's Fast:
- Running commands
- Using cached dependencies
- Parallel jobs

### The Optimization:
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

Cache once, reuse forever.

## The Mental Map

```
Push happens
  ↓
GitHub detects & decides
  ↓
Machines spin up (parallel)
  ↓
Each machine:
  - Gets the workflow
  - Runs steps in order
  - Reports back
  ↓
GitHub shows results
```

## The Final Truth

Actions isn't doing anything magical:
1. It's running shell commands
2. On temporary Linux machines
3. In response to events
4. With context about what triggered it

The power isn't in complexity. It's in simplicity, done at scale, triggered automatically.

That's the entire execution flow. No mysteries left.
# The Anatomy: Six Components, Zero Confusion

## The Brutal Truth
GitHub Actions has exactly six concepts. Not twenty. Not fifty. Six.

Master these six, and you own Actions. Everything else is noise.

## 1. Workflows: The Container
**What it really is**: A YAML file that says "when X happens, do Y"

**What matters**:
- Lives in `.github/workflows/`
- One file = one workflow
- Name it clearly: `deploy.yml`, not `workflow1.yml`

**The only syntax that matters**:
```yaml
name: What this workflow does
on: When to run
jobs: What to do
```

That's it. Three keys. Everything else is optional.

## 2. Events: The Triggers
**What it really is**: Stuff that happens in your repo

**The ones that matter** (90% of use cases):
- `push` - Code changed
- `pull_request` - PR opened/updated
- `workflow_dispatch` - Manual trigger
- `schedule` - Time-based

**The power move**:
```yaml
on:
  push:
    branches: [main]
    paths: ['src/**']
```
Don't react to everything. React to what matters.

## 3. Jobs: The Units of Work
**What it really is**: A task that runs on a machine

**What matters**:
- Jobs run in parallel by default
- Each job gets a fresh machine
- Jobs can depend on other jobs

**The pattern**:
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]
  
  deploy:
    needs: test  # Wait for test job
    runs-on: ubuntu-latest
    steps: [...]
```

Think of jobs as independent workers. They can work alone or together.

## 4. Steps: The Actual Commands
**What it really is**: The stuff that actually happens

**Two types only**:
1. Run a command: `run: npm test`
2. Use an action: `uses: actions/checkout@v4`

**The truth about steps**:
```yaml
steps:
  - uses: actions/checkout@v4  # Get the code
  - run: npm install           # Install dependencies
  - run: npm test              # Run tests
```

Steps run in order. One fails? The rest don't run. Simple.

## 5. Actions: The Reusable Parts
**What it really is**: Packaged steps someone else wrote

**The only ones you need to know**:
- `actions/checkout` - Get your code
- `actions/setup-node` - Install Node.js
- `actions/upload-artifact` - Save files

**The revelation**: You rarely need custom actions. Most workflows are just shell commands.

## 6. Runners: The Machines
**What it really is**: The computer that runs your job

**What matters**:
- `ubuntu-latest` - Use this 95% of the time
- `windows-latest` - When you must test Windows
- `macos-latest` - When you must test Mac

**The truth**: Unless you have special needs, always use `ubuntu-latest`. It's fast and free.

## The Architecture That Matters

```
Event happens
  ↓
Workflow triggers
  ↓
Jobs start (in parallel or sequence)
  ↓
Each job:
  - Gets a runner
  - Runs steps in order
  - Reports success/failure
```

## What's Actually Happening (The Demystification)

When you push code:
1. GitHub notices the push (event)
2. Checks `.github/workflows/` for matching workflows
3. Spins up virtual machines (runners)
4. Runs your commands (steps) on those machines
5. Reports results back to GitHub

It's not magic. It's just computers running commands when things happen.

## The 90% Use Case in 15 Lines

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm install
      - run: npm test
      - run: npm run build
```

This handles most projects. Everything else is edge cases.

## The Killer Insight

GitHub Actions isn't complex. It's dead simple:
1. Something happens (event)
2. A file describes what to do (workflow)
3. Machines run commands (jobs → steps)

The complexity isn't in Actions. It's in what you're trying to do with it.

Keep your workflows simple, and Actions stays simple.
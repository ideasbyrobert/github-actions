# The Syntax: YAML Without the Tears

## The Core Truth
GitHub Actions uses YAML. Not because YAML is great, but because it's readable. Here's everything that matters, nothing that doesn't.

## The Hierarchy of Power

```yaml
name: The workflow's name (optional but wise)
on: When this runs
env: Variables everywhere can see
defaults: Settings that apply everywhere
concurrency: How to handle multiple runs
jobs: The actual work
```

That's it. Six keys at the top level. Everything else is details.

## The "on" Key: Your Trigger System

### The Simple Triggers
```yaml
on: push                    # Any push
on: [push, pull_request]    # Multiple events
on: workflow_dispatch       # Manual button
```

### The Smart Triggers
```yaml
on:
  push:
    branches: [main, develop]
    paths: 
      - 'src/**'
      - '!src/tests/**'     # Exclude tests
  pull_request:
    types: [opened, synchronize]
```

**The insight**: Don't trigger on everything. Trigger on what matters.

## The "env" Key: Variables That Flow

```yaml
env:
  NODE_VERSION: 20          # Top level: everyone sees it

jobs:
  build:
    env:
      BUILD_MODE: production  # Job level: this job sees it
    steps:
      - run: echo $MESSAGE
        env:
          MESSAGE: hello      # Step level: just this step
```

**The cascade**: Variables flow down. Never up.

## The "defaults" Key: Stop Repeating Yourself

```yaml
defaults:
  run:
    shell: bash
    working-directory: ./app

jobs:
  test:
    steps:
      - run: npm test    # Runs in bash, in ./app
      - run: npm build   # Same defaults
```

**The power**: Set once, use everywhere.

## The "concurrency" Key: Traffic Control

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

**What this does**: 
- Push twice quickly? First run cancels
- Different branches? Run in parallel
- Same branch? Only latest runs

## The "jobs" Key: Where Work Happens

### The Minimal Job
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Done"
```

Three required things:
1. Job ID (`build`)
2. Runner (`runs-on`)
3. At least one step

### The Real-World Job
```yaml
jobs:
  test:
    name: Run Tests        # Human-readable name
    runs-on: ubuntu-latest
    timeout-minutes: 10    # Don't run forever
    
    strategy:
      matrix:
        node: [18, 20]
      fail-fast: false     # Don't stop if one fails
    
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

## The Steps: Your Commands

### Two Types Only
```yaml
steps:
  # Type 1: Use an action
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0    # Action inputs
  
  # Type 2: Run a command
  - run: |
      npm install
      npm test
```

## The Anatomy of a Step: Multi-Language Examples

A `step` is the smallest unit of work. It's either a `run` command or a reusable `uses` action. The most common pattern is to use a `setup-*` action to prepare an environment, then `run` commands in that environment.

Here's how it looks across different languages.

### Node.js

```yaml
- name: Set up Node.js
  # This action installs a specific Node.js version
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm' # Or 'yarn', 'pnpm'

- name: Install dependencies and run tests
  run: |
    npm ci
    npm test
```

### Python

```yaml
- name: Set up Python
  # This action installs a specific Python version
  uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'

- name: Install dependencies and run tests
  run: |
    pip install -r requirements.txt
    pytest
```

### Go

```yaml
- name: Set up Go
  # This action installs a specific Go version
  uses: actions/setup-go@v5
  with:
    go-version: '1.21'
    cache: true

- name: Run tests
  run: go test ./...
```

### Java (with Maven)

```yaml
- name: Set up JDK
  # This action installs a specific Java version
  uses: actions/setup-java@v4
  with:
    java-version: '17'
    distribution: 'temurin' # Popular open-source distribution
    cache: 'maven'

- name: Run tests with Maven
  run: mvn -B test
```

### Ruby

```yaml
- name: Set up Ruby
  # This action installs a specific Ruby version
  uses: ruby/setup-ruby@v1
  with:
    ruby-version: '3.2'
    bundler-cache: true # Caches gems

- name: Install dependencies and run tests
  run: |
    bundle install
    bundle exec rake
```

**Key Idea**: The pattern is always the same: `checkout` code -> `setup` environment -> `run` tools. Mastering this makes you language-agnostic in your CI/CD approach.

### The Power Features
```yaml
steps:
  - name: Only on main
    if: github.ref == 'refs/heads/main'
    run: ./deploy.sh
  
  - id: get-version
    run: echo "version=$(npm version)" >> $GITHUB_OUTPUT
  
  - run: echo "Version is ${{ steps.get-version.outputs.version }}"
```

## The Expression Syntax: Your Logic Layer

### The Basics
```yaml
if: success()                    # Previous step succeeded
if: failure()                    # Previous step failed
if: always()                     # Run no matter what
if: github.event_name == 'push'  # Conditional logic
```

### The Context Objects
```yaml
${{ github.repository }}     # owner/repo
${{ github.actor }}         # Who triggered this
${{ github.event_name }}    # What triggered this
${{ github.ref }}           # Branch/tag ref
${{ secrets.API_KEY }}      # Secret values
${{ env.NODE_VERSION }}     # Environment variables
```

## The Matrix: Multiplication Magic

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20]
    include:
      - os: ubuntu-latest
        node: 21
        experimental: true
    exclude:
      - os: windows-latest
        node: 18
```

**What happens**: Creates 5 jobs (2×2 + 1 include - 1 exclude)

## The Dependencies: Order Matters

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [...]
  
  build:
    needs: test    # Wait for test
    runs-on: ubuntu-latest
    steps: [...]
  
  deploy:
    needs: [test, build]    # Wait for both
    if: success()          # Only if both succeeded
    runs-on: ubuntu-latest
    steps: [...]
```

## The Syntax Pitfalls (And How to Avoid Them)

### Pitfall 1: Incorrect Indentation
```yaml
# WRONG
jobs:
build:            # Not indented
  runs-on: ubuntu-latest

# RIGHT
jobs:
  build:          # Indented
    runs-on: ubuntu-latest
```

### Pitfall 2: Quote Your Expressions
```yaml
# WRONG
if: github.ref == refs/heads/main

# RIGHT  
if: github.ref == 'refs/heads/main'
```

### Pitfall 3: Multi-line Strings
```yaml
# For commands
run: |
  line one
  line two

# For single line with literal newlines
run: "line one\nline two"
```

## The Golden Rules

1. **Indent with spaces, not tabs** (YAML law)
2. **Quote strings in expressions** (avoid parsing hell)
3. **Use `|` for multi-line commands** (readability)
4. **Name your steps** (debugging sanity)
5. **Set timeouts** (infinite runs = infinite bills)

## The Complete Mental Model

```yaml
name: What this workflow is called
on: What makes it run
env: Variables for everyone
defaults: Settings for everyone
concurrency: How multiple runs interact
jobs:
  job_id:
    name: What this job is called
    runs-on: What computer to use
    if: Should this job run?
    env: Variables for this job
    steps:
      - name: What this step does
        uses: OR run:
        if: Should this step run?
        with: OR env:
```

Master this structure, and you've mastered Actions syntax. Everything else is just looking up specific options when you need them.
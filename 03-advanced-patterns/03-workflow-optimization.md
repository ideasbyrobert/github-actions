# Workflow Optimization: Speed Without Sacrifice

## The Core Truth
Slow CI kills productivity. Every minute waiting is a minute not coding. Here's how to make workflows blazing fast without sacrificing reliability.

## The Speed Hierarchy

### Level 1: Cache Everything (80% of gains)
```yaml
- uses: actions/setup-node@v4
  with:
    cache: npm  # One line, massive speed up

# For custom caching
- uses: actions/cache@v4
  with:
    path: |
      ~/.npm
      ~/.cache
      node_modules
      .next/cache
    key: ${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**.[jt]s', '**.[jt]sx') }}
    restore-keys: |
      ${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-
      ${{ runner.os }}-
```

**The key insight**: Cache hit = 30 seconds. Cache miss = 3 minutes.

### Level 2: Parallelize Everything (15% of gains)
```yaml
jobs:
  # Bad: Sequential
  test:
    steps:
      - run: npm run lint
      - run: npm run test
      - run: npm run build

  # Good: Parallel
  lint:
    steps:
      - run: npm run lint
  test:
    steps:
      - run: npm run test
  build:
    steps:
      - run: npm run build
```

Three jobs, three machines, one-third the time.

### Level 3: Smart Triggering (5% of gains)
```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'package*.json'
      - '.github/workflows/**'
    paths-ignore:
      - '**.md'
      - 'docs/**'
```

Don't run CI for README changes.

## The Dependency Optimization Pattern

### Before: Install Everything Every Time
```yaml
steps:
  - uses: actions/checkout@v4
  - run: npm install  # 2-3 minutes
  - run: npm test
```

### After: Cache-First Strategy
```yaml
steps:
  - uses: actions/checkout@v4
  
  - name: Get npm cache directory
    id: npm-cache-dir
    shell: bash
    run: echo "dir=$(npm config get cache)" >> $GITHUB_OUTPUT
    
  - uses: actions/cache@v4
    id: npm-cache
    with:
      path: ${{ steps.npm-cache-dir.outputs.dir }}
      key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
      
  - run: npm ci --prefer-offline --no-audit  # 30 seconds with cache
  - run: npm test
```

**The secret flags**:
- `--prefer-offline`: Use cache first
- `--no-audit`: Skip security check (run separately)

## The Docker Optimization Pattern

### Slow: Build from Scratch
```yaml
- run: docker build -t myapp .  # 5-10 minutes
```

### Fast: Layer Caching
```yaml
- uses: docker/setup-buildx-action@v3

- uses: docker/build-push-action@v5
  with:
    context: .
    cache-from: type=gha
    cache-to: type=gha,mode=max
    tags: myapp:latest
```

**Result**: First build: 5 minutes. Subsequent: 30 seconds.

### Faster: Registry Caching
```yaml
- uses: docker/build-push-action@v5
  with:
    context: .
    cache-from: |
      type=registry,ref=myapp:buildcache
      type=gha
    cache-to: |
      type=registry,ref=myapp:buildcache,mode=max
      type=gha,mode=max
```

Cache survives even when GitHub cache expires.

## The Test Optimization Pattern

### Slow: Run All Tests Always
```yaml
- run: npm test  # 10 minutes
```

### Fast: Parallel Test Sharding
```yaml
test:
  strategy:
    matrix:
      shard: [1, 2, 3, 4]
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        cache: npm
    - run: npm ci
    - run: npm test -- --shard=${{ matrix.shard }}/4
```

**Result**: 10-minute test suite runs in 2.5 minutes.

### Faster: Smart Test Selection
```yaml
- name: Get changed files
  id: changed-files
  uses: tj-actions/changed-files@v39
  with:
    files: |
      src/**
      
- name: Run affected tests
  if: steps.changed-files.outputs.any_changed == 'true'
  run: |
    # Only test what changed
    npm test -- --findRelatedTests ${{ steps.changed-files.outputs.all_changed_files }}
```

## The Build Optimization Pattern

### The Incremental Build
```yaml
- uses: actions/cache@v4
  with:
    path: |
      .next/cache
      dist
      build
    key: build-${{ runner.os }}-${{ github.sha }}
    restore-keys: |
      build-${{ runner.os }}-
      
- run: npm run build -- --incremental
```

Previous build artifacts speed up next build.

### The Turbo Repo Pattern
```yaml
- name: Turbo Cache
  uses: actions/cache@v4
  with:
    path: .turbo
    key: turbo-${{ github.sha }}
    restore-keys: turbo-
    
- run: npx turbo run build test lint --cache-dir=.turbo
```

Turbo knows what changed. Only rebuilds affected packages.

## The Workflow Optimization Pattern

### Slow: Monolithic Workflow
```yaml
name: CI
on: [push]
jobs:
  everything:
    steps:
      - uses: actions/checkout@v4
      - run: npm install
      - run: npm run lint
      - run: npm test
      - run: npm run build
      - run: npm run e2e
```

### Fast: Fail Fast, Run Smart
```yaml
name: CI
on: [push]

jobs:
  quick-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run lint  # Fail fast on style issues
      
  test:
    needs: quick-checks  # Only if lint passes
    strategy:
      matrix:
        suite: [unit, integration]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          cache: npm
      - run: npm ci
      - run: npm run test:${{ matrix.suite }}
      
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          cache: npm
      - run: npm ci
      - run: npm run build
      
  e2e:
    needs: [test, build]  # Only after success
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
      - run: npm run e2e
```

Fail fast on cheap checks. Expensive tests only after cheap ones pass.

## The Cost Optimization Pattern

### Expensive: Large Runners for Everything
```yaml
runs-on: ubuntu-latest-8-cores  # $$$
```

### Smart: Right-Size Your Runners
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest  # 2 cores enough
    
  build:
    runs-on: ubuntu-latest-4-cores  # Needs more power
    
  test:
    runs-on: ubuntu-latest  # Standard is fine
```

### Smarter: Dynamic Runner Selection
```yaml
runs-on: ${{ github.event_name == 'pull_request' && 'ubuntu-latest' || 'ubuntu-latest-4-cores' }}
```

PRs get standard runners. Main branch gets powerful ones.

## The Concurrency Pattern

### Prevent Redundant Runs
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

Push twice? First run cancels. Saves time and money.

### Smart Concurrency Groups
```yaml
concurrency:
  group: deploy-${{ github.ref == 'refs/heads/main' && 'production' || github.head_ref }}
```

PRs can run in parallel. Production deploys queue.

## The Measurement Pattern

### Add Timing to Everything
```yaml
- name: Build
  run: |
    START=$(date +%s)
    npm run build
    END=$(date +%s)
    echo "Build took $((END-START)) seconds"
    echo "build-time=$((END-START))" >> $GITHUB_OUTPUT
```

### Track Performance Over Time
```yaml
- name: Report Metrics
  if: always()
  run: |
    curl -X POST ${{ secrets.METRICS_URL }} \
      -d '{
        "workflow": "${{ github.workflow }}",
        "duration": "${{ steps.build.outputs.build-time }}",
        "cache_hit": "${{ steps.cache.outputs.cache-hit }}"
      }'
```

## The Ultimate Optimization Checklist

1. **Cache Dependencies** ✓
   - Package managers
   - Build outputs
   - Docker layers

2. **Parallelize Jobs** ✓
   - Independent tasks
   - Test sharding
   - Matrix builds

3. **Optimize Triggers** ✓
   - Path filters
   - Conditional jobs
   - Smart concurrency

4. **Fail Fast** ✓
   - Quick checks first
   - Cancel on failure
   - Skip unnecessary steps

5. **Measure Everything** ✓
   - Job duration
   - Cache hit rates
   - Cost per run

## The 2-Minute Workflow

The goal:
```yaml
name: Lightning CI
on: [push, pull_request]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      # 5 seconds: Checkout
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      # 10 seconds: Setup with cache
      - uses: actions/setup-node@v4
        with:
          cache: npm
          
      # 30 seconds: Install (with cache)
      - run: npm ci --prefer-offline
      
      # 45 seconds: Parallel checks
      - run: |
          npm run lint &
          npm run typecheck &
          npm run test:unit &
          wait
          
      # 30 seconds: Build
      - run: npm run build
```

**Total**: Under 2 minutes. This is the goal. This is achievable.

Speed is a feature. Make it a priority.
# Testing That Works: CI Without the Suffering

## The Core Truth
Every CI system does the same thing: run tests when code changes. The difference? Good CI runs fast, fails clearly, and fixes easily. Bad CI is slow, cryptic, and fragile.

Here's how to build the good kind.

## The Universal Testing Pattern (for any language)

The core logic for CI is the same everywhere: check out code, set up the environment, install dependencies, and run tests. The only thing that changes is the language-specific commands.

This pattern handles 80% of projects. It triggers on all code changes, caches dependencies, uses deterministic installs, and provides a solid foundation for fast, reliable testing.

<details>
<summary><strong>Node.js Example</strong></summary>

```yaml
name: Node.js CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18.x, 20.x]
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci # Use 'ci' for faster, more reliable installs

      - name: Run tests
        run: npm test
```
**Why it works:**
- **`actions/setup-node`**: Installs Node.js and configures the `npm` cache.
- **`npm ci`**: Uses the `package-lock.json` for deterministic and fast dependency installation.
- **Matrix Strategy**: Tests against multiple Node.js versions simultaneously.

</details>

<details>
<summary><strong>Python Example</strong></summary>

```yaml
name: Python CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.9", "3.10", "3.11"]
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: 'pip'

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests with pytest
        run: pytest
```
**Why it works:**
- **`actions/setup-python`**: Installs Python and configures the `pip` cache.
- **`pip install -r`**: Installs dependencies from a requirements file.
- **Matrix Strategy**: Ensures your code works across different Python versions.

</details>

<details>
<summary><strong>Go Example</strong></summary>

```yaml
name: Go CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        go-version: ['1.20', '1.21']
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up Go ${{ matrix.go-version }}
        uses: actions/setup-go@v5
        with:
          go-version: ${{ matrix.go-version }}
          cache: true

      - name: Run tests
        run: go test -v ./...
```
**Why it works:**
- **`actions/setup-go`**: Installs Go and enables dependency caching.
- **`go test -v ./...`**: Runs all tests in the repository verbosely.
- **Matrix Strategy**: Validates compatibility with multiple Go versions.

</details>

<details>
<summary><strong>Java (Maven) Example</strong></summary>

```yaml
name: Java CI with Maven
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        java-version: [ '11', '17' ]
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up JDK ${{ matrix.java-version }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ matrix.java-version }}
          distribution: 'temurin'
          cache: 'maven'

      - name: Run tests with Maven
        run: mvn -B test --file pom.xml
```
**Why it works:**
- **`actions/setup-java`**: Installs the JDK and configures the Maven cache.
- **`distribution: 'temurin'`**: Uses a popular, open-source build of OpenJDK.
- **`mvn -B test`**: Runs tests in batch mode to prevent interactive prompts.
- **Matrix Strategy**: Verifies the code against key Long-Term Support (LTS) Java versions.

</details>

## The Speed Secrets

### Secret 1: Cache Everything Expensive
```yaml
- uses: actions/cache@v4
  with:
    path: |
      ~/.npm
      ~/.cache
      node_modules
    key: ${{ runner.os }}-deps-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-deps-
```

**The math**: First run: 3 minutes. Every run after: 30 seconds.

### Secret 2: Run in Parallel
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run lint
  
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
  
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
```

Three jobs. Three machines. One-third the time.

### Secret 3: Fail Fast
```yaml
strategy:
  fail-fast: true
  matrix:
    test-suite: [unit, integration, e2e]
```

One fails? Stop everything. Fix it. Don't waste compute.

## The Matrix: Test Everything That Matters

### The Cross-Platform Matrix
```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    node: [18, 20]
runs-on: ${{ matrix.os }}
```

Six combinations. Zero configuration per combination.

### The Smart Matrix
```yaml
strategy:
  matrix:
    include:
      # Fast smoke test
      - os: ubuntu-latest
        node: 20
        test-suite: smoke
      
      # Full test on main platforms  
      - os: ubuntu-latest
        node: 20
        test-suite: full
      
      # Windows only for latest
      - os: windows-latest
        node: 20
        test-suite: full
```

Test what matters. Skip what doesn't.

## Test Reporting That Actually Helps

### The Basic Report
```yaml
- name: Test
  run: npm test -- --reporter=json > test-results.json
  continue-on-error: true

- name: Report
  if: always()
  uses: dorny/test-reporter@v1
  with:
    name: Test Results
    path: test-results.json
    reporter: jest-json
```

### The Advanced Report
```yaml
- name: Test with Coverage
  run: npm test -- --coverage --coverageReporters=lcov

- name: Coverage Report
  uses: codecov/codecov-action@v3
  with:
    file: ./coverage/lcov.info
    fail_ci_if_error: true
```

Now PRs show: "Coverage decreased by 2.3%". Impossible to ignore.

## The Artifact Strategy

### Save What Failed
```yaml
- name: Run Tests
  run: npm test
  
- name: Upload Failure Artifacts
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: test-failures-${{ matrix.os }}
    path: |
      test-results/
      screenshots/
      logs/
```

Test fails? Download the evidence. Fix with precision.

### The Build Pipeline
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist/
  
  test-build:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: build
      - run: ./test-dist.sh
```

Build once. Test everywhere. No rebuilding.

## The Real-World Patterns

### Pattern 1: PR vs Main
```yaml
- name: Quick Tests
  if: github.event_name == 'pull_request'
  run: npm run test:quick

- name: Full Test Suite  
  if: github.ref == 'refs/heads/main'
  run: npm run test:full
```

PRs: Fast feedback. Main: Complete validation.

### Pattern 2: Conditional Testing
```yaml
- name: Check for Changes
  id: changes
  run: |
    if git diff --name-only ${{ github.event.before }} ${{ github.sha }} | grep -q "^src/"; then
      echo "src=true" >> $GITHUB_OUTPUT
    fi

- name: Run Tests
  if: steps.changes.outputs.src == 'true'
  run: npm test
```

No source changes? Skip tests. Save time.

### Pattern 3: The Flaky Test Handler
```yaml
- name: Run Tests
  id: test
  continue-on-error: true
  run: npm test

- name: Retry Flaky Tests
  if: steps.test.outcome == 'failure'
  run: npm test -- --retry=2
```

First run fails? Try again. Still fails? It's real.

## The Database Problem (Solved)

### Using Services
```yaml
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_PASSWORD: postgres
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5

steps:
  - run: npm test
    env:
      DATABASE_URL: postgresql://postgres:postgres@postgres:5432/test
```

Fresh database every run. No cleanup needed.

## The Integration Test Pattern

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Start your app
      - run: |
          npm run build
          npm start &
          npx wait-on http://localhost:3000
      
      # Run integration tests
      - run: npm run test:integration
      
      # Run E2E tests
      - run: npx playwright test
```

## The Performance Rules

1. **Cache dependencies** - Always
2. **Parallelize jobs** - When possible
3. **Matrix responsibly** - Test what matters
4. **Fail fast** - Don't waste time
5. **Report clearly** - Make failures obvious

## The Testing Philosophy

Your CI should be:
- **Fast**: Under 5 minutes or it's too slow
- **Clear**: Failures point to exact problems
- **Reliable**: No flaky tests. Ever.
- **Useful**: Catch real bugs, not false positives

## The Final Pattern

```yaml
name: CI
on: [push, pull_request]

jobs:
  # Quick feedback
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run lint
  
  # Parallel testing
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          cache: npm
      - run: npm ci
      - run: npm test -- --shard=${{ matrix.shard }}/4
  
  # Only after tests pass
  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
```

This is CI that works. Fast, parallel, and clear. Ship with confidence.
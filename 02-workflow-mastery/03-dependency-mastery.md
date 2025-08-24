# Dependency Mastery: Cache, Update, Publish

## The Core Truth
Dependencies are the slowest part of CI. Installing them every time is insanity. Caching them wrong is worse. Here's how to do it right.

## Caching Dependencies: The Right Way

Installing dependencies from scratch on every run is the single biggest bottleneck in most CI pipelines. Caching them is essential. While the `setup-*` actions provide a simple `cache: true` option, understanding the underlying `actions/cache` is key to mastery.

The core idea is to:
1.  **Create a unique key** based on the dependency manifest file (e.g., `package-lock.json`, `requirements.txt`).
2.  **Store the dependency folder** (e.g., `node_modules`, `pip_cache`) in GitHub's cache.
3.  **On the next run**, if the manifest file hasn't changed, restore the folder from the cache instead of downloading everything again.

Here are robust, production-ready patterns for major ecosystems.

<details>
<summary><strong>Node.js (npm/yarn/pnpm) Caching</strong></summary>

The `actions/setup-node` action provides the simplest way to enable caching.

```yaml
- name: Set up Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm' # or 'yarn', or 'pnpm'

- name: Install dependencies
  run: npm ci
```

**Under the hood**, this is what it's doing. Using `actions/cache` directly gives you more control.

```yaml
- name: Cache node modules
  id: cache-nodemodules
  uses: actions/cache@v4
  with:
    path: node_modules
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-

- name: Install dependencies
  if: steps.cache-nodemodules.outputs.cache-hit != 'true'
  run: npm ci
```
- **`key`**: The cache is only restored if the `package-lock.json` is identical.
- **`path`**: The `node_modules` directory is what gets cached.
- **`if` condition**: The `npm ci` step is skipped if the cache was restored successfully.

</details>

<details>
<summary><strong>Python (pip) Caching</strong></summary>

Use `actions/setup-python` for the simplest approach.

```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'

- name: Install dependencies
  run: pip install -r requirements.txt
```

For more control, you can specify the cache path and key manually.

```yaml
- name: Get pip cache dir
  id: pip-cache
  run: echo "dir=$(pip cache dir)" >> $GITHUB_OUTPUT

- name: Cache pip dependencies
  uses: actions/cache@v4
  with:
    path: ${{ steps.pip-cache.outputs.dir }}
    key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-

- name: Install dependencies
  run: pip install -r requirements.txt
```
- **`pip cache dir`**: We dynamically find the cache directory, as it can differ between OSes.
- **`key`**: The cache key is based on the contents of `requirements.txt`.

</details>

<details>
<summary><strong>Java (Maven/Gradle) Caching</strong></summary>

`actions/setup-java` handles this automatically.

```yaml
- name: Set up JDK with Maven cache
  uses: actions/setup-java@v4
  with:
    java-version: '17'
    distribution: 'temurin'
    cache: 'maven' # or 'gradle'

- name: Build with Maven
  run: mvn -B package --file pom.xml
```

The manual equivalent for Maven:

```yaml
- name: Cache local Maven repository
  uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: |
      ${{ runner.os }}-maven-
- name: Build with Maven
  run: mvn -B package --file pom.xml
```
- **`path`**: Maven's local repository (`~/.m2/repository`) is the standard location to cache.
- **`key`**: The `pom.xml` file determines when the cache should be invalidated.

</details>

<details>
<summary><strong>Go Caching</strong></summary>

`actions/setup-go` with `cache: true` is the easiest way.

```yaml
- uses: actions/setup-go@v5
  with:
    go-version: '1.21'
    cache: true

- run: go build
```

The manual approach gives you insight into what's cached: the Go module cache and build cache.

```yaml
- uses: actions/cache@v4
  with:
    # In order: Go module cache, Go build cache
    path: |
      ~/go/pkg/mod
      ~/.cache/go-build
    key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}
    restore-keys: |
      ${{ runner.os }}-go-

- run: go build
```
- **`path`**: We cache both the downloaded modules and the build cache.
- **`key`**: The `go.sum` file, which contains checksums of direct and indirect dependencies, is the perfect cache key.

</details>

<details>
<summary><strong>Ruby (Bundler) Caching</strong></summary>

The `ruby/setup-ruby` action has built-in support for Bundler caching.

```yaml
- uses: ruby/setup-ruby@v1
  with:
    ruby-version: '3.2'
    bundler-cache: true # Automatically runs 'bundle install' and caches gems

# No 'bundle install' needed here, the action does it.
- run: bundle exec rake
```

And the manual equivalent:

```yaml
- name: Cache gems
  uses: actions/cache@v4
  with:
    path: vendor/bundle
    key: ${{ runner.os }}-gems-${{ hashFiles('**/Gemfile.lock') }}
    restore-keys: |
      ${{ runner.os }}-gems-

- name: Install gems
  run: |
    bundle config path vendor/bundle
    bundle install --jobs 4 --retry 3
```
- **`bundler-cache: true`**: This is the magic flag that handles everything.
- **Manual `path`**: We configure bundler to install gems into `vendor/bundle` so it's easy to cache within our project directory.

</details>

## The Dependency Update Pattern

### Automated Updates with Dependabot
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: "/"
    schedule:
      interval: weekly
    open-pull-requests-limit: 10
    groups:
      minor-and-patch:
        patterns:
          - "*"
        update-types:
          - "minor"
          - "patch"
```

### Auto-Merge Safe Updates
```yaml
name: Auto-merge Dependabot
on: pull_request

jobs:
  dependabot:
    runs-on: ubuntu-latest
    if: github.actor == 'dependabot[bot]'
    steps:
      - name: Auto-merge minor updates
        if: contains(github.event.pull_request.labels.*.name, 'dependencies')
        run: gh pr merge --auto --merge "$PR_URL"
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Minor updates? Tests pass? Auto-merge. Major updates? Human reviews.

## The Package Publishing Pattern

### NPM Publishing
```yaml
name: Publish Package
on:
  release:
    types: [published]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: 'https://registry.npmjs.org'
          
      - run: npm ci
      - run: npm test
      - run: npm run build
      
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Docker Publishing
```yaml
name: Publish Docker
on:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        
      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}
          
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            myapp/image:latest
            myapp/image:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**The magic**: `cache-from` and `cache-to` = Docker layers cached in GitHub.

### Multi-Registry Publishing
```yaml
publish:
  strategy:
    matrix:
      include:
        - registry: npm
          url: https://registry.npmjs.org
          token: NPM_TOKEN
        - registry: github
          url: https://npm.pkg.github.com
          token: GITHUB_TOKEN
          
  steps:
    - uses: actions/setup-node@v4
      with:
        registry-url: ${{ matrix.url }}
        
    - run: npm publish
      env:
        NODE_AUTH_TOKEN: ${{ secrets[matrix.token] }}
```

One package. Multiple registries. Zero duplication.

## The Monorepo Pattern

```yaml
name: Monorepo CI
on: [push, pull_request]

jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      packages: ${{ steps.filter.outputs.changes }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: filter
        with:
          filters: |
            package-a:
              - 'packages/a/**'
            package-b:
              - 'packages/b/**'
            shared:
              - 'packages/shared/**'
              
  test:
    needs: changes
    if: needs.changes.outputs.packages != '[]'
    strategy:
      matrix:
        package: ${{ fromJSON(needs.changes.outputs.packages) }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test --workspace=packages/${{ matrix.package }}
```

Only test what changed. Monorepo speed achieved.

## The Version Management Pattern

### Automatic Versioning
```yaml
name: Release
on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Need full history
          
      - name: Bump version
        id: version
        run: |
          # Conventional commits = automatic versioning
          if git log -1 --pretty=%B | grep -q "^BREAKING CHANGE"; then
            npm version major
          elif git log -1 --pretty=%B | grep -q "^feat"; then
            npm version minor
          else
            npm version patch
          fi
          echo "version=$(node -p "require('./package.json').version")" >> $GITHUB_OUTPUT
          
      - name: Create Release
        uses: actions/create-release@v1
        with:
          tag_name: v${{ steps.version.outputs.version }}
          release_name: Release ${{ steps.version.outputs.version }}
```

Commit message drives version. No manual bumping.

## The Dependency Security Pattern

```yaml
name: Security Audit
on:
  schedule:
    - cron: '0 0 * * *'  # Daily
  push:
    paths:
      - '**/package*.json'

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm audit --audit-level=high
      
      - name: Create issue for vulnerabilities
        if: failure()
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: 'Security vulnerabilities found',
              body: 'npm audit found high severity vulnerabilities'
            })
```

Daily checks. Automatic issues. Security automated.

## The Performance Rules

1. **Always cache dependencies** - Setup actions do this automatically
2. **Cache build outputs** - Next.js cache, Webpack cache, etc.
3. **Use exact versions in CI** - `npm ci` not `npm install`
4. **Update strategically** - Group minor updates, review majors
5. **Publish on tags** - Not every commit needs publishing

## The Complete Dependency Pipeline

```yaml
name: Dependency Pipeline
on:
  push:
    branches: [main]
  pull_request:

jobs:
  install:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm audit
      
  test:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
      
  publish:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: 'https://registry.npmjs.org'
      - run: npm ci
      - run: npm run build
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

This is dependency management that scales. Fast installs, automatic updates, secure publishing.

Never wait for npm install again.
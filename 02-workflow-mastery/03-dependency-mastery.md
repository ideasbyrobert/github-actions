# Dependency Mastery: Cache, Update, Publish

## The Core Truth
Dependencies are the slowest part of CI. Installing them every time is insanity. Caching them wrong is worse. Here's how to do it right.

## The Universal Caching Pattern

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: npm  # Magic line
```

This one line saves minutes. For every package manager:
- `cache: npm` for Node
- `cache: pip` for Python  
- `cache: maven` for Java
- `cache: gradle` for Gradle

## The Advanced Cache Pattern

```yaml
- uses: actions/cache@v4
  id: cache
  with:
    path: |
      ~/.npm
      ~/.cache
      node_modules
      .next/cache
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
      ${{ runner.os }}-
      
- if: steps.cache.outputs.cache-hit != 'true'
  run: npm ci
```

**Why this works**:
- Exact match on lock file = perfect cache hit
- Lock file changes = new cache
- Fallback keys = partial cache better than none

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
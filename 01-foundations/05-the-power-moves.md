# The Power Moves: 20% Effort, 80% Results

## The Brutal Truth About Actions
90% of workflows are doing the same 5 things. Master these patterns, and you'll handle almost every real-world scenario.

## Power Move 1: The Universal CI Pattern
**Use this for**: Every project that needs testing

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
```

**Why this works**:
- Runs on PRs (catch bugs early)
- Runs on main (verify merges)
- Caches dependencies (fast runs)
- Uses `npm ci` not `npm install` (reproducible)

## Power Move 2: The Matrix Build
**Use this for**: Testing across multiple versions/platforms

```yaml
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [18, 20]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

**The magic**: This creates 4 jobs (2 OS × 2 Node versions) with 6 lines.

## Power Move 3: The Smart Deploy
**Use this for**: Deploying only from main, only when tests pass

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: success()
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
    environment:
      name: production
      url: https://myapp.com
```

**Why this is bulletproof**:
- `needs: test` - Deploy only after tests pass
- `if: success()` - Extra safety check
- `environment` - GitHub tracks deployments

## Power Move 4: The Secret Keeper
**Use this for**: Using API keys and passwords safely

```yaml
steps:
  - name: Deploy to AWS
    env:
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    run: |
      aws s3 sync ./dist s3://my-bucket
```

**The rules**:
1. Never put secrets in workflows
2. Use repository secrets (Settings → Secrets)
3. Reference with `${{ secrets.NAME }}`
4. GitHub redacts them in logs automatically

## Power Move 5: The Conditional Execution
**Use this for**: Different actions based on context

```yaml
steps:
  - name: Development Build
    if: github.ref != 'refs/heads/main'
    run: npm run build:dev
  
  - name: Production Build
    if: github.ref == 'refs/heads/main'
    run: npm run build:prod
  
  - name: Deploy Preview
    if: github.event_name == 'pull_request'
    run: deploy-preview --url=${{ github.event.pull_request.html_url }}
```

**The power**: One workflow, multiple behaviors.

## Power Move 6: The Artifact Pipeline
**Use this for**: Passing data between jobs

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - run: ./deploy.sh dist/
```

**Why this matters**: Build once, deploy anywhere.

## Power Move 7: The Manual Trigger
**Use this for**: Workflows you run on-demand

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        type: choice
        options:
          - production
          - staging
      
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh --env=${{ inputs.environment }}
```

**The result**: A "Deploy" button in GitHub's UI.

## Power Move 8: The Scheduled Task
**Use this for**: Recurring maintenance

```yaml
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM daily
    
jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - run: ./cleanup-old-data.sh
```

**Remember**: Cron runs in UTC.

## Power Move 9: The PR Automation
**Use this for**: Automatic PR labeling/assignment

```yaml
on:
  pull_request:
    types: [opened]

jobs:
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/labeler@v4
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
```

**The magic**: `GITHUB_TOKEN` is automatic. No setup needed.

## Power Move 10: The Cache Master
**Use this for**: Speeding up everything

```yaml
- uses: actions/cache@v4
  with:
    path: |
      ~/.npm
      node_modules
    key: deps-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      deps-${{ runner.os }}-
```

**The impact**: 5-minute builds become 30-second builds.

## The Meta Power Move: Debugging

When things go wrong:

```yaml
- name: Debug Context
  run: |
    echo "Event: ${{ toJSON(github.event) }}"
    echo "Context: ${{ toJSON(github) }}"
```

This shows you EVERYTHING GitHub knows.

## The Patterns That Matter

1. **Test on PR, deploy on main**
2. **Cache everything expensive**
3. **Use matrices for variations**
4. **Keep secrets in secrets**
5. **Build once, use artifacts**

## The Final Wisdom

Don't build complex workflows. Build simple workflows that combine well.

The best GitHub Actions workflow is the one that:
- Runs fast
- Fails clearly
- Succeeds reliably

These power moves get you there.

Everything else is just details.
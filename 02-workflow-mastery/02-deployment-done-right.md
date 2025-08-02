# Deployment Done Right: Ship Without Fear

## The Core Truth
Deployment isn't about moving files. It's about moving files safely, tracking what moved, and being able to unmove them. GitHub Actions makes this automatic.

## The Fundamental Pattern

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
```

This looks simple. It's not. That `environment: production` line gives you:
- Deployment history
- Protection rules
- Secret scoping
- Manual approvals
- Rollback tracking

## Environments: Your Safety Net

### The Setup
```yaml
jobs:
  deploy-staging:
    environment: staging
    steps:
      - run: echo "Deploying to staging"
  
  deploy-production:
    environment:
      name: production
      url: https://myapp.com
    steps:
      - run: echo "Deploying to production"
```

### What You Get
1. **Deployment History**: Every deployment tracked
2. **Environment URL**: Click to view the deployed app
3. **Protection Rules**: Require approvals, restrict branches
4. **Secret Scoping**: Production secrets stay in production

## The Multi-Stage Pipeline

```yaml
name: Deploy Pipeline
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
  
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - run: ./deploy.sh staging
  
  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://myapp.com
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - run: ./deploy.sh production
```

**The flow**: Test → Build → Staging → Production. Each stage gates the next.

## Secrets: The Right Way

### Environment-Specific Secrets
```yaml
deploy-staging:
  environment: staging
  steps:
    - run: ./deploy.sh
      env:
        API_KEY: ${{ secrets.STAGING_API_KEY }}
        
deploy-production:
  environment: production
  steps:
    - run: ./deploy.sh
      env:
        API_KEY: ${{ secrets.PRODUCTION_API_KEY }}
```

**The magic**: Same secret name, different values per environment.

### The OIDC Pattern (No More Long-Lived Keys)
```yaml
jobs:
  deploy:
    permissions:
      id-token: write
      contents: read
    
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActions
          aws-region: us-east-1
      
      - run: aws s3 sync ./dist s3://my-bucket
```

No secrets stored. GitHub proves its identity. AWS trusts GitHub.

## Protection Rules: Your Guardrails

### In GitHub Settings
```
Environment: production
✓ Required reviewers: 2
✓ Allowed branches: main
✓ Wait timer: 5 minutes
✓ Restrict to specific users/teams
```

### The Result
```yaml
deploy:
  environment: production  # Now requires approval
```

Push to main → Workflow pauses → Reviewers approve → Deployment proceeds.

## The Rollback Pattern

### Option 1: The Revert
```yaml
on:
  workflow_dispatch:
    inputs:
      sha:
        description: 'Commit SHA to deploy'
        required: true

jobs:
  rollback:
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ inputs.sha }}
      - run: ./deploy.sh
```

Manual trigger. Pick a commit. Deploy it.

### Option 2: The Blue-Green
```yaml
deploy:
  steps:
    - id: deploy
      run: |
        NEW_VERSION=$(./deploy.sh --blue-green)
        echo "version=$NEW_VERSION" >> $GITHUB_OUTPUT
    
    - name: Smoke Test
      run: ./test.sh ${{ steps.deploy.outputs.version }}
      
    - name: Switch Traffic
      run: ./switch-traffic.sh ${{ steps.deploy.outputs.version }}
    
    - name: Keep Old Version
      if: failure()
      run: echo "Deployment failed, traffic remains on old version"
```

Deploy new version → Test it → Switch traffic. Fails? Traffic never moved.

## The Real-World Patterns

### Pattern 1: The Cautious Deployment
```yaml
deploy:
  strategy:
    max-parallel: 1
    matrix:
      region: [us-east-1, us-west-2, eu-west-1]
  
  steps:
    - run: ./deploy.sh --region ${{ matrix.region }}
    - run: ./health-check.sh --region ${{ matrix.region }}
```

Deploy region by region. One fails? Others don't start.

### Pattern 2: The Canary Release
```yaml
deploy-canary:
  environment: production-canary
  steps:
    - run: ./deploy.sh --canary 10%
    
    - name: Monitor Metrics
      run: |
        sleep 300  # 5 minutes
        ./check-metrics.sh || exit 1
    
deploy-full:
  needs: deploy-canary
  environment: production
  steps:
    - run: ./deploy.sh --full
```

10% of traffic → Monitor → Looking good? → 100%.

### Pattern 3: The Database Migration
```yaml
migrate:
  environment: production
  steps:
    - run: ./migrate.sh --check
    - run: ./migrate.sh --up
    
deploy:
  needs: migrate
  environment: production
  steps:
    - run: ./deploy.sh
```

Migrations first. Always. Failed migration? No deployment.

## The Notification Pattern

```yaml
deploy:
  steps:
    - uses: actions/checkout@v4
    - run: ./deploy.sh
    
    - name: Notify Success
      if: success()
      run: |
        curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
          -d '{"text":"Deployed to production: ${{ github.sha }}"}'
    
    - name: Notify Failure
      if: failure()
      run: |
        curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
          -d '{"text":"Deployment failed: ${{ github.sha }}"}'
```

## The Manual Approval Pattern

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
      version:
        description: 'Version to deploy'
        required: true

jobs:
  deploy:
    environment: ${{ inputs.environment }}
    steps:
      - run: ./deploy.sh --version ${{ inputs.version }}
```

Button in GitHub → Choose options → Deploy. Full control.

## The Zero-Downtime Rules

1. **Build once, deploy everywhere** (artifacts)
2. **Test in staging first** (always)
3. **Use environment protection** (approvals save lives)
4. **Monitor after deployment** (catch issues early)
5. **Keep rollback ready** (git revert is your friend)

## The Complete Pattern

```yaml
name: Production Deployment
on:
  push:
    branches: [main]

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
    environment:
      name: production
      url: https://myapp.com
    
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      
      - name: Deploy
        id: deploy
        run: |
          VERSION=$(date +%Y%m%d-%H%M%S)
          ./deploy.sh --version $VERSION
          echo "version=$VERSION" >> $GITHUB_OUTPUT
      
      - name: Smoke Test
        run: ./test-deployment.sh
      
      - name: Create Release
        uses: actions/create-release@v1
        with:
          tag_name: deploy-${{ steps.deploy.outputs.version }}
          release_name: Production ${{ steps.deploy.outputs.version }}
```

This is deployment done right. Safe, tracked, and reversible.

Ship with confidence. Sleep at night.
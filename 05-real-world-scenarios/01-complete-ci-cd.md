# Complete CI/CD: Real-World Production Pipeline

## The Scenario
You have a Node.js web application. You need testing, staging deployments, production deployments, rollbacks, monitoring, and everything in between. Here's the complete solution.

## The Full Pipeline

### 1. The CI Workflow
```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [develop, main]

permissions:
  contents: read
  pull-requests: write
  checks: write

jobs:
  # Quick checks first - fail fast
  lint-and-type:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          
      - run: npm ci --prefer-offline
      
      - name: Lint and Type Check
        run: |
          npm run lint
          npm run typecheck
          
  # Security scanning
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run security checks
        run: |
          npm audit --audit-level=high
          npx snyk test --severity-threshold=high
          
      - name: Run Trivy scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          
  # Parallel test execution
  test:
    needs: lint-and-type
    runs-on: ubuntu-latest
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          
      - run: npm ci --prefer-offline
      
      - name: Run tests
        run: npm test -- --shard=${{ matrix.shard }}/4 --coverage
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test
          
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage/lcov.info
          flags: unittests-shard-${{ matrix.shard }}
          
  # Build artifacts
  build:
    needs: lint-and-type
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          
      - run: npm ci --prefer-offline
      
      - name: Build application
        run: |
          npm run build
          tar -czf dist.tar.gz dist/
          
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist.tar.gz
          retention-days: 7
          
  # E2E tests
  e2e:
    needs: [test, build]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/download-artifact@v4
        with:
          name: dist
          
      - name: Extract build
        run: tar -xzf dist.tar.gz
        
      - name: Start app
        run: |
          npm run start:prod &
          npx wait-on http://localhost:3000
          
      - name: Run E2E tests
        uses: cypress-io/github-action@v5
        with:
          wait-on: 'http://localhost:3000'
          record: true
        env:
          CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}
```

### 2. The Deployment Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
        required: true

permissions:
  contents: read
  id-token: write

jobs:
  # Determine deployment target
  prepare:
    runs-on: ubuntu-latest
    outputs:
      environment: ${{ steps.target.outputs.environment }}
      version: ${{ steps.version.outputs.version }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      - id: target
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo "environment=${{ inputs.environment }}" >> $GITHUB_OUTPUT
          elif [ "${{ github.ref }}" = "refs/heads/main" ]; then
            echo "environment=staging" >> $GITHUB_OUTPUT
          fi
          
      - id: version
        run: |
          VERSION=$(git describe --tags --always --dirty)
          echo "version=$VERSION" >> $GITHUB_OUTPUT
          
  # Deploy to target environment
  deploy:
    needs: prepare
    runs-on: ubuntu-latest
    environment:
      name: ${{ needs.prepare.outputs.environment }}
      url: ${{ steps.deploy.outputs.url }}
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/download-artifact@v4
        with:
          name: dist
          
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
          
      - id: deploy
        name: Deploy to ${{ needs.prepare.outputs.environment }}
        run: |
          # Extract build
          tar -xzf dist.tar.gz
          
          # Deploy based on environment
          if [ "${{ needs.prepare.outputs.environment }}" = "production" ]; then
            URL="https://app.example.com"
            S3_BUCKET="prod-app-bucket"
            CF_DISTRIBUTION="E1234567890"
          else
            URL="https://staging.example.com"
            S3_BUCKET="staging-app-bucket"
            CF_DISTRIBUTION="E0987654321"
          fi
          
          # Upload to S3
          aws s3 sync dist/ s3://$S3_BUCKET/ --delete
          
          # Invalidate CloudFront
          aws cloudfront create-invalidation \
            --distribution-id $CF_DISTRIBUTION \
            --paths "/*"
            
          echo "url=$URL" >> $GITHUB_OUTPUT
          
      - name: Run smoke tests
        run: |
          npx wait-on ${{ steps.deploy.outputs.url }}
          curl -f ${{ steps.deploy.outputs.url }}/health
          
      - name: Create deployment record
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.repos.createDeployment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: context.sha,
              environment: '${{ needs.prepare.outputs.environment }}',
              description: 'Deployed version ${{ needs.prepare.outputs.version }}',
              auto_merge: false,
              required_contexts: [],
              production_environment: '${{ needs.prepare.outputs.environment }}' === 'production'
            });
```

### 3. The Release Workflow
```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.RELEASE_TOKEN }}
          
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: 'https://registry.npmjs.org'
          
      - name: Configure Git
        run: |
          git config user.name "Release Bot"
          git config user.email "bot@example.com"
          
      - name: Determine version bump
        id: version
        run: |
          # Analyze commits
          if git log --format=%B -n 10 | grep -q "BREAKING CHANGE"; then
            BUMP="major"
          elif git log --format=%B -n 10 | grep -qE "^feat(\(.*\))?:"; then
            BUMP="minor"
          else
            BUMP="patch"
          fi
          echo "bump=$BUMP" >> $GITHUB_OUTPUT
          
      - name: Bump version
        run: |
          npm version ${{ steps.version.outputs.bump }} --no-git-tag-version
          VERSION=$(node -p "require('./package.json').version")
          echo "VERSION=$VERSION" >> $GITHUB_ENV
          
      - name: Generate changelog
        run: |
          npx conventional-changelog -p angular -i CHANGELOG.md -s
          
      - name: Commit changes
        run: |
          git add package.json package-lock.json CHANGELOG.md
          git commit -m "chore(release): v$VERSION"
          git tag -a "v$VERSION" -m "Release v$VERSION"
          
      - name: Push changes
        run: |
          git push origin main
          git push origin "v$VERSION"
          
      - name: Create GitHub release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: v${{ env.VERSION }}
          release_name: v${{ env.VERSION }}
          body_path: ./CHANGELOG.md
          
      - name: Publish to NPM
        if: success()
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
          
      - name: Trigger production deployment
        run: |
          gh workflow run deploy.yml \
            -f environment=production \
            --ref v$VERSION
```

### 4. The Rollback Workflow
```yaml
# .github/workflows/rollback.yml
name: Rollback
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
        required: true
      version:
        description: 'Version to rollback to (e.g., v1.2.3)'
        required: true

permissions:
  contents: read
  id-token: write
  deployments: write

jobs:
  rollback:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ inputs.version }}
          
      - name: Validate version
        run: |
          if ! git rev-parse "${{ inputs.version }}" >/dev/null 2>&1; then
            echo "::error::Version ${{ inputs.version }} not found"
            exit 1
          fi
          
      - name: Get current deployment
        id: current
        uses: actions/github-script@v7
        with:
          script: |
            const deployments = await github.rest.repos.listDeployments({
              owner: context.repo.owner,
              repo: context.repo.repo,
              environment: '${{ inputs.environment }}',
              per_page: 1
            });
            return deployments.data[0]?.sha || '';
            
      - name: Build from tag
        run: |
          npm ci
          npm run build
          tar -czf dist.tar.gz dist/
          
      - name: Deploy previous version
        uses: ./.github/actions/deploy
        with:
          environment: ${{ inputs.environment }}
          version: ${{ inputs.version }}
          
      - name: Verify rollback
        run: |
          # Run health checks
          ./scripts/health-check.sh ${{ inputs.environment }}
          
      - name: Record rollback
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Rollback: ${context.payload.inputs.environment} to ${context.payload.inputs.version}`,
              body: `Rolled back from ${context.payload.current} to ${context.payload.inputs.version}`,
              labels: ['rollback', context.payload.inputs.environment]
            });
```

### 5. The Monitoring Workflow
```yaml
# .github/workflows/monitor.yml
name: Monitor
on:
  schedule:
    - cron: '*/5 * * * *'  # Every 5 minutes
  workflow_dispatch:

jobs:
  health-check:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [staging, production]
    steps:
      - uses: actions/checkout@v4
      
      - name: Check ${{ matrix.environment }} health
        id: health
        run: |
          if [ "${{ matrix.environment }}" = "production" ]; then
            URL="https://app.example.com"
          else
            URL="https://staging.example.com"
          fi
          
          # Check health endpoint
          HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" $URL/health)
          
          if [ "$HTTP_CODE" != "200" ]; then
            echo "unhealthy=true" >> $GITHUB_OUTPUT
            echo "code=$HTTP_CODE" >> $GITHUB_OUTPUT
          fi
          
          # Check response time
          RESPONSE_TIME=$(curl -o /dev/null -s -w "%{time_total}" $URL)
          if (( $(echo "$RESPONSE_TIME > 2" | bc -l) )); then
            echo "slow=true" >> $GITHUB_OUTPUT
            echo "time=$RESPONSE_TIME" >> $GITHUB_OUTPUT
          fi
          
      - name: Alert on issues
        if: steps.health.outputs.unhealthy == 'true' || steps.health.outputs.slow == 'true'
        run: |
          MESSAGE="${{ matrix.environment }} is "
          
          if [ "${{ steps.health.outputs.unhealthy }}" = "true" ]; then
            MESSAGE+="unhealthy (HTTP ${{ steps.health.outputs.code }})"
          elif [ "${{ steps.health.outputs.slow }}" = "true" ]; then
            MESSAGE+="slow (${​{ steps.health.outputs.time }}s)"
          fi
          
          # Send alerts
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d "{\"text\":\"🚨 $MESSAGE\"}"
            
          # Create issue
          gh issue create \
            --title "$MESSAGE" \
            --body "Automated health check failed at $(date)" \
            --label "incident,${{ matrix.environment }}"
```

## The Complete System

This pipeline provides:
- **CI**: Automated testing on every push
- **CD**: Automated deployment to staging
- **Release**: Semantic versioning and changelog
- **Rollback**: Quick recovery from issues
- **Monitoring**: Continuous health checks

All workflows work together as a complete system. Each piece is independent but integrated. This is production-ready CI/CD.
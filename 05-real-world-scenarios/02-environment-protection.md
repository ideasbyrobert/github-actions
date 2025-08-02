# Environment Protection: Production Safety Gates

## The Core Truth
Environments aren't just names. They're safety gates between your code and disaster. GitHub Actions environments provide approvals, restrictions, secrets, and audit trails. Use them or regret it.

## Environment Basics

### Creating an Environment
```yaml
# In your workflow
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production  # This creates/uses an environment
    steps:
      - run: echo "Deploying to production"
```

### What You Get
1. **Deployment history** - Every deployment tracked
2. **Protection rules** - Approvals, delays, restrictions
3. **Scoped secrets** - Environment-specific values
4. **URLs** - Link to deployed application
5. **Audit trail** - Who approved what, when

## Protection Rules: Your Safety Net

### Manual Approvals
```yaml
# Settings → Environments → production → Protection rules
# ✓ Required reviewers: Add team members

jobs:
  deploy:
    environment: 
      name: production
      url: https://app.example.com
    steps:
      - run: echo "This waits for approval"
```

**What happens**:
1. Workflow reaches this job
2. Pauses and notifies reviewers
3. Reviewer checks changes
4. Approves or rejects
5. Deployment proceeds or stops

### Time Delays
```yaml
# Settings → Environments → production → Protection rules
# ✓ Wait timer: 10 minutes

jobs:
  deploy:
    environment: production
    steps:
      - run: echo "Deploying in 10 minutes..."
```

**Why delays help**:
- Last chance to cancel
- Time to notice mistakes
- Allows monitoring preparation

### Branch Restrictions
```yaml
# Settings → Environments → production → Protection rules
# ✓ Deployment branches: main, release/*

on:
  push:
    branches: [main, develop]

jobs:
  deploy:
    environment: production  # Only runs from main/release
    steps:
      - run: ./deploy.sh
```

Feature branches can't deploy to production. Ever.

## Multi-Environment Pipeline

### The Standard Pattern
```yaml
name: Deploy Pipeline
on:
  push:
    branches: [main]

jobs:
  deploy-dev:
    runs-on: ubuntu-latest
    environment: development
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
        env:
          ENVIRONMENT: development
          API_KEY: ${{ secrets.API_KEY }}  # Dev API key
          
  deploy-staging:
    needs: deploy-dev
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
        env:
          ENVIRONMENT: staging
          API_KEY: ${{ secrets.API_KEY }}  # Staging API key
          
  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.example.com
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
        env:
          ENVIRONMENT: production
          API_KEY: ${{ secrets.API_KEY }}  # Prod API key
```

Same secret name, different values per environment.

## Advanced Protection Patterns

### Custom Protection Rules
```yaml
# Using GitHub Apps for custom rules
jobs:
  check-compliance:
    runs-on: ubuntu-latest
    outputs:
      compliant: ${{ steps.check.outputs.result }}
    steps:
      - id: check
        run: |
          # Check security scan passed
          # Check test coverage > 80%
          # Check no critical vulnerabilities
          echo "result=true" >> $GITHUB_OUTPUT
          
  deploy:
    needs: check-compliance
    if: needs.check-compliance.outputs.compliant == 'true'
    environment: production
    steps:
      - run: ./deploy.sh
```

### Dynamic Environments
```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [dev, staging, production]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - run: |
          echo "Deploying to ${{ inputs.environment }}"
          ./deploy.sh --env ${{ inputs.environment }}
```

### Environment-Specific Configurations
```yaml
jobs:
  configure:
    runs-on: ubuntu-latest
    outputs:
      config: ${{ steps.set.outputs.config }}
    steps:
      - id: set
        run: |
          if [[ "${{ github.ref }}" == "refs/heads/main" ]]; then
            echo 'config={"env":"prod","replicas":3}' >> $GITHUB_OUTPUT
          else
            echo 'config={"env":"dev","replicas":1}' >> $GITHUB_OUTPUT
          fi
          
  deploy:
    needs: configure
    environment: ${{ fromJSON(needs.configure.outputs.config).env }}
    steps:
      - run: |
          CONFIG='${{ needs.configure.outputs.config }}'
          REPLICAS=$(echo $CONFIG | jq -r .replicas)
          ./deploy.sh --replicas $REPLICAS
```

## Secret Management Per Environment

### Environment Secret Hierarchy
```yaml
# Repository secret: Available everywhere
# Environment secret: Only in that environment
# Same name? Environment wins

jobs:
  show-precedence:
    strategy:
      matrix:
        environment: [development, production]
    environment: ${{ matrix.environment }}
    steps:
      - run: |
          # Each environment sees its own DATABASE_URL
          echo "DB has ${#DATABASE_URL} characters"
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

### Rotation Pattern
```yaml
name: Rotate Production Secrets
on:
  schedule:
    - cron: '0 0 1 * *'  # Monthly

jobs:
  rotate:
    runs-on: ubuntu-latest
    environment: production-admin  # Special environment for admin tasks
    steps:
      - name: Generate new secrets
        id: generate
        run: |
          API_KEY=$(openssl rand -hex 32)
          echo "::add-mask::$API_KEY"
          echo "api-key=$API_KEY" >> $GITHUB_OUTPUT
          
      - name: Update external service
        run: |
          curl -X POST https://api.service.com/rotate \
            -H "Authorization: ${{ secrets.ADMIN_TOKEN }}" \
            -d '{"new_key":"${{ steps.generate.outputs.api-key }}"}'
            
      - name: Update GitHub
        uses: actions/github-script@v7
        with:
          github-token: ${{ secrets.ADMIN_TOKEN }}
          script: |
            await github.rest.actions.createOrUpdateEnvironmentSecret({
              repository_id: context.repo.id,
              environment_name: 'production',
              secret_name: 'API_KEY',
              encrypted_value: '${{ steps.generate.outputs.api-key }}'
            });
```

## Deployment Safety Patterns

### The Pre-Deploy Checklist
```yaml
jobs:
  preflight:
    runs-on: ubuntu-latest
    environment: production-readonly  # Read secrets, can't deploy
    outputs:
      ready: ${{ steps.check.outputs.ready }}
    steps:
      - uses: actions/checkout@v4
      
      - id: check
        run: |
          READY=true
          
          # Check migrations
          if ! ./check-migrations.sh; then
            echo "::error::Database migrations pending"
            READY=false
          fi
          
          # Check dependencies
          if npm audit --audit-level=high; then
            echo "::error::Security vulnerabilities found"
            READY=false
          fi
          
          # Check external services
          if ! curl -f https://api.service.com/health; then
            echo "::error::External service unhealthy"
            READY=false
          fi
          
          echo "ready=$READY" >> $GITHUB_OUTPUT
          
  deploy:
    needs: preflight
    if: needs.preflight.outputs.ready == 'true'
    environment: production
    steps:
      - run: ./deploy.sh
```

### The Canary Pattern
```yaml
jobs:
  deploy-canary:
    environment: production-canary
    steps:
      - run: |
          ./deploy.sh --canary 5%
          sleep 300  # Watch for 5 minutes
          
      - name: Check metrics
        id: metrics
        run: |
          ERROR_RATE=$(./get-metrics.sh error-rate)
          if (( $(echo "$ERROR_RATE > 0.02" | bc -l) )); then
            echo "::error::Error rate too high: $ERROR_RATE"
            echo "healthy=false" >> $GITHUB_OUTPUT
          else
            echo "healthy=true" >> $GITHUB_OUTPUT
          fi
          
  deploy-full:
    needs: deploy-canary
    if: needs.deploy-canary.outputs.healthy == 'true'
    environment: production
    steps:
      - run: ./deploy.sh --full
```

### The Blue-Green Pattern
```yaml
jobs:
  deploy-blue:
    environment: production-blue
    outputs:
      endpoint: ${{ steps.deploy.outputs.endpoint }}
    steps:
      - id: deploy
        run: |
          ENDPOINT=$(./deploy.sh --target blue)
          echo "endpoint=$ENDPOINT" >> $GITHUB_OUTPUT
          
  validate-blue:
    needs: deploy-blue
    runs-on: ubuntu-latest
    steps:
      - run: |
          ./run-tests.sh --endpoint ${{ needs.deploy-blue.outputs.endpoint }}
          
  switch-traffic:
    needs: validate-blue
    environment: production
    steps:
      - run: ./switch-traffic.sh --to blue
      
  cleanup-green:
    needs: switch-traffic
    if: success()
    runs-on: ubuntu-latest
    steps:
      - run: ./cleanup.sh --target green
```

## Audit and Compliance

### Deployment Tracking
```yaml
jobs:
  deploy:
    environment:
      name: production
      url: ${{ steps.deploy.outputs.url }}
    steps:
      - id: deploy
        run: |
          VERSION=$(git describe --tags --always)
          URL="https://app.example.com"
          
          ./deploy.sh --version $VERSION
          
          echo "url=$URL" >> $GITHUB_OUTPUT
          echo "version=$VERSION" >> $GITHUB_OUTPUT
          
      - name: Record deployment
        uses: actions/github-script@v7
        with:
          script: |
            // Create deployment record
            const deployment = await github.rest.repos.createDeployment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: context.sha,
              environment: 'production',
              description: 'Version ${{ steps.deploy.outputs.version }}',
              auto_merge: false,
              required_contexts: []
            });
            
            // Update status
            await github.rest.repos.createDeploymentStatus({
              owner: context.repo.owner,
              repo: context.repo.repo,
              deployment_id: deployment.data.id,
              state: 'success',
              environment_url: '${{ steps.deploy.outputs.url }}'
            });
```

### Compliance Reporting
```yaml
name: Deployment Audit
on:
  schedule:
    - cron: '0 9 * * 1'  # Weekly

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - name: Generate report
        uses: actions/github-script@v7
        with:
          script: |
            const deployments = await github.paginate(
              github.rest.repos.listDeployments,
              {
                owner: context.repo.owner,
                repo: context.repo.repo,
                environment: 'production',
                per_page: 100
              }
            );
            
            const report = deployments.map(d => ({
              date: d.created_at,
              user: d.creator.login,
              sha: d.sha,
              description: d.description
            }));
            
            // Create CSV
            const csv = [
              'Date,User,SHA,Description',
              ...report.map(r => 
                `${r.date},${r.user},${r.sha},"${r.description}"`
              )
            ].join('\n');
            
            // Save artifact
            require('fs').writeFileSync('deployments.csv', csv);
            
      - uses: actions/upload-artifact@v4
        with:
          name: deployment-audit
          path: deployments.csv
```

## Environment Best Practices

### 1. Progressive Deployment
```
development → staging → production
     ↓           ↓          ↓
No approval   1 approver  2 approvers
No delay      5 min delay 15 min delay
All branches  main only   main + tags
```

### 2. Secret Isolation
```yaml
# Never share secrets between environments
# Each environment gets its own:
- API keys
- Database credentials  
- Service accounts
- Certificates
```

### 3. Approval Groups
```yaml
# Settings → Environments → production → Protection rules
# Required reviewers:
- @org/platform-team     # Infrastructure changes
- @org/security-team     # Security-sensitive deploys
- @org/oncall-engineer   # Current oncall
```

### 4. Emergency Procedures
```yaml
name: Emergency Rollback
on:
  workflow_dispatch:
    inputs:
      confirm:
        description: 'Type ROLLBACK to confirm'
        required: true

jobs:
  rollback:
    if: inputs.confirm == 'ROLLBACK'
    environment: production-emergency  # Bypasses normal approvals
    steps:
      - run: ./emergency-rollback.sh
```

## The Complete Protection

Environments are your safety net. Use them for:
- **Approvals** - Humans verify before deploy
- **Delays** - Time to catch mistakes
- **Restrictions** - Only deploy from main
- **Secrets** - Environment-specific credentials
- **Audit** - Track who deployed what when

Production isn't a playground. Protect it accordingly.
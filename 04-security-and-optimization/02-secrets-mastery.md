# Secrets Mastery: Keys to the Kingdom

## The Core Truth
Secrets are the keys to your kingdom. One leak can destroy everything. GitHub Actions makes secrets management easy, but easy doesn't mean foolproof. Here's how to handle secrets like a pro.

## The Hierarchy of Secrets

### Level 1: Repository Secrets
```yaml
# Settings → Secrets → Actions
steps:
  - run: ./deploy.sh
    env:
      API_KEY: ${{ secrets.API_KEY }}
```

**Scope**: Single repository
**Use for**: Repository-specific credentials

### Level 2: Environment Secrets
```yaml
jobs:
  deploy:
    environment: production
    steps:
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}  # Production-specific value
```

**Scope**: Specific environment
**Use for**: Environment-specific credentials

### Level 3: Organization Secrets
```yaml
# Organization → Settings → Secrets
# Available to selected repositories
steps:
  - run: ./scan.sh
    env:
      SECURITY_TOKEN: ${{ secrets.ORG_SECURITY_TOKEN }}
```

**Scope**: Multiple repositories
**Use for**: Shared tools and services

## The Secret Patterns

### Pattern 1: The Minimal Exposure
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # Don't expose secret to entire job
      - name: Deploy only
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
        run: ./deploy.sh
        
      # This step can't see DEPLOY_KEY
      - name: Notify
        run: echo "Deployment complete"
```

Secret exists only where needed. Minimal exposure, minimal risk.

### Pattern 2: The Secret Validation
```yaml
- name: Validate secrets
  run: |
    # Check secrets exist without exposing them
    if [ -z "${{ secrets.API_KEY }}" ]; then
      echo "::error::API_KEY secret is not set"
      exit 1
    fi
    
    # Validate format without logging
    if [ ${#API_KEY} -lt 32 ]; then
      echo "::error::API_KEY appears invalid"
      exit 1
    fi
  env:
    API_KEY: ${{ secrets.API_KEY }}
```

### Pattern 3: The Multi-Secret Configuration
```yaml
- name: Configure services
  run: |
    # Create config file with multiple secrets
    cat > config.json << EOF
    {
      "database": {
        "host": "$DB_HOST",
        "password": "$DB_PASSWORD"
      },
      "api": {
        "key": "$API_KEY",
        "endpoint": "$API_ENDPOINT"
      }
    }
    EOF
    
    # Use config
    ./app --config config.json
    
    # Clean up
    rm -f config.json
  env:
    DB_HOST: ${{ secrets.DB_HOST }}
    DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
    API_KEY: ${{ secrets.API_KEY }}
    API_ENDPOINT: ${{ secrets.API_ENDPOINT }}
```

## The Rotation Strategy

### Automated Secret Rotation
```yaml
name: Rotate Secrets
on:
  schedule:
    - cron: '0 0 1 * *'  # Monthly
  workflow_dispatch:  # Manual trigger

jobs:
  rotate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate new secret
        id: generate
        run: |
          NEW_SECRET=$(openssl rand -base64 32)
          echo "::add-mask::$NEW_SECRET"
          echo "secret=$NEW_SECRET" >> $GITHUB_OUTPUT
          
      - name: Update external service
        env:
          CURRENT_KEY: ${{ secrets.API_KEY }}
          NEW_KEY: ${{ steps.generate.outputs.secret }}
        run: |
          # Update key in external service
          curl -X POST https://api.service.com/keys/rotate \
            -H "Authorization: Bearer $CURRENT_KEY" \
            -d "{\"new_key\": \"$NEW_KEY\"}"
            
      - name: Update GitHub secret
        env:
          GH_TOKEN: ${{ secrets.ADMIN_TOKEN }}
          NEW_KEY: ${{ steps.generate.outputs.secret }}
        run: |
          gh secret set API_KEY --body "$NEW_KEY"
          
      - name: Verify rotation
        run: |
          # Test new key works
          curl -H "Authorization: Bearer ${{ steps.generate.outputs.secret }}" \
            https://api.service.com/health
```

### Gradual Secret Migration
```yaml
# Support both old and new secrets during migration
- name: Authenticate
  run: |
    # Try new secret first
    if [ -n "${{ secrets.NEW_API_KEY }}" ]; then
      export API_KEY="${{ secrets.NEW_API_KEY }}"
      echo "Using new API key"
    else
      export API_KEY="${{ secrets.OLD_API_KEY }}"
      echo "Using legacy API key"
    fi
    
    ./authenticate.sh
```

## The OIDC Revolution

### Before: Long-Lived AWS Keys
```yaml
# DANGEROUS: Keys never expire
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
  AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### After: Short-Lived OIDC Tokens
```yaml
# SECURE: Token expires in 1 hour
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::${{ secrets.AWS_ACCOUNT }}:role/GitHubActions
      role-session-name: ${{ github.actor }}-${{ github.run_id }}
      aws-region: us-east-1
```

### Multi-Environment OIDC
```yaml
jobs:
  deploy:
    strategy:
      matrix:
        environment: [staging, production]
    environment: ${{ matrix.environment }}
    permissions:
      id-token: write
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}  # Environment-specific role
```

## The Audit Trail

### Track Secret Usage
```yaml
- name: Log secret usage
  run: |
    # Log usage without exposing secret
    echo "::notice::Using API_KEY for deployment to ${{ github.event.inputs.environment }}"
    echo "Actor: ${{ github.actor }}"
    echo "Workflow: ${{ github.workflow }}"
    echo "Run ID: ${{ github.run_id }}"
    
    # Send to audit system
    curl -X POST https://audit.company.com/events \
      -d '{
        "event": "secret_accessed",
        "secret": "API_KEY",
        "actor": "${{ github.actor }}",
        "workflow": "${{ github.workflow }}",
        "timestamp": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'"
      }'
```

## The Emergency Patterns

### Pattern 1: Secret Revocation
```yaml
name: Emergency Secret Revocation
on:
  workflow_dispatch:
    inputs:
      secret_name:
        description: 'Secret to revoke'
        required: true
        type: choice
        options:
          - API_KEY
          - DATABASE_URL
          - DEPLOY_TOKEN

jobs:
  revoke:
    runs-on: ubuntu-latest
    steps:
      - name: Revoke in external service
        run: |
          case "${{ inputs.secret_name }}" in
            API_KEY)
              curl -X DELETE https://api.service.com/keys/current
              ;;
            DATABASE_URL)
              ./revoke-db-credentials.sh
              ;;
            DEPLOY_TOKEN)
              ./revoke-deploy-token.sh
              ;;
          esac
          
      - name: Delete from GitHub
        env:
          GH_TOKEN: ${{ secrets.ADMIN_TOKEN }}
        run: |
          gh secret delete ${{ inputs.secret_name }}
          
      - name: Notify team
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d '{
              "text": "🚨 Secret ${{ inputs.secret_name }} has been revoked by ${{ github.actor }}"
            }'
```

### Pattern 2: Secret Leak Response
```yaml
name: Secret Leak Detection
on:
  push:
  pull_request:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      - name: Scan for secrets
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.pull_request.base.sha }}
          head: HEAD
          
      - name: If secrets found
        if: failure()
        run: |
          echo "::error::Potential secret leak detected!"
          
          # Auto-close PR
          gh pr close ${{ github.event.pull_request.number }} \
            --comment "PR closed due to potential secret leak. Please remove secrets and open a new PR."
          
          # Trigger revocation workflow
          gh workflow run revoke-all-secrets.yml
```

## The Best Practices Checklist

### Secret Creation
- [ ] Use strong, random values
- [ ] Set expiration reminders
- [ ] Document secret purpose
- [ ] Limit access scope
- [ ] Enable audit logging

### Secret Usage
- [ ] Minimal exposure principle
- [ ] Environment variables only
- [ ] Never in command line args
- [ ] Clean up after use
- [ ] Validate before use

### Secret Maintenance
- [ ] Regular rotation schedule
- [ ] Access review quarterly
- [ ] Remove unused secrets
- [ ] Update documentation
- [ ] Test revocation process

## The Master Pattern

Complete secret lifecycle management:
```yaml
name: Secret Lifecycle
on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  audit:
    runs-on: ubuntu-latest
    outputs:
      unused-secrets: ${{ steps.audit.outputs.unused }}
    steps:
      - name: Audit secret usage
        id: audit
        run: |
          # Check which secrets were used in last 30 days
          UNUSED=$(gh api /repos/${{ github.repository }}/actions/secrets \
            --jq '.secrets[].name' | while read secret; do
            USED=$(gh run list --limit 100 --json conclusion,createdAt | \
              jq -r '.[] | select(.createdAt > (now - 2592000)) | .conclusion' | \
              grep -q "success" && echo "used" || echo "unused")
            if [ "$USED" = "unused" ]; then
              echo "$secret"
            fi
          done | paste -sd "," -)
          
          echo "unused=$UNUSED" >> $GITHUB_OUTPUT
          
  rotate:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        secret: [API_KEY, DEPLOY_TOKEN]
    steps:
      - name: Rotate ${{ matrix.secret }}
        run: |
          # Generate new value
          NEW_VALUE=$(openssl rand -base64 32)
          
          # Update in external service
          ./rotate-secret.sh ${{ matrix.secret }} "$NEW_VALUE"
          
          # Update in GitHub
          echo "$NEW_VALUE" | gh secret set ${{ matrix.secret }}
          
  cleanup:
    needs: audit
    if: needs.audit.outputs.unused-secrets != ''
    runs-on: ubuntu-latest
    steps:
      - name: Remove unused secrets
        run: |
          for secret in $(echo "${{ needs.audit.outputs.unused-secrets }}" | tr "," "\n"); do
            echo "Removing unused secret: $secret"
            gh secret delete "$secret"
          done
```

Secrets are powerful. Handle with respect. Automate everything. Trust nothing.
# Security First: Protecting Your Workflows

## The Core Truth
GitHub Actions run code. Untrusted code. With access to secrets. In your infrastructure. One mistake = compromised repository, leaked secrets, or worse. Security isn't optional.

## The Threat Model

### What Can Go Wrong:
1. **Script Injection**: User input becomes code
2. **Secret Exposure**: Keys leaked in logs
3. **Supply Chain Attacks**: Malicious actions
4. **Token Hijacking**: Overprivileged GITHUB_TOKEN
5. **Resource Abuse**: Crypto mining on your dime

## Script Injection: The Silent Killer

### The Vulnerable Pattern
```yaml
# DANGER: Never do this
- name: Create issue comment
  run: |
    echo "Thanks for the PR ${{ github.event.pull_request.title }}"
```

If PR title is: `"; rm -rf / #` - You're pwned.

### The Secure Pattern
```yaml
# Safe: Use environment variables
- name: Create issue comment
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    echo "Thanks for the PR ${PR_TITLE}"
```

**The rule**: Never interpolate user input directly into shell commands.

### The Paranoid Pattern
```yaml
- name: Validate input
  env:
    USER_INPUT: ${{ github.event.comment.body }}
  run: |
    # Sanitize input
    SAFE_INPUT=$(echo "$USER_INPUT" | sed 's/[^a-zA-Z0-9 ]//g')
    
    # Use sanitized version
    echo "Processing: $SAFE_INPUT"
```

## Token Security: Principle of Least Privilege

### Default = Dangerous
```yaml
# Default GITHUB_TOKEN has write access to everything
jobs:
  dangerous:
    runs-on: ubuntu-latest
    steps:
      - run: echo "I can write to your repo!"
```

### Minimal Permissions
```yaml
# Explicit, minimal permissions
permissions:
  contents: read  # Only read code
  
jobs:
  safe:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
```

### The Permission Matrix
```yaml
# Read-only by default
permissions: read-all

jobs:
  needs-write:
    permissions:
      contents: read
      pull-requests: write  # Only this job can comment on PRs
    steps:
      - run: gh pr comment --body "Safe comment"
```

### The Zero-Permission Pattern
```yaml
# Maximum security: No permissions at all
permissions: {}

jobs:
  paranoid:
    runs-on: ubuntu-latest
    steps:
      - run: echo "I can't access anything!"
```

## Third-Party Actions: Trust But Verify

### The Danger
```yaml
# How do you know this is safe?
- uses: random-person/cool-action@v1
```

### The Safe Approach
```yaml
# Pin to exact commit (immutable)
- uses: actions/checkout@93ea575cb5d8a053eaa0ac8fa3b40d7e05a33cc8  # v3.0.0

# Or use only verified creators
- uses: actions/checkout@v4  # GitHub verified
- uses: docker/build-push-action@v5  # Docker Inc verified
```

### The Audit Pattern
```yaml
# Before using any action:
# 1. Check the source code
# 2. Review recent commits
# 3. Verify the maintainer
# 4. Pin to specific SHA

- uses: tj-actions/changed-files@d6babd6899969df1a11d14c368283ea4436bca78  # v39.2.0
```

## Secrets: Handle with Extreme Care

### Never Log Secrets
```yaml
# WRONG: Secrets in logs
- run: |
    echo "Deploying with key: ${{ secrets.API_KEY }}"  # DON'T DO THIS
    
# RIGHT: GitHub masks secrets automatically, but don't rely on it
- run: |
    export API_KEY="${{ secrets.API_KEY }}"
    ./deploy.sh  # Script uses $API_KEY internally
```

### Secret Rotation Pattern
```yaml
- name: Rotate secrets
  if: github.event_name == 'schedule'  # Weekly rotation
  run: |
    NEW_KEY=$(openssl rand -hex 32)
    
    # Update in external service
    curl -X POST https://api.service.com/rotate \
      -H "Authorization: ${{ secrets.CURRENT_KEY }}" \
      -d "{\"new_key\": \"$NEW_KEY\"}"
    
    # Update in GitHub
    gh secret set NEW_KEY --body "$NEW_KEY"
```

### Environment-Scoped Secrets
```yaml
jobs:
  deploy-staging:
    environment: staging
    steps:
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}  # Staging-specific secret
          
  deploy-production:
    environment: production
    steps:
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}  # Production-specific secret
```

Different environments, different secrets. Blast radius limited.

## OIDC: The Future of Authentication

### Stop Using Long-Lived Secrets
```yaml
# OLD WAY: Dangerous
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
  AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### Use OpenID Connect
```yaml
# NEW WAY: Secure
permissions:
  id-token: write
  contents: read
  
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/GitHubActions
      aws-region: us-east-1
      
  - run: aws s3 cp ./dist s3://my-bucket/
```

No secrets stored. Token expires in minutes. AWS trusts GitHub directly.

### Multi-Cloud OIDC
```yaml
# Azure
- uses: azure/login@v1
  with:
    client-id: ${{ secrets.AZURE_CLIENT_ID }}
    tenant-id: ${{ secrets.AZURE_TENANT_ID }}
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    
# Google Cloud
- uses: google-github-actions/auth@v1
  with:
    workload_identity_provider: ${{ secrets.WIF_PROVIDER }}
    service_account: ${{ secrets.WIF_SERVICE_ACCOUNT }}
```

## Security Scanning: Automate Everything

### Dependency Scanning
```yaml
name: Security Scan
on:
  push:
  schedule:
    - cron: '0 0 * * *'  # Daily

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Scan for vulnerabilities
      - name: Run Trivy
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'CRITICAL,HIGH'
          
      # Check for secrets
      - name: Scan for secrets
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          
      # SAST scanning
      - name: CodeQL Analysis
        uses: github/codeql-action/analyze@v2
```

### Container Scanning
```yaml
- name: Build image
  run: docker build -t myapp:${{ github.sha }} .
  
- name: Scan image
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: myapp:${{ github.sha }}
    exit-code: '1'  # Fail on vulnerabilities
```

## The Paranoid Workflow

Maximum security template:
```yaml
name: Paranoid CI
on:
  pull_request:
    types: [opened, synchronize]

# Minimal permissions by default
permissions:
  contents: read
  
jobs:
  validate:
    runs-on: ubuntu-latest
    permissions: {}  # No permissions at all
    steps:
      - name: Validate PR
        env:
          PR_TITLE: ${{ github.event.pull_request.title }}
          PR_BODY: ${{ github.event.pull_request.body }}
        run: |
          # Sanitize all inputs
          SAFE_TITLE=$(echo "$PR_TITLE" | tr -d '"`$')
          echo "Processing PR: $SAFE_TITLE"
          
  test:
    needs: validate
    runs-on: ubuntu-latest
    permissions:
      contents: read  # Only read code
    steps:
      # Pin every action to SHA
      - uses: actions/checkout@93ea575cb5d8a053eaa0ac8fa3b40d7e05a33cc8
        with:
          persist-credentials: false  # Don't persist auth
          
      - name: Run tests
        run: |
          # No secrets in commands
          npm test
          
  security-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write  # Only for uploading results
    steps:
      - uses: actions/checkout@93ea575cb5d8a053eaa0ac8fa3b40d7e05a33cc8
      
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v2
        
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v2
```

## The Security Checklist

### For Every Workflow:
- [ ] Set explicit `permissions`
- [ ] Pin actions to SHA
- [ ] Sanitize user inputs
- [ ] Use environment variables for dynamic values
- [ ] Review third-party actions
- [ ] Enable Dependabot for action updates
- [ ] Use OIDC instead of long-lived secrets
- [ ] Implement security scanning
- [ ] Audit workflow runs regularly

### For Sensitive Operations:
- [ ] Use environment protection rules
- [ ] Require manual approval
- [ ] Limit to protected branches
- [ ] Use separate runner groups
- [ ] Implement additional authentication

## The Golden Rules

1. **Never trust user input** - Always sanitize
2. **Least privilege always** - Minimal permissions
3. **Pin your dependencies** - Including actions
4. **Rotate secrets regularly** - Automate it
5. **Scan continuously** - Security is ongoing
6. **Use OIDC when possible** - Short-lived > long-lived
7. **Review logs regularly** - Detect anomalies
8. **Update frequently** - Patch vulnerabilities

Security isn't a feature. It's the foundation. Build on solid ground.
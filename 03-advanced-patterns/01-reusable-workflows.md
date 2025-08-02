# Reusable Workflows: Write Once, Run Everywhere

## The Core Truth
Copy-pasting workflows across repositories is insanity. Reusable workflows are the solution. Write the workflow once, call it everywhere, update it in one place.

## The Basic Pattern

### The Reusable Workflow
```yaml
# .github/workflows/reusable-ci.yml
name: Reusable CI

on:
  workflow_call:
    inputs:
      node-version:
        required: false
        type: string
        default: '20'
      run-build:
        required: false
        type: boolean
        default: true
    secrets:
      npm-token:
        required: false

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm
      - run: npm ci
      - run: npm test
      - if: inputs.run-build
        run: npm run build
```

### Calling the Workflow
```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    uses: ./.github/workflows/reusable-ci.yml
    with:
      node-version: '18'
      run-build: false
    secrets:
      npm-token: ${{ secrets.NPM_TOKEN }}
```

One workflow definition. Infinite reuse.

## The Cross-Repository Pattern

### In Your Shared Repository
```yaml
# org/shared-workflows/.github/workflows/deploy.yml
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      version:
        required: true
        type: string
    secrets:
      deploy-key:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - run: |
          echo "Deploying ${{ inputs.version }} to ${{ inputs.environment }}"
          ./deploy.sh --env ${{ inputs.environment }} --version ${{ inputs.version }}
        env:
          DEPLOY_KEY: ${{ secrets.deploy-key }}
```

### In Your Application Repository
```yaml
name: Deploy
on:
  push:
    tags: ['v*']

jobs:
  deploy-staging:
    uses: org/shared-workflows/.github/workflows/deploy.yml@v1
    with:
      environment: staging
      version: ${{ github.ref_name }}
    secrets:
      deploy-key: ${{ secrets.STAGING_DEPLOY_KEY }}
      
  deploy-production:
    needs: deploy-staging
    uses: org/shared-workflows/.github/workflows/deploy.yml@v1
    with:
      environment: production
      version: ${{ github.ref_name }}
    secrets:
      deploy-key: ${{ secrets.PROD_DEPLOY_KEY }}
```

Centralized workflows. Decentralized execution.

## The Output Pattern

### Workflow with Outputs
```yaml
on:
  workflow_call:
    outputs:
      version:
        description: "The version that was built"
        value: ${{ jobs.build.outputs.version }}
      artifact-name:
        description: "Name of the build artifact"
        value: ${{ jobs.build.outputs.artifact }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.version.outputs.version }}
      artifact: ${{ steps.build.outputs.artifact }}
    steps:
      - id: version
        run: echo "version=$(date +%Y%m%d-%H%M%S)" >> $GITHUB_OUTPUT
        
      - id: build
        run: |
          npm run build
          ARTIFACT="build-${{ steps.version.outputs.version }}"
          echo "artifact=$ARTIFACT" >> $GITHUB_OUTPUT
```

### Using the Outputs
```yaml
jobs:
  build:
    uses: ./.github/workflows/build.yml
    
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Deploying version ${{ needs.build.outputs.version }}"
          echo "Using artifact ${{ needs.build.outputs.artifact-name }}"
```

Data flows between workflows. Clean interfaces.

## The Matrix Pattern

### Reusable Matrix Workflow
```yaml
on:
  workflow_call:
    inputs:
      matrix-os:
        required: false
        type: string
        default: '["ubuntu-latest"]'
      matrix-node:
        required: false
        type: string
        default: '["20"]'

jobs:
  test:
    strategy:
      matrix:
        os: ${{ fromJSON(inputs.matrix-os) }}
        node: ${{ fromJSON(inputs.matrix-node) }}
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

### Calling with Custom Matrix
```yaml
jobs:
  test:
    uses: ./.github/workflows/matrix-test.yml
    with:
      matrix-os: '["ubuntu-latest", "windows-latest", "macos-latest"]'
      matrix-node: '["18", "20", "21"]'
```

Flexible matrices. Caller decides the combinations.

## The Conditional Pattern

### Smart Reusable Workflow
```yaml
on:
  workflow_call:
    inputs:
      skip-tests:
        type: boolean
        default: false
      deploy-environment:
        type: string
        required: false

jobs:
  test:
    if: ${{ !inputs.skip-tests }}
    runs-on: ubuntu-latest
    steps:
      - run: npm test
      
  deploy:
    if: ${{ inputs.deploy-environment != '' }}
    needs: test
    runs-on: ubuntu-latest
    environment: ${{ inputs.deploy-environment }}
    steps:
      - run: ./deploy.sh
```

Workflows adapt to caller needs. No duplication.

## The Inheritance Pattern

### Base Workflow
```yaml
# base-node-ci.yml
on:
  workflow_call:
    inputs:
      pre-test-command:
        type: string
        required: false
      post-test-command:
        type: string
        required: false

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      
      - if: ${{ inputs.pre-test-command != '' }}
        run: ${{ inputs.pre-test-command }}
        
      - run: npm test
      
      - if: ${{ inputs.post-test-command != '' }}
        run: ${{ inputs.post-test-command }}
```

### Extended Workflow
```yaml
jobs:
  frontend-ci:
    uses: ./.github/workflows/base-node-ci.yml
    with:
      pre-test-command: npm run lint
      post-test-command: npm run build
      
  backend-ci:
    uses: ./.github/workflows/base-node-ci.yml
    with:
      pre-test-command: npm run db:migrate
      post-test-command: npm run test:integration
```

One base. Multiple specializations.

## The Organization Pattern

### Standardized CI Across Organization
```yaml
# org/standards/.github/workflows/standard-ci.yml
on:
  workflow_call:
    inputs:
      language:
        required: true
        type: string

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Security Scan
        uses: org/security-scanner@v1
        
  license-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: License Compliance
        uses: org/license-checker@v1
        
  language-specific:
    needs: [security-scan, license-check]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - if: inputs.language == 'node'
        run: |
          npm ci
          npm test
      - if: inputs.language == 'python'
        run: |
          pip install -r requirements.txt
          pytest
```

Every repo gets security scanning and license checking. Automatically.

## The Version Management Pattern

### Versioned Workflows
```yaml
# Always use specific versions for external workflows
uses: org/workflows/.github/workflows/deploy.yml@v2.1.0

# Or use branch protection
uses: org/workflows/.github/workflows/deploy.yml@main
```

### Migration Strategy
```yaml
jobs:
  # Support both old and new versions during migration
  deploy-legacy:
    if: ${{ !contains(github.event.head_commit.message, '[new-deploy]') }}
    uses: org/workflows/.github/workflows/deploy.yml@v1
    
  deploy-new:
    if: ${{ contains(github.event.head_commit.message, '[new-deploy]') }}
    uses: org/workflows/.github/workflows/deploy.yml@v2
```

## The Best Practices

### 1. Input Validation
```yaml
on:
  workflow_call:
    inputs:
      environment:
        type: string
        required: true

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Validate Inputs
        run: |
          if [[ ! "${{ inputs.environment }}" =~ ^(staging|production)$ ]]; then
            echo "Invalid environment: ${{ inputs.environment }}"
            exit 1
          fi
```

### 2. Documentation
```yaml
# Reusable workflow for standardized deployments
# 
# Inputs:
#   environment: Target environment (staging/production)
#   version: Version to deploy (default: latest)
# 
# Secrets:
#   deploy-key: Authentication for deployment
# 
# Example:
#   uses: ./.github/workflows/deploy.yml
#   with:
#     environment: production
#     version: v1.2.3
```

### 3. Error Handling
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    outputs:
      status: ${{ steps.deploy.outcome }}
    steps:
      - id: deploy
        continue-on-error: true
        run: ./deploy.sh
        
      - if: steps.deploy.outcome == 'failure'
        run: |
          echo "::error::Deployment failed"
          ./rollback.sh
```

## The Power Move: Workflow Library

Create `github.com/your-org/actions`:
```
.github/workflows/
├── ci-node.yml
├── ci-python.yml
├── ci-go.yml
├── deploy-aws.yml
├── deploy-k8s.yml
├── security-scan.yml
└── release.yml
```

Now every repo can:
```yaml
uses: your-org/actions/.github/workflows/ci-node.yml@v1
```

Standardization achieved. Maintenance centralized. Updates propagated.

This is how you scale GitHub Actions across an organization. Write once, run everywhere, maintain in one place.
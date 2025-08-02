# Composite Actions: Building Blocks of Automation

## The Core Truth
Composite actions are reusable steps, not reusable workflows. They're LEGO blocks you snap together to build complex workflows. Smaller, sharper, more focused than workflows.

## Composite vs Reusable Workflows: The Real Difference

### Use Composite Actions When:
- You need reusable **steps** (not jobs)
- You want to share across **different** workflows
- You need something that works in **any** job
- You're building a toolkit of operations

### Use Reusable Workflows When:
- You need reusable **jobs**
- You want to standardize entire processes
- You need environment protection rules
- You're orchestrating complex multi-job pipelines

## The Basic Pattern

### Creating a Composite Action
```yaml
# .github/actions/setup-project/action.yml
name: 'Setup Project'
description: 'Setup Node, install deps, cache everything'

inputs:
  node-version:
    description: 'Node.js version'
    required: false
    default: '20'
  install-command:
    description: 'Command to install dependencies'
    required: false
    default: 'npm ci'

runs:
  using: 'composite'
  steps:
    - uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: npm
        
    - name: Cache dependencies
      uses: actions/cache@v4
      with:
        path: |
          ~/.npm
          node_modules
        key: deps-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}
        
    - name: Install dependencies
      shell: bash
      run: ${{ inputs.install-command }}
```

### Using the Action
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-project
        with:
          node-version: '18'
      - run: npm test
```

Three steps become one. Reusability achieved.

## The Output Pattern

### Action with Outputs
```yaml
# .github/actions/get-version/action.yml
name: 'Get Version'
description: 'Extract version from package.json or git tags'

outputs:
  version:
    description: 'The detected version'
    value: ${{ steps.version.outputs.version }}
  major:
    description: 'Major version number'
    value: ${{ steps.parse.outputs.major }}
  minor:
    description: 'Minor version number'
    value: ${{ steps.parse.outputs.minor }}

runs:
  using: 'composite'
  steps:
    - id: version
      shell: bash
      run: |
        if [ -f package.json ]; then
          VERSION=$(node -p "require('./package.json').version")
        else
          VERSION=$(git describe --tags --abbrev=0 || echo "0.0.0")
        fi
        echo "version=$VERSION" >> $GITHUB_OUTPUT
        
    - id: parse
      shell: bash
      run: |
        VERSION=${{ steps.version.outputs.version }}
        echo "major=$(echo $VERSION | cut -d. -f1)" >> $GITHUB_OUTPUT
        echo "minor=$(echo $VERSION | cut -d. -f2)" >> $GITHUB_OUTPUT
```

### Using the Outputs
```yaml
steps:
  - uses: actions/checkout@v4
  - id: version
    uses: ./.github/actions/get-version
  - run: |
      echo "Version: ${{ steps.version.outputs.version }}"
      echo "Major: ${{ steps.version.outputs.major }}"
```

## The Docker Build Pattern

### Reusable Docker Builder
```yaml
# .github/actions/docker-build/action.yml
name: 'Docker Build and Push'
description: 'Build and optionally push Docker images'

inputs:
  image-name:
    description: 'Docker image name'
    required: true
  dockerfile:
    description: 'Path to Dockerfile'
    default: './Dockerfile'
  push:
    description: 'Push image to registry'
    default: 'false'
  registry:
    description: 'Docker registry'
    default: 'docker.io'

outputs:
  image-tag:
    description: 'Full image tag that was built'
    value: ${{ steps.meta.outputs.tags }}

runs:
  using: 'composite'
  steps:
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
      
    - name: Generate metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ inputs.registry }}/${{ inputs.image-name }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=semver,pattern={{version}}
          type=sha
          
    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        context: .
        file: ${{ inputs.dockerfile }}
        push: ${{ inputs.push }}
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

Now any workflow can build Docker images in one line.

## The Multi-Language Pattern

### Universal Test Runner
```yaml
# .github/actions/run-tests/action.yml
name: 'Run Tests'
description: 'Detect language and run appropriate tests'

inputs:
  coverage:
    description: 'Generate coverage report'
    default: 'true'

runs:
  using: 'composite'
  steps:
    - name: Detect language
      id: detect
      shell: bash
      run: |
        if [ -f package.json ]; then
          echo "language=node" >> $GITHUB_OUTPUT
        elif [ -f requirements.txt ]; then
          echo "language=python" >> $GITHUB_OUTPUT
        elif [ -f go.mod ]; then
          echo "language=go" >> $GITHUB_OUTPUT
        else
          echo "language=unknown" >> $GITHUB_OUTPUT
        fi
        
    - name: Run Node tests
      if: steps.detect.outputs.language == 'node'
      shell: bash
      run: |
        npm test -- --coverage=${{ inputs.coverage }}
        
    - name: Run Python tests
      if: steps.detect.outputs.language == 'python'
      shell: bash
      run: |
        pytest ${{ inputs.coverage == 'true' && '--cov' || '' }}
        
    - name: Run Go tests
      if: steps.detect.outputs.language == 'go'
      shell: bash
      run: |
        go test ./... ${{ inputs.coverage == 'true' && '-cover' || '' }}
```

Language agnostic. Drop in any repo.

## The Conditional Execution Pattern

### Smart Deployment Action
```yaml
# .github/actions/smart-deploy/action.yml
name: 'Smart Deploy'
description: 'Deploy only if conditions are met'

inputs:
  environment:
    required: true
  skip-on-draft:
    default: 'true'
  require-approval:
    default: 'false'

runs:
  using: 'composite'
  steps:
    - name: Check conditions
      id: check
      shell: bash
      run: |
        SHOULD_DEPLOY=true
        
        # Skip draft PRs
        if [[ "${{ inputs.skip-on-draft }}" == "true" ]] && \
           [[ "${{ github.event.pull_request.draft }}" == "true" ]]; then
          SHOULD_DEPLOY=false
        fi
        
        echo "should-deploy=$SHOULD_DEPLOY" >> $GITHUB_OUTPUT
        
    - name: Wait for approval
      if: inputs.require-approval == 'true' && steps.check.outputs.should-deploy == 'true'
      uses: trstringer/manual-approval@v1
      with:
        approvers: deploy-team
        
    - name: Deploy
      if: steps.check.outputs.should-deploy == 'true'
      shell: bash
      run: |
        echo "Deploying to ${{ inputs.environment }}"
        ./deploy.sh --env ${{ inputs.environment }}
```

## The Error Handling Pattern

### Resilient Action
```yaml
# .github/actions/resilient-npm-install/action.yml
name: 'Resilient NPM Install'
description: 'Install with retries and fallbacks'

inputs:
  max-attempts:
    default: '3'

runs:
  using: 'composite'
  steps:
    - name: Try npm ci
      id: npm-ci
      shell: bash
      continue-on-error: true
      run: |
        for i in $(seq 1 ${{ inputs.max-attempts }}); do
          echo "Attempt $i..."
          if npm ci; then
            echo "success=true" >> $GITHUB_OUTPUT
            exit 0
          fi
          sleep 5
        done
        echo "success=false" >> $GITHUB_OUTPUT
        
    - name: Fallback to npm install
      if: steps.npm-ci.outputs.success == 'false'
      shell: bash
      run: |
        echo "npm ci failed, falling back to npm install"
        rm -rf node_modules package-lock.json
        npm install
        
    - name: Verify installation
      shell: bash
      run: npm list --depth=0
```

Handles flaky networks. Never fails unnecessarily.

## The Marketplace Pattern

### Publishing Your Action
```yaml
# action.yml in repository root
name: 'My Awesome Action'
description: 'Does awesome things'
author: 'Your Name'

branding:
  icon: 'zap'
  color: 'yellow'

inputs:
  # ... your inputs

runs:
  using: 'composite'
  steps:
    # ... your steps
```

### Using Published Actions
```yaml
steps:
  # From marketplace
  - uses: owner/repo-name@v1
    with:
      param: value
      
  # From current repo
  - uses: ./.github/actions/local-action
  
  # From another repo
  - uses: owner/repo/.github/actions/action-name@main
```

## The Testing Pattern

### Test Your Actions
```yaml
# .github/workflows/test-actions.yml
name: Test Actions

on: [push, pull_request]

jobs:
  test-setup-action:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-project
      - run: |
          # Verify action worked
          node --version
          test -d node_modules
          
  test-version-action:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: version
        uses: ./.github/actions/get-version
      - run: |
          # Verify outputs
          test -n "${{ steps.version.outputs.version }}"
          test -n "${{ steps.version.outputs.major }}"
```

## The Best Practices

### 1. Always Specify Shell
```yaml
steps:
  - shell: bash  # Always explicit
    run: echo "Hello"
```

### 2. Handle Cross-Platform
```yaml
- shell: bash
  run: |
    if [ "$RUNNER_OS" == "Windows" ]; then
      # Windows-specific commands
    else
      # Unix commands
    fi
```

### 3. Validate Inputs
```yaml
- name: Validate inputs
  shell: bash
  run: |
    if [ -z "${{ inputs.required-param }}" ]; then
      echo "::error::required-param is required"
      exit 1
    fi
```

### 4. Document Thoroughly
```yaml
name: 'Action Name'
description: |
  Detailed description of what this action does.
  
  Example usage:
    - uses: ./.github/actions/my-action
      with:
        param: value
```

## The Power of Composition

Combine multiple actions:
```yaml
steps:
  - uses: ./.github/actions/setup-project
  - uses: ./.github/actions/run-tests
  - uses: ./.github/actions/build-docker
    with:
      push: true
  - uses: ./.github/actions/smart-deploy
    with:
      environment: production
```

Each action focused. Together powerful. This is the Unix philosophy applied to GitHub Actions.

Build small. Compose big. Reuse everywhere.
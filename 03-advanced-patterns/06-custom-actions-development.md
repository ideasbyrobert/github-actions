# Custom Actions Development: Build Your Own Tools

## The Core Truth
Composite actions are training wheels. Real power comes from JavaScript and Docker actions. Build once, use everywhere, share with the world.

## The Three Types of Actions

### 1. Composite Actions (Already Covered)
```yaml
# Simple, limited, but effective
runs:
  using: 'composite'
  steps:
    - run: echo "I'm made of other steps"
```

### 2. JavaScript Actions (Most Common)
```javascript
// Fast, powerful, full GitHub API access
const core = require('@actions/core');
core.setOutput('time', new Date().toTimeString());
```

### 3. Docker Actions (Most Flexible)
```dockerfile
# Any language, any environment, slower to start
FROM alpine:3.14
COPY entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

## JavaScript Action: From Zero to Published

### Step 1: Initialize Your Action
```bash
mkdir my-awesome-action
cd my-awesome-action
npm init -y
npm install @actions/core @actions/github
```

### Step 2: Create action.yml
```yaml
name: 'My Awesome Action'
description: 'Does awesome things'
author: 'Your Name'

inputs:
  myInput:
    description: 'Input description'
    required: true
    default: 'default value'
  
outputs:
  myOutput:
    description: 'Output description'

runs:
  using: 'node20'
  main: 'dist/index.js'

branding:
  icon: 'zap'
  color: 'yellow'
```

### Step 3: Write Your Action
```javascript
// index.js
const core = require('@actions/core');
const github = require('@actions/github');

async function run() {
  try {
    // Get inputs
    const myInput = core.getInput('myInput');
    console.log(`Hello ${myInput}!`);
    
    // Get context
    const { context } = github;
    console.log(`Event: ${context.eventName}`);
    console.log(`Actor: ${context.actor}`);
    
    // Do something useful
    const time = new Date().toTimeString();
    
    // Set outputs
    core.setOutput('myOutput', time);
    
    // Use GitHub API
    const token = core.getInput('github-token');
    if (token) {
      const octokit = github.getOctokit(token);
      const { data: pullRequest } = await octokit.rest.pulls.get({
        owner: context.repo.owner,
        repo: context.repo.repo,
        pull_number: context.payload.pull_request?.number
      });
      console.log(`PR Title: ${pullRequest.title}`);
    }
    
  } catch (error) {
    core.setFailed(error.message);
  }
}

run();
```

### Step 4: Package Your Action
```bash
# Install packaging tool
npm install -g @vercel/ncc

# Package into single file
ncc build index.js --license licenses.txt

# Commit the dist folder
git add action.yml dist/index.js
git commit -m "Initial action"
```

### Step 5: Test Your Action
```yaml
# .github/workflows/test.yml
name: Test Action
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Test my action
        uses: ./
        with:
          myInput: 'World'
          github-token: ${{ secrets.GITHUB_TOKEN }}
        id: test
        
      - name: Check output
        run: echo "Time was ${{ steps.test.outputs.myOutput }}"
```

## Advanced JavaScript Action Patterns

### Pattern 1: File Operations
```javascript
const core = require('@actions/core');
const fs = require('fs').promises;
const path = require('path');

async function run() {
  try {
    const filePath = core.getInput('file');
    const content = core.getInput('content');
    
    // Create directory if needed
    await fs.mkdir(path.dirname(filePath), { recursive: true });
    
    // Write file
    await fs.writeFile(filePath, content);
    
    // Read and output
    const written = await fs.readFile(filePath, 'utf8');
    core.setOutput('file-content', written);
    
  } catch (error) {
    core.setFailed(error.message);
  }
}
```

### Pattern 2: HTTP Requests
```javascript
const core = require('@actions/core');
const github = require('@actions/github');
const https = require('https');

async function makeRequest(url, options = {}) {
  return new Promise((resolve, reject) => {
    https.get(url, options, (res) => {
      let data = '';
      res.on('data', chunk => data += chunk);
      res.on('end', () => resolve(JSON.parse(data)));
    }).on('error', reject);
  });
}

async function run() {
  try {
    const endpoint = core.getInput('endpoint');
    const data = await makeRequest(endpoint);
    
    core.setOutput('response', JSON.stringify(data));
    
    // Add annotation
    core.notice(`API returned ${data.length} items`);
    
  } catch (error) {
    core.error(`Request failed: ${error.message}`);
    core.setFailed(error.message);
  }
}
```

### Pattern 3: Progress Reporting
```javascript
const core = require('@actions/core');

async function longRunningTask() {
  const steps = 100;
  
  await core.group('Processing files', async () => {
    for (let i = 0; i < steps; i++) {
      // Update progress
      core.info(`Progress: ${i + 1}/${steps}`);
      
      // Do work
      await processFile(i);
      
      // Add annotations
      if (i % 10 === 0) {
        core.notice(`Milestone: ${i} files processed`);
      }
    }
  });
}
```

## Docker Action Development

### Basic Docker Action Structure
```dockerfile
# Dockerfile
FROM alpine:3.14

RUN apk add --no-cache \
  bash \
  git \
  curl \
  jq

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
```

```bash
#!/bin/bash
# entrypoint.sh
set -e

# Get inputs
INPUT_NAME="${INPUT_NAME:-World}"

# Do work
echo "Hello $INPUT_NAME!"
RESULT="Processed at $(date)"

# Set outputs
echo "result=$RESULT" >> $GITHUB_OUTPUT

# Exit successfully
exit 0
```

```yaml
# action.yml
name: 'Docker Action'
description: 'Runs in Docker'

inputs:
  name:
    description: 'Name to greet'
    required: false
    default: 'World'

outputs:
  result:
    description: 'Processing result'

runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.name }}
```

### Advanced Docker Action
```dockerfile
# Multi-language support
FROM python:3.11-slim

# Install dependencies
RUN pip install requests pyyaml

# Install other tools
RUN apt-get update && apt-get install -y \
  git \
  curl \
  && rm -rf /var/lib/apt/lists/*

COPY src/ /app/
WORKDIR /app

ENTRYPOINT ["python", "/app/main.py"]
```

```python
# main.py
import os
import sys
import json
import yaml

def main():
    # Get inputs from environment
    config_file = os.environ.get('INPUT_CONFIG', 'config.yml')
    
    # Process
    with open(config_file, 'r') as f:
        config = yaml.safe_load(f)
    
    result = process_config(config)
    
    # Set outputs
    with open(os.environ['GITHUB_OUTPUT'], 'a') as f:
        f.write(f"result={json.dumps(result)}\n")
    
    # Add summary
    with open(os.environ['GITHUB_STEP_SUMMARY'], 'a') as f:
        f.write(f"## Processing Complete\n\n")
        f.write(f"- Items processed: {len(result)}\n")
        f.write(f"- Status: Success\n")

if __name__ == '__main__':
    main()
```

## Testing Your Actions

### Unit Testing JavaScript Actions
```javascript
// __tests__/index.test.js
const core = require('@actions/core');
const { run } = require('../index');

// Mock @actions/core
jest.mock('@actions/core');

describe('My Action', () => {
  beforeEach(() => {
    jest.resetAllMocks();
  });
  
  test('sets output correctly', async () => {
    core.getInput.mockReturnValue('test-input');
    
    await run();
    
    expect(core.setOutput).toHaveBeenCalledWith(
      'myOutput',
      expect.any(String)
    );
  });
  
  test('handles errors', async () => {
    core.getInput.mockImplementation(() => {
      throw new Error('Test error');
    });
    
    await run();
    
    expect(core.setFailed).toHaveBeenCalledWith('Test error');
  });
});
```

### Integration Testing
```yaml
# .github/workflows/integration-test.yml
name: Integration Test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Test action
        uses: ./
        id: test
        with:
          myInput: 'test-${{ matrix.os }}'
          
      - name: Verify output
        run: |
          if [ -z "${{ steps.test.outputs.myOutput }}" ]; then
            echo "::error::No output generated"
            exit 1
          fi
```

## Publishing to the Marketplace

> **Note**: For comprehensive guidance on versioning, releasing, and long-term maintenance of actions, see [10-action-release-and-maintenance.md](./10-action-release-and-maintenance.md)

### 1. Prepare Your Repository
```bash
# Required files
README.md      # Detailed documentation
LICENSE        # MIT, Apache, etc.
action.yml     # Action metadata
dist/          # Compiled code (JS actions)
Dockerfile     # For Docker actions
```

### 2. Create a Release
```bash
# Tag your release
git tag -a v1.0.0 -m "Initial release"
git push origin v1.0.0

# Create GitHub release
gh release create v1.0.0 \
  --title "v1.0.0" \
  --notes "Initial release of my awesome action"
```

### 3. Publish to Marketplace
- Go to your repository
- Click "Releases"
- Click "Draft a new release"
- Check "Publish this Action to the GitHub Marketplace"
- Fill in categories and description
- Publish

### 4. Version Management
```yaml
# Users can reference your action:
uses: username/action-name@v1      # Major version tag
uses: username/action-name@v1.0.0  # Specific version
uses: username/action-name@main    # Latest (not recommended)

# Update major version tag
git tag -fa v1 -m "Update v1 tag"
git push origin v1 --force
```

## Best Practices

### 1. Input Validation
```javascript
const core = require('@actions/core');

function validateInputs() {
  const url = core.getInput('url', { required: true });
  
  if (!url.startsWith('https://')) {
    throw new Error('URL must use HTTPS');
  }
  
  const timeout = parseInt(core.getInput('timeout') || '60');
  if (isNaN(timeout) || timeout < 1) {
    throw new Error('Timeout must be a positive number');
  }
  
  return { url, timeout };
}
```

### 2. Error Handling
```javascript
async function run() {
  try {
    await doWork();
  } catch (error) {
    // Log full error for debugging
    console.error(error);
    
    // User-friendly error message
    core.setFailed(`Action failed: ${error.message}`);
    
    // Add error annotation
    core.error(error.message, {
      title: 'Action Error',
      file: 'index.js',
      startLine: error.line
    });
  }
}
```

### 3. Performance
```javascript
// Cache expensive operations
const cache = new Map();

async function expensiveOperation(key) {
  if (cache.has(key)) {
    core.debug(`Cache hit for ${key}`);
    return cache.get(key);
  }
  
  const result = await doExpensiveWork(key);
  cache.set(key, result);
  return result;
}
```

### 4. Security
```javascript
// Never log sensitive data
const token = core.getInput('token');
core.setSecret(token); // Mask in logs

// Sanitize user input
const userInput = core.getInput('command');
const safe = userInput.replace(/[;&|`$]/g, '');

// Use environment variables for sensitive data
process.env.API_KEY = core.getInput('api-key');
```

## The Complete Example: PR Size Labeler

```javascript
// index.js
const core = require('@actions/core');
const github = require('@actions/github');

async function run() {
  try {
    const token = core.getInput('github-token', { required: true });
    const sizes = {
      xs: parseInt(core.getInput('xs-size') || '10'),
      s: parseInt(core.getInput('s-size') || '30'),
      m: parseInt(core.getInput('m-size') || '100'),
      l: parseInt(core.getInput('l-size') || '500'),
      xl: parseInt(core.getInput('xl-size') || '1000')
    };
    
    const octokit = github.getOctokit(token);
    const { context } = github;
    
    if (context.eventName !== 'pull_request') {
      core.setFailed('This action only works on pull requests');
      return;
    }
    
    // Get PR diff
    const { data: pr } = await octokit.rest.pulls.get({
      owner: context.repo.owner,
      repo: context.repo.repo,
      pull_number: context.payload.pull_request.number
    });
    
    const additions = pr.additions;
    const deletions = pr.deletions;
    const total = additions + deletions;
    
    // Determine size
    let size = 'xs';
    if (total > sizes.xl) size = 'xxl';
    else if (total > sizes.l) size = 'xl';
    else if (total > sizes.m) size = 'l';
    else if (total > sizes.s) size = 'm';
    else if (total > sizes.xs) size = 's';
    
    // Apply label
    await octokit.rest.issues.addLabels({
      owner: context.repo.owner,
      repo: context.repo.repo,
      issue_number: context.payload.pull_request.number,
      labels: [`size/${size}`]
    });
    
    core.setOutput('size', size);
    core.setOutput('total-changes', total);
    
    // Add summary
    await core.summary
      .addHeading('PR Size Analysis')
      .addTable([
        [{data: 'Metric', header: true}, {data: 'Value', header: true}],
        ['Size', size.toUpperCase()],
        ['Additions', `+${additions}`],
        ['Deletions', `-${deletions}`],
        ['Total', total.toString()]
      ])
      .write();
      
  } catch (error) {
    core.setFailed(error.message);
  }
}

run();
```

This is how you build tools that last. Start simple, test thoroughly, share generously.
# GitHub Apps: The Complete Guide

## The Core Truth
GitHub Apps are the future of GitHub integrations. More secure than personal access tokens. More granular than OAuth apps. More powerful than workflow tokens. If you're building anything that interacts with GitHub at scale, you need GitHub Apps.

## What Are GitHub Apps?

Think of GitHub Apps as automated team members:
- They act on their own behalf (not as a user)
- They have fine-grained permissions
- They receive webhooks about repository events
- They can be installed on multiple accounts
- They authenticate with short-lived tokens

**GitHub Apps vs Other Auth Methods**:
```
Personal Access Token: All your permissions
OAuth App: User's permissions
GitHub App: Exactly the permissions it needs
```

## Your First GitHub App

### Step 1: Register the App

Navigate to Settings:
- Personal account: Settings → Developer settings → GitHub Apps
- Organization: Your organizations → [Org] → Settings → Developer settings → GitHub Apps

Click "New GitHub App" and configure:

```yaml
# Basic Information
GitHub App name: my-automation-bot
Homepage URL: https://github.com/myorg/my-bot
Description: Automates our development workflow

# Webhook
Webhook URL: https://my-bot.example.com/webhook
Webhook secret: generate-a-secure-random-string

# Permissions (start minimal)
Repository permissions:
  Contents: Read
  Issues: Write
  Pull requests: Write

# Subscribe to events
Webhook events:
  - Issues
  - Pull request
  - Push

# Where can this GitHub App be installed?
○ Only on this account
● Any account
```

### Step 2: Download Private Key

After creation:
1. Note your App ID (you'll need this)
2. Generate a private key (downloads .pem file)
3. Keep this key secure - it's your app's identity

### Step 3: Basic Implementation

```javascript
// app.js - Minimal GitHub App
const { App } = require('@octokit/app');
const { createNodeMiddleware } = require('@octokit/webhooks');
const express = require('express');

// Initialize the app
const app = new App({
  appId: process.env.APP_ID,
  privateKey: process.env.PRIVATE_KEY,
  webhooks: {
    secret: process.env.WEBHOOK_SECRET
  }
});

// Handle webhook events
app.webhooks.on('issues.opened', async ({ octokit, payload }) => {
  await octokit.rest.issues.createComment({
    owner: payload.repository.owner.login,
    repo: payload.repository.name,
    issue_number: payload.issue.number,
    body: 'Thanks for opening this issue! We'll look into it.'
  });
});

// Start server
const expressApp = express();
expressApp.use(createNodeMiddleware(app));
expressApp.listen(3000, () => {
  console.log('GitHub App listening on port 3000');
});
```

## Authentication Deep Dive

### The Three-Layer Authentication Model

```
1. App Authentication (JWT)
   ↓
2. Installation Authentication (Installation Token)
   ↓
3. API Requests (Using Installation Token)
```

### Layer 1: JWT Authentication

Your app authenticates itself with a JWT:

```javascript
const jwt = require('jsonwebtoken');

function generateJWT(appId, privateKey) {
  const now = Math.floor(Date.now() / 1000);
  
  const payload = {
    iat: now,           // Issued at
    exp: now + 600,     // Expires in 10 minutes
    iss: appId          // Issuer (your app ID)
  };
  
  return jwt.sign(payload, privateKey, { algorithm: 'RS256' });
}

// Use the JWT
const token = generateJWT(APP_ID, PRIVATE_KEY);
const response = await fetch('https://api.github.com/app', {
  headers: {
    Authorization: `Bearer ${token}`,
    Accept: 'application/vnd.github.v3+json'
  }
});
```

### Layer 2: Installation Tokens

Apps are installed on accounts. Each installation needs its own token:

```javascript
// Get installations
async function getInstallations(jwt) {
  const response = await fetch('https://api.github.com/app/installations', {
    headers: {
      Authorization: `Bearer ${jwt}`,
      Accept: 'application/vnd.github.v3+json'
    }
  });
  return response.json();
}

// Get installation token
async function getInstallationToken(jwt, installationId) {
  const response = await fetch(
    `https://api.github.com/app/installations/${installationId}/access_tokens`,
    {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${jwt}`,
        Accept: 'application/vnd.github.v3+json'
      }
    }
  );
  return response.json();
}
```

### Layer 3: Making API Requests

Use installation tokens for API calls:

```javascript
// With raw fetch
const installationToken = await getInstallationToken(jwt, installationId);

await fetch('https://api.github.com/repos/owner/repo/issues', {
  method: 'POST',
  headers: {
    Authorization: `token ${installationToken.token}`,
    Accept: 'application/vnd.github.v3+json'
  },
  body: JSON.stringify({
    title: 'New issue',
    body: 'Created by my GitHub App'
  })
});

// With Octokit (recommended)
const octokit = await app.getInstallationOctokit(installationId);
await octokit.rest.issues.create({
  owner: 'owner',
  repo: 'repo',
  title: 'New issue',
  body: 'Created by my GitHub App'
});
```

## Permission System Mastery

### Understanding Scopes

GitHub Apps use granular permissions:

```yaml
# Repository permissions
Actions: Read          # View workflow runs
Administration: Write  # Manage settings
Checks: Write         # Create check runs
Contents: Read        # Access code
Deployments: Write    # Manage deployments
Issues: Write         # Manage issues
Metadata: Read        # Basic repo info (always granted)
Packages: Write       # Manage packages
Pages: Write          # Manage GitHub Pages
Pull requests: Write  # Manage PRs
Secrets: Write        # Manage secrets
Security events: Read # View security alerts
Webhooks: Write       # Manage webhooks

# Organization permissions
Administration: Read   # View org settings
Members: Read         # View members
Projects: Write       # Manage projects
Teams: Read           # View teams

# Account permissions
Email: Read           # View email addresses
Profile: Read         # View profile info
```

### Permission Best Practices

```javascript
// Bad: Request everything
permissions: {
  contents: 'write',
  issues: 'write',
  pull_requests: 'write',
  administration: 'write',
  // ... everything else
}

// Good: Minimum required
permissions: {
  issues: 'write',        // Only what you need
  metadata: 'read'        // Always included anyway
}
```

### Dynamic Permission Requests

Apps can request additional permissions:

```javascript
app.webhooks.on('installation.created', async ({ octokit, payload }) => {
  // Check current permissions
  const { permissions } = payload.installation;
  
  if (!permissions.issues || permissions.issues !== 'write') {
    // Request additional permissions
    await octokit.rest.apps.createInstallationAccessToken({
      installation_id: payload.installation.id,
      permissions: {
        issues: 'write'
      }
    });
  }
});
```

## Webhook Handling Patterns

### Basic Webhook Server

```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secret) {
  const hmac = crypto.createHmac('sha256', secret);
  const digest = 'sha256=' + hmac.update(payload).digest('hex');
  
  // Timing-safe comparison
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(digest)
  );
}

expressApp.post('/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  const signature = req.headers['x-hub-signature-256'];
  
  if (!verifyWebhookSignature(req.body, signature, WEBHOOK_SECRET)) {
    return res.status(401).send('Unauthorized');
  }
  
  const event = req.headers['x-github-event'];
  const payload = JSON.parse(req.body);
  
  // Process event
  processWebhook(event, payload);
  
  res.status(200).send('OK');
});
```

### Advanced Event Handling

```javascript
// Event router pattern
const eventHandlers = {
  'issues.opened': handleIssueOpened,
  'issues.closed': handleIssueClosed,
  'pull_request.opened': handlePROpened,
  'pull_request.synchronize': handlePRUpdate,
  'push': handlePush,
  'installation.created': handleNewInstallation,
  'installation.deleted': handleRemovedInstallation
};

async function processWebhook(event, action, payload) {
  const eventKey = action ? `${event}.${action}` : event;
  const handler = eventHandlers[eventKey];
  
  if (handler) {
    try {
      await handler(payload);
    } catch (error) {
      console.error(`Error handling ${eventKey}:`, error);
      // Don't throw - GitHub will retry
    }
  }
}

// Specific handlers
async function handlePROpened(payload) {
  const { pull_request, repository, installation } = payload;
  
  // Get authenticated client for this installation
  const octokit = await app.getInstallationOctokit(installation.id);
  
  // Add labels
  await octokit.rest.issues.addLabels({
    owner: repository.owner.login,
    repo: repository.name,
    issue_number: pull_request.number,
    labels: ['needs-review']
  });
  
  // Run checks
  await createCheckRun(octokit, repository, pull_request.head.sha);
}
```

## Real-World Patterns

### Multi-Repository Operations

```javascript
async function updateAllRepositories(installationId) {
  const octokit = await app.getInstallationOctokit(installationId);
  
  // Get all accessible repositories
  const { data: { repositories } } = 
    await octokit.rest.apps.listReposAccessibleToInstallation({
      per_page: 100
    });
  
  // Update each repository
  for (const repo of repositories) {
    try {
      await octokit.rest.repos.update({
        owner: repo.owner.login,
        repo: repo.name,
        has_issues: true,
        has_wiki: false
      });
      
      console.log(`Updated ${repo.full_name}`);
    } catch (error) {
      console.error(`Failed to update ${repo.full_name}:`, error.message);
    }
  }
}
```

### Check Runs and Status

```javascript
async function createCheckRun(octokit, repository, sha) {
  // Create check run
  const { data: checkRun } = await octokit.rest.checks.create({
    owner: repository.owner.login,
    repo: repository.name,
    name: 'My App Checks',
    head_sha: sha,
    status: 'in_progress',
    started_at: new Date().toISOString()
  });
  
  // Do some validation
  const results = await runValidation(repository, sha);
  
  // Update check run
  await octokit.rest.checks.update({
    owner: repository.owner.login,
    repo: repository.name,
    check_run_id: checkRun.id,
    status: 'completed',
    conclusion: results.success ? 'success' : 'failure',
    completed_at: new Date().toISOString(),
    output: {
      title: results.success ? 'All checks passed' : 'Checks failed',
      summary: results.summary,
      text: results.details,
      annotations: results.annotations
    }
  });
}
```

### Probot Framework

For complex apps, use Probot:

```javascript
// app.js with Probot
module.exports = (app) => {
  // Listen for issues
  app.on('issues.opened', async (context) => {
    const issueComment = context.issue({
      body: 'Thanks for opening this issue!'
    });
    
    await context.octokit.issues.createComment(issueComment);
  });
  
  // Listen for PRs
  app.on(['pull_request.opened', 'pull_request.synchronize'], async (context) => {
    const pr = context.payload.pull_request;
    
    // Create a check
    const check = await context.octokit.checks.create({
      ...context.repo(),
      name: 'My Check',
      head_sha: pr.head.sha,
      status: 'in_progress'
    });
    
    // Run validation
    const result = await runChecks(pr);
    
    // Update check
    await context.octokit.checks.update({
      ...context.repo(),
      check_run_id: check.data.id,
      status: 'completed',
      conclusion: result.passed ? 'success' : 'failure'
    });
  });
};
```

## GitHub App Manifests

Create apps programmatically:

```javascript
// Create app from manifest
const manifest = {
  name: 'My Automated App',
  url: 'https://example.com',
  hook_attributes: {
    url: 'https://example.com/webhook'
  },
  redirect_url: 'https://example.com/callback',
  public: true,
  default_permissions: {
    issues: 'write',
    pull_requests: 'write'
  },
  default_events: [
    'issues',
    'pull_request'
  ]
};

// Redirect user to create app
const params = new URLSearchParams({
  manifest: JSON.stringify(manifest)
});

const createUrl = `https://github.com/settings/apps/new?${params}`;
```

## Rate Limiting and Best Practices

### Understanding Rate Limits

```javascript
// Check rate limits
async function checkRateLimits(octokit) {
  const { data: rateLimit } = await octokit.rest.rateLimit.get();
  
  console.log('Core API:', rateLimit.resources.core);
  console.log('Search API:', rateLimit.resources.search);
  console.log('GraphQL:', rateLimit.resources.graphql);
  
  // Installation token limits
  console.log('Installation:', rateLimit.resources.integration_manifest);
}

// Handle rate limiting
async function rateLimitedRequest(octokit, request) {
  try {
    return await request();
  } catch (error) {
    if (error.status === 403 && error.response?.headers['x-ratelimit-remaining'] === '0') {
      const resetTime = error.response.headers['x-ratelimit-reset'];
      const waitTime = resetTime * 1000 - Date.now();
      
      console.log(`Rate limited. Waiting ${waitTime}ms...`);
      await new Promise(resolve => setTimeout(resolve, waitTime));
      
      return request();
    }
    throw error;
  }
}
```

### Efficient API Usage

```javascript
// Bad: Multiple requests
const issues = await octokit.rest.issues.listForRepo({ owner, repo });
for (const issue of issues.data) {
  const comments = await octokit.rest.issues.listComments({
    owner,
    repo,
    issue_number: issue.number
  });
}

// Good: GraphQL for complex queries
const query = `
  query($owner: String!, $repo: String!) {
    repository(owner: $owner, name: $repo) {
      issues(first: 100) {
        nodes {
          number
          title
          comments(first: 10) {
            nodes {
              body
              author {
                login
              }
            }
          }
        }
      }
    }
  }
`;

const result = await octokit.graphql(query, { owner, repo });
```

## Marketplace Distribution

### Preparing for Marketplace

1. **Requirements Checklist**:
   - Clear description and documentation
   - Privacy policy URL
   - Terms of service URL
   - Support contact information
   - Detailed setup instructions

2. **App Configuration**:
```yaml
# In your app settings
Public: Yes
Active: Yes
Webhook URL: https://your-production-url.com/webhook
Request user authorization (OAuth) during installation: No (unless needed)
```

3. **Listing Information**:
```markdown
# Name
My Awesome GitHub App

# Short description
Automates your workflow with intelligent PR management

# Categories
- Code review
- Continuous integration
- Dependency management

# Pricing plans
Free tier: Up to 10 repositories
Pro tier: Unlimited repositories
```

### Security Best Practices

```javascript
// 1. Validate webhook payloads
function validateWebhook(payload, signature) {
  // Always verify signatures
}

// 2. Use environment variables
const config = {
  appId: process.env.APP_ID,
  privateKey: process.env.PRIVATE_KEY,
  webhookSecret: process.env.WEBHOOK_SECRET
};

// 3. Implement proper error handling
app.webhooks.on('error', (error) => {
  console.error('Webhook error:', error);
  // Log to monitoring service
});

// 4. Limit permissions per installation
async function checkPermissions(installation) {
  // Verify app has necessary permissions
  // Request additional permissions if needed
}

// 5. Audit logging
function logActivity(action, installation, details) {
  console.log({
    timestamp: new Date().toISOString(),
    action,
    installation_id: installation.id,
    details
  });
}
```

## Testing Your GitHub App

### Local Development

```bash
# Use smee.io for webhook forwarding
npm install -g smee-client
smee -u https://smee.io/your-channel -p 3000 -P /webhook

# Or use ngrok
ngrok http 3000
```

### Integration Tests

```javascript
// test/app.test.js
const nock = require('nock');
const { Probot, ProbotOctokit } = require('probot');

describe('GitHub App', () => {
  let probot;
  
  beforeEach(() => {
    probot = new Probot({
      appId: 123,
      privateKey: 'test-key',
      Octokit: ProbotOctokit.defaults({
        retry: { enabled: false },
        throttle: { enabled: false }
      })
    });
    
    probot.load(require('../app'));
  });
  
  test('creates comment on issue opened', async () => {
    const mock = nock('https://api.github.com')
      .post('/repos/owner/repo/issues/1/comments', {
        body: 'Thanks for opening this issue!'
      })
      .reply(201);
    
    await probot.receive({
      name: 'issues',
      payload: {
        action: 'opened',
        issue: { number: 1 },
        repository: { owner: { login: 'owner' }, name: 'repo' }
      }
    });
    
    expect(mock.isDone()).toBe(true);
  });
});
```

## Common Patterns and Solutions

### Auto-closing Stale Issues

```javascript
app.webhooks.on('schedule.repository', async ({ octokit, payload }) => {
  const { repository } = payload;
  const thirtyDaysAgo = new Date();
  thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);
  
  const issues = await octokit.rest.issues.listForRepo({
    owner: repository.owner.login,
    repo: repository.name,
    state: 'open',
    sort: 'updated',
    direction: 'asc',
    since: thirtyDaysAgo.toISOString()
  });
  
  for (const issue of issues.data) {
    if (!issue.pull_request) {  // Only issues, not PRs
      await octokit.rest.issues.createComment({
        owner: repository.owner.login,
        repo: repository.name,
        issue_number: issue.number,
        body: 'This issue has been inactive for 30 days and will be closed soon.'
      });
      
      await octokit.rest.issues.addLabels({
        owner: repository.owner.login,
        repo: repository.name,
        issue_number: issue.number,
        labels: ['stale']
      });
    }
  }
});
```

### PR Auto-merge

```javascript
app.webhooks.on('check_suite.completed', async ({ octokit, payload }) => {
  if (payload.check_suite.conclusion !== 'success') return;
  
  // Find associated PRs
  const prs = await octokit.rest.pulls.list({
    owner: payload.repository.owner.login,
    repo: payload.repository.name,
    head: payload.check_suite.head_sha,
    state: 'open'
  });
  
  for (const pr of prs.data) {
    // Check if PR has auto-merge label
    const hasAutoMerge = pr.labels.some(l => l.name === 'auto-merge');
    
    if (hasAutoMerge) {
      // Check if approved
      const reviews = await octokit.rest.pulls.listReviews({
        owner: payload.repository.owner.login,
        repo: payload.repository.name,
        pull_number: pr.number
      });
      
      const approved = reviews.data.some(r => r.state === 'APPROVED');
      
      if (approved) {
        await octokit.rest.pulls.merge({
          owner: payload.repository.owner.login,
          repo: payload.repository.name,
          pull_number: pr.number,
          merge_method: 'squash'
        });
      }
    }
  }
});
```

## The Future: GitHub App Actions

Combine GitHub Apps with Actions:

```yaml
name: Use GitHub App
on: push

jobs:
  app-task:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/create-github-app-token@v1
        id: app-token
        with:
          app-id: ${{ secrets.APP_ID }}
          private-key: ${{ secrets.APP_PRIVATE_KEY }}
          
      - name: Use app token
        env:
          GITHUB_TOKEN: ${{ steps.app-token.outputs.token }}
        run: |
          # Now you have a GitHub App token
          # With exactly the permissions your app has
          gh api repos/${{ github.repository }}/issues
```

## Key Takeaways

1. **Start Simple** - Basic webhook handling first, add features gradually
2. **Minimum Permissions** - Only request what you need
3. **Token Lifecycle** - Installation tokens expire after 1 hour
4. **Rate Limits** - 5,000 requests/hour per installation
5. **Security First** - Always verify webhooks, never log secrets
6. **User Experience** - Clear setup instructions, helpful error messages
7. **Monitor Everything** - Log webhook events, API calls, errors

GitHub Apps are powerful. Use them wisely.
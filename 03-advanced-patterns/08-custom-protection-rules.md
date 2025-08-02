# Custom Protection Rules: Automated Deployment Gates

## The Core Truth
Manual approvals are good. Automated approvals based on real conditions are better. Custom protection rules let you build intelligent gates that check external systems, run security scans, verify metrics, and make deployment decisions automatically. This is deployment protection at scale.

## What Are Custom Protection Rules?

Built-in protection rules:
- ✓ Manual approvals
- ✓ Time delays  
- ✓ Branch restrictions

Custom protection rules:
- ✓ Check if Jira ticket is approved
- ✓ Verify security scan passed
- ✓ Ensure load balancer is healthy
- ✓ Validate compliance requirements
- ✓ Anything your GitHub App can check

## The Architecture

```
Deployment triggered
    ↓
GitHub sends webhook to your app
    ↓
Your app checks external systems
    ↓
Your app approves/rejects/reports status
    ↓
Deployment proceeds or stops
```

## Building Your First Custom Protection Rule

### Step 1: Create the GitHub App

> **Note**: For a complete guide on creating and configuring GitHub Apps, see [09-github-apps-complete-guide.md](./09-github-apps-complete-guide.md)

```yaml
# App configuration
name: Deployment Guardian
description: Custom deployment protection

# Permissions needed
Repository permissions:
  Actions: Read
  Deployments: Read and write

# Subscribe to events
Webhook events:
  - deployment_protection_rule
```

### Step 2: Implement the Webhook Handler

```javascript
// Simple Node.js webhook handler
const express = require('express');
const { App } = require('@octokit/app');
const { createNodeMiddleware } = require('@octokit/webhooks');

const app = new App({
  appId: process.env.APP_ID,
  privateKey: process.env.PRIVATE_KEY,
  webhooks: { secret: process.env.WEBHOOK_SECRET }
});

// Handle deployment protection rule webhook
app.webhooks.on('deployment_protection_rule', async ({ octokit, payload }) => {
  const { 
    deployment,
    environment,
    run_id,
    repository
  } = payload;
  
  console.log(`Protection rule triggered for ${environment}`);
  
  try {
    // Your custom logic here
    const approved = await checkDeploymentCriteria(deployment, environment);
    
    // Respond to GitHub
    await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
      owner: repository.owner.login,
      repo: repository.name,
      run_id: run_id,
      state: approved ? 'approved' : 'rejected',
      comment: approved 
        ? `✅ All checks passed for ${environment}`
        : `❌ Deployment criteria not met`
    });
  } catch (error) {
    // Report status without approving/rejecting
    await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
      owner: repository.owner.login,
      repo: repository.name,
      run_id: run_id,
      comment: `⚠️ Error checking deployment criteria: ${error.message}`
    });
  }
});

async function checkDeploymentCriteria(deployment, environment) {
  // Your custom checks
  const checks = await Promise.all([
    checkJiraTicket(deployment),
    checkSecurityScan(deployment),
    checkHealthMetrics(environment),
    checkComplianceRules(deployment)
  ]);
  
  return checks.every(check => check.passed);
}

const expressApp = express();
expressApp.use(createNodeMiddleware(app));
expressApp.listen(3000);
```

### Step 3: Enable in Your Repository

1. Install your GitHub App on the repository
2. Go to Settings → Environments → [Your Environment]
3. Under "Deployment protection rules", check your custom rule
4. Save changes

Now every deployment will trigger your custom checks!

## Real-World Protection Rules

### Security Scan Gate

```javascript
async function securityScanGate({ octokit, payload }) {
  const { deployment, repository, run_id } = payload;
  
  // Check latest security scan
  const scanResult = await fetch(`https://security-scanner.com/api/repos/${repository.full_name}/scan/latest`);
  const scan = await scanResult.json();
  
  // Post status update
  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: repository.owner.login,
    repo: repository.name,
    run_id,
    comment: `## Security Scan Results
    
| Check | Status |
|-------|--------|
| Critical Vulnerabilities | ${scan.critical === 0 ? '✅ None' : `❌ ${scan.critical} found`} |
| High Vulnerabilities | ${scan.high === 0 ? '✅ None' : `⚠️ ${scan.high} found`} |
| License Issues | ${scan.license_issues ? '❌ Found' : '✅ Clear'} |
| Last Scan | ${new Date(scan.timestamp).toLocaleString()} |`
  });
  
  // Approve only if no critical issues
  if (scan.critical === 0 && !scan.license_issues) {
    await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
      owner: repository.owner.login,
      repo: repository.name,
      run_id,
      state: 'approved',
      comment: '✅ Security scan passed - no critical issues found'
    });
  } else {
    await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
      owner: repository.owner.login,
      repo: repository.name,
      run_id,
      state: 'rejected',
      comment: '❌ Security scan failed - critical vulnerabilities or license issues detected'
    });
  }
}
```

### Jira Ticket Validation

```javascript
async function jiraTicketGate({ octokit, payload }) {
  const { deployment, repository, run_id } = payload;
  
  // Extract Jira ticket from commit or PR
  const ticketRegex = /([A-Z]+-\d+)/g;
  const tickets = deployment.description?.match(ticketRegex) || [];
  
  if (tickets.length === 0) {
    await reject(octokit, payload, 'No Jira ticket found in deployment');
    return;
  }
  
  // Check ticket status
  const jiraResponse = await fetch(`https://jira.company.com/rest/api/2/issue/${tickets[0]}`, {
    headers: {
      'Authorization': `Basic ${Buffer.from(`${JIRA_USER}:${JIRA_TOKEN}`).toString('base64')}`
    }
  });
  
  const ticket = await jiraResponse.json();
  const status = ticket.fields.status.name;
  const approvals = ticket.fields.customfield_10100; // Custom approval field
  
  // Create detailed status report
  const report = `## Jira Validation
  
**Ticket**: [${tickets[0]}](https://jira.company.com/browse/${tickets[0]})
**Summary**: ${ticket.fields.summary}
**Status**: ${status}
**Type**: ${ticket.fields.issuetype.name}
**Approvals**: ${approvals?.length || 0} of 2 required

### Approval Status
${approvals?.map(a => `- ${a.approver}: ${a.status}`).join('\n') || 'No approvals yet'}`;

  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: repository.owner.login,
    repo: repository.name,
    run_id,
    comment: report
  });
  
  // Check if ready for deployment
  if (status === 'Ready for Deploy' && approvals?.length >= 2) {
    await approve(octokit, payload, 'Jira ticket validated and approved');
  } else {
    await reject(octokit, payload, 'Jira ticket not ready for deployment');
  }
}
```

### Health Check Gate

```javascript
async function healthCheckGate({ octokit, payload }) {
  const { environment, repository, run_id } = payload;
  
  // Map environment to endpoints
  const endpoints = {
    'staging': 'https://staging.example.com/health',
    'production': 'https://api.example.com/health'
  };
  
  const endpoint = endpoints[environment];
  if (!endpoint) {
    await approve(octokit, payload, 'No health check configured for this environment');
    return;
  }
  
  // Perform health checks
  const checks = await Promise.all([
    checkEndpointHealth(endpoint),
    checkDatabaseHealth(environment),
    checkQueueHealth(environment),
    checkCacheHealth(environment)
  ]);
  
  // Generate report
  const report = `## Pre-Deployment Health Check
  
| Component | Status | Response Time | Details |
|-----------|--------|---------------|---------|
${checks.map(c => `| ${c.name} | ${c.healthy ? '✅' : '❌'} | ${c.responseTime}ms | ${c.details} |`).join('\n')}

**Overall Health**: ${checks.every(c => c.healthy) ? '✅ Healthy' : '❌ Unhealthy'}`;

  // Post status
  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: repository.owner.login,
    repo: repository.name,
    run_id,
    comment: report
  });
  
  // Make decision
  if (checks.every(c => c.healthy)) {
    await approve(octokit, payload, 'All systems healthy');
  } else {
    await reject(octokit, payload, 'System health check failed');
  }
}
```

### Compliance Gate

```javascript
async function complianceGate({ octokit, payload }) {
  const { deployment, environment, repository, run_id } = payload;
  
  // Run compliance checks
  const checks = {
    'SOC2': await checkSOC2Compliance(repository),
    'GDPR': await checkGDPRCompliance(repository),
    'PCI': environment === 'production' ? await checkPCICompliance(repository) : { passed: true },
    'Audit Log': await checkAuditLogCompliance(deployment),
    'Change Window': await checkChangeWindow(environment)
  };
  
  const allPassed = Object.values(checks).every(c => c.passed);
  
  // Generate compliance report
  const report = `## Compliance Check Results
  
${Object.entries(checks).map(([name, result]) => 
  `### ${name}
- Status: ${result.passed ? '✅ Compliant' : '❌ Non-compliant'}
- Details: ${result.details}
${result.remediations ? `- Required Actions: ${result.remediations}` : ''}`
).join('\n\n')}

**Deployment Decision**: ${allPassed ? '✅ Approved' : '❌ Blocked'}`;

  // Send decision
  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: repository.owner.login,
    repo: repository.name,
    run_id,
    state: allPassed ? 'approved' : 'rejected',
    comment: report
  });
}
```

## Advanced Patterns

### Multi-Stage Validation

```javascript
// Run checks in stages, report progress
async function multiStageValidation({ octokit, payload }) {
  const stages = [
    { name: 'Security Scan', fn: runSecurityScan },
    { name: 'Integration Tests', fn: runIntegrationTests },
    { name: 'Performance Tests', fn: runPerformanceTests },
    { name: 'Approval Check', fn: checkApprovals }
  ];
  
  for (const [index, stage] of stages.entries()) {
    // Update status
    await updateStatus(octokit, payload, 
      `Running ${stage.name} (${index + 1}/${stages.length})...`);
    
    const result = await stage.fn(payload);
    
    if (!result.passed) {
      await reject(octokit, payload, 
        `Failed at stage: ${stage.name}\nReason: ${result.reason}`);
      return;
    }
  }
  
  await approve(octokit, payload, 'All validation stages passed');
}
```

### Conditional Rules Based on Changes

```javascript
async function conditionalProtection({ octokit, payload }) {
  const { deployment, repository, run_id } = payload;
  
  // Get files changed in deployment
  const compareUrl = deployment.payload?.compare;
  const files = await getChangedFiles(octokit, repository, compareUrl);
  
  const checks = [];
  
  // Database changes require DBA approval
  if (files.some(f => f.includes('migrations/'))) {
    checks.push(checkDBAApproval(deployment));
  }
  
  // Security changes require security team approval
  if (files.some(f => f.includes('security/') || f.includes('auth/'))) {
    checks.push(checkSecurityTeamApproval(deployment));
  }
  
  // Infrastructure changes require additional validation
  if (files.some(f => f.includes('terraform/') || f.includes('.tf'))) {
    checks.push(validateTerraformPlan(deployment));
  }
  
  // Run applicable checks
  const results = await Promise.all(checks);
  const allPassed = results.every(r => r.passed);
  
  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: repository.owner.login,
    repo: repository.name,
    run_id,
    state: allPassed ? 'approved' : 'rejected',
    comment: generateConditionalReport(results)
  });
}
```

### Integration with External Systems

```javascript
// Integrate with ServiceNow, PagerDuty, etc.
async function changeManagementGate({ octokit, payload }) {
  const { deployment, environment, repository, run_id } = payload;
  
  // Check ServiceNow for approved change request
  const changeRequest = await serviceNow.getChangeRequest(deployment.id);
  
  if (!changeRequest) {
    // Create change request automatically
    const cr = await serviceNow.createChangeRequest({
      title: `Deploy ${repository.name} to ${environment}`,
      description: deployment.description,
      environment: environment,
      risk: calculateRisk(deployment),
      implementation_plan: deployment.payload?.implementation_plan
    });
    
    await updateStatus(octokit, payload, 
      `Change request created: ${cr.number}\nWaiting for approval...`);
    return; // Will check again on next webhook
  }
  
  // Check if approved
  if (changeRequest.state === 'Approved') {
    await approve(octokit, payload, 
      `Change request ${changeRequest.number} approved by ${changeRequest.approved_by}`);
  } else if (changeRequest.state === 'Rejected') {
    await reject(octokit, payload, 
      `Change request ${changeRequest.number} rejected: ${changeRequest.rejection_reason}`);
  } else {
    await updateStatus(octokit, payload, 
      `Change request ${changeRequest.number} is ${changeRequest.state}`);
  }
}
```

## Status Reporting

You can post up to 10 status updates without approving or rejecting:

```javascript
async function updateStatus(octokit, payload, message) {
  const { repository, run_id } = payload;
  
  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: repository.owner.login,
    repo: repository.name,
    run_id,
    comment: message // No state = just a status update
  });
}

// Use it for progress updates
await updateStatus(octokit, payload, '🔍 Running security scan...');
await runSecurityScan();
await updateStatus(octokit, payload, '✅ Security scan complete');

await updateStatus(octokit, payload, '🧪 Running integration tests...');
await runTests();
await updateStatus(octokit, payload, '✅ Integration tests passed');
```

## Best Practices

### 1. Fail Gracefully
```javascript
try {
  const result = await performCheck();
  await approve(octokit, payload, 'Check passed');
} catch (error) {
  // Don't reject on transient failures
  if (error.code === 'ECONNREFUSED') {
    await updateStatus(octokit, payload, 
      '⚠️ Unable to reach validation service. Retrying...');
    return; // GitHub will retry the webhook
  }
  
  await reject(octokit, payload, `Check failed: ${error.message}`);
}
```

### 2. Provide Clear Feedback
```javascript
// Bad
await reject(octokit, payload, 'Failed');

// Good
await reject(octokit, payload, `Deployment blocked:
- Security scan found 3 critical vulnerabilities
- Required approvals: 1 of 2 received
- Change window: Closed (opens at 9 AM PST)

To proceed:
1. Fix vulnerabilities in PR #123
2. Get approval from @security-team
3. Wait for change window or request exception`);
```

### 3. Handle Timeouts
Remember: Protection rules timeout after 30 days. For long-running processes:

```javascript
async function longRunningCheck({ octokit, payload }) {
  const { deployment } = payload;
  
  // Check if process already started
  const processId = await getProcessId(deployment.id);
  
  if (!processId) {
    // Start async process
    const id = await startLongProcess(deployment);
    await updateStatus(octokit, payload, 
      `Started validation process ${id}. This may take up to 24 hours.`);
    return;
  }
  
  // Check process status
  const status = await checkProcessStatus(processId);
  
  if (status.complete) {
    await (status.passed ? approve : reject)(octokit, payload, status.details);
  } else {
    await updateStatus(octokit, payload, 
      `Validation ${status.percentComplete}% complete. ETA: ${status.eta}`);
  }
}
```

### 4. Test Your Protection Rules
```javascript
// Create test endpoint
app.post('/test-webhook', async (req, res) => {
  const testPayload = {
    ...req.body,
    repository: { name: 'test-repo', owner: { login: 'test-owner' } },
    run_id: 12345,
    environment: 'test'
  };
  
  await app.webhooks.receive({
    name: 'deployment_protection_rule',
    payload: testPayload
  });
  
  res.json({ status: 'Test complete' });
});
```

## Deployment Protection at Scale

### Multiple Protection Rules
```javascript
// Orchestrate multiple checks efficiently
async function orchestratedProtection({ octokit, payload }) {
  const rules = [
    { name: 'Security', check: securityCheck, required: true },
    { name: 'Performance', check: performanceCheck, required: true },
    { name: 'Compliance', check: complianceCheck, required: true },
    { name: 'Business Hours', check: businessHoursCheck, required: false }
  ];
  
  // Run checks in parallel
  const results = await Promise.allSettled(
    rules.map(async rule => ({
      ...rule,
      result: await rule.check(payload)
    }))
  );
  
  // Aggregate results
  const report = results.map(r => {
    if (r.status === 'rejected') {
      return `❌ ${r.value.name}: Check failed - ${r.reason}`;
    }
    return r.value.result.passed 
      ? `✅ ${r.value.name}: ${r.value.result.message}`
      : `${r.value.required ? '❌' : '⚠️'} ${r.value.name}: ${r.value.result.message}`;
  }).join('\n');
  
  const requiredPassed = results
    .filter(r => r.status === 'fulfilled' && r.value.required)
    .every(r => r.value.result.passed);
  
  await octokit.request('POST /repos/{owner}/{repo}/actions/runs/{run_id}/deployment_protection_rule', {
    owner: payload.repository.owner.login,
    repo: payload.repository.name,
    run_id: payload.run_id,
    state: requiredPassed ? 'approved' : 'rejected',
    comment: `## Protection Rule Summary\n\n${report}`
  });
}
```

## The Power of Custom Protection

With custom protection rules, you can:
- Enforce compliance automatically
- Integrate with any external system
- Make intelligent deployment decisions
- Provide rich feedback to developers
- Scale protection across hundreds of repositories

No more manual checks. No more forgotten validations. Just intelligent, automated deployment protection.

Your deployments are now as smart as your code.
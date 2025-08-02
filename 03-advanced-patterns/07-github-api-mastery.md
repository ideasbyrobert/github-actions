# GitHub API Mastery: Automate Everything

## The Core Truth
GitHub Actions can read your code. But with the GitHub API, it can read and write everything else: issues, PRs, projects, releases, even other workflows. This is where automation becomes magic.

## The Three Ways to Use GitHub API

### 1. GitHub CLI (`gh`) - The Quick Way
```yaml
steps:
  - name: Create issue
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: |
      gh issue create \
        --title "Deployment completed" \
        --body "Version ${{ github.sha }} deployed successfully"
```

### 2. GitHub Script Action - The Powerful Way
```yaml
steps:
  - uses: actions/github-script@v7
    with:
      script: |
        await github.rest.issues.create({
          owner: context.repo.owner,
          repo: context.repo.repo,
          title: 'Deployment completed',
          body: `Version ${context.sha} deployed successfully`
        });
```

### 3. Direct API Calls - The Flexible Way
```yaml
steps:
  - name: Call API directly
    run: |
      curl -X POST \
        -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \
        -H "Accept: application/vnd.github.v3+json" \
        https://api.github.com/repos/${{ github.repository }}/issues \
        -d '{
          "title": "Deployment completed",
          "body": "Version ${{ github.sha }} deployed successfully"
        }'
```

## GitHub CLI: Power at Your Fingertips

### PR Automation
```yaml
name: PR Automation
on:
  pull_request:
    types: [opened]

jobs:
  setup-pr:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Auto-assign PR
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # Assign to author
          gh pr edit ${{ github.event.pull_request.number }} \
            --add-assignee ${{ github.event.pull_request.user.login }}
          
          # Add labels based on files changed
          if gh pr diff ${{ github.event.pull_request.number }} --name-only | grep -q "^docs/"; then
            gh pr edit ${{ github.event.pull_request.number }} --add-label "documentation"
          fi
          
          if gh pr diff ${{ github.event.pull_request.number }} --name-only | grep -q "^src/"; then
            gh pr edit ${{ github.event.pull_request.number }} --add-label "code"
          fi
          
          # Add reviewers based on CODEOWNERS
          REVIEWERS=$(gh pr view ${{ github.event.pull_request.number }} --json files \
            --jq '.files[].path' | xargs -I {} gh api /repos/:owner/:repo/codeowners/{} \
            --jq '.owners[]' | sort -u | grep -v ${{ github.event.pull_request.user.login }} | head -2)
          
          if [ -n "$REVIEWERS" ]; then
            gh pr edit ${{ github.event.pull_request.number }} \
              --add-reviewer $(echo $REVIEWERS | tr '\n' ',')
          fi
```

### Release Management
```yaml
- name: Create release with assets
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    # Create release
    gh release create v${{ env.VERSION }} \
      --title "Release ${{ env.VERSION }}" \
      --notes "$(cat CHANGELOG.md)" \
      --target ${{ github.sha }}
    
    # Upload assets
    gh release upload v${{ env.VERSION }} \
      dist/*.zip \
      dist/*.tar.gz \
      --clobber
```

### Workflow Management
```yaml
- name: Trigger other workflows
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    # List recent workflow runs
    gh run list --workflow=deploy.yml --json status,conclusion,databaseId
    
    # Cancel running workflows
    gh run list --workflow=test.yml --status=in_progress --json databaseId \
      --jq '.[].databaseId' | xargs -I {} gh run cancel {}
    
    # Re-run failed workflow
    FAILED_RUN=$(gh run list --workflow=build.yml --status=failure --limit=1 --json databaseId --jq '.[0].databaseId')
    if [ -n "$FAILED_RUN" ]; then
      gh run rerun $FAILED_RUN
    fi
    
    # Trigger workflow in another repo
    gh workflow run deploy.yml \
      --repo ${{ github.repository_owner }}/another-repo \
      --ref main \
      -f environment=production \
      -f version=${{ env.VERSION }}
```

## GitHub Script: JavaScript Power

### Complex PR Analysis
```yaml
- uses: actions/github-script@v7
  with:
    script: |
      // Get PR details
      const pr = context.payload.pull_request;
      
      // Analyze PR size and complexity
      const { data: files } = await github.rest.pulls.listFiles({
        owner: context.repo.owner,
        repo: context.repo.repo,
        pull_number: pr.number
      });
      
      const stats = {
        files: files.length,
        additions: files.reduce((sum, f) => sum + f.additions, 0),
        deletions: files.reduce((sum, f) => sum + f.deletions, 0),
        hasTests: files.some(f => f.filename.includes('test')),
        hasLargeFiles: files.some(f => f.changes > 500)
      };
      
      // Add labels based on analysis
      const labels = [];
      if (stats.additions + stats.deletions < 10) labels.push('size/xs');
      else if (stats.additions + stats.deletions < 50) labels.push('size/s');
      else if (stats.additions + stats.deletions < 200) labels.push('size/m');
      else if (stats.additions + stats.deletions < 500) labels.push('size/l');
      else labels.push('size/xl');
      
      if (!stats.hasTests && files.some(f => f.filename.endsWith('.js'))) {
        labels.push('needs-tests');
      }
      
      if (stats.hasLargeFiles) {
        labels.push('large-changes');
      }
      
      await github.rest.issues.addLabels({
        owner: context.repo.owner,
        repo: context.repo.repo,
        issue_number: pr.number,
        labels
      });
      
      // Comment with analysis
      const comment = `## PR Analysis
      - **Files changed**: ${stats.files}
      - **Lines added**: ${stats.additions}
      - **Lines deleted**: ${stats.deletions}
      - **Has tests**: ${stats.hasTests ? '✅' : '❌'}
      ${stats.hasLargeFiles ? '\n⚠️ Large files detected (>500 changes)' : ''}`;
      
      await github.rest.issues.createComment({
        owner: context.repo.owner,
        repo: context.repo.repo,
        issue_number: pr.number,
        body: comment
      });
```

### Project Board Automation
```yaml
- uses: actions/github-script@v7
  with:
    script: |
      // Move issue to project column based on labels
      const issue = context.payload.issue;
      
      // Get project
      const { data: projects } = await github.rest.projects.listForRepo({
        owner: context.repo.owner,
        repo: context.repo.repo
      });
      
      const project = projects.find(p => p.name === 'Development');
      if (!project) return;
      
      // Get columns
      const { data: columns } = await github.rest.projects.listColumns({
        project_id: project.id
      });
      
      // Determine target column
      let targetColumn;
      if (issue.labels.some(l => l.name === 'bug')) {
        targetColumn = columns.find(c => c.name === 'Bugs');
      } else if (issue.labels.some(l => l.name === 'enhancement')) {
        targetColumn = columns.find(c => c.name === 'Enhancements');
      } else {
        targetColumn = columns.find(c => c.name === 'Backlog');
      }
      
      if (targetColumn) {
        // Create or move card
        await github.rest.projects.createCard({
          column_id: targetColumn.id,
          content_id: issue.id,
          content_type: 'Issue'
        });
      }
```

### Cross-Repository Operations
```yaml
- uses: actions/github-script@v7
  with:
    github-token: ${{ secrets.ORG_ADMIN_TOKEN }}
    script: |
      // Update multiple repositories
      const repos = ['frontend', 'backend', 'docs'];
      const version = '${{ env.VERSION }}';
      
      for (const repo of repos) {
        // Update package.json version
        const { data: file } = await github.rest.repos.getContent({
          owner: context.repo.owner,
          repo,
          path: 'package.json'
        });
        
        const content = Buffer.from(file.content, 'base64').toString();
        const pkg = JSON.parse(content);
        pkg.version = version;
        
        await github.rest.repos.createOrUpdateFileContents({
          owner: context.repo.owner,
          repo,
          path: 'package.json',
          message: `chore: bump version to ${version}`,
          content: Buffer.from(JSON.stringify(pkg, null, 2)).toString('base64'),
          sha: file.sha
        });
        
        // Create matching tag
        const { data: commit } = await github.rest.repos.getCommit({
          owner: context.repo.owner,
          repo,
          ref: 'main'
        });
        
        await github.rest.git.createRef({
          owner: context.repo.owner,
          repo,
          ref: `refs/tags/v${version}`,
          sha: commit.sha
        });
      }
```

## Direct API Integration

### GraphQL Queries
```yaml
- name: Complex GraphQL query
  run: |
    QUERY='
    query($owner: String!, $repo: String!) {
      repository(owner: $owner, name: $repo) {
        pullRequests(first: 10, states: OPEN) {
          nodes {
            number
            title
            author { login }
            reviews(first: 10) {
              nodes {
                state
                author { login }
              }
            }
          }
        }
      }
    }'
    
    RESPONSE=$(curl -X POST \
      -H "Authorization: bearer ${{ secrets.GITHUB_TOKEN }}" \
      -H "Content-Type: application/json" \
      https://api.github.com/graphql \
      -d "{
        \"query\": \"$QUERY\",
        \"variables\": {
          \"owner\": \"${{ github.repository_owner }}\",
          \"repo\": \"${{ github.event.repository.name }}\"
        }
      }")
    
    # Process response
    echo "$RESPONSE" | jq '.data.repository.pullRequests.nodes[] | 
      select(.reviews.nodes | map(.state) | contains(["APPROVED"]) | not) |
      "PR #\(.number): \(.title) needs review"'
```

### Webhook Creation
```yaml
- name: Create webhook for external service
  run: |
    curl -X POST \
      -H "Authorization: token ${{ secrets.ADMIN_TOKEN }}" \
      -H "Accept: application/vnd.github.v3+json" \
      https://api.github.com/repos/${{ github.repository }}/hooks \
      -d '{
        "name": "web",
        "active": true,
        "events": ["push", "pull_request"],
        "config": {
          "url": "https://my-service.com/webhook",
          "content_type": "json",
          "secret": "${{ secrets.WEBHOOK_SECRET }}"
        }
      }'
```

## Advanced Patterns

### PR Dependency Management
```yaml
- uses: actions/github-script@v7
  with:
    script: |
      // Check if PR depends on other PRs
      const prBody = context.payload.pull_request.body || '';
      const dependsOnRegex = /depends on #(\d+)/gi;
      const dependencies = [...prBody.matchAll(dependsOnRegex)].map(m => parseInt(m[1]));
      
      if (dependencies.length > 0) {
        let allMerged = true;
        let status = '## Dependency Status\n\n';
        
        for (const prNumber of dependencies) {
          const { data: pr } = await github.rest.pulls.get({
            owner: context.repo.owner,
            repo: context.repo.repo,
            pull_number: prNumber
          });
          
          if (pr.merged) {
            status += `- ✅ #${prNumber}: ${pr.title}\n`;
          } else {
            status += `- ❌ #${prNumber}: ${pr.title} (${pr.state})\n`;
            allMerged = false;
          }
        }
        
        // Update PR comment
        const comments = await github.rest.issues.listComments({
          owner: context.repo.owner,
          repo: context.repo.repo,
          issue_number: context.payload.pull_request.number
        });
        
        const botComment = comments.data.find(c => 
          c.user.type === 'Bot' && c.body.includes('Dependency Status')
        );
        
        if (botComment) {
          await github.rest.issues.updateComment({
            owner: context.repo.owner,
            repo: context.repo.repo,
            comment_id: botComment.id,
            body: status
          });
        } else {
          await github.rest.issues.createComment({
            owner: context.repo.owner,
            repo: context.repo.repo,
            issue_number: context.payload.pull_request.number,
            body: status
          });
        }
        
        // Add/remove label
        if (!allMerged) {
          await github.rest.issues.addLabels({
            owner: context.repo.owner,
            repo: context.repo.repo,
            issue_number: context.payload.pull_request.number,
            labels: ['blocked']
          });
        }
      }
```

### Automated Issue Triage
```yaml
- uses: actions/github-script@v7
  with:
    script: |
      const issue = context.payload.issue;
      const body = issue.body || '';
      const title = issue.title || '';
      
      // Auto-labeling based on content
      const labelRules = [
        { regex: /\bbug\b/i, label: 'bug' },
        { regex: /\bfeature\b/i, label: 'enhancement' },
        { regex: /\bdocs?\b/i, label: 'documentation' },
        { regex: /\bperformance\b/i, label: 'performance' },
        { regex: /\bsecurity\b/i, label: 'security' }
      ];
      
      const labels = [];
      const text = `${title} ${body}`;
      
      for (const rule of labelRules) {
        if (rule.regex.test(text)) {
          labels.push(rule.label);
        }
      }
      
      // Assign based on component
      const componentMap = {
        'auth': '@security-team',
        'api': '@backend-team',
        'ui': '@frontend-team',
        'database': '@data-team'
      };
      
      let assignee = null;
      for (const [component, team] of Object.entries(componentMap)) {
        if (text.toLowerCase().includes(component)) {
          assignee = team;
          break;
        }
      }
      
      // Apply changes
      if (labels.length > 0) {
        await github.rest.issues.addLabels({
          owner: context.repo.owner,
          repo: context.repo.repo,
          issue_number: issue.number,
          labels
        });
      }
      
      if (assignee) {
        await github.rest.issues.createComment({
          owner: context.repo.owner,
          repo: context.repo.repo,
          issue_number: issue.number,
          body: `Automatically assigning to ${assignee} based on component detection.`
        });
      }
```

## Performance and Rate Limits

### Batch Operations
```yaml
- uses: actions/github-script@v7
  with:
    script: |
      // Batch API calls to avoid rate limits
      const issues = await github.paginate(github.rest.issues.listForRepo, {
        owner: context.repo.owner,
        repo: context.repo.repo,
        state: 'open',
        per_page: 100
      });
      
      // Process in batches
      const batchSize = 10;
      for (let i = 0; i < issues.length; i += batchSize) {
        const batch = issues.slice(i, i + batchSize);
        
        await Promise.all(batch.map(async (issue) => {
          // Process each issue
          if (!issue.assignee && issue.labels.some(l => l.name === 'bug')) {
            await github.rest.issues.update({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: issue.number,
              assignees: ['oncall-engineer']
            });
          }
        }));
        
        // Respect rate limits
        await new Promise(resolve => setTimeout(resolve, 1000));
      }
```

### Rate Limit Handling
```yaml
- name: Check rate limits
  run: |
    RATE_LIMIT=$(curl -s \
      -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \
      https://api.github.com/rate_limit)
    
    REMAINING=$(echo $RATE_LIMIT | jq '.rate.remaining')
    RESET=$(echo $RATE_LIMIT | jq '.rate.reset')
    
    if [ $REMAINING -lt 100 ]; then
      echo "::warning::Low API rate limit: $REMAINING remaining"
      WAIT_TIME=$((RESET - $(date +%s)))
      if [ $WAIT_TIME -gt 0 ]; then
        echo "::notice::Waiting $WAIT_TIME seconds for rate limit reset"
        sleep $WAIT_TIME
      fi
    fi
```

## The Golden Rules

1. **Use `gh` for simple operations** - It's fast and readable
2. **Use github-script for complex logic** - Full JavaScript power
3. **Use direct API for special cases** - Maximum flexibility
4. **Always handle rate limits** - Your workflows will thank you
5. **Cache API responses** - Don't fetch the same data twice
6. **Use GraphQL for complex queries** - One request instead of many
7. **Batch operations** - Faster and more efficient

The GitHub API turns your workflows from simple scripts into intelligent automation. Master it, and nothing is impossible.
# Action Release and Maintenance: The Complete Lifecycle

## The Core Truth
Publishing an action is the beginning, not the end. Users depend on your action. Break their workflows, lose their trust. Master versioning, releases, and maintenance to build actions that last.

## The Action Lifecycle

```
1. Development → 2. Initial Release → 3. Active Maintenance → 4. Maturity → 5. Deprecation
```

Each phase has different challenges. Plan for all of them.

## Versioning Strategy: The Foundation

### Semantic Versioning for Actions

Actions follow semantic versioning with a twist:

```
v1.2.3
│ │ └── Patch: Bug fixes, security patches (always safe)
│ └──── Minor: New features, backward compatible (usually safe)
└────── Major: Breaking changes (requires user action)
```

### The Three-Tag Strategy

```bash
# After releasing v1.2.3
git tag v1.2.3                    # Specific version
git tag -fa v1.2 -m "Update v1.2" # Minor version pointer
git tag -fa v1 -m "Update v1"     # Major version pointer

git push origin v1.2.3
git push origin v1.2 --force
git push origin v1 --force
```

Users can choose their stability level:
- `@v1` - Get all compatible updates automatically
- `@v1.2` - Get patches only
- `@v1.2.3` - Never change (most stable)

### When to Bump Versions

**Patch Version (v1.0.0 → v1.0.1)**:
- Bug fixes
- Security patches
- Documentation updates
- Performance improvements (no API changes)

**Minor Version (v1.0.0 → v1.1.0)**:
- New optional inputs
- New outputs (existing outputs unchanged)
- New features (backward compatible)
- Dependency updates (non-breaking)

**Major Version (v1.0.0 → v2.0.0)**:
- Removed/renamed inputs
- Changed input behavior
- Modified output format
- Breaking dependency updates
- Node version requirements change

## Release Workflow: Automated Excellence

### The Complete Release Pipeline

```yaml
name: Release Action
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to release (leave empty for auto)'
        required: false

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Need full history for versioning
          
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          
      - name: Install dependencies
        run: npm ci
        
      - name: Run tests
        run: npm test
        
      - name: Build action
        run: npm run build
        
      - name: Calculate version
        id: version
        run: |
          if [[ -n "${{ inputs.version }}" ]]; then
            VERSION="${{ inputs.version }}"
          else
            # Auto-calculate from conventional commits
            VERSION=$(npx semantic-release --dry-run | grep 'next release version' | sed 's/.*version is //')
            
            if [[ -z "$VERSION" ]]; then
              echo "No release needed"
              exit 0
            fi
          fi
          
          echo "version=$VERSION" >> $GITHUB_OUTPUT
          echo "version_tag=v$VERSION" >> $GITHUB_OUTPUT
          
      - name: Update version in files
        if: steps.version.outputs.version
        run: |
          # Update package.json
          npm version ${{ steps.version.outputs.version }} --no-git-tag-version
          
          # Update action.yml if it has version info
          if grep -q "version:" action.yml; then
            sed -i "s/version: .*/version: '${{ steps.version.outputs.version }}'/" action.yml
          fi
          
      - name: Bundle action
        run: |
          # Bundle with dependencies
          npm run package
          
          # Commit dist changes
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -m "chore: release ${{ steps.version.outputs.version_tag }} [skip ci]"
          
      - name: Create release
        if: steps.version.outputs.version
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # Generate changelog
          CHANGELOG=$(git log $(git describe --tags --abbrev=0)..HEAD --pretty=format:"- %s" | grep -v "skip ci")
          
          # Create release
          gh release create ${{ steps.version.outputs.version_tag }} \
            --title "Release ${{ steps.version.outputs.version_tag }}" \
            --notes "$CHANGELOG" \
            --target main
            
      - name: Update major/minor tags
        if: steps.version.outputs.version
        run: |
          VERSION=${{ steps.version.outputs.version }}
          MAJOR=$(echo $VERSION | cut -d. -f1)
          MINOR=$(echo $VERSION | cut -d. -f1,2)
          
          # Update major version tag
          git tag -fa "v$MAJOR" -m "Update major version tag"
          git push origin "v$MAJOR" --force
          
          # Update minor version tag
          git tag -fa "v$MINOR" -m "Update minor version tag"
          git push origin "v$MINOR" --force
          
      - name: Publish to Marketplace
        if: steps.version.outputs.version && !contains(steps.version.outputs.version, '-')
        run: |
          # Marketplace publishes automatically when you create a release
          # But verify the action.yml is valid
          echo "Action published to GitHub Marketplace"
```

### Pre-release Management

```yaml
- name: Handle pre-release
  if: contains(steps.version.outputs.version, '-')
  run: |
    gh release create ${{ steps.version.outputs.version_tag }} \
      --title "Pre-release ${{ steps.version.outputs.version_tag }}" \
      --notes "$CHANGELOG" \
      --target main \
      --prerelease
      
    # Don't update major/minor tags for pre-releases
    echo "Pre-release created, skipping tag updates"
```

## Marketplace Publishing: Stand Out

### Action Metadata Excellence

```yaml
# action.yml
name: 'My Awesome Action'
description: 'Clear, concise description that explains the value'
author: 'YourName'
branding:
  icon: 'check-circle'  # Choose wisely - this is your visual identity
  color: 'green'        # Match your brand

inputs:
  token:
    description: 'GitHub token for API access'
    required: false
    default: ${{ github.token }}
  
  config-file:
    description: 'Path to configuration file'
    required: false
    default: '.github/my-action.yml'

outputs:
  result:
    description: 'The result of the action'
  
  report-url:
    description: 'URL to detailed report'

runs:
  using: 'node20'
  main: 'dist/index.js'
```

### README for Marketplace Success

```markdown
# Action Name

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Action%20Name-blue?logo=github)](https://github.com/marketplace/actions/action-name)
[![Test](https://github.com/owner/action/workflows/test.yml/badge.svg)](https://github.com/owner/action/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/owner/action)](https://github.com/owner/action/releases)

One-line pitch that explains why someone needs this action.

## Features

- ✅ **Feature 1**: Brief explanation
- ✅ **Feature 2**: Brief explanation  
- ✅ **Feature 3**: Brief explanation

## Quick Start

\```yaml
- uses: owner/action@v1
  with:
    # Only required inputs shown
    required-input: value
\```

## Examples

### Basic Usage

\```yaml
name: My Workflow
on: push

jobs:
  action-job:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: owner/action@v1
        with:
          config-file: .github/config.yml
\```

### Advanced Usage

\```yaml
- uses: owner/action@v1
  with:
    all-inputs: shown
    with-explanations: true
  env:
    CUSTOM_ENV: value
\```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `input-name` | What it does | Yes/No | `default` |

## Outputs

| Name | Description | Example |
|------|-------------|---------|
| `output-name` | What it contains | `example-value` |

## Requirements

- GitHub Actions runner (Ubuntu, macOS, or Windows)
- Any specific requirements

## License

MIT
```

### Marketplace Categories

Choose the right category:
- **Continuous integration** - Testing, building
- **Code quality** - Linting, formatting, analysis
- **Dependency management** - Updates, security
- **Deployment** - Deploy to platforms
- **Security** - Vulnerability scanning
- **Utilities** - General purpose tools
- **Publishing** - Package publishing
- **Monitoring** - Observability, alerts

## Maintenance: The Long Game

### Version Support Matrix

```markdown
# Support Policy

| Version | Support Level | End of Support |
|---------|---------------|----------------|
| v3.x    | Active        | Current        |
| v2.x    | Maintenance   | 2024-12-31     |
| v1.x    | Security Only | 2024-06-30     |
| v0.x    | Deprecated    | 2023-12-31     |

**Active**: New features, bug fixes, security patches
**Maintenance**: Bug fixes and security patches only
**Security Only**: Critical security patches only
**Deprecated**: No updates, migrate ASAP
```

### Deprecation Process

```yaml
# 1. Announce deprecation (3-6 months ahead)
- name: Deprecation Warning
  run: |
    echo "::warning::Action v1 will be deprecated on 2024-06-30. Please upgrade to v2."
    echo "::warning::Migration guide: https://github.com/owner/action/blob/main/MIGRATION.md"

# 2. Add runtime warnings
if (version.major === 1) {
  core.warning('This version is deprecated. Please upgrade to v2.');
  core.warning('See migration guide: https://...');
}

# 3. Update README with deprecation notice
> ⚠️ **DEPRECATION NOTICE**: Version 1.x is deprecated and will stop receiving updates on June 30, 2024.
> Please upgrade to v2.x. See [Migration Guide](MIGRATION.md).

# 4. Final deprecation
- Create final release with clear deprecation
- Archive old version branches
- Update marketplace listing
```

### Migration Guides

```markdown
# Migrating from v1 to v2

## Breaking Changes

### Renamed Inputs
- `api-token` → `github-token` (for consistency)
- `config` → `config-file` (clarity)

### Changed Behavior
- Default branch detection now uses `github.event.repository.default_branch`
- Error handling is now stricter (exits with error code)

## Migration Steps

1. Update your workflow files:
   \```diff
   - uses: owner/action@v1
     with:
   -   api-token: ${{ secrets.GITHUB_TOKEN }}
   -   config: .github/config.yml
   +   github-token: ${{ secrets.GITHUB_TOKEN }}
   +   config-file: .github/config.yml
   \```

2. Test in a separate branch
3. Monitor for warnings
4. Deploy to production

## Automated Migration

Run this script to update all workflows:
\```bash
./scripts/migrate-v1-to-v2.sh
\```
```

## Handling User Issues

### Issue Templates

```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: Bug Report
description: Report a bug in the action
labels: ["bug", "needs-triage"]
body:
  - type: input
    attributes:
      label: Action Version
      description: What version are you using?
      placeholder: v1.2.3
    validations:
      required: true
      
  - type: textarea
    attributes:
      label: Workflow File
      description: Paste the relevant part of your workflow
      render: yaml
    validations:
      required: true
      
  - type: textarea
    attributes:
      label: Expected Behavior
      description: What should happen?
    validations:
      required: true
      
  - type: textarea
    attributes:
      label: Actual Behavior
      description: What actually happened?
    validations:
      required: true
```

### Support Channels

```markdown
# Getting Help

## 🐛 Found a Bug?
- Search [existing issues](https://github.com/owner/action/issues)
- Create a [bug report](https://github.com/owner/action/issues/new?template=bug_report.yml)
- Include workflow file and error messages

## 💡 Feature Request?
- Check [discussions](https://github.com/owner/action/discussions) first
- Create a [feature request](https://github.com/owner/action/issues/new?template=feature_request.yml)
- Explain use case and value

## 💬 Questions?
- Start a [discussion](https://github.com/owner/action/discussions/new)
- Check [FAQ](FAQ.md)
- Review [examples](examples/)

## 🚀 Priority Support
- Available for sponsors
- Direct email support
- Priority bug fixes
```

## Security Maintenance

### Security Policy

```markdown
# Security Policy

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 3.x     | ✅ Yes            |
| 2.x     | ✅ Yes            |
| 1.x     | ⚠️ Security only  |
| < 1.0   | ❌ No             |

## Reporting a Vulnerability

**DO NOT** create a public issue.

Instead:
1. Email: security@example.com
2. Use [GitHub Security Advisories](https://github.com/owner/action/security/advisories/new)
3. Include:
   - Description of vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

## Response Time

- **Critical**: Within 24 hours
- **High**: Within 3 days
- **Medium**: Within 7 days
- **Low**: Within 14 days

## Disclosure Policy

1. Report received and acknowledged
2. Vulnerability confirmed and fixed
3. Release prepared with fix
4. Security advisory published
5. Public disclosure (after users have time to update)
```

### Dependency Management

```yaml
name: Dependency Updates
on:
  schedule:
    - cron: '0 0 * * 1'  # Weekly
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Update dependencies
        run: |
          npm update
          npm audit fix
          
      - name: Check for changes
        id: changes
        run: |
          if [[ -n $(git status --porcelain) ]]; then
            echo "has_changes=true" >> $GITHUB_OUTPUT
          fi
          
      - name: Create PR
        if: steps.changes.outputs.has_changes
        uses: peter-evans/create-pull-request@v5
        with:
          title: 'chore: update dependencies'
          body: |
            ## Dependency Updates
            
            This PR updates dependencies to their latest versions.
            
            ### Security Fixes
            Run `npm audit` to see security fixes included.
            
            ### Testing
            - [ ] All tests pass
            - [ ] Manual testing completed
          branch: deps/update-${{ github.run_number }}
          commit-message: 'chore: update dependencies'
```

## Monitoring and Analytics

### Usage Tracking

```javascript
// Track usage (respect privacy)
async function trackUsage(context) {
  // Only track if user opts in
  if (core.getInput('telemetry') !== 'true') {
    return;
  }
  
  // Anonymous tracking
  const payload = {
    action: 'owner/action',
    version: process.env.ACTION_VERSION,
    runner_os: process.env.RUNNER_OS,
    event_name: context.eventName,
    // No repository or user information
  };
  
  // Send to analytics
  await fetch('https://analytics.example.com/track', {
    method: 'POST',
    body: JSON.stringify(payload)
  }).catch(() => {
    // Ignore errors - don't break action
  });
}
```

### Success Metrics

Track what matters:
- Weekly downloads
- Unique repositories using action
- Issue resolution time
- Version adoption rates
- User satisfaction (stars, feedback)

## Best Practices Checklist

### Before Every Release

- [ ] All tests pass
- [ ] Dependencies updated
- [ ] Security audit clean
- [ ] Documentation updated
- [ ] Examples tested
- [ ] Migration guide (if breaking)
- [ ] Changelog updated
- [ ] Version bumped correctly

### Monthly Maintenance

- [ ] Review and triage issues
- [ ] Update dependencies
- [ ] Check security advisories
- [ ] Review action performance
- [ ] Update documentation
- [ ] Engage with community

### Quarterly Planning

- [ ] Review support matrix
- [ ] Plan deprecations
- [ ] Assess new features
- [ ] Update roadmap
- [ ] Review analytics
- [ ] Plan major versions

## The Golden Rules

1. **Never break users** - Deprecate gracefully
2. **Communicate changes** - Early and often
3. **Support transitions** - Provide migration tools
4. **Fix security fast** - Within 24-48 hours
5. **Document everything** - Examples beat explanations
6. **Engage community** - They're your best testers
7. **Automate releases** - Consistency matters

Building an action is easy. Maintaining it is hard. Do it right, and users will trust you with their workflows for years.
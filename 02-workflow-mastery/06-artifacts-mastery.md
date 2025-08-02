# Artifacts Mastery: Share Data Between Everything

## The Core Truth
Workflows are isolated. Jobs are isolated. But artifacts break down these walls. Build once, test everywhere. Generate here, deploy there. Artifacts are your data bridges.

## Artifact Basics: Upload and Download

### Simple Upload
```yaml
steps:
  - name: Build application
    run: npm run build
    
  - name: Upload build artifacts
    uses: actions/upload-artifact@v4
    with:
      name: build-output
      path: dist/
```

### Simple Download
```yaml
steps:
  - name: Download build artifacts
    uses: actions/download-artifact@v4
    with:
      name: build-output
      path: dist/
```

That's the basics. Now let's master it.

## Advanced Upload Patterns

### Multi-Path Upload
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: test-results
    path: |
      test-results/
      coverage/
      logs/**/*.log
      !logs/**/debug.log  # Exclude debug logs
    retention-days: 30
```

### Conditional Upload
```yaml
- name: Upload failure artifacts
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: failure-logs-${{ github.run_id }}
    path: |
      logs/
      screenshots/
      core-dumps/
    retention-days: 7
```

### Dynamic Artifact Names
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: build-${{ matrix.os }}-${{ matrix.node }}-${{ github.sha }}
    path: dist/
    compression-level: 9  # Maximum compression
```

## Cross-Job Artifact Sharing

### Build Once, Test Everywhere
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      
      - uses: actions/upload-artifact@v4
        with:
          name: app-build
          path: |
            dist/
            package.json
            package-lock.json
          
  test-unit:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app-build
          
      - run: npm test:unit
      
  test-integration:
    needs: build
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app-build
          
      - run: npm test:integration
```

### Artifact Aggregation
```yaml
jobs:
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    runs-on: ubuntu-latest
    steps:
      - run: npm test -- --shard=${{ matrix.shard }}/4
      
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-${{ matrix.shard }}
          path: coverage/
          
  coverage-report:
    needs: test
    runs-on: ubuntu-latest
    steps:
      # Download all coverage artifacts
      - uses: actions/download-artifact@v4
        with:
          pattern: coverage-*
          path: coverage-parts/
          
      - name: Merge coverage
        run: |
          npm install -g nyc
          nyc merge coverage-parts coverage-merged/coverage.json
          nyc report --reporter=html --reporter=text
          
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
```

## Cross-Workflow Artifact Sharing

### Using workflow_run
```yaml
# Workflow 1: build.yml
name: Build
on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build-${{ github.sha }}
          path: dist/

# Workflow 2: deploy.yml
name: Deploy
on:
  workflow_run:
    workflows: [Build]
    types: [completed]

jobs:
  deploy:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Download artifact from build workflow
        uses: actions/github-script@v7
        with:
          script: |
            const artifacts = await github.rest.actions.listWorkflowRunArtifacts({
              owner: context.repo.owner,
              repo: context.repo.repo,
              run_id: context.payload.workflow_run.id
            });
            
            const buildArtifact = artifacts.data.artifacts.find(
              a => a.name.startsWith('build-')
            );
            
            const download = await github.rest.actions.downloadArtifact({
              owner: context.repo.owner,
              repo: context.repo.repo,
              artifact_id: buildArtifact.id,
              archive_format: 'zip'
            });
            
            require('fs').writeFileSync('build.zip', Buffer.from(download.data));
            
      - run: |
          unzip build.zip
          ./deploy.sh dist/
```

### Cross-Repository Artifacts
```yaml
- name: Download artifact from another repo
  uses: actions/github-script@v7
  with:
    github-token: ${{ secrets.CROSS_REPO_TOKEN }}
    script: |
      // Find the latest successful run
      const runs = await github.rest.actions.listWorkflowRuns({
        owner: 'my-org',
        repo: 'shared-components',
        workflow_id: 'build.yml',
        status: 'success',
        per_page: 1
      });
      
      const latestRun = runs.data.workflow_runs[0];
      
      // Get artifacts from that run
      const artifacts = await github.rest.actions.listWorkflowRunArtifacts({
        owner: 'my-org',
        repo: 'shared-components',
        run_id: latestRun.id
      });
      
      // Download the one we need
      const artifact = artifacts.data.artifacts.find(a => a.name === 'components');
      const download = await github.rest.actions.downloadArtifact({
        owner: 'my-org',
        repo: 'shared-components',
        artifact_id: artifact.id,
        archive_format: 'zip'
      });
      
      require('fs').writeFileSync('components.zip', Buffer.from(download.data));
```

## Artifact Lifecycle Management

### Retention Strategies
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: logs-${{ github.run_number }}
    path: logs/
    retention-days: ${{ github.ref == 'refs/heads/main' && 90 || 7 }}
    # Main branch: 90 days
    # Other branches: 7 days
```

### Cleanup Old Artifacts
```yaml
name: Cleanup Artifacts
on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v7
        with:
          script: |
            const cutoffDate = new Date();
            cutoffDate.setDate(cutoffDate.getDate() - 30);
            
            // List all artifacts
            const artifacts = await github.paginate(
              github.rest.actions.listArtifactsForRepo,
              {
                owner: context.repo.owner,
                repo: context.repo.repo,
                per_page: 100
              }
            );
            
            // Delete old ones
            const oldArtifacts = artifacts.filter(
              a => new Date(a.created_at) < cutoffDate
            );
            
            console.log(`Found ${oldArtifacts.length} artifacts to delete`);
            
            for (const artifact of oldArtifacts) {
              await github.rest.actions.deleteArtifact({
                owner: context.repo.owner,
                repo: context.repo.repo,
                artifact_id: artifact.id
              });
              console.log(`Deleted ${artifact.name}`);
            }
```

## Large Artifact Handling

### Chunked Upload for Large Files
```yaml
- name: Create large artifact
  run: |
    # Create 5GB file
    dd if=/dev/zero of=large-file.bin bs=1G count=5
    
    # Split into chunks
    split -b 1G large-file.bin chunk-
    
- name: Upload chunks
  run: |
    for chunk in chunk-*; do
      echo "Uploading $chunk"
      # Use actions/upload-artifact@v4 for each chunk
    done
```

### Compressed Artifacts
```yaml
- name: Compress before upload
  run: |
    tar -czf build.tar.gz dist/
    # Or use 7z for better compression
    7z a -mx=9 build.7z dist/
    
- uses: actions/upload-artifact@v4
  with:
    name: build-compressed
    path: build.tar.gz
    compression-level: 0  # Already compressed
```

## Advanced Patterns

### Test Report Aggregation
```yaml
jobs:
  test:
    strategy:
      matrix:
        suite: [unit, integration, e2e]
    steps:
      - run: npm run test:${{ matrix.suite }} -- --reporter=json
      
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results-${{ matrix.suite }}
          path: |
            test-results/*.json
            test-results/*.xml
            coverage/
            
  report:
    needs: test
    if: always()
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          pattern: test-results-*
          path: all-results/
          
      - name: Generate unified report
        run: |
          # Merge all test results
          node scripts/merge-test-results.js all-results/ > unified-report.json
          
          # Generate HTML report
          node scripts/generate-report.js unified-report.json > report.html
          
      - uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: |
            report.html
            unified-report.json
```

### Build Matrix Artifacts
```yaml
jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        arch: [x64, arm64]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Build
        run: |
          npm run build -- --target=${{ matrix.os }}-${{ matrix.arch }}
          
      - uses: actions/upload-artifact@v4
        with:
          name: build-${{ matrix.os }}-${{ matrix.arch }}
          path: dist/
          
  release:
    needs: build
    runs-on: ubuntu-latest
    steps:
      # Download all builds
      - uses: actions/download-artifact@v4
        with:
          pattern: build-*
          path: builds/
          
      - name: Create release package
        run: |
          cd builds
          for dir in */; do
            zip -r "${dir%/}.zip" "$dir"
          done
          
      - uses: actions/upload-artifact@v4
        with:
          name: release-packages
          path: builds/*.zip
```

### Artifact-Based Deployment
```yaml
jobs:
  build:
    outputs:
      version: ${{ steps.version.outputs.version }}
    steps:
      - id: version
        run: echo "version=$(date +%Y%m%d-%H%M%S)" >> $GITHUB_OUTPUT
        
      - uses: actions/upload-artifact@v4
        with:
          name: deploy-${{ steps.version.outputs.version }}
          path: |
            dist/
            deploy-scripts/
            config/
            
  deploy-staging:
    needs: build
    environment: staging
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: deploy-${{ needs.build.outputs.version }}
          
      - run: ./deploy-scripts/deploy.sh staging
      
  deploy-production:
    needs: [build, deploy-staging]
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: deploy-${{ needs.build.outputs.version }}
          
      - run: ./deploy-scripts/deploy.sh production
```

## Performance Optimization

### Selective Downloads
```yaml
# Download only what you need
- uses: actions/download-artifact@v4
  with:
    name: build-output
    path: dist/
    # Don't download into nested directory
    
# Download specific files from artifact
- name: Extract specific files
  run: |
    # Download as zip
    gh run download ${{ github.run_id }} -n build-output
    
    # Extract only needed files
    unzip -j build-output.zip "dist/app.js" "dist/app.css" -d public/
```

### Artifact Caching Strategy
```yaml
- name: Check if artifact exists
  id: check
  uses: actions/github-script@v7
  with:
    script: |
      try {
        const artifacts = await github.rest.actions.listWorkflowRunArtifacts({
          owner: context.repo.owner,
          repo: context.repo.repo,
          run_id: context.runId
        });
        
        const exists = artifacts.data.artifacts.some(
          a => a.name === 'build-cache'
        );
        
        return exists;
      } catch {
        return false;
      }
      
- name: Use cached build
  if: steps.check.outputs.result == 'true'
  uses: actions/download-artifact@v4
  with:
    name: build-cache
    
- name: Fresh build
  if: steps.check.outputs.result != 'true'
  run: npm run build
```

## Best Practices

### 1. Name Artifacts Clearly
```yaml
# Bad
name: artifact

# Good
name: test-results-${{ matrix.os }}-${{ github.sha }}
```

### 2. Set Appropriate Retention
```yaml
# Logs: Short retention
retention-days: 3

# Releases: Long retention
retention-days: 90

# PR artifacts: Medium retention
retention-days: 14
```

### 3. Compress Wisely
```yaml
# Already compressed files (images, zips)
compression-level: 0

# Text files, logs
compression-level: 9
```

### 4. Clean Up
```yaml
# Always clean up large artifacts
- name: Delete artifact after use
  if: always()
  uses: geekyeggo/delete-artifact@v2
  with:
    name: large-build-files
```

## The Golden Rules

1. **Build once, use everywhere** - Don't rebuild in every job
2. **Name uniquely** - Avoid conflicts with timestamps/SHAs
3. **Set retention wisely** - Storage costs money
4. **Download selectively** - Don't download everything
5. **Compress appropriately** - Balance speed vs size
6. **Clean up after yourself** - Delete unneeded artifacts
7. **Use patterns for bulk operations** - Download/upload multiple at once

Artifacts are the glue between your workflow pieces. Master them, and complex pipelines become simple.
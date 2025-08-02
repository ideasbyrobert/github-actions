# Workflow Commands: Talk to the Runner

## The Core Truth
Your workflow runs in a black box. But workflow commands let you reach out - add colors, group output, hide secrets, create annotations. These commands turn logs from walls of text into useful information.

## The Command Format
```bash
echo "::command parameter1=value,parameter2=value::message"
```

Simple syntax. Powerful results.

## Essential Commands

### Error, Warning, Notice
```yaml
steps:
  - name: Status messages
    run: |
      echo "::error::Something went wrong!"
      echo "::warning::This might be a problem"
      echo "::notice::FYI, this happened"
      
      # With file location
      echo "::error file=app.js,line=10,col=5::Syntax error"
      echo "::warning file=test.py,line=50::Deprecated function"
      
      # With title
      echo "::error title=Build Failed::Missing dependencies"
```

**What you get**: Annotations in PR files, summary in workflow run.

### Debug Messages
```yaml
# First, enable debug logging
# Add secret: ACTIONS_STEP_DEBUG = true

steps:
  - run: |
      echo "::debug::Detailed information here"
      echo "::debug::Variable value: $SOME_VAR"
```

**Note**: Only visible when debug logging is enabled.

### Group Output
```yaml
steps:
  - name: Grouped output
    run: |
      echo "::group::Installing dependencies"
      npm install
      pip install -r requirements.txt
      echo "::endgroup::"
      
      echo "::group::Running tests"
      npm test
      pytest
      echo "::endgroup::"
```

**Result**: Collapsible sections in logs. Clean and organized.

### Mask Sensitive Data
```yaml
steps:
  - name: Hide secrets
    run: |
      PASSWORD=$(generate-password)
      echo "::add-mask::$PASSWORD"
      
      # Now PASSWORD is hidden in logs
      echo "Password is $PASSWORD"  # Shows: Password is ***
      
      # Mask multiple values
      API_KEY="sk-1234567890"
      TOKEN="ghp_abcdef123456"
      
      echo "::add-mask::$API_KEY"
      echo "::add-mask::$TOKEN"
```

**Critical**: Always mask sensitive data before using it.

## Output Management

### Set Output (New Style)
```yaml
steps:
  - id: generate
    run: |
      # New style (GitHub Actions v2)
      echo "version=1.2.3" >> $GITHUB_OUTPUT
      echo "hash=$(git rev-parse HEAD)" >> $GITHUB_OUTPUT
      
      # Multiline output
      {
        echo 'json_data<<EOF'
        cat data.json
        echo 'EOF'
      } >> $GITHUB_OUTPUT
      
  - run: |
      echo "Version: ${{ steps.generate.outputs.version }}"
      echo "Hash: ${{ steps.generate.outputs.hash }}"
```

### Environment Variables
```yaml
steps:
  - name: Set environment variables
    run: |
      # For current step only
      export TEMP_VAR="temporary"
      
      # For all subsequent steps
      echo "PERMANENT_VAR=persistent" >> $GITHUB_ENV
      
      # Multiline environment variable
      {
        echo 'MULTILINE_VAR<<EOF'
        echo 'Line 1'
        echo 'Line 2'
        echo 'EOF'
      } >> $GITHUB_ENV
      
  - run: echo "$PERMANENT_VAR"  # Works
```

### PATH Manipulation
```yaml
steps:
  - name: Add to PATH
    run: |
      echo "/my/custom/bin" >> $GITHUB_PATH
      echo "$HOME/.local/bin" >> $GITHUB_PATH
      
  - run: my-custom-command  # Now available
```

## Job Summaries

### Basic Summary
```yaml
steps:
  - name: Create summary
    run: |
      echo "# Deployment Summary" >> $GITHUB_STEP_SUMMARY
      echo "" >> $GITHUB_STEP_SUMMARY
      echo "- **Version**: $VERSION" >> $GITHUB_STEP_SUMMARY
      echo "- **Environment**: Production" >> $GITHUB_STEP_SUMMARY
      echo "- **Status**: ✅ Success" >> $GITHUB_STEP_SUMMARY
```

### Advanced Summary with Tables
```yaml
steps:
  - name: Test results summary
    if: always()
    run: |
      cat >> $GITHUB_STEP_SUMMARY << 'EOF'
      ## Test Results
      
      | Suite | Passed | Failed | Time |
      |-------|--------|--------|------|
      | Unit | 150 | 0 | 2.3s |
      | Integration | 45 | 2 | 15.2s |
      | E2E | 12 | 1 | 45.6s |
      
      ### Failed Tests
      - `test_user_login` - Timeout after 30s
      - `test_api_response` - Expected 200, got 500
      - `test_checkout_flow` - Element not found
      
      [View full report](https://example.com/test-report)
      EOF
```

### Dynamic Summary Generation
```yaml
steps:
  - name: Generate summary
    uses: actions/github-script@v7
    with:
      script: |
        const fs = require('fs');
        
        // Build summary content
        let summary = '# Build Summary\n\n';
        
        // Add metadata
        summary += `- **Commit**: ${context.sha.substring(0, 7)}\n`;
        summary += `- **Author**: ${context.actor}\n`;
        summary += `- **Branch**: ${context.ref.replace('refs/heads/', '')}\n\n`;
        
        // Add test results
        const testResults = JSON.parse(fs.readFileSync('test-results.json', 'utf8'));
        summary += '## Test Results\n\n';
        summary += `Total: ${testResults.total}, Passed: ${testResults.passed}, Failed: ${testResults.failed}\n\n`;
        
        // Add coverage
        if (testResults.coverage) {
          summary += `## Coverage: ${testResults.coverage}%\n\n`;
          summary += '```\n';
          summary += fs.readFileSync('coverage.txt', 'utf8');
          summary += '\n```\n';
        }
        
        // Write summary
        fs.appendFileSync(process.env.GITHUB_STEP_SUMMARY, summary);
```

## Advanced Command Patterns

### Conditional Annotations
```yaml
steps:
  - name: Lint with annotations
    run: |
      # Run linter and capture output
      npm run lint --format=json > lint-results.json || true
      
      # Parse and create annotations
      node -e "
        const results = require('./lint-results.json');
        results.forEach(file => {
          file.messages.forEach(msg => {
            const level = msg.severity === 2 ? 'error' : 'warning';
            console.log(\`::\${level} file=\${file.filePath},line=\${msg.line},col=\${msg.column}::\${msg.message}\`);
          });
        });
      "
```

### Progress Reporting
```yaml
steps:
  - name: Long running task
    run: |
      TOTAL=100
      
      echo "::group::Processing items"
      for i in $(seq 1 $TOTAL); do
        # Process item
        process-item $i
        
        # Report progress every 10 items
        if [ $((i % 10)) -eq 0 ]; then
          echo "::notice::Processed $i/$TOTAL items ($(( i * 100 / TOTAL ))%)"
        fi
      done
      echo "::endgroup::"
      
      echo "::notice title=Complete::Processed all $TOTAL items successfully"
```

### Smart Error Handling
```yaml
steps:
  - name: Build with error handling
    id: build
    run: |
      # Capture both stdout and stderr
      if ! npm run build > build.log 2>&1; then
        # Extract error from log
        ERROR=$(tail -n 20 build.log | grep -i error | head -1)
        
        # Create annotation
        echo "::error title=Build Failed::$ERROR"
        
        # Add details to summary
        {
          echo "## ❌ Build Failed"
          echo ""
          echo "### Error"
          echo "\`\`\`"
          tail -n 50 build.log
          echo "\`\`\`"
        } >> $GITHUB_STEP_SUMMARY
        
        exit 1
      fi
      
      echo "::notice::Build completed successfully"
```

### Test Result Formatting
```yaml
steps:
  - name: Format test results
    if: always()
    run: |
      # Parse test results
      TOTAL=$(jq '.stats.tests' test-results.json)
      PASSED=$(jq '.stats.passes' test-results.json)
      FAILED=$(jq '.stats.failures' test-results.json)
      SKIPPED=$(jq '.stats.pending' test-results.json)
      
      # Create summary
      {
        echo "## Test Results"
        echo ""
        echo "| Status | Count |"
        echo "|--------|-------|"
        echo "| ✅ Passed | $PASSED |"
        echo "| ❌ Failed | $FAILED |"
        echo "| ⏭️ Skipped | $SKIPPED |"
        echo "| **Total** | **$TOTAL** |"
      } >> $GITHUB_STEP_SUMMARY
      
      # Add annotations for failures
      jq -r '.failures[] | "::error file=\(.file),line=\(.line)::\(.title): \(.error)"' test-results.json
```

## Platform-Specific Commands

### Cross-Platform Output
```yaml
steps:
  - name: Cross-platform commands
    shell: bash
    run: |
      # Works on all platforms
      echo "::notice::Running on $RUNNER_OS"
      
      # Platform-specific handling
      if [[ "$RUNNER_OS" == "Windows" ]]; then
        echo "::group::Windows specific setup"
        # Windows commands
        echo "::endgroup::"
      else
        echo "::group::Unix setup"
        # Unix commands
        echo "::endgroup::"
      fi
```

### PowerShell Commands
```yaml
steps:
  - name: PowerShell workflow commands
    shell: pwsh
    run: |
      Write-Output "::notice::PowerShell version: $($PSVersionTable.PSVersion)"
      
      # Error handling
      try {
        # Some operation
        throw "Something went wrong"
      } catch {
        Write-Output "::error::$($_.Exception.Message)"
      }
```

## Command Reference

### Output Commands
```bash
# Logging
echo "::debug::message"
echo "::notice::message"
echo "::warning::message"
echo "::error::message"

# With parameters
echo "::warning file=app.js,line=1,col=5,endColumn=7::message"
echo "::error title=Error Title::message"

# Grouping
echo "::group::Group Title"
echo "::endgroup::"

# Masking
echo "::add-mask::secret-value"

# Stop/Start commands (hide from logs)
echo "::stop-commands::pause-logging"
# Commands here won't show
echo "::pause-logging::"

# Save state (deprecated, use GITHUB_OUTPUT)
echo "::save-state name=STATE_NAME::value"

# Set output (deprecated, use GITHUB_OUTPUT)
echo "::set-output name=NAME::value"
```

### File-Based Commands
```bash
# Outputs (use instead of ::set-output)
echo "name=value" >> $GITHUB_OUTPUT

# Environment variables
echo "VAR=value" >> $GITHUB_ENV

# PATH
echo "/path/to/bin" >> $GITHUB_PATH

# Summary
echo "# Summary" >> $GITHUB_STEP_SUMMARY
```

## Best Practices

1. **Use appropriate levels** - Error for failures, warning for issues, notice for info
2. **Include file locations** - Makes annotations actionable in PRs
3. **Group related output** - Keeps logs readable
4. **Mask all secrets** - Even generated ones
5. **Create useful summaries** - Highlight what matters
6. **Handle multiline content** - Use heredocs for complex output
7. **Test commands locally** - Most work in regular shell with minor modifications

Workflow commands are your communication channel. Use them to make workflows that inform, not overwhelm.
# Your First Workflow: Hello, Actions!

## The Starting Point
You've never written a GitHub Actions workflow. You're staring at an empty repository. Let's fix that in 5 minutes.

## Step 1: Create the Magic Folder
```bash
# In your repository root
mkdir -p .github/workflows
```

**Why**: GitHub only looks for workflows in `.github/workflows/`. Nowhere else.

## Step 2: Create Your First Workflow File
```bash
# Create the file
touch .github/workflows/hello.yml
```

**Why the name**: You can name it anything.yml. Pick something meaningful.

## Step 3: Write Your First Workflow
```yaml
name: My First Workflow

on: push

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Say Hello
        run: echo "Hello, GitHub Actions!"
```

**What each line does**:
- `name`: What you'll see in the GitHub UI
- `on: push`: Run this whenever code is pushed
- `jobs`: The work to do
- `say-hello`: Name of your job (can be anything)
- `runs-on`: Which computer to use (ubuntu-latest = free Linux)
- `steps`: The actual commands
- `run`: The command to execute

## Step 4: Push and Watch
```bash
git add .github/workflows/hello.yml
git commit -m "Add first workflow"
git push
```

## Step 5: See It Run
1. Go to your repository on GitHub
2. Click the "Actions" tab
3. Watch your workflow run
4. Click on it to see the output

**What you'll see**:
```
Run echo "Hello, GitHub Actions!"
Hello, GitHub Actions!
```

## Your Second Workflow: Do Something Useful
```yaml
name: Welcome New Contributors

on:
  pull_request:
    types: [opened]

jobs:
  welcome:
    runs-on: ubuntu-latest
    steps:
      - name: Welcome First-Time Contributors
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '👋 Thanks for your first contribution!'
            })
```

**What's new here**:
- `on: pull_request`: Triggers on PR events
- `types: [opened]`: Only when PR is opened
- `uses`: Using a pre-built action instead of `run`
- `with`: Passing data to the action

## Your Third Workflow: Real CI
```yaml
name: Test My Code

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Get the code
        uses: actions/checkout@v4
        
      - name: Install Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          
      - name: Install dependencies
        run: npm install
        
      - name: Run tests
        run: npm test
```

**What's happening**:
1. `checkout`: Downloads your code
2. `setup-node`: Installs Node.js
3. `npm install`: Installs your packages
4. `npm test`: Runs your tests

## Common Beginner Mistakes (And Fixes)

### Mistake 1: Wrong Folder
```
❌ .github/workflow/hello.yml    # Missing 's'
❌ github/workflows/hello.yml    # Missing dot
❌ .github/workflows/hello.yaml  # .yml is more common
✅ .github/workflows/hello.yml   # Perfect!
```

### Mistake 2: Indentation Errors
```yaml
# WRONG - No indentation
name: Bad Workflow
on: push
jobs:
test:
runs-on: ubuntu-latest

# RIGHT - Proper indentation (2 spaces)
name: Good Workflow
on: push
jobs:
  test:
    runs-on: ubuntu-latest
```

### Mistake 3: Forgetting Checkout
```yaml
# WRONG - No code to test!
steps:
  - run: npm test

# RIGHT - Get code first
steps:
  - uses: actions/checkout@v4
  - run: npm test
```

## Understanding What Happened

When you pushed your workflow:
1. GitHub detected the new file in `.github/workflows/`
2. It registered the workflow
3. The `on: push` trigger fired immediately
4. GitHub spun up a fresh Ubuntu machine
5. It ran your steps in order
6. It reported the results

## Your Learning Path

### Week 1: Basics
- Make workflows that run on push
- Use `actions/checkout` to get code
- Run simple commands

### Week 2: Triggers
- Try different triggers: `pull_request`, `schedule`, `workflow_dispatch`
- Add conditions with `if:`
- Use different runners: `windows-latest`, `macos-latest`

### Week 3: Real Work
- Add testing to your project
- Cache dependencies
- Create build artifacts

## The Mental Model

Think of it like this:
```
Event happens → GitHub notices → Spins up computer → Runs your steps → Shows results
```

That's it. Everything else is details.

## Next Steps

1. **Experiment**: Change the message, add more steps
2. **Break things**: See what error messages look like
3. **Browse Actions**: Look at `.github/workflows/` in popular repos
4. **Read next**: Move to `01-the-heart.md` when ready

## The Five-Minute Challenge

Create a workflow that:
1. Runs on push
2. Prints the current date
3. Lists all files in the repository
4. Shows who pushed the code

<details>
<summary>Answer (try first!)</summary>

```yaml
name: Five Minute Challenge

on: push

jobs:
  explore:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Show date
        run: date
        
      - name: List files
        run: ls -la
        
      - name: Who pushed
        run: echo "Pushed by ${{ github.actor }}"
```
</details>

## Remember

Everyone starts here. The "experts" just started earlier. Your first workflow is the hardest. The second is easier. By the tenth, you'll wonder why this seemed difficult.

Welcome to GitHub Actions!
# The Mental Model: How to Think About Actions

## Forget Everything You Think You Know
GitHub Actions is not:
- A CI/CD tool (that's just one use case)
- A testing framework (that's just what it can run)
- A deployment system (that's just another task)

## The Right Mental Model: Event → Decision → Action

Think of your repository as a smart building:
- **Sensors** detect events (someone at the door)
- **Logic** decides what to do (is it a delivery?)
- **Actuators** take action (open the door)

```yaml
on: [push]              # Sensor: detect a push
jobs:
  build:
    if: github.branch == 'main'  # Logic: only for main branch
    steps:
      - run: npm test   # Actuator: run tests
```

## The Three-Layer Architecture of Understanding

### Layer 1: Events (The Triggers)
Your repo is constantly listening:
- Code changes (push, pull_request)
- Human actions (issues, comments)
- Time passing (schedule)
- External webhooks (repository_dispatch)

### Layer 2: Context (The Intelligence)
When triggered, Actions knows everything:
- Who did it (`github.actor`)
- What changed (`github.event`)
- Where it happened (`github.ref`)
- Why it triggered (`github.event_name`)

### Layer 3: Execution (The Response)
Based on context, you decide:
- What to run (jobs)
- Where to run it (runners)
- In what order (dependencies)
- Under what conditions (if statements)

## The Paradigm: Declarative Reactions

Traditional programming:
```javascript
while (true) {
  if (checkForPush()) {
    runTests()
  }
  sleep(60)
}
```

Actions thinking:
```yaml
on: push
jobs:
  test:
    steps:
      - run: npm test
```

You don't write the loop. You declare the reaction.

## The Power of This Model

### 1. Composition Over Configuration
Instead of one monolithic CI system, you have:
- Small, focused workflows
- Each handling specific events
- Working together naturally

### 2. Context-Aware Execution
```yaml
- run: |
    if [ "${{ github.event_name }}" == "pull_request" ]; then
      echo "Running PR checks"
    else
      echo "Running full build"
    fi
```

The robot knows why it woke up and acts accordingly.

### 3. Fail-Fast, Recover-Quick
Each workflow is isolated. One fails? Others continue. Fix it, push again. The robot tries again.

## The Zen of Actions

**Don't orchestrate. React.**

Bad thinking: "I need to set up a complex pipeline"
Good thinking: "When X happens, Y should follow"

**Don't poll. Listen.**

Bad: Check every hour if something changed
Good: React instantly when it changes

**Don't assume. Know.**

Bad: Hope the right branch is checked out
Good: Use the context to know exactly what's happening

## Your New Mindset

1. **Think in Events**: What can happen in my repo?
2. **Think in Reactions**: What should happen when it does?
3. **Think in Context**: What information do I need to react correctly?

When you see a workflow file, don't read it as "steps to execute."
Read it as "reactions to events."

This shift changes everything.
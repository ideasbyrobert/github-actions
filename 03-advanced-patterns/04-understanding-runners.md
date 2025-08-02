# Understanding Runners: Where Your Code Actually Runs

## The Core Truth
Every workflow runs on a computer. That computer is called a runner. Choose wrong, and you'll waste money, time, or both. Choose right, and everything just works.

## The Two Types That Matter

### GitHub-Hosted Runners: The Easy Choice
```yaml
runs-on: ubuntu-latest  # GitHub's computer, not yours
```

**What you get**:
- Fresh machine every time
- Pre-installed tools
- Zero maintenance
- Automatic updates
- 2 CPUs, 7GB RAM (standard)

**The options**:
```yaml
# Linux (most common, fastest, cheapest)
runs-on: ubuntu-latest    # Ubuntu 22.04
runs-on: ubuntu-22.04     # Specific version
runs-on: ubuntu-20.04     # Older version

# Windows (for Windows-specific builds)
runs-on: windows-latest   # Windows Server 2022
runs-on: windows-2022     # Specific version
runs-on: windows-2019     # Older version

# macOS (for iOS/macOS builds)
runs-on: macos-latest     # macOS 12 Monterey
runs-on: macos-13         # macOS 13 Ventura
runs-on: macos-12         # macOS 12 Monterey
```

### Self-Hosted Runners: The Power Choice
```yaml
runs-on: self-hosted  # Your computer
```

**What you get**:
- Your hardware
- Your tools
- Your network
- Your control
- Your responsibility

## The Decision Matrix

### Use GitHub-Hosted When:
- You're starting out (always)
- You need standard environments
- You want zero maintenance
- Your builds are under 30 minutes
- You need isolated environments
- Security is paramount

### Use Self-Hosted When:
- You need specific hardware (GPUs, ARM)
- You have license restrictions
- You need access to internal resources
- Your builds are huge (>1 hour)
- You need persistent caches
- Cost is a major concern at scale

## GitHub-Hosted Deep Dive

### What's Pre-Installed
```yaml
steps:
  - name: Show what's available
    run: |
      echo "Node: $(node --version)"
      echo "Python: $(python --version)"
      echo "Java: $(java --version)"
      echo "Docker: $(docker --version)"
      echo "Git: $(git --version)"
```

**Everything you need**:
- Languages: Node, Python, Ruby, Go, Java, .NET
- Tools: Docker, Kubernetes, Terraform, AWS CLI
- Databases: PostgreSQL, MySQL, MongoDB clients
- Browsers: Chrome, Firefox, Edge (for testing)

### The Limits
```yaml
# Standard runner limits
# CPU: 2 cores
# RAM: 7 GB
# Disk: 14 GB
# Time: 6 hours max per job
# Month: 2,000 minutes free (private repos)
```

### Larger Runners (Paid)
```yaml
# More power when needed
runs-on: ubuntu-latest-4-cores   # 4 CPUs, 16 GB RAM
runs-on: ubuntu-latest-8-cores   # 8 CPUs, 32 GB RAM
runs-on: ubuntu-latest-16-cores  # 16 CPUs, 64 GB RAM
runs-on: ubuntu-latest-32-cores  # 32 CPUs, 128 GB RAM
runs-on: ubuntu-latest-64-cores  # 64 CPUs, 256 GB RAM
```

## Self-Hosted Deep Dive

### Setting Up Your First Runner

#### Step 1: Add Runner to Repository
```bash
# In GitHub: Settings → Actions → Runners → New self-hosted runner

# Download
curl -o actions-runner-linux-x64-2.311.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.311.0/actions-runner-linux-x64-2.311.0.tar.gz

# Extract
tar xzf ./actions-runner-linux-x64-2.311.0.tar.gz

# Configure
./config.sh --url https://github.com/OWNER/REPO --token YOUR_TOKEN

# Run
./run.sh
```

#### Step 2: Use in Workflow
```yaml
jobs:
  build:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v4
      - run: echo "Running on my machine!"
```

### Runner Groups and Labels
```yaml
# Target specific runners
runs-on: [self-hosted, linux, x64, gpu]

# Or specific groups
runs-on: 
  group: gpu-runners
  labels: [8-gpu, high-memory]
```

### The Architecture
```yaml
# Organization-level runners
jobs:
  build:
    runs-on: [self-hosted, organization]

# Repository-specific runners  
jobs:
  test:
    runs-on: [self-hosted, repo-specific]
```

## Security Considerations

### GitHub-Hosted = Secure by Default
```yaml
# Each job gets a fresh VM
# Destroyed after job completes
# No data persistence
# No access to your network
```

### Self-Hosted = Your Responsibility
```yaml
# NEVER use self-hosted for public repos
# Forks could run malicious code
# Always use for private repos only

# Good: Private repo
on:
  push:
    branches: [main]
jobs:
  deploy:
    if: github.repository == 'myorg/private-repo'
    runs-on: self-hosted

# Bad: Public repo with fork PRs
on: pull_request  # Danger! Forks can run code
jobs:
  test:
    runs-on: self-hosted  # They're in your network!
```

## Cost Optimization

### Free Tier (GitHub-Hosted)
```yaml
# Public repos: Unlimited free minutes
# Private repos: 2,000 minutes/month free

# Optimization tips:
# 1. Use Linux (1x multiplier) not Windows (2x) or macOS (10x)
# 2. Cancel redundant runs
# 3. Use caching aggressively
# 4. Parallelize wisely
```

### Self-Hosted Economics
```yaml
# Break-even calculation:
# GitHub-hosted: $0.008/minute (Linux)
# Self-hosted: Your infrastructure costs

# If you use > 15,000 minutes/month
# Self-hosted becomes cheaper
```

## Performance Patterns

### Network-Intensive Work
```yaml
# Self-hosted runner in same network
jobs:
  download-large-data:
    runs-on: [self-hosted, datacenter]
    steps:
      - run: aws s3 sync s3://huge-bucket ./data  # Fast!
```

### GPU/ML Workloads
```yaml
jobs:
  train-model:
    runs-on: [self-hosted, gpu]
    steps:
      - run: python train.py --gpus 8  # Not possible on GitHub-hosted
```

### Persistent Cache
```yaml
# Self-hosted maintains cache between runs
jobs:
  build:
    runs-on: self-hosted
    steps:
      - run: |
          if [ -d node_modules ]; then
            echo "Cache hit!"  # Still there from last run
          fi
```

## Advanced Patterns

### Hybrid Approach
```yaml
# Use both types strategically
jobs:
  test:
    runs-on: ubuntu-latest  # Quick, isolated tests
    
  build:
    runs-on: [self-hosted, build-farm]  # Heavy compilation
    
  deploy:
    runs-on: [self-hosted, production]  # Network access needed
```

### Dynamic Runner Selection
```yaml
jobs:
  build:
    runs-on: ${{ github.event_name == 'push' && 'ubuntu-latest' || 'self-hosted' }}
    # PRs use GitHub-hosted (security)
    # Pushes use self-hosted (speed)
```

### Runner Monitoring
```yaml
# Health check your self-hosted runners
name: Runner Health Check
on:
  schedule:
    - cron: '*/15 * * * *'

jobs:
  check:
    runs-on: self-hosted
    timeout-minutes: 5
    steps:
      - run: |
          echo "Runner responsive at $(date)"
          df -h  # Disk space
          free -m  # Memory
          uptime  # Load
```

## Troubleshooting Runners

### GitHub-Hosted Issues
```yaml
# Symptom: "No hosted runners available"
# Fix: Check GitHub status page

# Symptom: "Out of disk space"
# Fix: Clean during workflow
steps:
  - name: Free disk space
    run: |
      sudo rm -rf /usr/share/dotnet
      sudo rm -rf /opt/ghc
      df -h
```

### Self-Hosted Issues
```yaml
# Symptom: "No runners online"
# Debug:
- name: Check runner status
  run: |
    cd /path/to/runner
    ./config.sh remove --token TOKEN
    ./config.sh --url URL --token NEW_TOKEN
    sudo ./svc.sh install
    sudo ./svc.sh start
```

## The Decision Framework

Choose GitHub-Hosted if:
- [x] You want to focus on code, not infrastructure
- [x] You need maximum security isolation
- [x] Your builds are reasonably sized
- [x] You're just getting started

Choose Self-Hosted if:
- [x] You need specialized hardware
- [x] You require network access to internal resources
- [x] You're running more than 15,000 minutes/month
- [x] You need persistent state between runs

## The Golden Rules

1. **Start with GitHub-hosted** - Always
2. **Move to self-hosted when necessary** - Not before
3. **Never use self-hosted for public repos** - Security first
4. **Monitor self-hosted runners** - They're your responsibility
5. **Use labels effectively** - Target the right runner
6. **Calculate ROI** - Self-hosted isn't always cheaper

Runners are just computers. Pick the right computer for the job.
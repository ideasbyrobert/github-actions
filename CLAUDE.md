# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a comprehensive GitHub Actions learning guide consisting of 36 markdown files organized into 5 progressive learning paths. The guide teaches GitHub Actions from first principles with a focus on clarity over complexity.

## Repository Structure

The content follows a strict progressive learning path:
- `01-foundations/` - Core concepts and mental models (start here)
- `02-workflow-mastery/` - Practical workflow patterns 
- `03-advanced-patterns/` - Advanced techniques and optimizations
- `04-security-and-optimization/` - Security and production practices
- `05-real-world-scenarios/` - Complete real-world examples

## Content Guidelines

When working with this repository:

1. **Writing Style**
   - Clarity beats complexity - make the complex feel simple
   - No fluff - every word must earn its place
   - Show the why, not just the what
   - One idea at a time - master it before moving on
   - Use concrete examples over abstract theory

2. **Code Examples**
   - All workflow examples should be complete and runnable
   - Include comments only when they add significant value
   - Show both the simple case and the real-world pattern
   - Highlight common pitfalls with "WRONG" and "RIGHT" examples

3. **File Naming**
   - Guides are numbered sequentially within each folder
   - Use descriptive names with hyphens: `XX-descriptive-name.md`
   - Maintain the progressive learning order

## Key Principles

This guide operates on these principles:
- **No assumptions** - Built from first principles
- **No academic theory** - Only what works in practice  
- **No complexity worship** - Simple is better than clever
- **Kill the noise** - 10% insight, 90% noise removed

## Architecture and Key Concepts

### The Clarity Architect Persona
This guide was built following the "Clarity Architect" principle - stripping away complexity to make GitHub Actions obvious. When contributing:
- Transform complex concepts into simple truths
- Use concrete examples over abstract explanations
- Build concepts progressively - each file assumes knowledge from previous files

### Critical Networking Distinction
The #1 source of errors in service containers:
- **Container Jobs**: Access services by name (`postgres`, `redis`)
- **Runner Jobs**: Access services via `localhost`
This distinction appears in `03-advanced-patterns/05-containers-and-services.md`

### Cross-Cutting Themes
1. **Workflow Commands** (`01-foundations/08-workflow-commands.md`) - Used throughout for debugging
2. **Contexts** (`01-foundations/07-the-intelligence.md`) - Foundation for all dynamic workflows
3. **Caching** - Appears in dependency management, optimization, and troubleshooting
4. **Security** - Woven through all advanced patterns, not just security section
5. **Enterprise Integration** - ArgoCD, Rancher, Kubernetes, Artifactory patterns in real-world scenarios

## Common Tasks

### Adding New Content
- New guides should fit within the existing 5-folder structure
- Each guide should build on previous concepts
- Include practical, runnable examples
- Add the guide to the README.md index
- Update the count in this file's Project Overview

### Updating Examples
- Ensure all GitHub Actions syntax is current (check for deprecations)
- Test examples when possible
- Update version numbers (e.g., `actions/checkout@v4`)
- Maintain consistency with existing patterns
- Prefer `ubuntu-latest` for examples unless demonstrating OS-specific features

### Cross-References
- Link to other guides when building on concepts
- Use relative paths for internal links
- Reference specific sections with clear descriptions
- Add "Note" callouts for important cross-references

## Target Audience

The guide is designed for developers who:
- Are tired of copy-pasting workflows without understanding
- Want to build CI/CD that actually works
- Need to debug workflows without guessing
- Want to master Actions, not just use it

Content should always serve this audience's needs for practical, clear understanding.

## Major Architectural Patterns

### Enterprise Deployment Pipeline
The real-world scenarios (especially 03 and 04) demonstrate a complete enterprise pipeline:
1. **Build & Push** → Container registries (GitHub Container Registry, Artifactory)
2. **GitOps** → ArgoCD for declarative deployments
3. **Multi-Cluster** → Rancher for managing multiple Kubernetes clusters
4. **Validation** → Comprehensive post-deployment checks
5. **Observability** → Integration with Prometheus, Grafana, Falco

### Key Integration Points
- **Artifactory**: Central artifact repository for images, test results, validation reports
- **ArgoCD**: GitOps deployment operator, manages actual Kubernetes deployments
- **Rancher**: Multi-cluster Kubernetes management
- **Istio**: Service mesh for advanced traffic management
- **GitHub Apps**: Custom automation and deployment protection

## Recent Additions

The following guides were recently added to fill identified gaps:
- `02-workflow-mastery/07-workflow-run-management.md` - UI-based workflow management, monitoring, debugging
- `03-advanced-patterns/08-custom-protection-rules.md` - GitHub Apps for deployment protection
- `03-advanced-patterns/09-github-apps-complete-guide.md` - Comprehensive GitHub Apps development
- `03-advanced-patterns/10-action-release-and-maintenance.md` - Action lifecycle management
- `05-real-world-scenarios/03-container-orchestration-pipelines.md` - Enterprise container orchestration with ArgoCD, Rancher, Kubernetes
- `05-real-world-scenarios/04-post-deployment-validation.md` - Comprehensive validation suite with Artifactory integration

These additions ensure complete coverage of GitHub Actions ecosystem beyond just workflow syntax, including enterprise-grade deployment patterns.
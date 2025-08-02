# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a comprehensive GitHub Actions learning guide consisting of 30 markdown files organized into 5 progressive learning paths. The guide teaches GitHub Actions from first principles with a focus on clarity over complexity.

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

## Common Tasks

### Adding New Content
- New guides should fit within the existing 5-folder structure
- Each guide should build on previous concepts
- Include practical, runnable examples
- Add the guide to the README.md index

### Updating Examples
- Ensure all GitHub Actions syntax is current
- Test examples when possible
- Update version numbers (e.g., `actions/checkout@v4`)
- Maintain consistency with existing patterns

### Cross-References
- Link to other guides when building on concepts
- Use relative paths for internal links
- Reference specific sections with clear descriptions

## Target Audience

The guide is designed for developers who:
- Are tired of copy-pasting workflows without understanding
- Want to build CI/CD that actually works
- Need to debug workflows without guessing
- Want to master Actions, not just use it

Content should always serve this audience's needs for practical, clear understanding.
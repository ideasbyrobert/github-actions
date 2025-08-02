# Release Automation: Ship Like a Pro

## The Core Truth
Manual releases are where mistakes happen. Forgotten steps, wrong versions, missing artifacts. Automation removes the human error. Here's how to release perfectly, every time.

## The Semantic Versioning Pattern

```yaml
name: Release
on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for version calculation
          
      - name: Calculate Version
        id: version
        run: |
          # Get latest tag
          LATEST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")
          
          # Analyze commits since last tag
          if git log $LATEST_TAG..HEAD --grep="BREAKING CHANGE" --oneline | grep -q .; then
            VERSION_BUMP="major"
          elif git log $LATEST_TAG..HEAD --grep="^feat" --oneline | grep -q .; then
            VERSION_BUMP="minor"
          else
            VERSION_BUMP="patch"
          fi
          
          # Calculate new version
          NEW_VERSION=$(npx semver $LATEST_TAG -i $VERSION_BUMP)
          echo "version=$NEW_VERSION" >> $GITHUB_OUTPUT
          echo "bump=$VERSION_BUMP" >> $GITHUB_OUTPUT
```

Commit messages drive versions. No manual decisions.

## The GitHub Release Pattern

```yaml
- name: Create Release
  uses: actions/create-release@v1
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  with:
    tag_name: v${{ steps.version.outputs.version }}
    release_name: Release ${{ steps.version.outputs.version }}
    body: |
      ## What's Changed
      ${{ steps.changelog.outputs.changes }}
      
      **Full Changelog**: ${{ github.server_url }}/${{ github.repository }}/compare/${{ steps.version.outputs.previous }}...v${{ steps.version.outputs.version }}
    draft: false
    prerelease: false
```

## The Changelog Generation Pattern

### Automatic from Commits
```yaml
- name: Generate Changelog
  id: changelog
  run: |
    # Get commits since last tag
    LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "")
    
    echo "## Changes" > changelog.md
    echo "" >> changelog.md
    
    # Features
    echo "### Features" >> changelog.md
    git log $LAST_TAG..HEAD --grep="^feat" --pretty="- %s" >> changelog.md
    
    # Fixes
    echo "### Bug Fixes" >> changelog.md
    git log $LAST_TAG..HEAD --grep="^fix" --pretty="- %s" >> changelog.md
    
    # Breaking Changes
    if git log $LAST_TAG..HEAD --grep="BREAKING CHANGE" --oneline | grep -q .; then
      echo "### ⚠️ BREAKING CHANGES" >> changelog.md
      git log $LAST_TAG..HEAD --grep="BREAKING CHANGE" --pretty="- %s" >> changelog.md
    fi
    
    # Output for GitHub release
    echo "changes=$(cat changelog.md)" >> $GITHUB_OUTPUT
```

### Using Conventional Commits
```yaml
- name: Conventional Changelog
  id: changelog
  uses: TriPSs/conventional-changelog-action@v4
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    output-file: false
    skip-version-file: true
    skip-commit: true
    
- name: Create Release
  uses: actions/create-release@v1
  with:
    tag_name: ${{ steps.changelog.outputs.tag }}
    release_name: ${{ steps.changelog.outputs.tag }}
    body: ${{ steps.changelog.outputs.clean_changelog }}
```

## The Asset Upload Pattern

```yaml
build-and-release:
  strategy:
    matrix:
      include:
        - os: ubuntu-latest
          asset_name: myapp-linux
        - os: windows-latest
          asset_name: myapp-windows.exe
        - os: macos-latest
          asset_name: myapp-macos
          
  runs-on: ${{ matrix.os }}
  steps:
    - uses: actions/checkout@v4
    
    - name: Build
      run: |
        npm run build
        npm run package
        
    - name: Upload Release Asset
      uses: actions/upload-release-asset@v1
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      with:
        upload_url: ${{ needs.create-release.outputs.upload_url }}
        asset_path: ./dist/${{ matrix.asset_name }}
        asset_name: ${{ matrix.asset_name }}
        asset_content_type: application/octet-stream
```

One release. Multiple platform builds. All assets attached.

## The Multi-Platform Release Pattern

```yaml
name: Multi-Platform Release
on:
  push:
    tags: ['v*']

jobs:
  create-release:
    runs-on: ubuntu-latest
    outputs:
      upload_url: ${{ steps.release.outputs.upload_url }}
    steps:
      - uses: actions/checkout@v4
      - id: release
        uses: actions/create-release@v1
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          
  publish-npm:
    needs: create-release
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
          
  publish-docker:
    needs: create-release
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          docker build -t myapp:${{ github.ref_name }} .
          docker push myapp:${{ github.ref_name }}
          
  publish-homebrew:
    needs: create-release
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          # Update homebrew formula
          brew bump-formula-pr --url="$DOWNLOAD_URL" --sha256="$SHA"
```

One tag triggers everything. NPM, Docker, Homebrew. Coordinated release.

## The Pre-Release Pattern

```yaml
- name: Determine Release Type
  id: release-type
  run: |
    if [[ "${{ github.ref }}" == *"-beta"* ]]; then
      echo "prerelease=true" >> $GITHUB_OUTPUT
    else
      echo "prerelease=false" >> $GITHUB_OUTPUT
    fi
    
- name: Create Release
  uses: actions/create-release@v1
  with:
    tag_name: ${{ github.ref }}
    prerelease: ${{ steps.release-type.outputs.prerelease }}
```

Beta tags = pre-releases. Stable tags = full releases. Automatic.

## The Rollback-Ready Pattern

```yaml
- name: Backup Previous Release
  run: |
    # Tag the previous release for easy rollback
    CURRENT=$(git describe --tags --abbrev=0)
    git tag -a "backup-$CURRENT" -m "Backup before ${{ steps.version.outputs.version }}"
    git push origin "backup-$CURRENT"
    
- name: Create Release
  id: release
  uses: actions/create-release@v1
  with:
    tag_name: v${{ steps.version.outputs.version }}
    
- name: Verify Release
  run: |
    # Run smoke tests on released version
    ./verify-release.sh ${{ steps.version.outputs.version }}
    
- name: Rollback if Failed
  if: failure()
  run: |
    # Delete failed release
    gh release delete v${{ steps.version.outputs.version }} -y
    git push origin :refs/tags/v${{ steps.version.outputs.version }}
```

Release fails? Automatic cleanup. Previous version stays live.

## The Complete Release Pipeline

```yaml
name: Automated Release
on:
  workflow_dispatch:
  push:
    branches: [main]
    paths-ignore:
      - '**.md'
      - '.github/**'

jobs:
  check-release:
    runs-on: ubuntu-latest
    outputs:
      should-release: ${{ steps.check.outputs.release }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          
      - id: check
        run: |
          # Check if there are releasable commits
          LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "")
          COMMITS=$(git log $LAST_TAG..HEAD --grep="^(feat|fix|perf|refactor)" --oneline)
          
          if [[ -n "$COMMITS" ]]; then
            echo "release=true" >> $GITHUB_OUTPUT
          else
            echo "release=false" >> $GITHUB_OUTPUT
          fi
          
  release:
    needs: check-release
    if: needs.check-release.outputs.should-release == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          token: ${{ secrets.RELEASE_TOKEN }}  # Token with push rights
          
      - name: Setup Git
        run: |
          git config user.name "Release Bot"
          git config user.email "bot@example.com"
          
      - name: Calculate Version
        id: version
        run: |
          # Semantic version calculation
          npx standard-version --dry-run | grep "tagging release" | awk '{print $4}' > version.txt
          VERSION=$(cat version.txt)
          echo "version=$VERSION" >> $GITHUB_OUTPUT
          
      - name: Update Files
        run: |
          # Update version in files
          npm version ${{ steps.version.outputs.version }} --no-git-tag-version
          npx standard-version --skip.tag --skip.commit
          
      - name: Commit Changes
        run: |
          git add .
          git commit -m "chore(release): ${{ steps.version.outputs.version }}"
          git push
          
      - name: Create Tag
        run: |
          git tag -a "v${{ steps.version.outputs.version }}" -m "Release ${{ steps.version.outputs.version }}"
          git push origin "v${{ steps.version.outputs.version }}"
          
      - name: Generate Release Notes
        id: notes
        run: |
          npx conventional-changelog -p angular -i CHANGELOG.md -s
          
      - name: Create GitHub Release
        uses: actions/create-release@v1
        with:
          tag_name: v${{ steps.version.outputs.version }}
          release_name: v${{ steps.version.outputs.version }}
          body_path: ./CHANGELOG.md
          
      - name: Publish to NPM
        run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
          
      - name: Announce Release
        run: |
          curl -X POST ${{ secrets.SLACK_WEBHOOK }} \
            -d "{\"text\":\"Released v${{ steps.version.outputs.version }} 🚀\"}"
```

This is release automation perfection. Version calculated, changelog generated, assets built, packages published. All from a git push.

Ship confidently. Ship consistently. Ship automatically.
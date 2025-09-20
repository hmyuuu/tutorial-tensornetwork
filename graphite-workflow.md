---
inclusion: always
---

# Graphite CLI Workflow Configuration

This file contains the complete Graphite CLI workflow for professional PR management integrated with Git worktrees.

## Core Graphite Commands

### Branch Management
```bash
# Create new branch with commit
gt create branch-name -am "commit message"

# Rename current branch
gt rename new-branch-name

# Track branch against parent
gt track --parent main

# Delete branch
gt delete branch-name
```

### Stack Operations
```bash
# View current stack
gt log short

# Restack branch on parent
gt restack

# Restack with conflict resolution
gt restack --continue

# Sync all branches
gt sync
```

### PR Management
```bash
# Submit single branch
gt submit

# Submit entire stack
gt submit --stack

# Merge PR
gt merge

# Merge with confirmation
gt merge --confirm

# Check branch info and PR status
gt branch info
```

## Complete Development Workflow

### 1. Feature Development
```bash
# Navigate to development worktree
cd worktrees/development

# Create feature branch with initial commit
gt create my-feature -am "feat: initial implementation

- Add core functionality
- Include tests and documentation
- Follow project standards"

# Track against main (automatic for new branches)
gt track --parent main
```

### 2. Iterative Development
```bash
# Make changes and commit
git add .
git commit -m "feat: enhance feature with additional functionality"

# Or create new branch for additional work
gt create feature-enhancement -am "feat: add enhancement to feature"

# View your stack
gt log short
```

### 3. PR Submission and Management
```bash
# Submit entire stack
gt submit --stack

# Check PR status
gt branch info

# If changes needed, make commits and resubmit
git add .
git commit -m "fix: address review feedback"
gt submit --stack
```

### 4. Merging and Cleanup
```bash
# Merge when ready (merges entire stack in order)
gt merge --confirm

# Sync and clean up merged branches
gt sync

# View remaining branches
gt log short
```

## Advanced Patterns

### Stack Reorganization
```bash
# Rename branch for clarity
gt rename feature-user-auth

# Restack if parent changed
gt restack

# Split work into multiple branches
gt create feature-auth-ui -am "feat: add authentication UI"
gt create feature-auth-api -am "feat: add authentication API"
```

### Conflict Resolution
```bash
# When restack has conflicts
gt restack
# Resolve conflicts in editor
git add .
gt restack --continue
```

### Branch Dependencies
```bash
# Create dependent branches
gt create feature-base -am "feat: base functionality"
gt create feature-extension -am "feat: extend base functionality"

# Graphite automatically manages dependencies
gt submit --stack
```

## Integration with Git Worktrees

### Worktree-Specific Setup
```bash
# In development worktree
cd worktrees/development

# Initialize Graphite (one-time)
gt init

# Configure trunk branch
gt repo init --trunk main
```

### Best Practices
1. **Always work in development worktree**
2. **Use descriptive branch names**
3. **Create atomic commits**
4. **Submit stacks regularly**
5. **Merge promptly when approved**
6. **Clean up with gt sync**

## Troubleshooting

### Common Issues
```bash
# Branch not tracked
gt track --parent main

# Conflicts during restack
gt restack
# Resolve conflicts
git add .
gt restack --continue

# PR submission failed
gt submit --stack --force

# Sync issues
gt sync --force
```

### Recovery Commands
```bash
# Reset branch to remote
git reset --hard origin/branch-name

# Recreate branch from main
gt create new-branch -am "feat: recreate feature"

# Force sync everything
gt sync --force --all
```

## Configuration Options

### Graphite Config
```bash
# Set default editor
gt config set editor "code --wait"

# Set merge strategy
gt config set merge.strategy "squash"

# Set auto-restack
gt config set restack.auto true
```

### Aliases (Optional)
```bash
# Add legacy aliases
gt aliases --legacy

# Custom aliases
gt aliases add gc "create"
gt aliases add gs "submit --stack"
gt aliases add gm "merge --confirm"
```

## Quality Gates

### Before Submission
- [ ] All tests pass (`bun test`)
- [ ] Build succeeds (`bun run build`)
- [ ] Integration tests pass
- [ ] Code follows standards
- [ ] Commit messages are descriptive

### Before Merge
- [ ] PR approved by reviewers
- [ ] CI/CD passes
- [ ] No merge conflicts
- [ ] Documentation updated
- [ ] Breaking changes documented

## Metrics and Monitoring

### Track Workflow Efficiency
- Time from branch creation to merge
- Number of restack operations needed
- PR approval time
- Conflict resolution frequency

### Success Indicators
- Clean linear history maintained
- Fast PR turnaround
- Minimal conflicts
- Consistent code quality
- Team adoption rate

## Team Collaboration

### Shared Standards
- Use conventional commit format
- Create descriptive branch names
- Submit stacks regularly
- Review PRs promptly
- Merge when approved

### Communication
- Link PRs in team chat
- Document breaking changes
- Share workflow improvements
- Provide feedback on process

This Graphite workflow provides professional-grade development experience with clean history, efficient PR management, and seamless team collaboration.
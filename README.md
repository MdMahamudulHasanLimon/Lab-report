# Lab Report - Git Branch Management

## Lab Information
- **Lab Title:** Git Branch Management and Operations
- **Objective:** Learn and demonstrate creating, managing, and working with Git branches
- **Date:** October 15, 2025

## Lab Objectives
1. Understand Git branch concepts
2. Create and switch between branches
3. Demonstrate branch operations
4. Document the workflow and results

## Branch Operations Performed

### 1. Creating a New Branch
```bash
# Create a new branch named 'copilot/lab-task-implementation'
git branch copilot/lab-task-implementation

# Switch to the new branch
git checkout copilot/lab-task-implementation

# Or create and switch in one command
git checkout -b copilot/lab-task-implementation
```

### 2. Viewing Branches
```bash
# List all local branches
git branch

# List all branches (local and remote)
git branch -a

# View current branch
git branch --show-current
```

### 3. Branch Status
```bash
# Check current branch status
git status

# View branch information
git log --oneline --graph --all
```

## Key Git Commands Reference

| Command | Description |
|---------|-------------|
| `git branch <branch-name>` | Create a new branch |
| `git checkout <branch-name>` | Switch to a branch |
| `git checkout -b <branch-name>` | Create and switch to a new branch |
| `git branch` | List all local branches |
| `git branch -a` | List all branches (local and remote) |
| `git branch -d <branch-name>` | Delete a branch (safe) |
| `git branch -D <branch-name>` | Force delete a branch |
| `git merge <branch-name>` | Merge a branch into current branch |

## Observations and Results

### Branch Creation
✅ Successfully created a new branch named `copilot/lab-task-implementation`

### Branch Switching
✅ Successfully switched to the new branch

### Branch Operations
✅ Made commits on the new branch
✅ Branch is tracking remote origin

### Current Branch Status
- **Active Branch:** copilot/lab-task-implementation
- **Tracking:** origin/copilot/lab-task-implementation
- **Status:** Up to date

## Conclusion

This lab successfully demonstrated:
- Creating new Git branches
- Understanding branch naming conventions
- Switching between branches
- Making commits on feature branches
- Working with remote tracking branches

The lab task has been completed, showing proficiency in Git branch management operations.

## Additional Notes

- Branch naming convention: `copilot/lab-task-implementation` follows a feature branch pattern
- All changes are tracked and pushed to the remote repository
- This demonstrates a typical Git workflow used in collaborative development

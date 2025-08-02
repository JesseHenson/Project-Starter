# Project Setup Guide

## Overview
Complete guide for setting up a new development environment using this project starter template.

## Prerequisites
- Git installed and configured
- Modern terminal (zsh, bash, or similar)
- Code editor (VS Code recommended for Cursor integration)

## Step-by-Step Setup

### 1. Copy Project Template
```bash
# Copy the starter template to your new project
cp -r "Project Starter"/* /path/to/your/new/project/
cd /path/to/your/new/project/
```

### 2. Initialize Git Repository
```bash
# Initialize git (if not already done)
git init
git add .
git commit -m "feat: initial project setup from starter template"

# Connect to remote repository
git remote add origin your-repo-url
git push -u origin main
```

### 3. Choose Your Tech Stack

#### For Python Projects
```bash
# Install uv (check docs/package-manager.md for latest)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment
uv venv
source .venv/bin/activate  # Unix/macOS

# Initialize project
uv init
```

#### For Node.js Projects
```bash
# Install pnpm globally
npm install -g pnpm

# Initialize project
pnpm init
pnpm install
```

### 4. Customize Documentation
1. **Update** `docs/deployment_guide.md` with your specific platform details
2. **Modify** `docs/package_manager.md` if using different tools
3. **Customize** `docs/testing_strategy.md` for your testing approach
4. **Remove** sections in docs that don't apply to your project

### 5. Set Up Development Workflow
```bash
# Create your first feature branch
git checkout -b cursor/feature/initial-setup

# Make your first changes
# ... edit files ...

# Commit using conventional commits
git add .
git commit -m "feat: customize project documentation for [PROJECT_NAME]"
git push -u origin cursor/feature/initial-setup
```

### 6. Configure Development Environment

#### Environment Variables
```bash
# Create .env file (add to .gitignore)
touch .env

# Add required variables (see docs/deployment_guide.md)
echo "NODE_ENV=development" >> .env
echo "DATABASE_URL=your_local_db_url" >> .env
```

#### IDE Setup (VS Code/Cursor)
1. Install recommended extensions for your stack
2. Configure settings for the project
3. Set up debugging configuration
4. Configure linting and formatting

## Common Next Steps

### Add Dependencies
```bash
# Python with uv
uv add requests fastapi uvicorn
uv add --dev pytest black ruff

# Node.js with pnpm
pnpm add react react-dom
pnpm add -D typescript @types/react vite
```

### Set Up Testing
```bash
# Python
uv run pytest --version

# Node.js
pnpm test
```

### Configure CI/CD
1. Set up GitHub Actions (see docs/deployment_guide.md)
2. Configure deployment pipeline
3. Set up environment variables in CI

## Common Issues

### Permission Errors
```bash
# Fix permission issues with uv
chmod +x ~/.cargo/bin/uv

# Or reinstall uv
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Package Installation Issues
```bash
# Clear npm/pnpm cache
pnpm store prune
rm -rf node_modules pnpm-lock.yaml
pnpm install

# Clear uv cache
uv cache clean
rm uv.lock
uv sync
```

### Git Issues
```bash
# Reset if initial commit went wrong
git reset --soft HEAD~1
git add .
git commit -m "feat: initial project setup"
```

## Related Resources
- [Git Workflow](../../docs/git_workflow.md) - Branch strategy and commands
- [Package Manager](../../docs/package_manager.md) - Detailed setup instructions
- [Testing Strategy](../../docs/testing_strategy.md) - Testing setup and patterns
- [Deployment Guide](../../docs/deployment_guide.md) - Platform-specific deployment

## Success Checklist
- [ ] Project template copied successfully
- [ ] Git repository initialized and connected
- [ ] Package manager set up (uv or pnpm)
- [ ] Documentation customized for your project
- [ ] Development branch created
- [ ] Environment variables configured
- [ ] Dependencies installed
- [ ] Tests running
- [ ] Ready to start feature development
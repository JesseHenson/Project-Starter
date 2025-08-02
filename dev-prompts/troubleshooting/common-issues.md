# Common Development Issues

## Overview
Solutions to frequently encountered problems when using this project starter template.

## Package Management Issues

### uv (Python) Issues

#### Installation Problems
```bash
# Issue: uv command not found
# Solution: Add to PATH or reinstall
export PATH="$HOME/.cargo/bin:$PATH"
source ~/.bashrc  # or ~/.zshrc

# Alternative: Reinstall uv
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### Virtual Environment Issues
```bash
# Issue: Virtual environment not activating
# Solution: Check activation command
source .venv/bin/activate  # Unix/macOS
# NOT: source .venv/Scripts/activate (Windows only)

# Issue: Package not found after installation
# Solution: Ensure virtual environment is active
which python  # Should show .venv/bin/python
uv sync  # Reinstall all dependencies
```

#### Lock File Issues
```bash
# Issue: Dependency conflicts
# Solution: Clear cache and regenerate lock file
uv cache clean
rm uv.lock
uv sync

# Issue: Different uv versions
# Solution: Use consistent uv version across team
uv --version
# Update in CI/CD to match local version
```

### pnpm (Node.js) Issues

#### Installation Problems
```bash
# Issue: pnpm command not found
# Solution: Install globally
npm install -g pnpm
# or use corepack (Node.js 16+)
corepack enable
corepack prepare pnpm@latest --activate

# Issue: Permission errors
# Solution: Fix npm permissions or use nvm
nvm use node  # if using nvm
```

#### Module Resolution Issues
```bash
# Issue: Module not found errors
# Solution: Clear cache and reinstall
pnpm store prune
rm -rf node_modules pnpm-lock.yaml
pnpm install

# Issue: Peer dependency warnings
# Solution: Install peer dependencies explicitly
pnpm add react react-dom  # if using React libraries
```

## Git Workflow Issues

### Branch Management
```bash
# Issue: Can't switch branches with uncommitted changes
# Solution: Stash changes
git stash push -m "work in progress"
git checkout main
git stash pop  # when ready to continue

# Issue: Branch doesn't exist remotely
# Solution: Push new branch with upstream
git push -u origin cursor/feature/new-feature

# Issue: Remote branch deleted but local still exists
# Solution: Clean up tracking branches
git remote prune origin
git branch -d old-branch-name
```

### Merge Conflicts
```bash
# Issue: Merge conflicts during rebase
# Solution: Resolve step by step
git status  # See conflicted files
# Edit files to resolve conflicts
git add resolved-file.js
git rebase --continue

# Issue: Complex conflicts
# Solution: Use merge tool
git mergetool
# or abort and try merge instead of rebase
git rebase --abort
git merge origin/main
```

### Commit Issues
```bash
# Issue: Wrong commit message
# Solution: Amend last commit
git commit --amend -m "correct message"

# Issue: Committed wrong files
# Solution: Reset and recommit
git reset --soft HEAD~1
git reset unwanted-file.js
git commit -m "correct commit"
git add unwanted-file.js
git commit -m "separate commit for other changes"
```

## Testing Issues

### Python Testing (pytest)
```bash
# Issue: Tests not discovered
# Solution: Check pytest configuration
# Ensure test files start with test_ or end with _test.py
# Check pytest.ini or pyproject.toml configuration

# Issue: Import errors in tests
# Solution: Install package in development mode
uv add --dev -e .
# or adjust PYTHONPATH
export PYTHONPATH="${PYTHONPATH}:$(pwd)/src"

# Issue: Async test failures
# Solution: Use pytest-asyncio
uv add --dev pytest-asyncio
# Mark async tests properly
@pytest.mark.asyncio
async def test_async_function():
    result = await my_async_function()
    assert result == expected
```

### JavaScript Testing (Vitest)
```bash
# Issue: Tests not running
# Solution: Check test script and config
pnpm test  # Should run vitest
# Check vite.config.ts has test configuration

# Issue: DOM not available in tests
# Solution: Configure jsdom environment
# In vite.config.ts:
test: {
  environment: 'jsdom',
  setupFiles: ['./src/test/setup.ts']
}

# Issue: Module mocking not working
# Solution: Use vi.mock syntax
import { vi } from 'vitest'
vi.mock('./api', () => ({
  fetchUser: vi.fn()
}))
```

## Deployment Issues

### Build Failures
```bash
# Issue: Build fails in production but works locally
# Solution: Check environment differences
# 1. Environment variables
# 2. Node.js/Python version differences
# 3. Dependencies (dev vs production)
# 4. File path case sensitivity

# Issue: Memory issues during build
# Solution: Increase memory limit
NODE_OPTIONS="--max-old-space-size=4096" npm run build
# or for Python
export PYTHONMAXMEMORY=4096

# Issue: TypeScript errors in production
# Solution: Fix type issues or adjust tsconfig
# Check tsconfig.json strict settings
# Ensure all types are properly defined
```

### Runtime Errors
```bash
# Issue: Application crashes on startup
# Solution: Check logs and environment
# 1. Verify environment variables are set
# 2. Check database connection
# 3. Verify port binding
# 4. Check file permissions

# Issue: 404 errors for SPA routes
# Solution: Configure server for client-side routing
# Vercel: add rewrites to vercel.json
# Netlify: add _redirects file
# Express: serve index.html for all routes
```

### Database Connection Issues
```bash
# Issue: Database connection timeout
# Solution: Check connection string and network
# 1. Verify database URL format
# 2. Check database provider status
# 3. Verify IP allowlisting
# 4. Test connection locally

# Issue: Migration failures
# Solution: Check migration state
# For SQLAlchemy:
alembic current
alembic history
# For Prisma:
npx prisma migrate status
npx prisma db push  # if in development
```

## Environment Setup Issues

### IDE/Editor Issues
```bash
# Issue: TypeScript not working in VS Code
# Solution: Configure workspace TypeScript
# 1. Install TypeScript extension
# 2. Set workspace TypeScript version
# 3. Check tsconfig.json paths
# 4. Restart TypeScript server (Cmd+Shift+P > TypeScript: Restart TS Server)

# Issue: ESLint not working
# Solution: Configure ESLint properly
# 1. Install ESLint extension
# 2. Check .eslintrc.js configuration
# 3. Verify ESLint is installed as dev dependency
# 4. Check workspace settings
```

### Environment Variables
```bash
# Issue: Environment variables not loading
# Solution: Check .env file location and syntax
# 1. Ensure .env is in project root
# 2. No spaces around = sign
# 3. Use quotes for values with spaces
# 4. Restart development server after changes

# Issue: Different environments have different variables
# Solution: Use environment-specific files
# .env.local (local development)
# .env.staging (staging environment)
# .env.production (production environment)
```

## Performance Issues

### Slow Build Times
```bash
# Issue: Slow Python builds
# Solution: Optimize uv configuration
# Use uv's built-in caching
uv cache info
# Consider using uv's pre-built wheels

# Issue: Slow Node.js builds
# Solution: Optimize build process
# 1. Use pnpm for faster installs
# 2. Enable build caching
# 3. Optimize webpack/vite configuration
# 4. Use build cache in CI/CD
```

### Slow Test Execution
```bash
# Issue: Slow Python tests
# Solution: Run tests in parallel
uv run pytest -n auto  # requires pytest-xdist

# Issue: Slow JavaScript tests
# Solution: Configure Vitest for performance
# In vite.config.ts:
test: {
  pool: 'threads',
  poolOptions: {
    threads: {
      singleThread: false
    }
  }
}
```

## Debugging Tips

### General Debugging
```bash
# Enable verbose logging
export DEBUG=*  # Node.js
export PYTHONPATH=src LOGLEVEL=debug  # Python

# Check process and ports
lsof -i :3000  # Check what's using port 3000
ps aux | grep node  # Check running Node processes
ps aux | grep python  # Check running Python processes
```

### Network Issues
```bash
# Test API endpoints
curl -X GET http://localhost:8000/health
curl -X POST http://localhost:8000/api/test -H "Content-Type: application/json" -d '{"test": true}'

# Check DNS resolution
nslookup yourdomain.com
dig yourdomain.com
```

## Getting Help

### When to Ask for Help
1. **After trying documented solutions** above
2. **With specific error messages** and steps to reproduce
3. **Including environment details** (OS, versions, etc.)
4. **With relevant logs** and configuration files

### Information to Include
- Operating system and version
- Node.js/Python version
- Package manager versions (uv, pnpm)
- Error messages (full stack traces)
- Steps to reproduce the issue
- What you've already tried

### Useful Commands for Debugging
```bash
# System information
uname -a  # System info
node --version  # Node.js version
uv --version  # uv version
pnpm --version  # pnpm version

# Project information
git status  # Git state
git log --oneline -10  # Recent commits
ls -la  # File permissions
env | grep -E "(NODE|PYTHON|PATH)"  # Environment variables
```

## Related Resources
- [Package Manager Guide](../../docs/package_manager.md) - Setup and configuration
- [Git Workflow](../../docs/git_workflow.md) - Branch management and commands
- [Testing Strategy](../../docs/testing_strategy.md) - Testing setup and best practices
- [Deployment Guide](../../docs/deployment_guide.md) - Platform-specific deployment issues
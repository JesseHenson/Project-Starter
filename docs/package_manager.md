# Package Manager Guide - August 2025

## Python: uv (Preferred)

### Installation
```bash
# Install uv (check for latest method)
curl -LsSf https://astral.sh/uv/install.sh | sh
# or
pip install uv
```

### Project Setup
```bash
# Create new project
uv init my-project
cd my-project

# Initialize existing project
uv init

# Create virtual environment
uv venv

# Activate virtual environment
source .venv/bin/activate  # Unix/macOS
# or
.venv\Scripts\activate     # Windows
```

### Dependency Management
```bash
# Add dependencies
uv add requests pandas numpy

# Add development dependencies
uv add --dev pytest black ruff mypy

# Add from requirements.txt
uv add -r requirements.txt

# Remove dependencies
uv remove requests

# Update dependencies
uv sync
```

### Running Commands
```bash
# Run Python script
uv run python script.py

# Run module
uv run -m pytest

# Run with specific Python version
uv run --python 3.12 script.py
```

### Configuration Files
```toml
# pyproject.toml
[project]
name = "my-project"
version = "0.1.0"
description = ""
dependencies = [
    "requests>=2.31.0",
    "pandas>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
    "mypy>=1.0.0",
]

[tool.uv]
dev-dependencies = [
    "pytest>=7.0.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
]
```

## Node.js: Current Best Practices (2025)

### Package Manager Priority (verify current status)
1. **pnpm** (preferred for performance and disk efficiency)
2. **yarn** (if team already uses it)
3. **npm** (fallback, comes with Node.js)

### pnpm Commands
```bash
# Install pnpm
npm install -g pnpm

# Project setup
pnpm init
pnpm install

# Add dependencies
pnpm add react react-dom
pnpm add -D typescript @types/react

# Scripts
pnpm run dev
pnpm run build
pnpm run test

# Update dependencies
pnpm update
```

### Package.json Best Practices
```json
{
  "name": "my-react-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@typescript-eslint/eslint-plugin": "^7.0.0",
    "@typescript-eslint/parser": "^7.0.0",
    "@vitejs/plugin-react": "^4.3.0",
    "eslint": "^8.57.0",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.7",
    "typescript": "^5.2.0",
    "vite": "^5.3.0",
    "vitest": "^1.6.0"
  }
}
```

### Modern React/Node Stack (verify current status)
- **Build Tool**: Vite (preferred over Webpack for speed)
- **Framework**: Next.js 14+ with App Router
- **Testing**: Vitest (preferred over Jest for Vite projects)
- **Linting**: ESLint with TypeScript support
- **Formatting**: Prettier
- **Type Checking**: TypeScript 5.x

### Lock Files
- **Python (uv)**: `uv.lock`
- **Node (pnpm)**: `pnpm-lock.yaml`
- **Always commit lock files** to ensure reproducible builds

### Environment Management
```bash
# Python with uv
echo "python-version = '3.12'" >> .uvrc

# Node with .nvmrc
echo "20.15.0" > .nvmrc  # Use current LTS
nvm use  # if using nvm
```

### Common Issues & Solutions

#### uv Issues
```bash
# Clear cache
uv cache clean

# Reinstall dependencies
rm uv.lock
uv sync

# Check Python versions
uv python list
```

#### pnpm Issues
```bash
# Clear cache
pnpm store prune

# Reinstall node_modules
rm -rf node_modules pnpm-lock.yaml
pnpm install
```

### Security Best Practices
- Regularly audit dependencies: `uv audit` / `pnpm audit`
- Keep dependencies updated
- Use exact versions for critical dependencies
- Review dependency licenses before adding

### Performance Tips
- Use `uv` for Python (faster than pip)
- Use `pnpm` for Node.js (faster, more efficient than npm)
- Enable caching in CI/CD pipelines
- Use `--frozen-lockfile` in production builds
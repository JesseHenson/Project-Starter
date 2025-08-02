# Project Starter Template

A comprehensive development starter template for Cursor AI that includes standardized workflows, documentation, and AI agent guidelines for modern software development.

## Purpose

This project serves as a **reusable foundation** that you can copy into any new project to instantly set up:

- ✅ **Standardized development workflows** (Git, testing, deployment)
- ✅ **Package manager best practices** (uv for Python, pnpm for Node.js)
- ✅ **AI agent guidelines** for consistent code assistance
- ✅ **Documentation templates** for quick project setup
- ✅ **Development prompts** for common tasks and guides

## What's Included

### 📁 Documentation (`docs/`)
- **`git_workflow.md`** - Branch strategy, conventional commits, and Git best practices
- **`package_manager.md`** - Modern package management with uv (Python) and pnpm (Node.js)
- **`testing_strategy.md`** - Comprehensive testing setup with pytest and Vitest
- **`deployment_guide.md`** - Deployment template for various platforms

### 🤖 AI Configuration (`.cursor/`)
- **Modern `.mdc` rules** following 2025 best practices
- **Core rules** (`.cursor/index.mdc`) for project-wide standards
- **Context-specific rules** (`.cursor/rules/*.mdc`) for domain expertise
- **Token-optimized** for maximum AI performance

### 💡 Development Prompts (`dev-prompts/`)
- **Quick start guides** for new team members
- **Feature implementation examples**
- **Deployment and setup instructions**
- **Common troubleshooting guides**

### 🧠 Memory Bank (`memory-bank/`)
- **Persistent AI context** across chat sessions
- **Project knowledge** that survives conversation restarts
- **Structured documentation** for consistent AI assistance
- **Best practices from 2025** community research

## How to Use

### 1. Copy to New Project
```bash
# Copy this entire directory structure to your new project
cp -r "Project Starter"/* /path/to/your/new/project/
```

### 2. Customize Documentation
- Update `docs/deployment_guide.md` with your specific deployment setup
- Modify `docs/` files to match your project's tech stack
- Add project-specific documentation as needed

### 3. Set Up Development Environment
Follow the guides in the `docs/` folder to set up:
- Package management with modern tools
- Git workflow with branch conventions
- Testing strategy appropriate for your stack
- Deployment pipeline

### 4. Use AI-Powered Development
The modern `.cursor/` configuration ensures that AI agents:
- Follow your established conventions automatically
- Load context-specific rules only when relevant
- **Read memory bank** for persistent project context
- Reference the correct documentation efficiently
- Use the `dev-prompts/` folder for guidance examples
- Maintain consistency with optimized token usage

## Key Benefits

### 🚀 **Faster Project Setup**
- Skip the "how do we structure this?" discussions
- Start with proven patterns and conventions
- Focus on building features, not configuring tools

### 🎯 **Consistent Development**
- Standardized Git workflows across all projects
- Modern package management practices
- Comprehensive testing strategies

### 🤖 **AI-Optimized Workflow**
- Modern `.mdc` rules format for maximum efficiency
- Context-aware rule activation based on file patterns
- Token-optimized for better AI performance
- Consistent code style and patterns

### 📚 **Knowledge Sharing**
- New team members can reference standardized docs
- AI agents provide consistent guidance
- Best practices are documented and enforced

## Customization

### For Different Tech Stacks
- **Frontend Projects**: Keep Node.js/pnpm sections, remove Python
- **Backend Projects**: Keep Python/uv sections, add your specific frameworks
- **Full-Stack**: Use both package managers as needed
- **Mobile/Desktop**: Adapt package management sections for your tools

### For Different Teams
- Modify git workflow conventions in `docs/git_workflow.md`
- Update testing strategies in `docs/testing_strategy.md`
- Customize deployment guides for your infrastructure
- Add team-specific prompts to `dev-prompts/`

## Philosophy

This starter embodies modern development principles:

- **Code-first approach** - Prefer programmatic solutions over GUI tools
- **Automation** - Minimize manual, repetitive tasks
- **Documentation as code** - Keep docs close to the codebase
- **AI-assisted development** - Leverage AI for consistency and efficiency
- **Best practices by default** - Start with proven patterns

## Contributing

When you improve this starter template:

1. Test changes across different project types
2. Update documentation to reflect new best practices
3. Ensure AI agent rules remain effective
4. Consider backward compatibility for existing projects

---

**Ready to start building?** Copy this template, customize the docs for your project, and let the AI agents help you maintain consistency while you focus on creating great software.
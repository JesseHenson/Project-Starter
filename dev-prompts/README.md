# Development Prompts

## Purpose: HOW (Instructions & Procedures)

This folder contains **step-by-step instructions**, templates, and procedural knowledge for common development tasks. It focuses on **HOW to do things** rather than project context.

> **Note**: For project context and state (WHAT), see `memory-bank/` folder instead.

## Organization

### 📁 Folders
- **`quick-start/`** - Getting started guides for new team members
- **`deployment/`** - Deployment procedures and guides
- **`features/`** - Feature implementation examples and patterns
- **`troubleshooting/`** - Common issues and solutions
- **`code-patterns/`** - Reusable code patterns and best practices
- **`api-examples/`** - API usage examples and integration guides

## Clear System Separation

### dev-prompts/ = HOW (Instructions)
- ✅ **Step-by-step procedures** for common tasks
- ✅ **Templates** for recurring development needs  
- ✅ **Research findings** and knowledge artifacts
- ✅ **Troubleshooting guides** and solutions
- ✅ **Code patterns** and best practices

### memory-bank/ = WHAT (Context)
- ✅ **Project state** and current work
- ✅ **Business decisions** and architecture choices
- ✅ **Active work** tracking and progress
- ✅ **Project knowledge** that AI loads each session

## Usage Guidelines

### For AI Agents
- **Reference** existing prompts for HOW to do tasks
- **Load memory bank** first for WHAT you're working on
- **Update** prompts when new procedures are established
- **Create** new prompts for recurring guidance needs
- **Capture research** findings as knowledge artifacts

### For Developers
- **Check** relevant prompts before starting procedures
- **Update** prompts when discovering better approaches
- **Add** new prompts for complex procedures you've solved
- **Share** patterns that work well for the team

## Prompt Template

When creating new prompts, use this structure:

```markdown
# [Task Title]

## Overview
Brief description of what this guide covers.

## Prerequisites
- List any requirements
- Dependencies that must be met
- Previous steps that should be completed

## Step-by-Step Instructions
1. Clear, actionable steps
2. Include code examples
3. Explain key concepts
4. Provide context for decisions

## Common Issues
- Expected problems and solutions
- Error messages and fixes
- Tips for troubleshooting

## Related Resources
- Link to relevant documentation
- Related prompts in this folder
- External resources if needed
```

## Maintenance

### Regular Updates
- Review prompts monthly for accuracy
- Update when tools or processes change
- Remove outdated information
- Add new patterns as they emerge

### Quality Standards
- Test all code examples
- Verify external links work
- Keep examples simple but complete
- Include error handling where appropriate

## Integration with Memory Bank

### Session Start Pattern
```
1. Load memory-bank/ for WHAT (project context)
2. Reference dev-prompts/ for HOW (when instructions needed)
3. Update memory-bank/ with new decisions
4. Update dev-prompts/ with new procedures/research
```

### Content Guidelines
- **dev-prompts/**: Procedural knowledge that applies across projects
- **memory-bank/**: Project-specific context and current state
- **docs/**: Detailed reference documentation
- When in doubt: Instructions go in dev-prompts, context goes in memory-bank
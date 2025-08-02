# Cursor Rules Best Practices - 2025 Update

## Overview
Based on research of current Cursor AI best practices, this project has been updated to use the modern `.cursor/rules` approach with `.mdc` files instead of the legacy `.cursorrules` format.

## Key Best Practices Discovered

### 1. Modern File Structure
- **Use**: `.cursor/index.mdc` for core project rules
- **Use**: `.cursor/rules/*.mdc` for context-specific rules
- **Avoid**: Legacy `.cursorrules` file

### 2. YAML Frontmatter Format
All `.mdc` files must start with YAML frontmatter:
```yaml
---
description: Brief description of what this rule covers
globs: "file patterns this rule applies to"
alwaysApply: true/false
---
```

### 3. Concise and Action-Oriented
- Keep rules under 100 lines for optimal token usage
- Use direct commands, not explanations
- Reference documentation for details
- Be terse and expert-focused

### 4. Token Efficiency
- Minimize context to maximize AI performance
- Only load relevant rules based on file context
- Separate concerns into focused rule files
- Reference external docs rather than embedding details

## Updated Structure

### Core Rules (`.cursor/index.mdc`)
- Always applies to all files
- Contains essential project conventions
- References primary documentation
- Defines dev-prompts usage patterns

### Context-Specific Rules (`.cursor/rules/`)
- `documentation.mdc` - Activates when editing docs or markdown
- `package-management.mdc` - Activates for dependency files
- `testing.mdc` - Activates when working with test files

## Benefits of New Approach

### For AI Performance
- Reduced token usage means more context for code understanding
- Relevant rules only load when needed
- Clearer, more actionable guidance
- Better consistency across development tasks

### For Development Team
- Rules are discoverable and organized by domain
- Easy to update specific areas without affecting others
- Clear separation of concerns
- Automatic activation based on file context

## Migration from Legacy Rules

### What Changed
1. **File Format**: Moved from `.cursor/rules` text file to `.cursor/index.mdc`
2. **Structure**: Added YAML frontmatter and reorganized content
3. **Organization**: Split domain-specific rules into separate files
4. **Content**: Made rules more concise and action-oriented

### What Stayed the Same
- Core development principles
- Git workflow conventions
- Documentation references
- dev-prompts folder usage

## How Cursor Uses These Rules

### Rule Activation
1. **Global Rules** (`.cursor/index.mdc`): Always active
2. **Context Rules** (`.cursor/rules/*.mdc`): Active when file patterns match

### Performance Impact
- Fewer tokens consumed by irrelevant rules
- More capacity for code understanding and generation
- Better context-aware assistance
- Faster response times

## Best Practices for Custom Rules

### Writing Effective Rules
1. **Be Specific**: Use exact commands and patterns
2. **Be Concise**: Keep under 100 lines per file
3. **Reference Docs**: Point to documentation rather than embedding
4. **Use Examples**: Include brief, concrete examples
5. **Test Impact**: Monitor AI behavior after rule changes

### Organization Guidelines
1. **Single Responsibility**: One domain per rule file
2. **Clear Naming**: Use descriptive filenames
3. **Appropriate Globs**: Target specific file patterns
4. **Regular Updates**: Keep rules current with project evolution

## Examples from Research

### Cursor Employees' Approach
```markdown
DO NOT GIVE ME HIGH LEVEL SHIT, IF I ASK FOR FIX OR EXPLANATION, 
I WANT ACTUAL CODE OR EXPLANATION!!!

Be casual unless otherwise specified
Be terse
Suggest solutions that I didn't think about
Treat me as an expert
```

### Token-Optimized Rules
- Start with most important rules
- Use bullet points over paragraphs
- Eliminate redundancy across files
- Leverage markdown structure for clarity

## Implementation Recommendations

### For New Projects
1. Copy this project structure as a starting template
2. Customize `.cursor/index.mdc` for your specific needs
3. Add context-specific rules as your project grows
4. Reference your documentation structure

### For Existing Projects
1. Audit current `.cursorrules` effectiveness
2. Split into domain-specific files
3. Add YAML frontmatter and glob patterns
4. Test with actual development tasks

## References

- [Kirill Markin's Comprehensive Guide](https://kirill-markin.com/articles/cursor-ide-rules-for-ai/)
- [Cursor Employee Rules Examples](https://levelup.gitconnected.com/rules-for-ai-from-cursor-employees-and-more-e903b1dc5887)
- [Modern .mdc File Patterns](https://forum.cursor.com/t/how-to-force-your-cursor-ai-agent-to-always-follow-your-rules/80199)
- [Rule Organization Framework](https://solosalon.clinamenic.com/cursor-rules-framework)

## Continuous Improvement

### Monitor Effectiveness
- Track how well AI follows new rules
- Measure development speed improvements
- Note any confusion or inconsistencies
- Adjust based on team feedback

### Regular Updates
- Review rules monthly for relevance
- Update when tools or patterns change
- Remove outdated information
- Add new patterns as they emerge
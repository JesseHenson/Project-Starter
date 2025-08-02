# Memory Bank Usage Guide

## Overview
The memory bank provides persistent context for AI conversations, eliminating the need to re-explain project details in every chat session.

## Quick Commands

### Starting New Chats
```
Read memory bank
```
or
```
Get up to speed with this project
```

### During Development
```
Update memory bank with [new decision/pattern]
```

### Planning Mode
```
PLAN - enter planning mode with memory context
```

### Implementation Mode
```
ACT - execute with full project awareness
```

## Memory Bank Files

### Core Files (Always Present)
- **`projectbrief.md`** - Project overview, requirements, goals
- **`systemPatterns.md`** - Architecture decisions, patterns used
- **`techContext.md`** - Technologies, tools, development setup
- **`activeContext.md`** - Current work, recent decisions
- **`progress.md`** - Completed items, known issues, next steps
- **`productContext.md`** - Why project exists, business context

### File Size Guidelines
- Keep each file **under 200 lines** for optimal token usage
- Use bullet points and structured formatting
- Focus on decisions and reasoning, not just facts
- Date important changes for context tracking

## Best Practices

### When Starting Work
1. **Always begin**: "Read memory bank"
2. **Let AI load context** before asking questions
3. **Reference memory** when making decisions
4. **Ask specific questions** after context is loaded

### During Development
- **Update activeContext.md** after major decisions
- **Add new patterns** to systemPatterns.md
- **Track progress** in progress.md
- **Document reasoning** behind technical choices

### When Finishing Sessions
- **Update memory bank** with new learnings
- **Capture decisions** made during the session
- **Note any new patterns** discovered
- **Update progress** status

## Example Workflows

### New Feature Development
```
1. "Read memory bank and review current progress"
2. "PLAN mode - design the user authentication feature"
3. "ACT mode - implement the login system"
4. "Update memory bank with authentication patterns used"
```

### Bug Fixing
```
1. "Read memory bank for context on this error"
2. "Review systemPatterns.md for error handling approach"
3. "Fix the bug following established patterns"
4. "Update progress.md with bug resolution"
```

### Research Sessions
```
1. "Read memory bank for current tech stack"
2. "Research best practices for [specific topic]"
3. "Capture findings in dev-prompts/[relevant-folder]"
4. "Update techContext.md with new tool decisions"
```

## System Integration

### Memory Bank = WHAT (Context)
- **Project state** and current work
- **Business decisions** and architecture choices  
- **Active work** tracking and progress
- **Project knowledge** that AI loads each session
- **Persistent context** across conversations

### Dev-Prompts = HOW (Instructions)
- **Step-by-step procedures** for common tasks
- **Templates** for recurring development needs
- **Research findings** and knowledge artifacts
- **Troubleshooting guides** and solutions
- **Code patterns** and best practices

### Clear Usage Pattern
```
Session Start:
1. Load memory-bank/ for WHAT (project context)
2. Reference dev-prompts/ for HOW (when instructions needed)
3. Update memory-bank/ with new decisions
4. Update dev-prompts/ with new procedures/research
```

## Troubleshooting

### Memory Bank Not Loading
- Check that files exist in `memory-bank/` folder
- Ensure `.cursor/rules/memory-bank.mdc` is present
- Try "Read all files in memory-bank folder"

### Context Getting Stale
- Review and update `activeContext.md` regularly
- Archive completed items from `progress.md`
- Keep files under 200 lines for efficiency

### Inconsistent AI Responses
- Ensure memory bank is read at start of conversations
- Update files when project direction changes
- Use consistent language across memory files

## Advanced Usage

### Team Collaboration
- Share memory bank files via git
- Review memory bank during onboarding
- Update collectively during team decisions

### Cross-Project Learning
- Extract common patterns to separate templates
- Reference successful patterns from other projects
- Build institutional knowledge over time

## Success Indicators
- ✅ Less time explaining project context
- ✅ More consistent AI responses
- ✅ Faster onboarding for new team members
- ✅ Better decision tracking and continuity
- ✅ Improved project velocity
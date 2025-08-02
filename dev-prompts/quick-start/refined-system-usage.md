# Refined System Usage Guide

## Overview
The system has been refined with clear separation between context and instructions for maximum efficiency and clarity.

## Two-System Architecture

### 🧠 memory-bank/ = WHAT (Project Context)
**Purpose**: Persistent project knowledge that AI loads automatically
**Content**: 
- Current project state and active work
- Business decisions and architecture choices
- Progress tracking and project knowledge
- Technologies and patterns in use

**Usage**: Load first in every conversation
```
Read memory bank
```

### 📋 dev-prompts/ = HOW (Instructions & Procedures)
**Purpose**: Step-by-step guidance and procedural knowledge
**Content**:
- Procedures for common development tasks
- Templates for recurring needs
- Research findings and knowledge artifacts
- Troubleshooting guides and solutions

**Usage**: Reference when you need HOW to do something
```
Check dev-prompts for deployment procedure
```

## Session Start Pattern

### 1. Context First (WHAT)
```
1. Load memory-bank/ for project awareness
2. Understand current state and active work
3. Review recent decisions and patterns
```

### 2. Instructions As Needed (HOW)
```
1. Reference dev-prompts/ for specific procedures
2. Follow step-by-step guides
3. Use templates and examples
```

### 3. Update Both Systems
```
1. Update memory-bank/ with new decisions/context
2. Update dev-prompts/ with new procedures/research
3. Keep both systems current and valuable
```

## Clear Decision Rules

### Add to memory-bank/ when:
- ✅ Making business or architecture decisions
- ✅ Changing project direction or focus
- ✅ Adding new technologies or patterns
- ✅ Tracking progress on current work
- ✅ Documenting project-specific context

### Add to dev-prompts/ when:
- ✅ Creating step-by-step procedures
- ✅ Capturing research findings
- ✅ Documenting troubleshooting solutions
- ✅ Building reusable templates
- ✅ Establishing code patterns

### When Unsure
Ask: **"Is this WHAT (context) or HOW (instruction)?"**
- **WHAT** → memory-bank/
- **HOW** → dev-prompts/

## Success Indicators

### System Working Well:
- ✅ AI loads project context quickly each session
- ✅ Clear separation between context and procedures
- ✅ No confusion about where information belongs
- ✅ Both systems stay current and valuable
- ✅ Faster development with better AI assistance

### Refinement Complete:
- ✅ Memory bank usage consolidated in memory-bank/usage-guide.md
- ✅ dev-prompts/ README clarifies HOW vs WHAT separation
- ✅ Cursor rules updated for clear boundaries
- ✅ Documentation reflects refined architecture
- ✅ Clear session workflow established
# Active Context

## Current Sprint/Focus
- **Primary Objective**: Create clean starter template with universal patterns only
- **Key Features Being Developed**: 
  - Deployment preferences reset to placeholders for maximum flexibility
  - Universal development patterns and best practices retained
  - Platform-agnostic configuration templates
  - Dynamic preference system available for any team's needs

## Recent Decisions
- **2025-01-XX**: Adopted modern `.cursor/index.mdc` format over legacy `.cursorrules`
- **2025-01-XX**: Implemented context-specific rules in `.cursor/rules/` directory
- **2025-01-XX**: Created research-to-dev-prompts pattern for knowledge capture
- **2025-01-XX**: Refined system separation - memory-bank/ for WHAT (context), dev-prompts/ for HOW (instructions)
- **2025-01-XX**: Consolidated memory bank usage into memory-bank/usage-guide.md
- **2025-01-XX**: Updated cursor rules for clearer boundaries between context and instructions
- **2025-01-XX**: Implemented dynamic project initialization with placeholder detection
- **2025-01-XX**: Created branch-based preference system for reusable templates
- **2025-01-XX**: Reset starter template to universal patterns with deployment flexibility
- **2025-01-XX**: Added memory bank system based on community best practices
- **2025-01-XX**: Implemented date-aware session initialization protocol
- **2025-01-XX**: Enhanced memory bank rules to include temporal context verification

## Next Priorities
1. Test memory bank integration with actual development workflows
2. Create additional dev-prompt examples for common scenarios
3. Document migration guide for existing projects
4. Add automated memory bank initialization scripts

## Open Questions
- Should memory bank files be auto-generated or manually maintained?
- How to balance memory bank file size with comprehensive context?
- Integration with MCP servers vs file-based approach?
- Best practices for team sharing of memory banks?

## Current Implementation Status
- ✅ Core memory bank structure created
- ✅ Memory bank rule (.cursor/rules/memory-bank.mdc) implemented
- ✅ Integration with core project rules
- ✅ Research documentation captured
- 🔄 Testing memory bank effectiveness in practice
- ⏳ Additional prompt templates
- ⏳ Documentation updates
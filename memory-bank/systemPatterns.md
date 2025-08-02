# System Architecture & Patterns

## Architecture Style
- **Template-based** project starter with modular components
- **Documentation-driven** development approach
- **AI-optimized** structure for consistent agent assistance

## Key Components
- **`.cursor/`** - AI rules and configuration with modern .mdc format
- **`docs/`** - Comprehensive project documentation and guides
- **`dev-prompts/`** - Reusable instruction templates and examples
- **`memory-bank/`** - Persistent context for AI sessions

## Design Patterns Used
- **Template Pattern**: Reusable project structure across different tech stacks
- **Strategy Pattern**: Context-specific rules that activate based on file patterns
- **Documentation as Code**: All guidance stored as versioned markdown files
- **Knowledge Capture Pattern**: Research findings stored as dev-prompts artifacts

## Technology Decisions
- **Rules Format**: Modern `.cursor/index.mdc` with YAML frontmatter (vs legacy .cursorrules)
- **Package Managers**: uv for Python (modern, fast), pnpm for Node.js (efficient, performant)
- **Testing**: pytest for Python, Vitest for JavaScript (modern, fast alternatives)
- **Documentation**: Markdown with consistent structure and cross-references
- **Memory System**: File-based memory bank for simplicity and portability

## File Organization Principles
- **Separation of Concerns**: Rules, docs, prompts, and memory in separate folders
- **Context-Aware Activation**: Rules only load when relevant to current work
- **Token Optimization**: Concise rules under 100 lines for better AI performance
- **Cross-References**: Use @ symbols and relative links for documentation connections

## Integration Patterns
- **Rules → Documentation**: Core rules reference detailed docs for specifics
- **Documentation → Prompts**: Complex procedures stored as dev-prompts
- **Memory Bank → All**: Persistent context across all components
- **Research → Knowledge**: Findings captured as reusable artifacts
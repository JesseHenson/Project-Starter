# Technology Context

## Deployment Preferences (To Be Configured)

### Frontend/Static Hosting: [CDN_PROVIDER]
- **Preferred**: [NETLIFY | VERCEL | CLOUDFLARE_PAGES]
- **Reasoning**: [DEPLOYMENT_REASONING]
- **CLI Tool**: [netlify-cli | vercel | wrangler]
- **Use Cases**: [PROJECT_TYPE_FRONTEND]
- **Alternative**: [ALTERNATIVE_FRONTEND_PLATFORM]

### Backend/API Hosting: [BACKEND_PROVIDER]
- **Preferred**: [CLOUDFLARE_WORKERS | RAILWAY | VERCEL | FLY_IO]
- **Reasoning**: [BACKEND_REASONING]
- **CLI Tool**: [wrangler | railway | vercel | fly]
- **Use Cases**: [PROJECT_TYPE_BACKEND]
- **Alternative**: [ALTERNATIVE_BACKEND_PLATFORM]

### Infrastructure & Services: [INFRASTRUCTURE_PROVIDER]
- **Domain Management**: [CLOUDFLARE | NAMECHEAP | GODADDY]
- **CDN**: [PLATFORM_CDN]
- **Analytics**: [ANALYTICS_PLATFORM]
- **Security**: [SECURITY_PROVIDER]
- **Additional Services**: [ADDITIONAL_SERVICES]

### Decision Logic (To Be Defined)
- **Primary Strategy**: [DEPLOYMENT_STRATEGY]
- **Technology Focus**: [TECH_FOCUS]
- **Scaling Approach**: [SCALING_STRATEGY]
- **Cost Optimization**: [COST_STRATEGY]

## Development Environment
- **Primary IDE**: Cursor AI with modern rules configuration
- **File Format**: Markdown for documentation, YAML frontmatter for rules
- **Version Control**: Git with conventional commit patterns

## Package Management
- **Python**: uv (modern, fast dependency management)
  - Virtual environments: `uv venv`
  - Dependencies: `uv add <package>`
  - Dev dependencies: `uv add --dev <package>`
- **Node.js**: pnpm (efficient, fast package manager)
  - Installation: `pnpm install`
  - Dependencies: `pnpm add <package>`
  - Dev dependencies: `pnpm add -D <package>`

## Testing Strategy
- **Python**: pytest with coverage, async support
- **JavaScript**: Vitest with React Testing Library
- **Test Structure**: 70% unit, 20% integration, 10% E2E
- **Coverage**: Target 80%+ code coverage

## AI Configuration
- **Rules Format**: `.cursor/index.mdc` (core) + `.cursor/rules/*.mdc` (context-specific)
- **Memory System**: File-based memory bank in `memory-bank/` folder
- **Token Optimization**: Rules under 100 lines, context-aware loading
- **Documentation**: Structured markdown with cross-references

## File Structure Standards
```
project/
├── .cursor/
│   ├── index.mdc           # Core rules
│   └── rules/              # Context-specific rules
├── docs/                   # Detailed documentation
├── dev-prompts/            # Instruction templates
├── memory-bank/            # Persistent AI context
└── [project files]
```

## Development Workflow
- **Branching**: `cursor/[type]/[description]` convention
- **Commits**: Conventional commit format
- **Documentation**: Update docs when behavior changes
- **Memory**: Update memory bank after major decisions
- **Prompts**: Capture research as dev-prompt artifacts

## Deployment Considerations
- **Platform Agnostic**: Template works with various deployment targets
- **Documentation**: Platform-specific guides in docs/deployment_guide.md
- **Environment**: Configuration through environment variables
- **Monitoring**: Health checks and logging patterns included
# Technology Context

## Deployment Preferences (Configured: 2025-01-XX)

### Frontend/Static Hosting
- **Preferred**: Netlify
- **Reasoning**: Excellent CDN performance, seamless build integration, great developer experience
- **CLI Tool**: netlify-cli
- **Use Cases**: Static sites, React/Vue/Angular apps, JAMstack applications
- **Alternative**: Vercel (for Next.js projects or when Vercel-specific features needed)

### Backend/API Hosting  
- **Preferred**: Cloudflare Workers
- **Reasoning**: Global edge deployment, serverless architecture, integrated with Cloudflare ecosystem
- **CLI Tool**: wrangler
- **Use Cases**: APIs, serverless functions, edge computing, microservices
- **Alternative**: Railway (for traditional server architecture or long-running processes)

### Infrastructure & Domain Management
- **Domain Management**: Cloudflare
- **CDN**: Cloudflare (API) + Netlify (frontend assets)
- **Analytics**: Cloudflare Analytics + Netlify Analytics
- **Security**: Cloudflare security suite (DDoS, WAF, SSL)
- **Additional Services**: Cloudflare Workers KV, R2 storage when needed

### Decision Logic
- **CDN-first**: If it can be served via CDN → Netlify
- **Edge-first**: If it needs computation → Cloudflare Workers  
- **Vercel exception**: Next.js projects or Vercel-specific features → Vercel
- **Traditional server**: Long-running processes or large dependencies → Railway/Fly.io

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
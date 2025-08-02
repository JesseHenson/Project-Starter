# Project Initialization Workflow

## Overview
This guide handles the initial setup when starting a new project from the Project Starter template.

## Automatic Detection
The AI will automatically detect placeholder patterns and guide you through preference selection.

## Preference Gathering Process

### 1. Placeholder Scan
AI checks for patterns like:
- `[PLATFORM_NAME]` - Deployment platforms
- `[PROJECT_TYPE]` - Application type
- `[TECH_STACK]` - Technology choices
- `[CDN_PROVIDER]` - Frontend hosting
- `[BACKEND_PROVIDER]` - API hosting

### 2. Current Research
AI performs web search for:
- 2025 best practices for detected categories
- Tool comparisons and recommendations
- Pricing and feature analysis
- Performance benchmarks

### 3. Smart Suggestions
Based on research, AI presents:
- Current top options with pros/cons
- Cost considerations
- Integration benefits
- Performance characteristics

### 4. Preference Capture
User provides preferences for:
- **Frontend/Static Hosting**: Where to deploy frontend apps
- **Backend/API Hosting**: Where to deploy APIs and backends
- **Infrastructure**: Domain, CDN, additional services
- **CLI Tools**: Preferred deployment tools

### 5. Memory Bank Update
Decisions stored in `memory-bank/techContext.md`:
```markdown
## Deployment Preferences (Configured: 2025-01-XX)

### Frontend/Static Hosting
- **Preferred**: Netlify
- **Reasoning**: Excellent CDN, easy setup, good for static sites
- **CLI Tool**: netlify-cli

### Backend/API Hosting  
- **Preferred**: Cloudflare Workers
- **Reasoning**: Serverless, global edge, integrated ecosystem
- **CLI Tool**: wrangler

### Infrastructure
- **Domain Management**: Cloudflare
- **CDN**: Cloudflare/Netlify
- **Additional Services**: Cloudflare Analytics, Workers KV
```

### 6. Documentation Update
All placeholders replaced with chosen tools:
- `docs/deployment_guide.md` updated
- `dev-prompts/deployment/*.md` updated
- Examples added for chosen platforms
- Alternative options preserved for reference

## Example Commands

### Start New Project
```
"Initialize this project with deployment preferences"
```

### Force Re-initialization
```
"Re-scan for placeholders and update preferences"
```

### Update Specific Category
```
"Update backend hosting preferences with current 2025 options"
```

## Common Preference Patterns

### Full-Stack Web Applications
- **Frontend**: Netlify (CDN-optimized)
- **Backend**: Cloudflare Workers (global edge)
- **Database**: Cloudflare D1 or external
- **Domain**: Cloudflare

### Static Sites + API
- **Frontend**: Netlify (static hosting)
- **API**: Cloudflare Workers (serverless)
- **CMS**: Headless CMS of choice
- **Domain**: Cloudflare

### Microservices Architecture
- **Frontend**: Netlify/Vercel
- **Services**: Cloudflare Workers (edge)
- **Gateway**: Cloudflare
- **Monitoring**: Cloudflare Analytics

## Success Indicators
- ✅ All placeholders replaced with specific tools
- ✅ Memory bank contains clear preferences
- ✅ Deployment guides updated with chosen platforms
- ✅ CLI commands ready for immediate use
- ✅ Alternative options documented for future reference
# Platform Deployment Setup

## Overview
Guide for setting up deployment using your configured platform preferences. This guide adapts to the platforms chosen during project initialization.

## Prerequisites
- Project code ready for deployment
- Platform accounts created for your chosen providers
- Environment variables identified  
- Database provider chosen (if needed)
- CLI tools installed for your platforms

## Platform Configurations

> **Note**: These will be automatically updated based on your project preferences. If you see placeholders like [CDN_PROVIDER], run the project initialization workflow.

### Frontend/Static Hosting: [CDN_PROVIDER]

#### Netlify Setup (if chosen)
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login and deploy
netlify login
netlify init
netlify deploy --prod
```

#### Cloudflare Pages Setup (if chosen)
```bash
# Install Wrangler CLI
npm install -g wrangler

# Login and create Pages project
wrangler login
wrangler pages create [project-name]
wrangler pages deploy dist
```

#### Vercel Setup (if chosen)
```bash
# Install Vercel CLI
npm install -g vercel

# Login and deploy
vercel login
vercel --prod
```

### Backend/API Hosting: [BACKEND_PROVIDER]

#### Cloudflare Workers Setup (if chosen)
```bash
# Install Wrangler CLI (if not installed)
npm install -g wrangler

# Login and create Worker
wrangler login
wrangler init [worker-name]
wrangler deploy
```

#### Railway Setup (if chosen)
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

#### Fly.io Setup (if chosen)
```bash
# Install Fly CLI
curl -L https://fly.io/install.sh | sh

# Login and deploy
fly auth login
fly launch
```

## Step-by-Step Deployment

### 1. Prepare Your Project
```bash
# Ensure all tests pass
npm test  # or uv run pytest

# Build the project
npm run build  # or uv run python -m build

# Test production build locally
npm run preview  # or uv run gunicorn main:app
```

### 2. Environment Variables Setup
```bash
# List required environment variables
# (Copy from your .env.example or docs/deployment_guide.md)

# For Vercel
vercel env add DATABASE_URL
vercel env add API_KEY_SERVICE

# For Railway
railway variables set DATABASE_URL=your_value
railway variables set API_KEY_SERVICE=your_value
```

### 3. Database Setup (if needed)
```bash
# Popular database providers:
# - Supabase (PostgreSQL)
# - PlanetScale (MySQL) 
# - Neon (PostgreSQL)
# - MongoDB Atlas

# Example: Supabase setup
# 1. Create project at supabase.com
# 2. Get connection string
# 3. Add to environment variables
```

### 4. Deploy Application
```bash
# Platform-specific deployment commands

# Vercel (automatic from Git)
git push origin main  # triggers deployment

# Railway
railway up

# Fly.io
fly deploy

# Manual deployment
npm run build && npm run deploy
```

### 5. Configure Domain (Optional)
```bash
# Custom domain setup
# 1. Add domain in platform dashboard
# 2. Update DNS records
# 3. SSL certificate (usually automatic)

# Vercel domain
vercel domains add yourdomain.com

# Railway domain
railway domain add yourdomain.com
```

## Environment-Specific Setup

### Development Environment
```bash
# Usually runs locally with:
npm run dev  # or uv run uvicorn main:app --reload

# Environment variables from .env file
# Database: local SQLite or Docker container
```

### Staging Environment
```bash
# Deploys from main branch
# Environment variables: staging values
# Database: staging database (separate from prod)
# URL: https://yourapp-staging.platform.com
```

### Production Environment
```bash
# Deploys from tags or manual trigger
# Environment variables: production values
# Database: production database
# URL: https://yourdomain.com
```

## Common Configuration Files

### vercel.json
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "pnpm install",
  "framework": "vite",
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

### fly.toml (for Python apps)
```toml
app = "your-app-name"
primary_region = "lax"

[build]
  builder = "paketobuildpacks/builder:base"

[env]
  PORT = "8080"

[[services]]
  http_checks = []
  internal_port = 8080
  processes = ["app"]
  protocol = "tcp"
  script_checks = []

  [services.concurrency]
    hard_limit = 25
    soft_limit = 20
    type = "connections"

  [[services.ports]]
    force_https = true
    handlers = ["http"]
    port = 80

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443
```

### Dockerfile (if needed)
```dockerfile
# Python example
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8080
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]

# Node.js example
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

## Monitoring and Health Checks

### Basic Health Check
```python
# Python/FastAPI
@app.get("/health")
async def health_check():
    return {"status": "healthy", "timestamp": datetime.utcnow()}
```

```javascript
// Node.js/Express
app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date().toISOString() });
});
```

### Monitoring Setup
```bash
# Set up basic monitoring
# 1. Platform-provided monitoring (usually included)
# 2. External monitoring (UptimeRobot, Pingdom)
# 3. Error tracking (Sentry, LogRocket)
# 4. Performance monitoring (appropriate for your stack)
```

## Troubleshooting Common Issues

### Build Failures
```bash
# Check build logs
vercel logs  # or platform equivalent

# Common fixes:
# 1. Verify package.json scripts
# 2. Check environment variables
# 3. Ensure all dependencies are listed
# 4. Test build locally first
```

### Runtime Errors
```bash
# Check application logs
railway logs  # or platform equivalent

# Common fixes:
# 1. Verify environment variables are set
# 2. Check database connection
# 3. Ensure correct port binding
# 4. Verify file paths (case-sensitive in production)
```

### Database Connection Issues
```bash
# Common fixes:
# 1. Verify connection string format
# 2. Check database provider status
# 3. Ensure IP allowlisting (if required)
# 4. Test connection from local environment
```

## Success Checklist
- [ ] Platform account set up
- [ ] Repository connected to platform
- [ ] Environment variables configured
- [ ] Database connected (if needed)
- [ ] Application builds successfully
- [ ] Health check endpoint responds
- [ ] Domain configured (if custom domain)
- [ ] SSL certificate active
- [ ] Monitoring configured
- [ ] Backup strategy implemented

## Related Resources
- [Deployment Guide Template](../../docs/deployment_guide.md) - Detailed deployment documentation
- [Platform Documentation](https://docs.vercel.com) - Platform-specific guides
- [Environment Variables](../../docs/package_manager.md) - Environment setup
- [Troubleshooting](../troubleshooting/) - Common deployment issues
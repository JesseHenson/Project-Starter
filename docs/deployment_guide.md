# Deployment Guide Template

> **Note**: This is a template to be filled out by an agent once you start working on a specific project. Copy this template and customize it for your project's specific deployment needs.

## Project Information
- **Project Name**: [PROJECT_NAME]
- **Project Type**: [WEB_APP | API | MOBILE_APP | DESKTOP_APP | LIBRARY]
- **Tech Stack**: [FRAMEWORK/LANGUAGE]
- **Last Updated**: [DATE]

## Deployment Environments

### Development
- **URL**: [DEV_URL]
- **Purpose**: Feature development and testing
- **Auto-deploy**: [YES/NO] from branch `develop`
- **Database**: [DEV_DB_INFO]

### Staging
- **URL**: [STAGING_URL]  
- **Purpose**: Pre-production testing and QA
- **Auto-deploy**: [YES/NO] from branch `main`
- **Database**: [STAGING_DB_INFO]

### Production
- **URL**: [PROD_URL]
- **Purpose**: Live application
- **Deploy Method**: [MANUAL/AUTO] 
- **Database**: [PROD_DB_INFO]

## Deployment Platforms

### Primary Platform: [PLATFORM_NAME]
- **Service**: [e.g., Vercel, Netlify, Railway, Fly.io, AWS, GCP, Azure]
- **Account**: [ACCOUNT_INFO]
- **Region**: [DEPLOYMENT_REGION]
- **Pricing Tier**: [FREE/HOBBY/PRO]

### Frontend/Static Hosting: [CDN_PROVIDER]
- **Service**: [NETLIFY | VERCEL | CLOUDFLARE_PAGES | OTHER]
- **CLI Tool**: [netlify-cli | vercel | wrangler | custom]
- **Use Cases**: [STATIC_SITES | SPA | JAMSTACK | OTHER]

### Backend/API Hosting: [BACKEND_PROVIDER]
- **Service**: [CLOUDFLARE_WORKERS | RAILWAY | VERCEL | FLY_IO | OTHER]
- **CLI Tool**: [wrangler | railway | vercel | fly | custom]
- **Architecture**: [SERVERLESS | CONTAINERS | TRADITIONAL | MICROSERVICES]

### Database: [DATABASE_PROVIDER]
- **Type**: [POSTGRESQL | MYSQL | MONGODB | SQLITE | OTHER]
- **Provider**: [PLANETSCALE | SUPABASE | CLOUDFLARE_D1 | AWS_RDS | OTHER]
- **Connection**: [POOLING | DIRECT | OTHER]

### Alternative Platforms (if any)
- **Backup Platform**: [PLATFORM_NAME]
- **Reason for alternative**: [REASON]

## Environment Variables

### Required Variables
```bash
# Database
DATABASE_URL=[DATABASE_CONNECTION_STRING]
DATABASE_PASSWORD=[SECRET]

# API Keys
API_KEY_SERVICE1=[SECRET]
API_KEY_SERVICE2=[SECRET]

# Application Settings
NODE_ENV=[development|staging|production]
APP_URL=[APPLICATION_URL]
JWT_SECRET=[SECRET]

# External Services
STRIPE_SECRET_KEY=[SECRET]
SENDGRID_API_KEY=[SECRET]
AWS_ACCESS_KEY_ID=[SECRET]
AWS_SECRET_ACCESS_KEY=[SECRET]
```

### Platform-Specific Setup
```bash
# Example for Vercel
vercel env add DATABASE_URL
vercel env add API_KEY_SERVICE1

# Example for Railway
railway variables set DATABASE_URL=your_value
railway variables set API_KEY_SERVICE1=your_value
```

## Build Configuration

### Build Commands
```bash
# Install dependencies
[INSTALL_COMMAND]  # e.g., uv sync, pnpm install

# Build application  
[BUILD_COMMAND]    # e.g., npm run build, uv run python -m build

# Start application
[START_COMMAND]    # e.g., npm start, uv run gunicorn main:app
```

### Build Settings (Platform-specific)
```yaml
# Example: vercel.json
{
  "buildCommand": "[BUILD_COMMAND]",
  "outputDirectory": "[OUTPUT_DIR]",
  "installCommand": "[INSTALL_COMMAND]"
}
```

### Docker Configuration (if applicable)
```dockerfile
# Dockerfile
FROM [BASE_IMAGE]
WORKDIR /app
COPY [SOURCE_FILES] .
RUN [BUILD_COMMANDS]
EXPOSE [PORT]
CMD [START_COMMAND]
```

## Database Deployment

### Database Provider
- **Service**: [e.g., Supabase, PlanetScale, Neon, AWS RDS]
- **Database Type**: [PostgreSQL, MySQL, SQLite, MongoDB]
- **Connection**: [CONNECTION_DETAILS]

### Migration Strategy
```bash
# Database migration commands
[MIGRATION_COMMAND]  # e.g., alembic upgrade head, npx prisma migrate deploy
```

### Backup Strategy
- **Frequency**: [DAILY/WEEKLY]
- **Method**: [AUTOMATED/MANUAL]
- **Storage**: [WHERE_BACKUPS_STORED]

## CI/CD Pipeline

### Repository Setup
- **Git Host**: [GitHub, GitLab, Bitbucket]
- **Main Branch**: [main/master]
- **Deploy Branch**: [main, develop, production]

### Automated Deployment
```yaml
# Example: .github/workflows/deploy.yml
name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup [LANGUAGE/RUNTIME]
        uses: [SETUP_ACTION]
      - name: Install dependencies
        run: [INSTALL_COMMAND]
      - name: Run tests
        run: [TEST_COMMAND]
      - name: Build
        run: [BUILD_COMMAND]
      - name: Deploy
        run: [DEPLOY_COMMAND]
```

### Deployment Triggers
- **Development**: Auto-deploy on push to `develop`
- **Staging**: Auto-deploy on push to `main`  
- **Production**: [Manual/Auto] deploy [TRIGGER_METHOD]

## Domain & SSL

### Domain Configuration
- **Domain Provider**: [PROVIDER]
- **Domain**: [YOUR_DOMAIN.COM]
- **DNS Settings**: [DNS_CONFIGURATION]

### SSL Certificate
- **Provider**: [Let's Encrypt, CloudFlare, Platform-managed]
- **Auto-renewal**: [YES/NO]

## Monitoring & Logging

### Application Monitoring
- **Service**: [e.g., Sentry, LogRocket, DataDog]
- **Error Tracking**: [ERROR_TRACKING_SETUP]
- **Performance Monitoring**: [PERFORMANCE_MONITORING]

### Infrastructure Monitoring
- **Uptime Monitoring**: [e.g., UptimeRobot, Pingdom]
- **Health Checks**: [HEALTH_CHECK_URLS]

### Logging
- **Log Storage**: [WHERE_LOGS_STORED]
- **Log Level**: [DEBUG/INFO/WARN/ERROR]
- **Log Retention**: [RETENTION_PERIOD]

## Security Considerations

### Access Control
- **Team Access**: [WHO_HAS_ACCESS]
- **API Security**: [API_SECURITY_MEASURES]
- **Database Security**: [DB_SECURITY_MEASURES]

### Secrets Management
- **Secret Storage**: [WHERE_SECRETS_STORED]
- **Rotation Policy**: [SECRET_ROTATION_SCHEDULE]
- **Access Control**: [WHO_CAN_ACCESS_SECRETS]

### Security Headers
```
# Example security headers
Content-Security-Policy: [CSP_POLICY]
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000
```

## Performance Optimization

### Caching Strategy
- **CDN**: [e.g., CloudFlare, AWS CloudFront]
- **Application Cache**: [CACHE_STRATEGY]
- **Database Cache**: [DB_CACHE_SETUP]

### Asset Optimization
- **Image Optimization**: [IMAGE_OPTIMIZATION_METHOD]
- **Code Splitting**: [CODE_SPLITTING_STRATEGY]
- **Bundle Size**: Target < [SIZE_LIMIT]

### Performance Monitoring
- **Core Web Vitals**: [MONITORING_SETUP]
- **Load Testing**: [LOAD_TESTING_TOOLS]
- **Performance Budget**: [PERFORMANCE_TARGETS]

## Backup & Recovery

### Data Backup
- **Database Backups**: [BACKUP_FREQUENCY] to [BACKUP_LOCATION]
- **File Backups**: [FILE_BACKUP_STRATEGY]
- **Backup Testing**: [TESTING_SCHEDULE]

### Disaster Recovery
- **RTO (Recovery Time Objective)**: [TARGET_TIME]
- **RPO (Recovery Point Objective)**: [DATA_LOSS_TOLERANCE]
- **Recovery Procedures**: [RECOVERY_STEPS]

### Rollback Strategy
```bash
# Example rollback commands
[ROLLBACK_COMMAND]  # e.g., vercel rollback, git revert
```

## Scaling Considerations

### Horizontal Scaling
- **Auto-scaling**: [YES/NO] based on [METRICS]
- **Load Balancing**: [LOAD_BALANCER_SETUP]
- **Service Limits**: [CURRENT_LIMITS]

### Database Scaling
- **Read Replicas**: [REPLICA_SETUP]
- **Connection Pooling**: [POOLING_CONFIGURATION]
- **Query Optimization**: [OPTIMIZATION_STRATEGY]

### Cost Optimization
- **Resource Monitoring**: [COST_MONITORING_TOOLS]
- **Scaling Triggers**: [SCALING_METRICS]
- **Budget Alerts**: [BUDGET_THRESHOLDS]

## Troubleshooting Guide

### Common Issues
| Issue | Symptoms | Solution |
|-------|----------|----------|
| [ISSUE_1] | [SYMPTOMS] | [SOLUTION_STEPS] |
| [ISSUE_2] | [SYMPTOMS] | [SOLUTION_STEPS] |
| [ISSUE_3] | [SYMPTOMS] | [SOLUTION_STEPS] |

### Debug Commands
```bash
# Check application logs
[LOG_COMMAND]

# Check application status
[STATUS_COMMAND]

# Restart application
[RESTART_COMMAND]

# Check resource usage
[RESOURCE_COMMAND]
```

### Emergency Contacts
- **Platform Support**: [SUPPORT_CONTACT]
- **Database Support**: [DB_SUPPORT_CONTACT]
- **DNS Support**: [DNS_SUPPORT_CONTACT]

## Deployment Checklist

### Pre-deployment
- [ ] Tests passing in CI/CD
- [ ] Code reviewed and approved
- [ ] Environment variables updated
- [ ] Database migrations ready
- [ ] Backup completed
- [ ] Monitoring configured

### Deployment
- [ ] Deploy to staging first
- [ ] Run smoke tests
- [ ] Check application health
- [ ] Verify database connections
- [ ] Test critical user flows
- [ ] Monitor error rates

### Post-deployment
- [ ] Verify production deployment
- [ ] Check performance metrics
- [ ] Monitor error rates for 24h
- [ ] Update documentation
- [ ] Notify stakeholders
- [ ] Clean up old deployments

## Team Access & Responsibilities

### Platform Access
| Team Member | Role | Platforms | Permissions |
|-------------|------|-----------|-------------|
| [NAME] | [ROLE] | [PLATFORMS] | [PERMISSIONS] |
| [NAME] | [ROLE] | [PLATFORMS] | [PERMISSIONS] |

### On-call Rotation
- **Primary**: [PRIMARY_CONTACT]
- **Secondary**: [SECONDARY_CONTACT]
- **Escalation**: [ESCALATION_CONTACT]

## Documentation Links

### Internal Documentation
- **Architecture Docs**: [LINK]
- **API Documentation**: [LINK]
- **Runbooks**: [LINK]

### External Resources
- **Platform Documentation**: [PLATFORM_DOCS_LINK]
- **Framework Documentation**: [FRAMEWORK_DOCS_LINK]
- **Third-party Services**: [SERVICE_DOCS_LINKS]

## Cost Management

### Current Costs
- **Platform**: $[AMOUNT]/month
- **Database**: $[AMOUNT]/month
- **CDN**: $[AMOUNT]/month
- **Monitoring**: $[AMOUNT]/month
- **Total**: $[TOTAL]/month

### Cost Optimization Opportunities
- [OPTIMIZATION_OPPORTUNITY_1]
- [OPTIMIZATION_OPPORTUNITY_2]
- [OPTIMIZATION_OPPORTUNITY_3]

### Budget Alerts
- **Monthly Limit**: $[LIMIT]
- **Alert Threshold**: [PERCENTAGE]%
- **Notification Recipients**: [EMAIL_ADDRESSES]

---

## Agent Instructions for Filling This Template

When an AI agent fills out this template:

1. **Replace all [PLACEHOLDER] values** with actual project information
2. **Remove sections that don't apply** to the specific project
3. **Add project-specific sections** as needed
4. **Verify all commands and configurations** are current for 2025
5. **Include actual URLs, credentials references, and contact information**
6. **Test all deployment commands** before documenting them
7. **Update the "Last Updated" date** when changes are made
8. **Consider security implications** of any information included

### Research Required
- **Current best practices** for the chosen deployment platform
- **Latest pricing and limits** for services
- **Current security recommendations** for the tech stack
- **Performance benchmarks** for similar applications
- **Monitoring and observability** best practices for 2025
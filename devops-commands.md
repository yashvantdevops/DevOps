# DevOps Quick Reference & Commands
## Production-Grade 2-Tier Docker Deployment Guide

---

## 🚀 QUICK START COMMANDS

### Development Environment
```bash
# Start with hot-reload and debugging
cd nodejs-express-postgres
docker-compose -f docker-compose.dev.yml up

# Access application
# App: http://localhost:3000
# Debugger: http://localhost:9229
```

### Staging Environment (Pre-Production Testing)
```bash
# Start staging environment
docker-compose -f docker-compose.staging.yml up -d

# View logs in real-time
docker-compose -f docker-compose.staging.yml logs -f

# Check container status
docker-compose -f docker-compose.staging.yml ps

# Stop all services
docker-compose -f docker-compose.staging.yml down
```

### Production Environment
```bash
# 1. Prepare environment file
cp .env.example .env
# Edit .env with production secrets
nano .env

# 2. Build and start
docker-compose -f docker-compose.prod.yml up -d

# 3. Verify all services are healthy
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs -f

# 4. Run initial migrations
docker-compose -f docker-compose.prod.yml exec app npm run migrate

# 5. Verify application health
curl http://localhost/health  # If behind reverse proxy
docker-compose -f docker-compose.prod.yml exec app curl http://localhost:3000/health
```

---

## 📊 MONITORING & INSPECTION

### View Logs
```bash
# All containers
docker-compose -f docker-compose.prod.yml logs

# Specific service
docker-compose -f docker-compose.prod.yml logs app
docker-compose -f docker-compose.prod.yml logs postgres-db

# Tail logs (follow mode)
docker-compose -f docker-compose.prod.yml logs -f app

# Last 100 lines
docker-compose -f docker-compose.prod.yml logs --tail=100 app

# Show timestamps
docker-compose -f docker-compose.prod.yml logs -f --timestamps app

# Since specific time
docker-compose -f docker-compose.prod.yml logs --since 2024-01-15T10:00:00 app
```

### Container Status & Inspection
```bash
# List all containers with status
docker-compose -f docker-compose.prod.yml ps

# Get detailed information
docker-compose -f docker-compose.prod.yml ps -a

# Inspect specific container
docker inspect express-app-prod
docker inspect postgres-db-prod

# Get container IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' express-app-prod

# Get container resource usage
docker stats express-app-prod
docker stats --no-stream  # One-time snapshot
```

### Network Inspection
```bash
# List all networks
docker network ls

# Inspect app network
docker network inspect app-network

# Test DNS resolution inside container
docker exec express-app-prod ping postgres-db
docker exec express-app-prod nslookup postgres-db

# Test port connectivity
docker exec express-app-prod nc -zv postgres-db 5432
```

### Volume Management
```bash
# List all volumes
docker volume ls

# Inspect specific volume
docker volume inspect postgres-data-prod

# Get volume location
docker volume inspect --format='{{.Mountpoint}}' postgres-data-prod

# List volumes with size
docker system df -v

# Remove unused volumes
docker volume prune -f
```

---

## 🔧 CONTAINER MANAGEMENT

### Execute Commands in Running Container
```bash
# Interactive shell
docker-compose -f docker-compose.prod.yml exec app /bin/bash
docker-compose -f docker-compose.prod.yml exec app sh  # Alpine

# Run single command
docker-compose -f docker-compose.prod.yml exec app npm run build
docker-compose -f docker-compose.prod.yml exec app npm run migrate
docker-compose -f docker-compose.prod.yml exec app npm run seed

# With environment variables
docker-compose -f docker-compose.prod.yml exec -e DEBUG=true app npm test

# Non-interactive mode (useful for piping)
docker-compose -f docker-compose.prod.yml exec -T app node -e "console.log('test')"
```

### Database Operations
```bash
# Connect to PostgreSQL
docker-compose -f docker-compose.prod.yml exec postgres-db psql -U produser -d expressdb

# Execute SQL command
docker-compose -f docker-compose.prod.yml exec postgres-db psql -U produser -d expressdb -c "SELECT * FROM users;"

# Connect to MySQL
docker-compose -f docker-compose.prod.yml exec mysql-db mysql -u produser -p

# List databases
docker-compose -f docker-compose.prod.yml exec postgres-db psql -U produser -l
```

### Scaling Services
```bash
# Scale application instances to 3
docker-compose -f docker-compose.prod.yml up -d --scale app=3

# Scale with specific limits
docker-compose -f docker-compose.prod.yml up -d --scale app=5

# View scaled instances
docker-compose -f docker-compose.prod.yml ps

# Stop scaling (back to 1)
docker-compose -f docker-compose.prod.yml up -d --scale app=1
```

### Restart Services
```bash
# Restart all services
docker-compose -f docker-compose.prod.yml restart

# Restart specific service
docker-compose -f docker-compose.prod.yml restart app
docker-compose -f docker-compose.prod.yml restart postgres-db

# Restart with fresh container (recreates)
docker-compose -f docker-compose.prod.yml up -d --force-recreate app

# Remove and restart
docker-compose -f docker-compose.prod.yml rm app
docker-compose -f docker-compose.prod.yml up -d app
```

### Update Containers
```bash
# Pull latest images
docker-compose -f docker-compose.prod.yml pull

# Rebuild local images
docker-compose -f docker-compose.prod.yml build --no-cache

# Update and restart services
docker-compose -f docker-compose.prod.yml up -d --build

# Specifically update app image
docker-compose -f docker-compose.prod.yml build --no-cache app
docker-compose -f docker-compose.prod.yml up -d app
```

---

## 💾 DATABASE BACKUP & RECOVERY

### PostgreSQL Backups
```bash
# Full backup
docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser expressdb > backup-$(date +%Y%m%d-%H%M%S).sql

# Binary backup (faster)
docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser -Fc expressdb > backup-$(date +%Y%m%d-%H%M%S).dump

# Backup specific table
docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser -t users expressdb > users-backup.sql

# Backup with compression
docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser -Fc --verbose expressdb > backup.dump

# Restore from SQL backup
docker-compose -f docker-compose.prod.yml exec -T postgres-db \
  psql -U produser -d expressdb < backup-20240115-101523.sql

# Restore from binary backup
docker-compose -f docker-compose.prod.yml exec -T postgres-db \
  pg_restore -U produser -d expressdb backup-20240115-101523.dump

# Verify backup integrity
docker-compose -f docker-compose.prod.yml exec -T postgres-db \
  pg_restore --list backup-20240115-101523.dump | head -20
```

### MySQL/MariaDB Backups
```bash
# Full backup
docker-compose -f docker-compose.prod.yml exec mysql-db \
  mysqldump -u produser -p$DB_PASSWORD expressdb > backup-$(date +%Y%m%d).sql

# All databases
docker-compose -f docker-compose.prod.yml exec mysql-db \
  mysqldump -u produser -p$DB_PASSWORD --all-databases > full-backup.sql

# With lock tables for consistency
docker-compose -f docker-compose.prod.yml exec mysql-db \
  mysqldump -u produser -p$DB_PASSWORD --lock-tables expressdb > backup.sql

# Restore backup
docker-compose -f docker-compose.prod.yml exec -T mysql-db \
  mysql -u produser -p$DB_PASSWORD expressdb < backup-20240115.sql
```

### Scheduled Backups (Cron)
```bash
# Add to crontab: crontab -e

# Daily backup at 2 AM
0 2 * * * cd /home/docker/nodejs-express-postgres && \
  docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser expressdb > /backups/backup-$(date +\%Y\%m\%d).sql

# Weekly backup (Sundays at 3 AM)
0 3 * * 0 cd /home/docker/nodejs-express-postgres && \
  docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser -Fc expressdb > /backups/backup-week-$(date +\%Y\%m\%d).dump

# Cleanup old backups (keep last 30 days)
0 4 * * * find /backups -name "backup-*.sql" -mtime +30 -delete
```

---

## 🔐 SECURITY OPERATIONS

### View Running Processes
```bash
# Inside container
docker-compose -f docker-compose.prod.yml exec app ps aux
docker-compose -f docker-compose.prod.yml exec app ps aux | grep node

# On host (Docker stats)
docker stats --no-stream
```

### Container Security Checks
```bash
# Check if running as root (bad!)
docker-compose -f docker-compose.prod.yml exec app whoami

# Verify read-only mounts
docker inspect express-app-prod | grep -A 20 Mounts

# Check capabilities (should be minimal)
docker inspect express-app-prod | grep CapAdd
docker inspect express-app-prod | grep CapDrop

# Verify SELinux/AppArmor
docker inspect express-app-prod | grep AppArmorProfile
```

### Secrets Management
```bash
# Pass secrets via environment
export DB_PASSWORD=$(openssl rand -base64 32)
docker-compose -f docker-compose.prod.yml up -d

# Use Docker secrets (Swarm mode)
echo "production_password_$(date +%s)" | docker secret create db_password_v1 -

# Rotate secrets
# 1. Create new secret
echo "new_password_$(date +%s)" | docker secret create db_password_v2 -

# 2. Update compose file to use new secret
# 3. Restart services
docker-compose -f docker-compose.prod.yml up -d --force-recreate

# 4. Remove old secret
docker secret rm db_password_v1
```

---

## 🧹 CLEANUP & MAINTENANCE

### Remove Stopped Containers
```bash
# Remove all stopped containers
docker container prune -f

# Remove with filter
docker container prune -f --filter "label=env=prod"
```

### Remove Unused Images
```bash
# Remove dangling images (without tag)
docker image prune -f

# Remove all unused images
docker image prune -f -a

# Remove with age filter
docker image prune -f -a --filter "until=24h"
```

### Remove Unused Volumes
```bash
# List unused volumes
docker volume ls -f dangling=true

# Remove all unused volumes
docker volume prune -f

# Remove specific volume
docker volume rm postgres-data-old
```

### Complete Cleanup
```bash
# Prune everything (stopped containers, dangling images, unused volumes)
docker system prune -f

# With volumes too
docker system prune -f -a --volumes

# Check space saved
docker system df
```

### Clean Build Cache
```bash
# Remove build cache
docker builder prune -f

# Rebuild without cache
docker-compose -f docker-compose.prod.yml build --no-cache
```

---

## 📈 PERFORMANCE OPTIMIZATION

### View Resource Usage
```bash
# Real-time stats
docker stats

# Specific container
docker stats express-app-prod

# JSON format for scripting
docker stats --format="{{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}" --no-stream
```

### Check Image Sizes
```bash
# List images with size
docker images

# See layer details
docker history express-app:prod

# Get only size
docker images --format "table {{.Repository}}\t{{.Size}}"
```

### Optimize Builds
```bash
# Use BuildKit for faster builds
export DOCKER_BUILDKIT=1
docker build --target production -t app:prod .

# Build with progress output
docker build --progress=plain -t app:prod .

# Parallel build stages
DOCKER_BUILDKIT=1 docker build -t app:prod .
```

---

## 🔍 TROUBLESHOOTING

### Service Won't Start
```bash
# Check logs
docker-compose -f docker-compose.prod.yml logs app

# Check exit code
docker-compose -f docker-compose.prod.yml ps
# Exit code meanings:
# 0 = running
# 1 = exited with error
# 125 = container error
# 126 = command invoke error
# 127 = file not found

# Check health status
docker inspect express-app-prod | grep -A 5 Health

# Test connectivity to database
docker-compose -f docker-compose.prod.yml exec app nc -zv postgres-db 5432

# Check disk space
docker system df
df -h /var/lib/docker
```

### Network Issues
```bash
# Test DNS resolution
docker exec express-app-prod nslookup postgres-db
docker exec express-app-prod getent hosts postgres-db

# Test port connectivity
docker exec express-app-prod telnet postgres-db 5432
docker exec express-app-prod nc -zv postgres-db 5432

# Check network configuration
docker network inspect app-network

# Test from host
docker run --rm --network app-network alpine nc -zv postgres-db 5432
```

### Performance Issues
```bash
# Check CPU and memory usage
docker stats --no-stream

# Identify memory leaks
docker exec express-app-prod ps aux
docker inspect express-app-prod | grep Memory

# Check disk I/O
docker stats --format="{{.Container}}\t{{.MemUsage}}\t{{.CPUPerc}}"

# Analyze slow queries (PostgreSQL)
docker exec postgres-db psql -U produser -d expressdb \
  -c "SELECT * FROM pg_stat_statements WHERE mean_exec_time > 1000 ORDER BY mean_exec_time DESC LIMIT 10;"
```

### Volume Mount Issues
```bash
# Check mount points
docker inspect express-app-prod | grep Mounts -A 20

# Verify permissions
docker exec express-app-prod ls -la /app

# Check bind mount source
docker volume inspect postgres-data-prod | grep Mountpoint

# Fix permission issues
sudo chown -R 1001:1001 /path/to/app/
sudo chmod 755 /path/to/app/
```

---

## 🔄 CI/CD INTEGRATION

### GitHub Actions Example
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: |
          docker-compose -f docker-compose.prod.yml build --no-cache
      
      - name: Run tests
        run: |
          docker-compose -f docker-compose.prod.yml up -d
          docker-compose -f docker-compose.prod.yml exec -T app npm run test
      
      - name: Push to registry
        run: |
          docker tag express-app:prod-v1.0.0 myregistry/express-app:latest
          docker push myregistry/express-app:latest
      
      - name: Deploy to production
        run: |
          ssh deploy@prod-server 'cd /home/docker/nodejs-express-postgres && \
            docker-compose -f docker-compose.prod.yml pull && \
            docker-compose -f docker-compose.prod.yml up -d'
```

---

## 📋 DEPLOYMENT CHECKLIST

### Pre-Deployment
- [ ] Update `.env` file with production secrets
- [ ] Review `docker-compose.prod.yml` for environment-specific config
- [ ] Backup current database
- [ ] Verify all container images build successfully
- [ ] Test on staging environment
- [ ] Check storage available: `docker system df`
- [ ] Verify network connectivity between services

### Deployment
- [ ] Pull latest code: `git pull origin main`
- [ ] Build images: `docker-compose build --no-cache`
- [ ] Start services: `docker-compose up -d`
- [ ] Run migrations: `docker-compose exec app npm run migrate`
- [ ] Verify health checks: `docker-compose ps`
- [ ] Check logs for errors: `docker-compose logs -f`
- [ ] Test API endpoints: `curl http://localhost:3000/health`

### Post-Deployment
- [ ] Monitor logs for errors
- [ ] Check container resource usage: `docker stats`
- [ ] Verify database connectivity and data integrity
- [ ] Test critical user workflows
- [ ] Monitor application metrics
- [ ] Document deployment time and changes
- [ ] Set up alerts for container restarts

### Rollback (if needed)
```bash
# Stop current deployment
docker-compose -f docker-compose.prod.yml down

# Restore previous database backup
docker-compose -f docker-compose.prod.yml exec -T postgres-db \
  psql -U produser -d expressdb < previous-backup.sql

# Start with previous image tag
docker-compose -f docker-compose.prod.yml up -d

# Verify
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs -f
```

---

## 💡 PRODUCTION BEST PRACTICES

1. **Always use named volumes for databases** (not bind mounts)
2. **Never expose database ports** to host in production
3. **Use environment files** (`.env`) for secrets
4. **Enable health checks** on all services
5. **Set resource limits** to prevent runaway containers
6. **Use appropriate restart policies** (`on-failure:5`)
7. **Collect logs** to centralized system (ELK, Datadog, etc.)
8. **Regular backups** of all databases
9. **Monitor container metrics** (CPU, memory, disk I/O)
10. **Keep base images updated** for security patches

---

## 🔗 Useful Links

- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Docker Networking](https://docs.docker.com/engine/network/)
- [Volume Management](https://docs.docker.com/engine/storage/volumes/)
- [Health Checks](https://docs.docker.com/engine/reference/builder/#healthcheck)
- [Resource Constraints](https://docs.docker.com/config/containers/resource_constraints/)


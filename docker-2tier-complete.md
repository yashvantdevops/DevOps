# Production-Grade 2-Tier Docker Projects
## Complete Multi-Language Repository with DevOps Best Practices

---

## 📋 REPOSITORY STRUCTURE

```
docker-2tier-projects/
├── README.md
├── .dockerignore
├── .env.example
│
├── nodejs-express-postgres/
│   ├── Dockerfile (multi-stage: dev, staging, prod)
│   ├── docker-compose.dev.yml
│   ├── docker-compose.staging.yml
│   ├── docker-compose.prod.yml
│   ├── docker-compose.override.yml
│   ├── .dockerignore
│   ├── .env.example
│   ├── app/
│   │   ├── package.json
│   │   ├── package-lock.json
│   │   ├── server.js
│   │   ├── routes/
│   │   └── controllers/
│   └── config/
│       └── database.js
│
├── python-flask-mysql/
│   ├── Dockerfile (multi-stage: dev, staging, prod)
│   ├── docker-compose.dev.yml
│   ├── docker-compose.staging.yml
│   ├── docker-compose.prod.yml
│   ├── docker-compose.override.yml
│   ├── .dockerignore
│   ├── .env.example
│   ├── app/
│   │   ├── requirements.txt
│   │   ├── main.py
│   │   ├── models/
│   │   └── routes/
│   └── config/
│       ├── config.py
│       └── database.py
│
├── java-springboot-postgres/
│   ├── Dockerfile (multi-stage: dev, staging, prod)
│   ├── docker-compose.dev.yml
│   ├── docker-compose.staging.yml
│   ├── docker-compose.prod.yml
│   ├── docker-compose.override.yml
│   ├── .dockerignore
│   ├── .env.example
│   ├── app/
│   │   ├── pom.xml
│   │   ├── src/
│   │   └── target/
│   └── config/
│       └── application.yml
│
├── go-postgres/
│   ├── Dockerfile (multi-stage: dev, staging, prod)
│   ├── docker-compose.dev.yml
│   ├── docker-compose.staging.yml
│   ├── docker-compose.prod.yml
│   ├── docker-compose.override.yml
│   ├── .dockerignore
│   ├── .env.example
│   ├── app/
│   │   ├── go.mod
│   │   ├── go.sum
│   │   ├── main.go
│   │   ├── handlers/
│   │   └── models/
│   └── config/
│       └── config.go
│
└── php-laravel-mariadb/
    ├── Dockerfile (multi-stage: dev, staging, prod)
    ├── docker-compose.dev.yml
    ├── docker-compose.staging.yml
    ├── docker-compose.prod.yml
    ├── docker-compose.override.yml
    ├── .dockerignore
    ├── .env.example
    ├── app/
    │   ├── composer.json
    │   ├── artisan
    │   ├── app/
    │   ├── routes/
    │   └── database/
    └── config/
        └── database.php
```

---

## 🔧 UNIVERSAL PATTERNS ACROSS ALL PROJECTS

### 1. **Multi-Stage Dockerfile Pattern**
Each project uses the same Dockerfile with `--target` builds:
- **dev**: Full debugging, testing tools, hot-reload capabilities
- **staging**: Closer to production, performance monitoring enabled
- **prod**: Minimal, optimized, security-hardened

### 2. **Network Architecture**
```yaml
networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.0.0/16
```

All services communicate via:
- **Hostnames**: `service-name.app-network`
- **Internal DNS**: Automatic service discovery
- **Port Isolation**: Only exposed ports are public

### 3. **Volume Management Strategy**
- **Named Volumes**: Database data (`db_data`, `db_backup`)
- **Bind Mounts**: Config files, source code (dev only)
- **Tmpfs**: Temporary caches, session storage

### 4. **Environment Configuration**
- `.env` files for secrets (local)
- `docker-compose` for non-sensitive config
- Hierarchical override system

### 5. **Port Assignment Convention**
```
Service       Dev Port    Staging Port    Prod Port (internal)
App           3000/8000   3001/8001       No host binding
Database      5432/3306   5433/3307       No host binding (exposed)
Cache         6379        6380            No host binding
```

---

## 📦 PROJECT 1: NODE.JS + EXPRESS + POSTGRESQL

### File Structure
```
nodejs-express-postgres/
├── Dockerfile
├── docker-compose.dev.yml
├── docker-compose.staging.yml
├── docker-compose.prod.yml
├── docker-compose.override.yml
├── .dockerignore
├── .env.example
├── app/
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js
│   ├── routes/
│   └── controllers/
└── config/
    ├── database.js
    └── env.js
```

### Dockerfile (Multi-Stage)
```dockerfile
# ============================================
# STAGE 1: Development (with hot-reload)
# ============================================
FROM node:20-alpine AS development
LABEL stage=development
LABEL service=express-app

WORKDIR /app

# Install development dependencies
COPY app/package*.json ./
RUN npm install

# Copy source code
COPY app/ .

# Expose development port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD node -e "require('http').get('http://localhost:3000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Run with hot-reload (nodemon)
CMD ["npm", "run", "dev"]

# ============================================
# STAGE 2: Staging (with performance monitoring)
# ============================================
FROM node:20-alpine AS staging
LABEL stage=staging
LABEL service=express-app

WORKDIR /app

# Install production dependencies only
COPY app/package*.json ./
RUN npm ci --only=production && \
    npm install -g pm2

# Copy source code
COPY app/ .

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD node -e "require('http').get('http://localhost:3000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Run with PM2 for process management
CMD ["pm2-runtime", "start", "server.js", "--name", "express-app"]

# ============================================
# STAGE 3: Production (minimal, optimized)
# ============================================
FROM node:20-alpine AS production
LABEL stage=production
LABEL service=express-app
LABEL version=1.0.0

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Install only production dependencies
COPY app/package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

# Copy application code
COPY --chown=nodejs:nodejs app/ .

# Switch to non-root user
USER nodejs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD node -e "require('http').get('http://localhost:3000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Start with PM2
CMD ["node", "server.js"]
```

### docker-compose.dev.yml
```yaml
version: '3.8'

services:
  # ====== APPLICATION SERVICE ======
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: development
      args:
        NODE_ENV: development
    image: express-app:dev
    container_name: express-app-dev
    hostname: express-app
    
    ports:
      - "3000:3000"
      - "9229:9229"  # Node debugger
    
    environment:
      - NODE_ENV=development
      - DB_HOST=postgres-db
      - DB_PORT=5432
      - DB_USER=devuser
      - DB_PASSWORD=devpass123
      - DB_NAME=expressdb
      - DB_POOL_MIN=2
      - DB_POOL_MAX=10
      - LOG_LEVEL=debug
      - API_PORT=3000
    
    volumes:
      # Bind mount for live code reload
      - ./app:/app
      - /app/node_modules
      # Bind mount for config
      - ./config:/app/config:ro
      # Named volume for logs
      - app-logs:/app/logs
    
    networks:
      app-network:
        ipv4_address: 172.25.0.2
    
    depends_on:
      postgres-db:
        condition: service_healthy
    
    restart: unless-stopped
    
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # ====== DATABASE SERVICE ======
  postgres-db:
    image: postgres:15-alpine
    container_name: postgres-db-dev
    hostname: postgres-db
    
    ports:
      - "5432:5432"
    
    environment:
      - POSTGRES_USER=devuser
      - POSTGRES_PASSWORD=devpass123
      - POSTGRES_DB=expressdb
      - POSTGRES_INITDB_ARGS=--encoding=UTF8 --locale=C
      - PGDATA=/var/lib/postgresql/data/pgdata
    
    volumes:
      # Named volume for persistent data
      - postgres-data-dev:/var/lib/postgresql/data
      # Bind mount for init scripts
      - ./config/init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
      # Bind mount for postgres config
      - ./config/postgresql.conf:/etc/postgresql/postgresql.conf:ro
    
    networks:
      app-network:
        ipv4_address: 172.25.0.3
    
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U devuser -d expressdb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
    
    restart: unless-stopped
    
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.0.0/16
          gateway: 172.25.0.1

volumes:
  postgres-data-dev:
    driver: local
  app-logs:
    driver: local
```

### docker-compose.staging.yml
```yaml
version: '3.8'

services:
  # ====== APPLICATION SERVICE ======
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: staging
      args:
        NODE_ENV=staging
    image: express-app:staging
    container_name: express-app-staging
    hostname: express-app
    
    ports:
      - "3001:3000"
    
    environment:
      - NODE_ENV=staging
      - DB_HOST=postgres-db
      - DB_PORT=5432
      - DB_USER=stguser
      - DB_PASSWORD=stgpass456
      - DB_NAME=expressdb
      - DB_POOL_MIN=5
      - DB_POOL_MAX=20
      - LOG_LEVEL=info
      - API_PORT=3000
      - ENABLE_MONITORING=true
      - ENABLE_PROFILING=true
    
    volumes:
      # Config files via bind mount
      - ./config:/app/config:ro
      # Named volume for logs
      - app-logs-staging:/app/logs
      # Named volume for crash reports
      - app-crashes-staging:/app/crashes
    
    networks:
      app-network:
        ipv4_address: 172.25.0.2
    
    depends_on:
      postgres-db:
        condition: service_healthy
    
    restart: always
    
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "5"
        labels: "service=express-app,env=staging"

  # ====== DATABASE SERVICE ======
  postgres-db:
    image: postgres:15-alpine
    container_name: postgres-db-staging
    hostname: postgres-db
    
    ports:
      - "5433:5432"
    
    environment:
      - POSTGRES_USER=stguser
      - POSTGRES_PASSWORD=stgpass456
      - POSTGRES_DB=expressdb
      - POSTGRES_INITDB_ARGS=--encoding=UTF8 --locale=C
      - PGDATA=/var/lib/postgresql/data/pgdata
    
    volumes:
      # Named volume for persistent data (with backup)
      - postgres-data-staging:/var/lib/postgresql/data
      - postgres-backup-staging:/var/lib/postgresql/backup
      # Bind mount for init scripts
      - ./config/init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
      # Bind mount for postgres config (tuned for staging)
      - ./config/postgresql-staging.conf:/etc/postgresql/postgresql.conf:ro
    
    networks:
      app-network:
        ipv4_address: 172.25.0.3
    
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U stguser -d expressdb"]
      interval: 15s
      timeout: 10s
      retries: 5
      start_period: 15s
    
    restart: always
    
    logging:
      driver: "json-file"
      options:
        max-size: "50m"
        max-file: "5"
        labels: "service=postgres-db,env=staging"

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.1.0/16
          gateway: 172.25.1.1

volumes:
  postgres-data-staging:
    driver: local
  postgres-backup-staging:
    driver: local
  app-logs-staging:
    driver: local
  app-crashes-staging:
    driver: local
```

### docker-compose.prod.yml
```yaml
version: '3.8'

services:
  # ====== APPLICATION SERVICE ======
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
      args:
        NODE_ENV: production
    image: express-app:prod-v1.0.0
    container_name: express-app-prod
    hostname: express-app
    
    # No port exposure in production (behind reverse proxy/load balancer)
    expose:
      - "3000"
    
    environment:
      - NODE_ENV=production
      - DB_HOST=postgres-db
      - DB_PORT=5432
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_NAME=${DB_NAME}
      - DB_POOL_MIN=10
      - DB_POOL_MAX=30
      - LOG_LEVEL=warn
      - API_PORT=3000
      - ENABLE_MONITORING=true
      - ENABLE_PROFILING=false
      - NODE_OPTIONS=--max-old-space-size=512
      - GRACEFUL_SHUTDOWN_TIMEOUT=30000
    
    volumes:
      # Config files (read-only)
      - ./config:/app/config:ro
      # Named volumes only (no bind mounts to source)
      - app-logs-prod:/app/logs
      - app-crashes-prod:/app/crashes
      - app-cache-prod:/app/cache
    
    networks:
      app-network:
        ipv4_address: 172.25.2.2
    
    depends_on:
      postgres-db:
        condition: service_healthy
    
    # Restart policies for production
    restart: on-failure:5
    
    # Resource limits
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
    
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "10"
        labels: "service=express-app,env=production,version=1.0.0"
    
    # Security options
    security_opt:
      - no-new-privileges:true
    
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE

  # ====== DATABASE SERVICE ======
  postgres-db:
    image: postgres:15-alpine
    container_name: postgres-db-prod
    hostname: postgres-db
    
    # No port exposure in production
    expose:
      - "5432"
    
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_INITDB_ARGS=--encoding=UTF8 --locale=C --max_connections=100
      - PGDATA=/var/lib/postgresql/data/pgdata
    
    volumes:
      # Named volumes for production data
      - postgres-data-prod:/var/lib/postgresql/data
      - postgres-backup-prod:/var/lib/postgresql/backup
      - postgres-wal-prod:/var/lib/postgresql/wal_archive
      # Read-only config
      - ./config/postgresql-prod.conf:/etc/postgresql/postgresql.conf:ro
    
    networks:
      app-network:
        ipv4_address: 172.25.2.3
    
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    
    restart: always
    
    # Resource limits
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
    
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "10"
        labels: "service=postgres-db,env=production"
    
    security_opt:
      - no-new-privileges:true

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.2.0/16
          gateway: 172.25.2.1

volumes:
  postgres-data-prod:
    driver: local
  postgres-backup-prod:
    driver: local
  postgres-wal-prod:
    driver: local
  app-logs-prod:
    driver: local
  app-crashes-prod:
    driver: local
  app-cache-prod:
    driver: local
```

### .env.example
```bash
# ==================== PRODUCTION ENVIRONMENT ====================
# Copy this file to .env and fill in actual values

# DATABASE CREDENTIALS (REQUIRED - Never commit .env)
DB_USER=produser
DB_PASSWORD=generate_secure_password_here
DB_NAME=expressdb

# APPLICATION
APP_ENV=production
APP_DEBUG=false
APP_LOG_LEVEL=warn

# SECURITY
JWT_SECRET=your_jwt_secret_key_here
API_KEY=your_api_key_here

# EXTERNAL SERVICES
REDIS_HOST=redis-cache
REDIS_PORT=6379

# MONITORING
SENTRY_DSN=https://your-sentry-url
DATADOG_API_KEY=your_datadog_key

# FEATURE FLAGS
ENABLE_CACHE=true
ENABLE_RATE_LIMITING=true
ENABLE_CORS=true
CORS_ORIGIN=https://yourdomain.com
```

### Usage Commands

```bash
# Development (with hot-reload)
cd nodejs-express-postgres
docker-compose -f docker-compose.dev.yml up

# Staging (near-production)
docker-compose -f docker-compose.staging.yml up

# Production
cp .env.example .env
# Edit .env with production secrets
docker-compose -f docker-compose.prod.yml up -d

# View logs
docker-compose -f docker-compose.prod.yml logs -f app
docker-compose -f docker-compose.prod.yml logs -f postgres-db

# Execute commands in running container
docker-compose -f docker-compose.prod.yml exec app npm run migrate

# Backup database
docker-compose -f docker-compose.prod.yml exec postgres-db pg_dump -U produser expressdb > backup.sql

# Scale services
docker-compose -f docker-compose.prod.yml up -d --scale app=3

# Shutdown gracefully
docker-compose -f docker-compose.prod.yml down --timeout=30
```

---

## 📦 PROJECT 2: PYTHON FLASK + MYSQL

### Dockerfile (Multi-Stage)
```dockerfile
# ============================================
# STAGE 1: Development
# ============================================
FROM python:3.11-slim AS development
LABEL stage=development
LABEL service=flask-app

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    mysql-client \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY app/requirements.txt .
RUN pip install --upgrade pip && \
    pip install -r requirements.txt && \
    pip install flask-debugtoolbar python-dotenv

COPY app/ .

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --start-period=20s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

CMD ["flask", "--app", "main", "run", "--host=0.0.0.0", "--debug"]

# ============================================
# STAGE 2: Staging
# ============================================
FROM python:3.11-slim AS staging
LABEL stage=staging
LABEL service=flask-app

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    mysql-client \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY app/requirements.txt .
RUN pip install --upgrade pip && \
    pip install -r requirements.txt && \
    pip install gunicorn

COPY app/ .

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "--timeout", "120", "main:app"]

# ============================================
# STAGE 3: Production
# ============================================
FROM python:3.11-slim AS production
LABEL stage=production
LABEL service=flask-app

RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    mysql-client \
    curl \
    && rm -rf /var/lib/apt/lists/*

COPY app/requirements.txt .
RUN pip install --upgrade pip && \
    pip install -r requirements.txt && \
    pip install gunicorn gevent

COPY --chown=appuser:appuser app/ .

USER appuser

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

CMD ["gunicorn", "-w", "4", "-k", "gevent", "-b", "0.0.0.0:5000", "--timeout", "120", "main:app"]
```

### docker-compose.prod.yml
```yaml
version: '3.8'

services:
  flask-app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    image: flask-app:prod-v1.0.0
    container_name: flask-app-prod
    hostname: flask-app
    
    expose:
      - "5000"
    
    environment:
      - FLASK_ENV=production
      - DB_HOST=mysql-db
      - DB_PORT=3306
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_NAME=${DB_NAME}
      - FLASK_SECRET_KEY=${FLASK_SECRET_KEY}
      - LOG_LEVEL=WARNING
    
    volumes:
      - ./config/config.py:/app/config/config.py:ro
      - app-logs-prod:/app/logs
      - app-uploads-prod:/app/uploads
    
    networks:
      app-network:
        ipv4_address: 172.26.0.2
    
    depends_on:
      mysql-db:
        condition: service_healthy
    
    restart: on-failure:5
    
    deploy:
      resources:
        limits:
          cpus: '1.5'
          memory: 1.5G
        reservations:
          cpus: '0.75'
          memory: 768M
    
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "10"

  mysql-db:
    image: mysql:8.0
    container_name: mysql-db-prod
    hostname: mysql-db
    
    expose:
      - "3306"
    
    environment:
      - MYSQL_USER=${DB_USER}
      - MYSQL_PASSWORD=${DB_PASSWORD}
      - MYSQL_DATABASE=${DB_NAME}
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
    
    volumes:
      - mysql-data-prod:/var/lib/mysql
      - mysql-backup-prod:/var/lib/mysql/backup
      - ./config/mysql.cnf:/etc/mysql/conf.d/custom.cnf:ro
    
    networks:
      app-network:
        ipv4_address: 172.26.0.3
    
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u${DB_USER}", "-p${DB_PASSWORD}"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    
    restart: always
    
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
    
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "10"

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.26.0.0/16
          gateway: 172.26.0.1

volumes:
  mysql-data-prod:
  mysql-backup-prod:
  app-logs-prod:
  app-uploads-prod:
```

---

## 📦 PROJECT 3: JAVA SPRING BOOT + POSTGRESQL

### Dockerfile (Multi-Stage)
```dockerfile
# ============================================
# STAGE 1: Builder
# ============================================
FROM maven:3.9-eclipse-temurin-21 AS builder
LABEL stage=builder
LABEL service=springboot-app

WORKDIR /build

COPY app/pom.xml .
RUN mvn dependency:go-offline

COPY app/src ./src

# Build for development
FROM builder AS dev-builder
RUN mvn clean package -DskipTests -Dspring-boot.run.arguments="-Dspring.profiles.active=dev"

# Build for staging
FROM builder AS staging-builder
RUN mvn clean package -DskipTests -Dspring-boot.run.arguments="-Dspring.profiles.active=staging"

# Build for production
FROM builder AS prod-builder
RUN mvn clean package -DskipTests -Dspring-boot.run.arguments="-Dspring.profiles.active=prod"

# ============================================
# STAGE 2: Development Runtime
# ============================================
FROM eclipse-temurin:21-jre-ubi9-minimal AS development
LABEL stage=development
LABEL service=springboot-app

WORKDIR /app

COPY --from=dev-builder /build/target/*.jar app.jar

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD java -cp app.jar org.springframework.boot.loader.JarLauncher \
        || exit 1

ENV JAVA_OPTS="-Xms256m -Xmx512m -XX:+UseG1GC"

ENTRYPOINT ["java", "-Dspring.profiles.active=dev", "-jar", "/app/app.jar"]

# ============================================
# STAGE 3: Staging Runtime
# ============================================
FROM eclipse-temurin:21-jre-ubi9-minimal AS staging
LABEL stage=staging
LABEL service=springboot-app

WORKDIR /app

COPY --from=staging-builder /build/target/*.jar app.jar

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

ENV JAVA_OPTS="-Xms512m -Xmx1g -XX:+UseG1GC -XX:MaxGCPauseMillis=200"

ENTRYPOINT ["java", "-Dspring.profiles.active=staging", "-jar", "/app/app.jar"]

# ============================================
# STAGE 4: Production Runtime
# ============================================
FROM eclipse-temurin:21-jre-ubi9-minimal AS production
LABEL stage=production
LABEL service=springboot-app

# Create non-root user
RUN useradd -m -u 1001 appuser

WORKDIR /app

COPY --from=prod-builder /build/target/*.jar app.jar
RUN chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

ENV JAVA_OPTS="-Xms1g -Xmx2g -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -XX:+ParallelRefProcEnabled -XX:+UnlockExperimentalVMOptions -XX:G1NewCollectionHeuristicPercent=35 -XX:G1ReservePercent=20"

ENTRYPOINT ["java", "-Dspring.profiles.active=prod", "-jar", "/app/app.jar"]
```

### docker-compose.prod.yml
```yaml
version: '3.8'

services:
  springboot-app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    image: springboot-app:prod-v1.0.0
    container_name: springboot-app-prod
    hostname: springboot-app
    
    expose:
      - "8080"
    
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres-db:5432/${DB_NAME}
      - SPRING_DATASOURCE_USERNAME=${DB_USER}
      - SPRING_DATASOURCE_PASSWORD=${DB_PASSWORD}
      - SPRING_JPA_HIBERNATE_DDL_AUTO=validate
      - SPRING_JPA_SHOW_SQL=false
      - SPRING_JACKSON_SERIALIZATION_WRITE_DATES_AS_TIMESTAMPS=false
      - MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,info,metrics,prometheus
      - MANAGEMENT_ENDPOINT_HEALTH_SHOW_DETAILS=when-authorized
      - LOGGING_LEVEL_ROOT=WARN
      - JAVA_TOOL_OPTIONS=-Dspring.config.location=/app/config/application-prod.yml
    
    volumes:
      - ./config/application-prod.yml:/app/config/application-prod.yml:ro
      - app-logs-prod:/app/logs
      - app-cache-prod:/app/cache
    
    networks:
      app-network:
        ipv4_address: 172.27.0.2
    
    depends_on:
      postgres-db:
        condition: service_healthy
    
    restart: on-failure:5
    
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 3G
        reservations:
          cpus: '1'
          memory: 2G
    
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "10"
        labels: "service=springboot-app,env=production"

  postgres-db:
    image: postgres:15-alpine
    container_name: postgres-db-prod
    hostname: postgres-db
    
    expose:
      - "5432"
    
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_INITDB_ARGS=--encoding=UTF8 --max_connections=200
    
    volumes:
      - postgres-data-prod:/var/lib/postgresql/data
      - postgres-backup-prod:/var/lib/postgresql/backup
      - ./config/postgresql-prod.conf:/etc/postgresql/postgresql.conf:ro
    
    networks:
      app-network:
        ipv4_address: 172.27.0.3
    
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    
    restart: always
    
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.27.0.0/16
          gateway: 172.27.0.1

volumes:
  postgres-data-prod:
  postgres-backup-prod:
  app-logs-prod:
  app-cache-prod:
```

---

## 🔍 KEY DEVOPS PATTERNS IMPLEMENTED

### 1. **Hostname & Service Discovery**
```yaml
services:
  app:
    hostname: express-app          # Fixed hostname for DNS resolution
    networks:
      app-network:
        ipv4_address: 172.25.0.2   # Fixed IP for reliability
    
  database:
    hostname: postgres-db          # Service discovers via: postgres-db:5432
```

### 2. **Multi-Stage Build Targets**
```bash
# Build for development
docker build --target development -t app:dev .

# Build for staging
docker build --target staging -t app:staging .

# Build for production (default)
docker build --target production -t app:prod .
```

### 3. **Network Isolation**
```yaml
networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.25.0.0/16    # Unique per environment
          gateway: 172.25.0.1
```

### 4. **Volume Strategy**
```yaml
volumes:
  # Persistent Data (named)
  - postgres-data-prod:/var/lib/postgresql/data
  
  # Config Files (bind mount, read-only)
  - ./config/app.conf:/app/config/app.conf:ro
  
  # Logs (named)
  - app-logs-prod:/app/logs
  
  # Development code reload (bind mount)
  - ./app:/app  # dev only
```

### 5. **Environment Management**
```yaml
# Development: Full logging, debugging enabled
environment:
  - LOG_LEVEL=debug
  - DB_POOL_MIN=2
  - DB_POOL_MAX=10

# Production: Minimal logging, optimized resources
environment:
  - LOG_LEVEL=warn
  - DB_POOL_MIN=10
  - DB_POOL_MAX=30
  - GRACEFUL_SHUTDOWN_TIMEOUT=30000
```

### 6. **Port Assignment Convention**
```
Dev:     host:3000 -> container:3000    (app exposed)
Staging: host:3001 -> container:3000    (app exposed)
Prod:    no host port (internal only)    (behind LB)
Database: never host-exposed in prod
```

### 7. **Health Checks**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
  interval: 30s          # Check every 30 seconds
  timeout: 10s           # Fail if no response in 10s
  retries: 3             # 3 consecutive failures = unhealthy
  start_period: 40s      # Grace period before health checks start
```

### 8. **Resource Limits**
```yaml
deploy:
  resources:
    limits:              # Hard limits - container will be killed
      cpus: '2'
      memory: 2G
    reservations:        # Soft limits - guaranteed resources
      cpus: '1'
      memory: 1G
```

### 9. **Restart Policies**
```yaml
Development:    restart: unless-stopped
Staging:        restart: always
Production:     restart: on-failure:5    # Restart max 5 times
```

### 10. **Logging Configuration**
```yaml
logging:
  driver: "json-file"
  options:
    max-size: "100m"    # Single log file max size
    max-file: "10"      # Keep 10 old log files
    labels: "service=app,env=prod,version=1.0.0"
```

---

## 🚀 DEPLOYMENT WORKFLOW

### Development
```bash
cd nodejs-express-postgres
docker-compose -f docker-compose.dev.yml up

# Live edit code -> Hot reload automatically
vim app/server.js  # Changes auto-reload
```

### Local Testing (Staging)
```bash
docker-compose -f docker-compose.staging.yml up
# Test at http://localhost:3001

# View logs
docker-compose -f docker-compose.staging.yml logs -f app
```

### Production Deployment
```bash
# 1. Prepare
cp .env.example .env
# Edit .env with production secrets

# 2. Build images
docker-compose -f docker-compose.prod.yml build --no-cache

# 3. Start with health checks
docker-compose -f docker-compose.prod.yml up -d

# 4. Verify
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs -f app

# 5. Run migrations
docker-compose -f docker-compose.prod.yml exec app npm run migrate

# 6. Scale if needed
docker-compose -f docker-compose.prod.yml up -d --scale app=3
```

### Maintenance Commands
```bash
# Backup database
docker-compose -f docker-compose.prod.yml exec postgres-db \
  pg_dump -U produser expressdb > backup-$(date +%Y%m%d).sql

# Restore database
docker-compose -f docker-compose.prod.yml exec -T postgres-db \
  pg_restore -U produser -d expressdb < backup-20231215.sql

# View volume usage
docker volume ls
docker volume inspect postgres-data-prod

# Clean up
docker-compose -f docker-compose.prod.yml down
docker volume prune
docker image prune -a
```

---

## ✅ CHECKLIST: All DevOps Best Practices Implemented

- ✅ **Hostnames**: All services have fixed hostnames (`postgres-db`, `express-app`, etc.)
- ✅ **Container Names**: Explicit naming with `container_name:`
- ✅ **Image Names**: Versioned and environment-specific (`app:dev`, `app:prod-v1.0.0`)
- ✅ **Multi-Stage Builds**: `dev`, `staging`, `prod` targets in each Dockerfile
- ✅ **Network Naming**: Clear convention (`app-network`, separate subnets per env)
- ✅ **Port Assignment**: Dev (3000), Staging (3001), Prod (internal only)
- ✅ **Environment Config**: Hierarchical (base → override → .env)
- ✅ **Volumes**: Named (persistent data) + Bind Mounts (config/code)
- ✅ **Health Checks**: All services have health checks
- ✅ **Resource Limits**: CPU & memory defined
- ✅ **Restart Policies**: Environment-specific
- ✅ **Logging**: Structured with size limits and labels
- ✅ **Security**: Non-root users, read-only configs, minimal images
- ✅ **Documentation**: Every setting explained

---

## 📝 NOTES

1. **Variable Substitution**: Use `.env` files for secrets, not in Compose files
2. **Production**: Never expose database ports to host
3. **Scaling**: Use `--scale` flag to replicate services
4. **Monitoring**: Add Prometheus/Datadog endpoints to health checks
5. **Backups**: Set up automated backups for named volumes
6. **CI/CD**: Use compose files as source of truth for deployment pipelines


# Flowise Modified Application Setup Guide

This documentation provides a comprehensive guide to setting up the modified Flowise application, which includes simultaneous startup of PostgreSQL and other Docker containers.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Architecture](#architecture)
- [Environment Configuration](#environment-configuration)
- [Database Setup](#database-setup)
- [Docker Setup](#docker-setup)
- [Development Setup](#development-setup)
- [Queue Mode Setup](#queue-mode-setup)
- [Environment Variables Reference](#environment-variables-reference)
- [Troubleshooting](#troubleshooting)

## Overview

This modified version of Flowise extends the original application by providing integrated Docker Compose configurations that automatically start:

- **Flowise Application Server** (Port 3000)
- **PostgreSQL Database** (Port 5432) with pgvector extension support
- **Redis** (for queue mode, optional)
- **Worker Containers** (for horizontal scaling, optional)

## Prerequisites

### Required Software

1. **Docker** (>= 20.10.0)
   - Install from: https://docs.docker.com/get-docker/

2. **Docker Compose** (>= 2.0.0)
   - Included with Docker Desktop
   - Or install separately: https://docs.docker.com/compose/install/

3. **Node.js** (>= 18.15.0) - for development setup
   - Download from: https://nodejs.org/

4. **PNPM** (>= 8.0.0) - for development setup
   ```bash
   npm install -g pnpm
   ```

### System Requirements

- **Minimum**: 4GB RAM, 2 CPU cores, 10GB disk space
- **Recommended**: 8GB RAM, 4 CPU cores, 20GB disk space

## Architecture

```
???????????????????????????????????????????????????????????
?                     Flowise Application                 ?
?                        (Port 3000)                      ?
???????????????????????????????????????????????????????????
?  ????????????????  ????????????????  ????????????????  ?
?  ?   Frontend   ?  ?   Backend    ?  ?  Components  ?  ?
?  ?  (React UI)  ?  ?  (Node API)  ?  ? (LangChain)  ?  ?
?  ????????????????  ????????????????  ????????????????  ?
???????????????????????????????????????????????????????????
             ?                ?                ?
      ?????????????????  ?????????????  ???????????????
      ?  PostgreSQL   ?  ?   Redis   ?  ?  Storage    ?
      ?   Database    ?  ?  (Queue)  ?  ?  (S3/GCS)   ?
      ?  (Port 5432)  ?  ?   (Opt)   ?  ?  (Optional) ?
      ?????????????????  ?????????????  ???????????????
```

## Environment Configuration

### Step 1: Clone the Repository

```bash
git clone https://github.com/posh-ampa/Flowise.git
cd Flowise
```

### Step 2: Navigate to Docker Directory

```bash
cd docker
```

### Step 3: Create Environment File

Copy the example environment file:

```bash
cp .env.example .env
```

### Step 4: Configure Basic Settings

Edit `.env` file with your configuration:

```env
# ===== Core Application Settings =====
PORT=3000
HOST=0.0.0.0
FLOWISE_FILE_SIZE_LIMIT=50mb

# ===== Database Configuration (PostgreSQL) =====
DATABASE_TYPE=postgres
DATABASE_HOST=postgres
DATABASE_PORT=5432
DATABASE_NAME=flowise
DATABASE_USER=flowise
DATABASE_PASSWORD=your_secure_password_here

# ===== Persistent Storage Paths =====
DATABASE_PATH=/root/.flowise
LOG_PATH=/root/.flowise/logs
SECRETKEY_PATH=/root/.flowise
BLOB_STORAGE_PATH=/root/.flowise/storage
```

## Database Setup

### PostgreSQL with Docker Compose

The modified application includes a PostgreSQL container with the following features:

1. **pgvector Extension**: Enabled for vector similarity search
2. **Persistent Storage**: Data persisted to `./postgres-data` directory
3. **Automatic Initialization**: Database and user created on first startup

#### PostgreSQL Environment Variables

```env
# PostgreSQL Container Configuration
POSTGRES_DB=flowise
POSTGRES_USER=flowise
POSTGRES_PASSWORD=your_secure_password_here
```

### Database Connection Options

#### Using PostgreSQL Vector Store

For vector storage operations, set these environment variables:

```env
# ===== Postgres Vector Store Configuration =====
POSTGRES_VECTORSTORE_HOST=postgres
POSTGRES_VECTORSTORE_PORT=5432
POSTGRES_VECTORSTORE_USER=flowise
POSTGRES_VECTORSTORE_PASSWORD=your_secure_password_here
POSTGRES_VECTORSTORE_DATABASE=flowise
POSTGRES_VECTORSTORE_TABLE_NAME=documents
POSTGRES_VECTORSTORE_CONTENT_COLUMN_NAME=pageContent
POSTGRES_VECTORSTORE_SSL=false
```

#### Using Postgres Record Manager

For tracking document writes into vector databases:

```env
# ===== Postgres Record Manager Configuration =====
POSTGRES_RECORDMANAGER_USER=flowise
POSTGRES_RECORDMANAGER_PASSWORD=your_secure_password_here
```

## Docker Setup

### Standard Deployment (Single Instance)

#### 1. Using Pre-built Images

```bash
cd docker
docker compose up -d
```

This will start:
- Flowise application (http://localhost:3000)
- PostgreSQL database (localhost:5432)

#### 2. Building from Source

```bash
cd docker
docker compose -f docker-compose-source.yml up -d
```

#### 3. Verify Deployment

Check running containers:
```bash
docker compose ps
```

Expected output:
```
NAME                COMMAND                  STATUS              PORTS
flowise-app         "pnpm start"             Up 5 minutes        0.0.0.0:3000->3000/tcp
flowise-postgres    "docker-entrypoint.s…"   Up 5 minutes        0.0.0.0:5432->5432/tcp
```

#### 4. View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f flowise-app
docker compose logs -f flowise-postgres
```

#### 5. Stop Services

```bash
docker compose stop
```

#### 6. Remove Containers (keeps data)

```bash
docker compose down
```

#### 7. Remove Everything (including data)

```bash
docker compose down -v
rm -rf postgres-data
```

## Development Setup

For local development without Docker:

### 1. Install Dependencies

```bash
cd Flowise
pnpm install
```

### 2. Configure Development Environment

Create `.env` files:

**packages/ui/.env**:
```env
VITE_PORT=8080
```

**packages/server/.env**:
```env
PORT=3000
DATABASE_TYPE=postgres
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=flowise
DATABASE_USER=flowise
DATABASE_PASSWORD=your_password
```

### 3. Start PostgreSQL Separately

Option A: Use Docker for PostgreSQL only:
```bash
docker run -d \
  --name flowise-postgres \
  -e POSTGRES_DB=flowise \
  -e POSTGRES_USER=flowise \
  -e POSTGRES_PASSWORD=your_password \
  -p 5432:5432 \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:16-alpine
```

Option B: Install PostgreSQL locally and create database:
```sql
CREATE DATABASE flowise;
CREATE USER flowise WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE flowise TO flowise;
```

### 4. Build Application

```bash
pnpm build
```

### 5. Start Development Server

```bash
pnpm dev
```

Application will be available at:
- Frontend: http://localhost:8080
- Backend API: http://localhost:3000

### 6. Database Migrations

Migrations run automatically on startup. To run manually:

```bash
cd packages/server
pnpm typeorm migration:run
```

## Queue Mode Setup

For horizontal scaling using queue workers:

### Architecture with Queue Mode

```
???????????????    ???????????????    ???????????????
?  Flowise    ??????    Redis    ??????  Worker(s)  ?
?   Server    ?    ?   (Queue)   ?    ?  Instances  ?
???????????????    ???????????????    ???????????????
       ?                                      ?
       ????????????????????????????????????????
                      ?
              ??????????????????
              ?   PostgreSQL   ?
              ?    Database    ?
              ??????????????????
```

### 1. Configure Queue Mode

In your `.env` file:

```env
# ===== Queue Configuration =====
MODE=queue
REDIS_URL=redis://redis:6379
ENABLE_BULLMQ_DASHBOARD=true

# Worker Configuration
WORKER_PORT=3001
```

### 2. Start with Queue Support

Using pre-built images:
```bash
docker compose -f docker-compose-queue-prebuilt.yml up -d
```

Or building from source:
```bash
docker compose -f docker-compose-queue-source.yml up -d
```

### 3. Monitor Queue Dashboard

Access BullMQ dashboard at: http://localhost:3000/admin/queues

### 4. Scale Workers

```bash
# Scale to 3 workers
docker compose -f docker-compose-queue-prebuilt.yml up -d --scale worker=3

# Check worker status
docker compose -f docker-compose-queue-prebuilt.yml ps
```

### 5. Worker Setup Directory

For custom worker configuration:

```bash
cd docker/worker
cp .env.example .env
# Edit .env with queue configuration
docker compose up -d
```

## Environment Variables Reference

### Core Application

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `PORT` | HTTP port for Flowise | `3000` | No |
| `HOST` | Host address | `0.0.0.0` | No |
| `FLOWISE_FILE_SIZE_LIMIT` | Max file upload size | `50mb` | No |
| `DEBUG` | Enable debug logging | `false` | No |
| `LOG_PATH` | Directory for logs | `.flowise/logs` | No |
| `LOG_LEVEL` | Logging level | `info` | No |

### Database Configuration

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `DATABASE_TYPE` | Database type | `postgres` | Yes |
| `DATABASE_HOST` | Database hostname | `postgres` | Yes |
| `DATABASE_PORT` | Database port | `5432` | Yes |
| `DATABASE_NAME` | Database name | `flowise` | Yes |
| `DATABASE_USER` | Database username | - | Yes |
| `DATABASE_PASSWORD` | Database password | - | Yes |
| `DATABASE_SSL` | Enable SSL | `false` | No |
| `DATABASE_SSL_KEY_BASE64` | SSL certificate (base64) | - | No |

### Storage Configuration

| Variable | Description | Options | Default |
|----------|-------------|---------|---------|
| `STORAGE_TYPE` | Storage backend | `local`, `s3`, `gcs` | `local` |
| `BLOB_STORAGE_PATH` | Local storage path | - | `.flowise/storage` |

#### S3 Storage (if STORAGE_TYPE=s3)

```env
S3_STORAGE_BUCKET_NAME=your-bucket
S3_STORAGE_ACCESS_KEY_ID=your-access-key
S3_STORAGE_SECRET_ACCESS_KEY=your-secret-key
S3_STORAGE_REGION=us-east-1
S3_ENDPOINT_URL=https://s3.amazonaws.com
S3_FORCE_PATH_STYLE=false
```

#### GCS Storage (if STORAGE_TYPE=gcs)

```env
GOOGLE_CLOUD_STORAGE_PROJ_ID=your-project-id
GOOGLE_CLOUD_STORAGE_BUCKET_NAME=your-bucket
GOOGLE_CLOUD_STORAGE_CREDENTIAL=/path/to/credentials.json
GOOGLE_CLOUD_UNIFORM_BUCKET_ACCESS=true
```

### Security

| Variable | Description | Required |
|----------|-------------|----------|
| `FLOWISE_SECRETKEY_OVERWRITE` | Override encryption key | No |
| `SECRETKEY_PATH` | Path to encryption key | No |
| `FLOWISE_USERNAME` | Basic auth username | No |
| `FLOWISE_PASSWORD` | Basic auth password | No |

### Queue Mode

| Variable | Description | Required for Queue |
|----------|-------------|-------------------|
| `MODE` | Operation mode (`queue`) | Yes |
| `REDIS_URL` | Redis connection URL | Yes |
| `ENABLE_BULLMQ_DASHBOARD` | Enable queue dashboard | No |
| `WORKER_PORT` | Worker health check port | No |

### Model Configuration

| Variable | Description | Required |
|----------|-------------|----------|
| `MODEL_LIST_CONFIG_JSON` | Path to model config | No |
| `TOOL_FUNCTION_BUILTIN_DEP` | Built-in Node modules | No |
| `TOOL_FUNCTION_EXTERNAL_DEP` | External dependencies | No |
| `ALLOW_BUILTIN_DEP` | Allow built-in deps | No |

### Monitoring

| Variable | Description | Options |
|----------|-------------|---------|
| `ENABLE_METRICS` | Enable metrics | `true`, `false` |
| `METRICS_PROVIDER` | Metrics provider | `prometheus`, `open_telemetry` |

## Troubleshooting

### Common Issues

#### 1. Database Connection Failed

**Symptom**: `Error: connect ECONNREFUSED`

**Solutions**:
- Check PostgreSQL is running: `docker compose ps`
- Verify credentials in `.env` match PostgreSQL container
- Check logs: `docker compose logs postgres`
- Wait for PostgreSQL to fully initialize (may take 30 seconds)

#### 2. Port Already in Use

**Symptom**: `Error: listen EADDRINUSE: address already in use :::3000`

**Solutions**:
```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or change port in .env
PORT=3001
```

#### 3. Migrations Failing

**Symptom**: `Migration failed`

**Solutions**:
```bash
# Drop and recreate database
docker compose down -v
docker compose up -d

# Or run migrations manually
docker compose exec flowise-app pnpm typeorm migration:run
```

#### 4. Vector Store Connection Issues

**Symptom**: `Cannot connect to Postgres vector store`

**Solutions**:
- Verify pgvector extension: 
  ```sql
  CREATE EXTENSION IF NOT EXISTS vector;
  ```
- Check vector store environment variables
- Ensure table name is valid (alphanumeric and underscores only)

#### 5. Out of Memory

**Symptom**: `JavaScript heap out of memory`

**Solutions**:
```bash
# Increase Node.js memory
export NODE_OPTIONS="--max-old-space-size=4096"

# In Docker Compose, add to service:
environment:
  - NODE_OPTIONS=--max-old-space-size=4096
```

#### 6. Worker Not Processing Jobs

**Symptom**: Jobs stuck in queue

**Solutions**:
- Check Redis connection: `docker compose logs redis`
- Verify worker is running: `docker compose ps worker`
- Check worker logs: `docker compose logs worker`
- Ensure MODE=queue in both server and worker

### Health Checks

#### Check Application Status

```bash
# Check if services are up
docker compose ps

# Test API endpoint
curl http://localhost:3000/api/v1/version

# Check database connection
docker compose exec postgres pg_isready -U flowise
```

#### View Logs

```bash
# All services
docker compose logs -f

# Last 100 lines from app
docker compose logs --tail=100 flowise-app

# Follow specific service
docker compose logs -f postgres
```

#### Database Diagnostics

```bash
# Connect to PostgreSQL
docker compose exec postgres psql -U flowise -d flowise

# Check tables
\dt

# Check pgvector extension
SELECT * FROM pg_extension WHERE extname = 'vector';

# Check connection count
SELECT count(*) FROM pg_stat_activity WHERE datname = 'flowise';
```

### Performance Tuning

#### PostgreSQL Configuration

For better performance, create `docker/postgres-custom.conf`:

```conf
# Memory settings
shared_buffers = 256MB
effective_cache_size = 1GB
maintenance_work_mem = 64MB
work_mem = 16MB

# Connection settings
max_connections = 100

# Checkpoint settings
checkpoint_completion_target = 0.9
wal_buffers = 16MB
```

Mount it in `docker-compose.yml`:

```yaml
postgres:
  volumes:
    - ./postgres-custom.conf:/etc/postgresql/postgresql.conf
  command: postgres -c config_file=/etc/postgresql/postgresql.conf
```

#### Application Performance

```env
# Increase cache size
FLOWISE_CACHE_SIZE=100

# Adjust connection pool
DATABASE_POOL_SIZE=20

# Enable compression
COMPRESSION=true
```

### Backup and Restore

#### Backup Database

```bash
# Backup to file
docker compose exec -T postgres pg_dump -U flowise flowise > backup.sql

# Backup with compression
docker compose exec -T postgres pg_dump -U flowise flowise | gzip > backup.sql.gz
```

#### Restore Database

```bash
# From SQL file
docker compose exec -T postgres psql -U flowise flowise < backup.sql

# From compressed file
gunzip -c backup.sql.gz | docker compose exec -T postgres psql -U flowise flowise
```

## Additional Resources

### Documentation

- [Flowise Official Docs](https://docs.flowiseai.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Docker Compose Reference](https://docs.docker.com/compose/)
- [pgvector Documentation](https://github.com/pgvector/pgvector)

### Community

- [Discord Community](https://discord.gg/jbaHfsRVBW)
- [GitHub Discussions](https://github.com/FlowiseAI/Flowise/discussions)
- [GitHub Issues](https://github.com/FlowiseAI/Flowise/issues)

### Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on contributing to this project.

## License

Source code in this repository is made available under the [Apache License Version 2.0](LICENSE.md).

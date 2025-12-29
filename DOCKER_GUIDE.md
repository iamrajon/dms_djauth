# 🐳 Docker PROJCT SETUP GUIDE - DJAUTH

## 🚀 Quick Start


### 2. Build Docker Images
```bash
docker-compose build
```
### 3. Start All Services
```bash
docker-compose up -d
```

### 4. Check Running Containers
```bash
docker-compose ps
```

### 5. View Logs
```bash
docker-compose logs -f
docker-compose logs -f web 
```
# Build without cache (clean build)
docker-compose build --no-cache

# Rebuild and start
docker-compose up -d --build


### Stopping & Removing

```bash
# Stop all services
docker-compose down

# Stop and remove volumes (⚠️ DELETES DATA)
docker-compose down -v

# Stop specific service
docker-compose stop web

# Restart all services
docker-compose restart

# Restart specific service
docker-compose restart web
```


### Executing Commands

```bash
# Run Django management commands
docker-compose exec web python manage.py <command>
docker-compose exec db psql -U rajon -d dev_database
```


## 📊 Volume Management

```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect linkly_redis_data

# Remove unused volumes
docker volume prune
```



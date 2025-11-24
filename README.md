# Docker Multi-Container Application

A complete Docker setup with multi-container architecture using Docker Compose for a full-stack application.

## 🏗️ Architecture

- **Frontend**: React application (Nginx)
- **Backend**: Node.js API server
- **Database**: PostgreSQL
- **Cache**: Redis
- **Message Queue**: RabbitMQ
- **Monitoring**: Prometheus + Grafana

## 📋 Prerequisites

- Docker >= 20.10
- Docker Compose >= 2.0

## 🚀 Quick Start

```bash
# Clone the repository
git clone <your-repo>

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

## 📁 Project Structure

```
.
├── docker-compose.yml       # Main compose file
├── frontend/
│   ├── Dockerfile
│   └── nginx.conf
├── backend/
│   ├── Dockerfile
│   └── src/
├── database/
│   └── init.sql
├── prometheus/
│   └── prometheus.yml
└── README.md
```

## 🔧 Services

### Frontend (Port 3000)
- React application served via Nginx
- Production-optimized build

### Backend API (Port 5000)
- Node.js Express server
- RESTful API endpoints
- Health check endpoint

### PostgreSQL (Port 5432)
- Persistent data storage
- Initialized with schema

### Redis (Port 6379)
- Caching layer
- Session storage

### RabbitMQ (Port 5672)
- Message queue
- Management UI on port 15672

### Prometheus (Port 9090)
- Metrics collection
- Service monitoring

### Grafana (Port 3001)
- Visualization dashboards
- Pre-configured dashboards

## 📊 Access Points

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- Grafana: http://localhost:3001 (admin/admin)
- RabbitMQ Management: http://localhost:15672 (guest/guest)
- Prometheus: http://localhost:9090

## 🔒 Environment Variables

Create `.env` file:

```env
POSTGRES_DB=myapp
POSTGRES_USER=admin
POSTGRES_PASSWORD=changeme
REDIS_PASSWORD=changeme
NODE_ENV=production
```

## 🛠️ Development

```bash
# Start in development mode
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Rebuild specific service
docker-compose build backend

# Execute command in container
docker-compose exec backend npm test
```

## 📝 Production Deployment

```bash
# Build production images
docker-compose -f docker-compose.yml -f docker-compose.prod.yml build

# Deploy
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 🔍 Monitoring

- Check service health: `docker-compose ps`
- View logs: `docker-compose logs [service-name]`
- Monitor resources: `docker stats`

## 🧪 Testing

```bash
# Run tests
docker-compose exec backend npm test

# Integration tests
docker-compose exec backend npm run test:integration
```

## 📄 License

MIT License


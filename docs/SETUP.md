# LAZ MKU Melati - Setup Guide

Complete setup instructions for development environment.

## Prerequisites

### System Requirements
- macOS 10.15+ / Windows 10+ / Linux
- Git 2.20+
- Docker & Docker Compose

### Software to Install
1. **Node.js 18+ LTS**
   ```bash
   # macOS with Homebrew
   brew install node@18
   
   # Or download from https://nodejs.org/
   ```

2. **Docker Desktop**
   - Download from https://www.docker.com/products/docker-desktop
   - Ensure Docker daemon is running

3. **Git**
   ```bash
   # macOS with Homebrew
   brew install git
   
   # Or download from https://git-scm.com/
   ```

## Project Setup

### 1. Clone/Navigate to Project
```bash
cd LAZ-MKU-Melati
```

### 2. Initialize Git Hooks (Optional but Recommended)
```bash
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### 3. Start Database & Services

```bash
# Start MySQL, PhpMyAdmin, Redis with Docker Compose
docker-compose up -d

# Verify services are running
docker-compose ps

# View logs
docker-compose logs -f mysql
```

Database will be available after ~30 seconds.

### 4. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with proper values:
# - Database credentials (should match docker-compose.yml)
# - JWT secret
# - Payment gateway keys (Midtrans)
nano .env

# Run database migrations
npm run migrate

# Seed initial data (optional)
npm run seed

# Start development server
npm run dev
```

Backend will run on `http://localhost:3000`

### 5. Frontend Setup (New Terminal)

```bash
cd frontend

# Install dependencies
npm install

# Create environment file
cp .env.local.example .env.local

# Edit .env.local with backend API URL
nano .env.local

# Start development server
npm run dev
```

Frontend will run on `http://localhost:3001`

### 6. Mobile App Setup (New Terminal)

```bash
cd mobile

# Install dependencies
npm install

# Create .env file
cat > .env << EOF
EXPO_PUBLIC_API_BASE_URL=http://localhost:3000/api
EXPO_PUBLIC_APP_NAME=LAZ MKU Melati
EOF

# Start Expo development server
npx expo start
```

Expo will provide QR code to scan with Expo Go app on your phone, or use iOS/Android simulators.

## Database Access

### PhpMyAdmin
- URL: `http://localhost:8081`
- Username: `laz_user`
- Password: `laz_password_123`
- Database: `laz_mku_melati`

### MySQL Client
```bash
# Connect via command line
mysql -h 127.0.0.1 -u laz_user -p laz_mku_melati

# Password: laz_password_123
```

## Environment Files

### Backend (.env)
```env
# Server
NODE_ENV=development
PORT=3000
API_URL=http://localhost:3000

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=laz_user
DB_PASSWORD=laz_password_123
DB_NAME=laz_mku_melati

# JWT
JWT_SECRET=your_secret_key_here_min_32_chars
JWT_EXPIRE=24h
JWT_REFRESH_EXPIRE=7d

# Midtrans
MIDTRANS_SERVER_KEY=your_midtrans_server_key
MIDTRANS_CLIENT_KEY=your_midtrans_client_key
MIDTRANS_IS_PRODUCTION=false

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password

# File Storage
STORAGE_TYPE=local  # or 's3'
STORAGE_PATH=./uploads

# Redis (optional)
REDIS_HOST=localhost
REDIS_PORT=6379
```

### Frontend (.env.local)
```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api
NEXT_PUBLIC_APP_NAME=LAZ MKU Melati
NEXT_PUBLIC_APP_DESCRIPTION=Platform Manajemen Zakat, Infaq, Sedekah
```

### Mobile (.env)
```env
EXPO_PUBLIC_API_BASE_URL=http://localhost:3000/api
EXPO_PUBLIC_APP_NAME=LAZ MKU Melati
```

## Service Status Check

```bash
# Check all services
docker-compose ps

# Expected output:
# NAME                  STATUS
# laz-mku-mysql         Up (healthy)
# laz-mku-phpmyadmin    Up
# laz-mku-redis         Up (healthy)
```

## Development Server Ports

| Service | Port | URL |
|---------|------|-----|
| Backend API | 3000 | http://localhost:3000 |
| Frontend Web | 3001 | http://localhost:3001 |
| PhpMyAdmin | 8081 | http://localhost:8081 |
| MySQL | 3306 | localhost:3306 |
| Redis | 6379 | localhost:6379 |
| Expo (Metro) | 8081 | http://localhost:8081 |

## Useful Commands

### Backend
```bash
cd backend

npm run dev           # Start dev server
npm run build         # Build for production
npm run test          # Run tests
npm run migrate       # Run database migrations
npm run seed          # Seed sample data
npm run lint          # Run linter
```

### Frontend
```bash
cd frontend

npm run dev           # Start dev server
npm run build         # Build for production
npm run start         # Start production server
npm run test          # Run tests
npm run lint          # Run linter
```

### Mobile
```bash
cd mobile

npx expo start        # Start dev server
npx expo run:ios      # Run on iOS simulator
npx expo run:android  # Run on Android emulator
npm run test          # Run tests
```

### Docker
```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f [service-name]

# Restart service
docker-compose restart [service-name]

# Rebuild services
docker-compose build

# Remove volumes (careful!)
docker-compose down -v
```

## Troubleshooting

### MySQL Connection Refused
```bash
# Check if MySQL is running
docker-compose ps

# Restart MySQL
docker-compose restart mysql

# Wait 30 seconds for MySQL to initialize
sleep 30

# Test connection
docker-compose exec mysql mysql -u laz_user -p laz_mku_melati
```

### Port Already in Use
```bash
# Kill process using port 3000 (macOS/Linux)
lsof -ti:3000 | xargs kill -9

# Or change port in .env
PORT=3001
```

### Node Modules Issues
```bash
# Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Database Migration Failed
```bash
# Reset database (careful - deletes all data!)
docker-compose down -v
docker-compose up -d mysql

# Wait for MySQL
sleep 30

# Run migrations again
npm run migrate
npm run seed
```

## Next Steps

1. Review API documentation: `docs/API.md`
2. Review Database schema: `docs/DATABASE.md`
3. Start development in backend, frontend, or mobile directory
4. Check README.md in each directory for specific setup

## Support

For issues or questions, please create an issue in the repository or contact the development team.

# JetPrintPro - Quick Start Guide

## 🚀 5-Minute Setup

### Prerequisites
- Node.js 16+ ([Download](https://nodejs.org/))
- PostgreSQL 12+ ([Download](https://www.postgresql.org/download/))
- Git
- npm or yarn

### Step 1: Clone Repository
```bash
git clone https://github.com/tamzkie24/JetPrintPro.git
cd JetPrintPro
```

### Step 2: Setup Database

```bash
# Create database
psql -U postgres
CREATE DATABASE jetprintpro;
CREATE DATABASE jetprintpro_test;
\q

# Run migrations
cd backend
npm install
npm run migrate

# Seed demo data
npm run seed
```

### Step 3: Setup Backend

```bash
cd backend

# Create .env file
cp .env.example .env

# Install dependencies
npm install

# Start server
npm start
```

Server runs on: `http://localhost:5000`

### Step 4: Setup Frontend

```bash
# In new terminal
cd frontend

# Install dependencies
npm install

# Start application
npm start
```

Application opens at: `http://localhost:3000`

### Step 5: Login

**Admin Account:**
```
Email: admin@jetprintpro.com
Password: Admin@123456
```

**Other Demo Accounts:**
```
manager@jetprintpro.com / Manager@123456
designer@jetprintpro.com / Designer@123456
production@jetprintpro.com / Prod@123456
cashier@jetprintpro.com / Cashier@123456
sales@jetprintpro.com / Sales@123456
```

---

## 🐳 Docker Quick Start (Alternative)

```bash
# Start all services
docker-compose up -d

# Wait for services to start (30 seconds)
sleep 30

# Run migrations
docker-compose exec backend npm run migrate

# Seed data
docker-compose exec backend npm run seed

# Access application
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000/api
# Database: localhost:5432

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

---

## 📝 Project Structure

```
JetPrintPro/
├── backend/                 # Node.js Express API
│   ├── src/
│   │   ├── config/         # Configuration
│   │   ├── controllers/    # Route controllers
│   │   ├── services/       # Business logic
│   │   ├── models/         # Database models
│   │   ├── middleware/     # Custom middleware
│   │   ├── routes/         # API routes
│   │   ├── utils/          # Utilities
│   │   └── __tests__/      # Tests
│   ├── database/
│   │   ├── migrations/     # Database migrations
│   │   └── seeders/        # Seed data
│   ├── package.json
│   └── .env
│
├── frontend/                # React Application
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── hooks/          # Custom hooks
│   │   ├── services/       # API services
│   │   ├── context/        # Context API
│   │   ├── styles/         # Global styles
│   │   ├── utils/          # Utilities
│   │   ├── App.jsx
│   │   └── index.jsx
│   ├── public/
│   ├── package.json
│   └── .env.local
│
├── database/                # Database files
│   ├── schema/
│   └── dumps/
│
├── docs/                    # Documentation
│   ├── DATABASE_SCHEMA.md
│   ├── API_DOCUMENTATION.md
│   ├── TESTING_GUIDE.md
│   ├── DEPLOYMENT.md
│   └── ARCHITECTURE.md
│
├── docker/
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── docker-compose.yml
│
├── .github/
│   └── workflows/           # CI/CD workflows
│
├── README.md
├── .env.example
├── .gitignore
└── docker-compose.yml
```

---

## 🧪 Testing

### Run Tests

```bash
# Backend unit tests
cd backend
npm test

# Frontend tests
cd frontend
npm test

# E2E tests
npx cypress open
```

### API Testing with Postman

1. Import: `docs/postman/JetPrintPro.postman_collection.json`
2. Configure environment with `base_url` and `auth_token`
3. Run test requests

---

## 📚 Available Scripts

### Backend

```bash
cd backend

# Development
npm start              # Start dev server
npm run dev            # With nodemon
npm test               # Run tests
npm run test:watch     # Watch mode

# Database
npm run migrate        # Run migrations
npm run migrate:undo   # Rollback migration
npm run seed           # Seed test data

# Production
npm run build          # Build
npm run start:prod     # Start production
```

### Frontend

```bash
cd frontend

# Development
npm start              # Start dev server
npm run build          # Production build
npm test               # Run tests
npm run test:watch     # Watch mode

# Other
npm run lint           # Lint code
npm run format         # Format code
```

---

## 🔧 Configuration

### Backend .env

```env
NODE_ENV=development
PORT=5000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=jetprintpro
DB_USER=postgres
DB_PASSWORD=password

JWT_SECRET=your_secret_key
JWT_EXPIRE=7d

UPLOAD_DIR=uploads
MAX_FILE_SIZE=52428800
```

### Frontend .env.local

```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_ENV=development
```

---

## 🐛 Troubleshooting

### Port Already in Use

```bash
# Kill process on port 5000
lsof -ti:5000 | xargs kill -9

# Or use different port
PORT=5001 npm start
```

### Database Connection Error

```bash
# Check PostgreSQL status
psql -U postgres

# Create database if not exists
CREATE DATABASE jetprintpro;
```

### Node Modules Issues

```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

---

## 📖 Documentation

- [Database Schema](./DATABASE_SCHEMA.md)
- [API Documentation](./API_DOCUMENTATION.md)
- [Testing Guide](./TESTING_GUIDE.md)
- [Deployment](./DEPLOYMENT.md)
- [Architecture](./ARCHITECTURE.md)

---

## 🆘 Need Help?

- Check [Troubleshooting](./TESTING_GUIDE.md#troubleshooting) section
- Review [GitHub Issues](https://github.com/tamzkie24/JetPrintPro/issues)
- Read documentation files in `/docs`

---

## ✅ Checklist After Setup

- [ ] Backend running on http://localhost:5000
- [ ] Frontend running on http://localhost:3000
- [ ] Database connected and populated
- [ ] Can login with demo accounts
- [ ] Dashboard displays data
- [ ] Can create new records
- [ ] Can run tests successfully

---

**Ready to go! Happy coding! 🚀**

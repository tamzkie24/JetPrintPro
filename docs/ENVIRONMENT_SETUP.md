# Environment Setup Guide

## System Requirements

### Minimum
- RAM: 4GB
- Disk: 10GB
- CPU: 2 cores

### Recommended
- RAM: 8GB+
- Disk: 20GB+
- CPU: 4+ cores

---

## Windows Setup

### 1. Install Node.js
- Download from: https://nodejs.org/
- Choose LTS version (16+)
- Run installer, accept defaults
- Verify: `node --version` and `npm --version`

### 2. Install PostgreSQL
- Download from: https://www.postgresql.org/download/windows/
- Run installer
- Remember the password for `postgres` user
- Verify: Open pgAdmin 4 or `psql`

### 3. Install Git
- Download from: https://git-scm.com/
- Run installer, accept defaults
- Verify: `git --version`

### 4. Install Docker (Optional)
- Download Docker Desktop: https://www.docker.com/products/docker-desktop
- Run installer
- Restart system
- Verify: `docker --version`

### 5. IDE Setup

**Visual Studio Code** (Recommended)
```
1. Download: https://code.visualstudio.com/
2. Install extensions:
   - ES7+ React/Redux/React-Native snippets
   - Prettier - Code formatter
   - ESLint
   - Thunder Client or REST Client
   - PostgreSQL
```

---

## macOS Setup

### 1. Install Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Node.js
```bash
brew install node
node --version
npm --version
```

### 3. Install PostgreSQL
```bash
brew install postgresql
brew services start postgresql
psql --version
```

### 4. Install Git
```bash
brew install git
git --version
```

### 5. Install Docker (Optional)
```bash
brew install docker
brew install docker-compose
docker --version
```

### 6. IDE Setup
```bash
# Install VS Code
brew install --cask visual-studio-code
```

---

## Linux (Ubuntu/Debian) Setup

### 1. Update System
```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Node.js
```bash
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt install -y nodejs
node --version
npm --version
```

### 3. Install PostgreSQL
```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl start postgresql
sudo -u postgres psql
```

### 4. Install Git
```bash
sudo apt install -y git
git --version
```

### 5. Install Docker
```bash
sudo apt install -y docker.io docker-compose
sudo usermod -aG docker $USER
docker --version
```

### 6. Install VS Code
```bash
sudo apt install -y code
code --version
```

---

## Database Setup (All Platforms)

### Create Databases

```bash
# Connect to PostgreSQL
psql -U postgres

# Create production database
CREATE DATABASE jetprintpro;

# Create test database
CREATE DATABASE jetprintpro_test;

# Create user (optional but recommended)
CREATE USER jetprintpro_user WITH PASSWORD 'your_secure_password';

# Grant privileges
GRANT ALL PRIVILEGES ON DATABASE jetprintpro TO jetprintpro_user;
GRANT ALL PRIVILEGES ON DATABASE jetprintpro_test TO jetprintpro_user;

# Exit
\q
```

### Verify Connection

```bash
# Using psql
psql -U jetprintpro_user -d jetprintpro -h localhost

# Or with postgres user
psql -U postgres -d jetprintpro
```

---

## Node.js & npm Configuration

### Set npm Global Path (Optional)

**Windows (PowerShell as Admin):**
```powershell
npm config set prefix "$env:AppData\npm"
```

**macOS/Linux:**
```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```

### Install Global Tools

```bash
# Node package manager
npm install -g npm@latest

# Yarn (alternative)
npm install -g yarn

# Build tools
npm install -g @vue/cli
npm install -g create-react-app
```

### Configure npm Registry

```bash
# Use default npm registry
npm config set registry https://registry.npmjs.org/

# Or use Yarn as alternative
yarn config set registry https://registry.yarnpkg.com
```

---

## Environment Variables

### Backend .env Template

Create `backend/.env`:

```env
# Application
NODE_ENV=development
PORT=5000
APP_NAME=JetPrintPro
APP_URL=http://localhost:5000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=jetprintpro
DB_USER=postgres
DB_PASSWORD=password
DB_DIALECT=postgres

# JWT
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRE=7d
JWT_REFRESH_SECRET=your_super_secret_refresh_key
JWT_REFRESH_EXPIRE=30d

# File Upload
UPLOAD_DIR=uploads
MAX_FILE_SIZE=52428800
ALLOWED_FILE_TYPES=pdf,psd,ai,jpg,png,cdr

# Email (Future)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM=noreply@jetprintpro.com

# Logging
LOG_LEVEL=debug

# CORS
CORS_ORIGIN=http://localhost:3000

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### Frontend .env.local Template

Create `frontend/.env.local`:

```env
REACT_APP_NAME=JetPrintPro
REACT_APP_VERSION=1.0.0
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_ENV=development
REACT_APP_DEBUG=true
```

---

## IDE Configuration

### VS Code Settings

Create `.vscode/settings.json`:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.formatOnPaste": true,
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "prettier.singleQuote": true,
  "prettier.trailingComma": "es5",
  "prettier.tabWidth": 2,
  "eslint.alwaysShowStatus": true,
  "eslint.format.enable": true
}
```

### VS Code Launch Configuration

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Backend",
      "program": "${workspaceFolder}/backend/server.js",
      "cwd": "${workspaceFolder}/backend",
      "restart": true,
      "runtimeArgs": ["--exec", "node"]
    }
  ]
}
```

---

## Verification Checklist

```bash
# Check Node.js
node --version          # Should be v16+
npm --version          # Should be 7+

# Check Git
git --version          # Should show version

# Check PostgreSQL
psql --version         # Should show version

# Test npm install
mkdir test-project
cd test-project
npm init -y
npm install express
cd ..
rm -rf test-project

# Test database connection
psql -U postgres -d jetprintpro -c "SELECT 1;"
```

---

## Common Issues & Solutions

### Issue: "npm: command not found"
**Solution:** Node.js not installed or PATH not set. Reinstall Node.js.

### Issue: "psql: command not found"
**Solution:** PostgreSQL not installed or PATH not set.
- Windows: Add `C:\Program Files\PostgreSQL\13\bin` to PATH
- Mac: `brew install postgresql`
- Linux: `sudo apt install postgresql-client`

### Issue: PostgreSQL connection refused
**Solution:** PostgreSQL service not running
```bash
# macOS
brew services start postgresql

# Windows
net start PostgreSQL

# Linux
sudo systemctl start postgresql
```

### Issue: Port 5000 already in use
**Solution:** Use different port or kill existing process
```bash
# Find and kill process
lsof -ti:5000 | xargs kill -9
# Or specify different port
PORT=5001 npm start
```

---

## Performance Tuning (Optional)

### npm Configuration
```bash
npm config set fetch-timeout=120000
npm config set fetch-retry-mintimeout=20000
npm config set fetch-retry-maxtimeout=120000
```

### PostgreSQL Configuration
```bash
# Increase max connections (if needed)
psql -U postgres -c "ALTER SYSTEM SET max_connections = 200;"
psql -U postgres -c "SELECT pg_reload_conf();"
```

---

**Environment setup complete! Ready to develop! 🚀**

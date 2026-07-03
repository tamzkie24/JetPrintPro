# JetPrintPro - Professional Printing Management System

## 📋 Overview

JetPrintPro is a modern, comprehensive web-based Printing Management System designed for professional printing businesses. Built with React, Node.js, and PostgreSQL, it provides complete management of orders, production, inventory, and billing.

## 🎯 Target Users

- **Admin** - System configuration and user management
- **Manager** - Business analytics and operations oversight
- **Production Staff** - Job execution and status tracking
- **Designer** - Job design and file management
- **Cashier** - Payment processing and invoicing
- **Sales Staff** - Customer management and quotation

## 🏗️ Architecture

```
JetPrintPro/
├── frontend/              # React + Tailwind CSS + Material UI
├── backend/               # Node.js + Express REST API
├── database/              # PostgreSQL schema & migrations
├── docs/                  # Documentation
└── docker/                # Docker configuration
```

## 🚀 Tech Stack

### Frontend
- **React 18** - UI library
- **Tailwind CSS** - Utility-first CSS
- **Material UI** - Component library
- **Axios** - HTTP client
- **React Query** - State management
- **React Router** - Navigation
- **Chart.js/Recharts** - Analytics

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **JWT** - Authentication
- **Bcrypt** - Password hashing
- **Joi** - Validation
- **Morgan** - Logging

### Database
- **PostgreSQL** - Relational database
- **Sequelize/TypeORM** - ORM
- **Migrations** - Schema versioning

## 📦 Features

### Core Modules
1. **Dashboard** - Real-time analytics and KPIs
2. **Customer Management** - Customer profiles and history
3. **Product Database** - Product catalog with specifications
4. **Quotation System** - Auto-generated quotes with PDF export
5. **Job Order Management** - Order tracking and assignment
6. **Production Queue** - Multi-stage production tracking
7. **Material Inventory** - Stock management with auto-deduction
8. **Supplier Management** - Vendor profiles and history
9. **Purchase Orders** - PO generation and tracking
10. **Delivery Module** - Logistics and proof of delivery
11. **Billing System** - Invoicing and payment processing
12. **Employee Management** - Staff profiles and attendance
13. **Reports** - Comprehensive business analytics
14. **User Management** - RBAC and permissions
15. **Settings** - System configuration

## 🔒 Security Features

- JWT-based authentication
- Role-Based Access Control (RBAC)
- Password encryption (bcrypt)
- CSRF protection
- Rate limiting
- Audit logs
- Automatic session logout
- Input validation

## 📱 Responsive Design

- Mobile-first approach
- Tablet optimization
- Desktop full-feature support
- Dark/Light mode support
- Accessibility compliance

## 🚀 Getting Started

### Prerequisites
- Node.js 16+
- PostgreSQL 12+
- npm or yarn

### Installation

1. Clone the repository
```bash
git clone https://github.com/tamzkie24/JetPrintPro.git
cd JetPrintPro
```

2. Setup backend
```bash
cd backend
npm install
cp .env.example .env
npm run migrate
npm start
```

3. Setup frontend
```bash
cd frontend
npm install
npm start
```

## 🐳 Docker Setup

```bash
docker-compose up -d
```

## 📚 Documentation

See `/docs` for:
- Database schema
- API documentation
- Component guides
- Setup instructions

## 📝 License

Proprietary - JetPrintPro

## 👨‍💻 Author

Tamzkie24

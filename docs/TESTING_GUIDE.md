# JetPrintPro - Complete Testing Guide

## 🧪 Testing Overview

This guide covers all testing methods for JetPrintPro including:
- Unit Testing
- Integration Testing
- API Testing
- End-to-End Testing
- Manual Testing
- Performance Testing

---

## 1️⃣ Unit Testing

### Backend Unit Tests (Jest + Supertest)

```bash
cd backend
npm install --save-dev jest supertest @testing-library/jest-dom
```

**Test Structure:**
```
backend/
├── src/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   └── __tests__/
│       ├── unit/
│       │   ├── controllers/
│       │   ├── services/
│       │   └── models/
│       └── integration/
```

### Example Backend Unit Test

```bash
# Run specific test file
npm test -- src/__tests__/unit/services/userService.test.js

# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

### Frontend Unit Tests (Jest + React Testing Library)

```bash
cd frontend
npm install --save-dev @testing-library/react @testing-library/jest-dom
```

**Test Structure:**
```
frontend/
├── src/
│   ├── components/
│   │   ├── Dashboard/
│   │   │   ├── Dashboard.jsx
│   │   │   └── Dashboard.test.jsx
│   │   └── __tests__/
│       ├── pages/
│       └── hooks/
```

```bash
# Run React tests
npm test

# Coverage report
npm test -- --coverage

# Watch mode
npm test -- --watch
```

---

## 2️⃣ API Testing with Postman

### Setup Postman

1. **Import Postman Collection:**
   - Open Postman
   - Click "Import"
   - Select `docs/postman/JetPrintPro.postman_collection.json`

2. **Configure Environment:**
   - Create New Environment: `Development`
   - Variables:
     ```json
     {
       "base_url": "http://localhost:5000/api",
       "auth_token": "",
       "user_id": "",
       "customer_id": "",
       "job_id": ""
     }
     ```

### Test Workflows

#### Authentication Flow
```
1. POST /auth/register - Create new user
2. POST /auth/login - Login and get JWT token
3. Store token in {{auth_token}} variable
4. Use token in Authorization header for all requests
```

#### Customer Management Flow
```
1. POST /customers - Create customer
2. GET /customers - List all customers
3. GET /customers/:id - Get specific customer
4. PUT /customers/:id - Update customer
5. DELETE /customers/:id - Delete customer
```

#### Job Order Flow
```
1. POST /quotations - Create quotation
2. POST /job-orders - Convert to job order
3. GET /job-orders/:id - View job details
4. PATCH /job-orders/:id/timeline - Update production stage
5. POST /invoices - Generate invoice
```

---

## 3️⃣ Integration Testing

### Backend Integration Tests

```bash
cd backend

# Create test database
npm run db:test:setup

# Run integration tests
npm run test:integration

# Run with verbose output
npm run test:integration -- --verbose
```

**Example Integration Test:**

```javascript
// backend/src/__tests__/integration/jobOrder.test.js
describe('Job Order Integration Tests', () => {
  beforeAll(async () => {
    await setupTestDB();
  });

  afterAll(async () => {
    await teardownTestDB();
  });

  test('Create job order from quotation', async () => {
    // 1. Create customer
    const customer = await createCustomer({...});
    
    // 2. Create quotation
    const quotation = await createQuotation({
      customerId: customer.id,
      ...
    });
    
    // 3. Convert to job order
    const jobOrder = await convertToJobOrder(quotation.id);
    
    // 4. Assert
    expect(jobOrder).toBeDefined();
    expect(jobOrder.status).toBe('pending');
  });
});
```

---

## 4️⃣ End-to-End Testing with Cypress

### Setup Cypress

```bash
cd frontend
npm install --save-dev cypress
npx cypress open
```

**Test Structure:**
```
frontend/cypress/
├── fixtures/
│   ├── users.json
│   ├── customers.json
│   └── products.json
├── e2e/
│   ├── auth.cy.js
│   ├── dashboard.cy.js
│   ├── customers.cy.js
│   ├── job-orders.cy.js
│   └── billing.cy.js
└── support/
    ├── commands.js
    └── e2e.js
```

### Example E2E Test

```javascript
// frontend/cypress/e2e/job-orders.cy.js
describe('Job Order Management', () => {
  beforeEach(() => {
    // Login
    cy.login('admin@jetprintpro.com', 'password123');
    cy.visit('/dashboard/job-orders');
  });

  it('Should create a new job order', () => {
    // Click create button
    cy.get('[data-testid="btn-create-job"]').click();
    
    // Fill form
    cy.get('[name="customer_id"]').select('1');
    cy.get('[name="due_date"]').type('2026-12-31');
    cy.get('[name="priority"]').select('high');
    
    // Submit
    cy.get('[data-testid="btn-submit"]').click();
    
    // Assert success
    cy.contains('Job Order Created Successfully').should('be.visible');
    cy.url().should('include', '/job-orders/');
  });

  it('Should track job order through production stages', () => {
    cy.get('[data-testid="job-order-1"]').click();
    
    // Move through stages
    cy.get('[data-testid="stage-design"]').click();
    cy.get('[data-testid="btn-mark-complete"]').click();
    
    cy.get('[data-testid="stage-printing"]').click();
    cy.get('[data-testid="btn-mark-complete"]').click();
    
    // Verify job completed
    cy.get('[data-testid="job-status"]').should('contain', 'Completed');
  });
});
```

### Run Cypress Tests

```bash
# Open Cypress Test Runner (Interactive)
npx cypress open

# Run all tests headless
npx cypress run

# Run specific test file
npx cypress run --spec "cypress/e2e/job-orders.cy.js"

# Run with specific browser
npx cypress run --browser chrome

# Generate report
npx cypress run --reporter json
```

---

## 5️⃣ Docker Testing

### Test Entire Stack with Docker Compose

```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# Run database migrations
docker-compose exec backend npm run migrate

# Seed test data
docker-compose exec backend npm run seed

# Run tests in container
docker-compose exec backend npm test

# View logs
docker-compose logs -f backend
docker-compose logs -f frontend

# Stop services
docker-compose down
```

---

## 6️⃣ Manual Testing - Demo Login

### Default Test Users

```javascript
// Admin Account
Email: admin@jetprintpro.com
Password: Admin@123456

// Manager Account
Email: manager@jetprintpro.com
Password: Manager@123456

// Production Staff
Email: production@jetprintpro.com
Password: Prod@123456

// Designer Account
Email: designer@jetprintpro.com
Password: Designer@123456

// Cashier Account
Email: cashier@jetprintpro.com
Password: Cashier@123456

// Sales Account
Email: sales@jetprintpro.com
Password: Sales@123456
```

### Test Scenarios

#### Scenario 1: Complete Order-to-Delivery Flow

1. **Login as Sales Staff**
   - Email: `sales@jetprintpro.com`
   - Password: `Sales@123456`

2. **Create Customer**
   - Navigate to Customers → Add New
   - Fill in:
     - Business Name: "Test Print Shop"
     - Contact Person: "John Doe"
     - Phone: "09123456789"
     - Email: "john@testshop.com"
   - Click Save

3. **Create Quotation**
   - Navigate to Quotations → New
   - Select customer: "Test Print Shop"
   - Add products:
     - Product: Tarpaulin 10oz
     - Quantity: 100 sqft
     - Unit Price: 50.00
   - Apply discount: 10%
   - Click Generate PDF
   - Click Send to Customer

4. **Convert to Job Order**
   - Quotation Status should be "Approved"
   - Click "Convert to Job Order"
   - Fill Job Details:
     - Designer: Select from list
     - Printer: Select from list
     - Due Date: Select date
     - Priority: High
   - Click Create

5. **Login as Designer**
   - Email: `designer@jetprintpro.com`
   - Password: `Designer@123456`
   - Navigate to Dashboard → Pending Jobs
   - Open the created job
   - Upload design file (PDF, PSD, AI, etc.)
   - Click "Design Complete"

6. **Login as Production Staff**
   - Email: `production@jetprintpro.com`
   - Password: `Prod@123456`
   - Navigate to Production Queue
   - Find the job
   - Move through stages:
     - Ready to Print → Start
     - Printing → Mark Complete
     - Laminating → Mark Complete
     - Cutting → Mark Complete
     - Packaging → Mark Complete
   - Job should move to "Completed"

7. **Login as Cashier**
   - Email: `cashier@jetprintpro.com`
   - Password: `Cashier@123456`
   - Navigate to Billing → Invoices → New
   - Select Job Order
   - Review amounts
   - Click "Generate Invoice"
   - Record Payment:
     - Payment Method: Cash
     - Amount: Full amount
     - Click "Record Payment"

8. **Verify Delivery**
   - Login as Admin/Manager
   - Navigate to Delivery → Schedule New
   - Select completed job
   - Set delivery date
   - Assign driver
   - Status changes to "Delivered"

#### Scenario 2: Dashboard Analytics

1. **Login as Manager**
   - Email: `manager@jetprintpro.com`
   - Password: `Manager@123456`

2. **Verify Dashboard Displays:**
   - ✓ Today's Sales (should show recent invoices)
   - ✓ Monthly Sales (chart showing trend)
   - ✓ Pending Orders (count and list)
   - ✓ Printing Queue (status breakdown)
   - ✓ Finished Orders (today)
   - ✓ Deliveries Today
   - ✓ Top Customers (by revenue)
   - ✓ Top Selling Products
   - ✓ Revenue Charts
   - ✓ Material Usage
   - ✓ Printer Status

#### Scenario 3: Material Inventory

1. **Login as Admin**
   - Email: `admin@jetprintpro.com`
   - Password: `Admin@123456`

2. **Test Material Management:**
   - Navigate to Inventory → Materials
   - Add New Material:
     - Type: 10oz Tarpaulin
     - Roll Width: 1.6m
     - Roll Length: 100m
     - Supplier: Select from list
     - Cost: 5000.00
     - Click Save
   - Update Inventory:
     - Check "Low Stock Alerts" display
     - Verify auto-deduction after job printing
     - Create Purchase Order for low items

---

## 7️⃣ Performance Testing with LoadTesting

### Simulate Multiple Users

```bash
# Install k6 for load testing
curl https://github.com/grafana/k6/releases/download/v0.40.0/k6-v0.40.0-linux-amd64.tar.gz | tar xz

# Run load test
./k6 run docs/load-tests/api-test.js
```

**Example Load Test:**

```javascript
// docs/load-tests/api-test.js
import http from 'k6/http';
import { check } from 'k6';

export let options = {
  stages: [
    { duration: '30s', target: 20 },  // Ramp-up
    { duration: '1m30s', target: 100 }, // Stay at 100
    { duration: '30s', target: 0 },    // Ramp-down
  ],
};

export default function () {
  let res = http.get('http://localhost:5000/api/dashboard');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
}
```

---

## 8️⃣ Reporting & Coverage

### Generate Reports

```bash
# Backend coverage
cd backend
npm test -- --coverage --coverageReporters=html
open coverage/index.html

# Frontend coverage
cd frontend
npm test -- --coverage --watchAll=false
open coverage/lcov-report/index.html

# E2E report
npx cypress run --reporter json --reporter-options "mochaFile=cypress/reports/junit.xml"
```

### Expected Coverage Targets
- **Statements:** > 80%
- **Branches:** > 75%
- **Functions:** > 80%
- **Lines:** > 80%

---

## 9️⃣ CI/CD Pipeline Testing

### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  backend-tests:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: postgres
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: 16
      - run: cd backend && npm install && npm test

  frontend-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: 16
      - run: cd frontend && npm install && npm test -- --coverage

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: cypress-io/github-action@v2
        with:
          build: npm run build
          start: npm start
```

---

## 🔟 Testing Checklist

### Before Release

- [ ] All unit tests passing (coverage > 80%)
- [ ] All integration tests passing
- [ ] All E2E tests passing
- [ ] No console errors
- [ ] Performance benchmarks met
- [ ] Security audit completed
- [ ] Database migrations tested
- [ ] Backup/restore tested
- [ ] Mobile responsive tested
- [ ] Browser compatibility tested (Chrome, Firefox, Safari, Edge)
- [ ] Dark mode tested
- [ ] Accessibility audit passed
- [ ] Load test passed (100+ concurrent users)
- [ ] Manual testing scenarios completed
- [ ] Production data anonymization verified

---

## 📊 Test Data & Fixtures

### Reset Test Data

```bash
# Backend
cd backend
npm run db:seed:test

# Frontend (clear localStorage)
open browser console
localStorage.clear()
sessionStorage.clear()
```

---

## 🆘 Troubleshooting

### Common Issues

**Issue: Tests fail with database connection error**
```bash
# Solution: Ensure PostgreSQL is running
psql -U postgres -d jetprintpro -f database/schema.sql
```

**Issue: Frontend tests timeout**
```bash
# Solution: Increase timeout in jest config
# jest.config.js
testTimeout: 10000
```

**Issue: Cypress tests can't find elements**
```bash
# Solution: Ensure data-testid attributes are in components
<button data-testid="btn-submit">Submit</button>
```

---

## 📚 Additional Resources

- [Jest Documentation](https://jestjs.io/)
- [React Testing Library](https://testing-library.com/react)
- [Cypress Documentation](https://docs.cypress.io/)
- [Postman Learning Center](https://learning.postman.com/)
- [k6 Load Testing](https://k6.io/docs/)

---

**Happy Testing! 🚀**

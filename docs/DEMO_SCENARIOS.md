# JetPrintPro - Demo Scenarios & Testing Guide

## 📋 Overview

This document provides step-by-step demo scenarios to test all major features of JetPrintPro.

---

## 🔐 Demo Accounts

### Admin Account
```
Email: admin@jetprintpro.com
Password: Admin@123456
Permissions: Full system access
```

### Manager Account
```
Email: manager@jetprintpro.com
Password: Manager@123456
Permissions: Reports, analytics, approvals
```

### Sales Account
```
Email: sales@jetprintpro.com
Password: Sales@123456
Permissions: Customers, quotations, orders
```

### Designer Account
```
Email: designer@jetprintpro.com
Password: Designer@123456
Permissions: Design jobs, file uploads
```

### Production Account
```
Email: production@jetprintpro.com
Password: Prod@123456
Permissions: Production queue, stage updates
```

### Cashier Account
```
Email: cashier@jetprintpro.com
Password: Cashier@123456
Permissions: Billing, invoices, payments
```

---

## 📊 Scenario 1: Dashboard Overview (Admin/Manager)

### Duration: 5 minutes

**Steps:**

1. **Login**
   - Email: `admin@jetprintpro.com`
   - Password: `Admin@123456`
   - Click "Sign In"

2. **Dashboard Verification**
   - ✓ Today's Sales widget showing recent invoices
   - ✓ Monthly Sales chart with revenue trend
   - ✓ Pending Orders count
   - ✓ Printing Queue status breakdown
   - ✓ Finished Orders today
   - ✓ Deliveries Today schedule
   - ✓ Top Customers by revenue
   - ✓ Top Selling Products
   - ✓ Revenue Charts and graphs
   - ✓ Material Usage tracking
   - ✓ Printer Status indicators
   - ✓ Notifications panel

3. **Expected Results**
   - Dashboard loads in < 2 seconds
   - All widgets display data
   - Charts are interactive
   - Dark/Light mode toggle works

---

## 👥 Scenario 2: Customer Management (Sales)

### Duration: 10 minutes

### 2.1 Create New Customer

**Steps:**

1. **Login as Sales**
   - Email: `sales@jetprintpro.com`
   - Password: `Sales@123456`

2. **Navigate to Customers**
   - Click Menu → Customers
   - Click "Add New Customer" button

3. **Fill Customer Form**
   ```
   Business Name: ABC Print Solutions
   Contact Person: Maria Garcia
   Email: maria@abcprints.com
   Phone: 09123456789
   TIN: 123-456-789-00
   Notes: Preferred supplier for corporate gifts
   ```

4. **Add Delivery Address**
   - Click "Add Address"
   - Address Type: Billing
   - Street: 123 Main Street
   - City: Metro Manila
   - Province: NCR
   - Postal Code: 1000
   - Click "Set as Default"

5. **Save Customer**
   - Click "Save Customer"
   - Success message appears
   - Customer ID: Note this ID

### 2.2 Search & Update Customer

**Steps:**

1. **Search Customer**
   - Use global search: Search "ABC Print"
   - Select from results

2. **Update Customer**
   - Click "Edit"
   - Change phone: 09987654321
   - Click "Save"
   - Verify update success

3. **View Customer History**
   - Click "View History" tab
   - See all previous transactions
   - Click on invoice to view details

### 2.3 Expected Results
   - ✓ Customer created successfully
   - ✓ Delivery address saved
   - ✓ Customer appears in search
   - ✓ Edit functionality works
   - ✓ History displays correctly

---

## 📝 Scenario 3: Quotation & Job Order Creation (Sales → Manager)

### Duration: 20 minutes

### 3.1 Create Quotation

**Steps (as Sales):**

1. **Navigate to Quotations**
   - Click Menu → Quotations
   - Click "New Quotation"

2. **Fill Quotation Details**
   ```
   Customer: ABC Print Solutions
   Delivery Date: [Select 7 days from now]
   Validity: 7 days
   ```

3. **Add Line Items**
   - Click "Add Product"
   - Product: 10oz Tarpaulin
   - Dimensions: Width 1.6m, Height 100m
   - Area: Auto-calculate to 160 sqm
   - Quantity: 100 sqft
   - Unit Price: 50.00
   - Line Total: 5,000.00

   - Click "Add Another"
   - Product: Sticker
   - Dimensions: Width 0.1m, Height 0.1m
   - Quantity: 1000 units
   - Unit Price: 0.50
   - Line Total: 500.00

4. **Calculate Totals**
   - Subtotal: 5,500.00
   - Discount: 10% = 550.00
   - After Discount: 4,950.00
   - VAT (12%): 594.00
   - Delivery Charge: 500.00
   - **Total: 6,044.00**

5. **Add Remarks**
   ```
   Rush order - expedited delivery
   Design to be provided by customer
   ```

6. **Generate & Send**
   - Click "Generate PDF"
   - PDF preview displays
   - Click "Save & Send to Customer"
   - Email sent confirmation

### 3.2 Approve & Convert to Job Order

**Steps (as Manager):**

1. **Login as Manager**
   - Email: `manager@jetprintpro.com`
   - Password: `Manager@123456`

2. **Review Quotation**
   - Click Menu → Quotations
   - Find "ABC Print Solutions" quotation
   - Click to open
   - Review all details

3. **Approve Quotation**
   - Click "Approve" button
   - Status changes to "Approved"
   - Quotation moved to Job Order queue

### 3.3 Create Job Order

**Steps (as Sales):**

1. **Convert to Job Order**
   - From quotation list, click on approved quote
   - Click "Convert to Job Order"

2. **Fill Job Order Details**
   ```
   Customer: ABC Print Solutions (auto-filled)
   Designer: Select from list
   Printer Assigned: Select from list
   Priority: High
   Rush Order: Yes ✓
   Due Date: [Select 5 days from now]
   ```

3. **Create Job Order**
   - Click "Create Job Order"
   - System generates JO Number (e.g., JO-2024-0001)
   - Status: Pending
   - Timeline initialized

### 3.4 Expected Results
   - ✓ Quotation created with correct calculations
   - ✓ PDF generated successfully
   - ✓ Email sent to customer
   - ✓ Manager can approve
   - ✓ Job order created from quotation
   - ✓ All data populated correctly

---

## 🎨 Scenario 4: Design & Approval Workflow (Designer)

### Duration: 15 minutes

**Steps:**

1. **Login as Designer**
   - Email: `designer@jetprintpro.com`
   - Password: `Designer@123456`

2. **View Assigned Jobs**
   - Click Menu → My Jobs
   - See list of jobs assigned to you
   - Status: "Design" stage

3. **Open Job**
   - Click on JO-2024-0001 (created in Scenario 3)
   - Review customer requirements

4. **Upload Design Files**
   - Click "Upload Design Files"
   - Select files:
     - Primary Design: sample.psd
     - Reference: spec_sheet.pdf
   - Files upload
   - Both show in "File Attachments" section

5. **Add Design Notes**
   ```
   Completed design in 2 variations:
   - Version 1: Classic layout (FINAL)
   - Version 2: Modern layout (Alternative)
   Customer to select preferred version.
   ```

6. **Mark Design Complete**
   - Click "Submit for Approval"
   - Status changes to "Ready to Print"
   - Notification sent to Manager

7. **Manager Approval**
   - Login as Manager
   - Click Menu → Approvals
   - Review submitted design
   - Click "Approve" or "Request Changes"
   - If approved: Status → "Ready to Print"

### 4.1 Expected Results
   - ✓ Designer can view assigned jobs
   - ✓ Files upload successfully (PDF, PSD, AI, etc.)
   - ✓ Version history tracked
   - ✓ Manager notification sent
   - ✓ Approval workflow functions

---

## 🖨️ Scenario 5: Production Queue Management (Production)

### Duration: 25 minutes

**Steps:**

1. **Login as Production**
   - Email: `production@jetprintpro.com`
   - Password: `Prod@123456`

2. **View Production Queue**
   - Click Menu → Production Queue
   - View jobs by stage:
     - Pending: Count
     - Design: Count
     - Ready to Print: Count (should see JO-2024-0001)

3. **Start Printing Job**
   - Find JO-2024-0001 status "Ready to Print"
   - Click "Start Printing"
   - Stage timeline records:
     - Start Time: Current time
     - Operator: Current user
   - Status changes to "Printing"

4. **Track Material Usage**
   - System auto-deducts from inventory:
     - 10oz Tarpaulin: -100 sqft
     - Sticker material: -1000 units
   - Remaining inventory updated
   - Stock alert triggers if low

5. **Move Through Stages**
   - Click "Complete Printing"
     - End Time recorded
     - Duration calculated
     - Move to next stage: "Laminating"
   
   - Click "Start Laminating"
   - Add remarks: "Applied 150 micron gloss laminate"
   - Click "Complete Laminating"
   - Move to "Mounting"

   - Click "Start Mounting"
   - Add remarks: "Mounted on 3mm Sintra board"
   - Click "Complete Mounting"
   - Move to "Cutting"

   - Click "Start Cutting"
   - Add remarks: "Cut to specifications and trimmed"
   - Click "Complete Cutting"
   - Move to "Packaging"

   - Click "Start Packaging"
   - Add remarks: "Packed in eco-friendly boxes"
   - Click "Complete Packaging"
   - Job Status: "Completed" ✓

6. **View Timeline**
   - Click "View Full Timeline"
   - See all stages with:
     - Start/End times
     - Duration per stage
     - Operator names
     - Remarks
   - Example:
     ```
     Design: 2 hours (Designer Name)
     Ready to Print: 0.5 hours
     Printing: 3 hours (Production Staff)
     Laminating: 1 hour
     Mounting: 1.5 hours
     Cutting: 0.5 hours
     Packaging: 0.5 hours
     Total: 8.5 hours
     ```

7. **Handle On-Hold**
   - If issue arises: Click "Put on Hold"
   - Add reason: "Waiting for customer approval"
   - Status paused
   - Resume when ready: Click "Resume"

### 5.1 Expected Results
   - ✓ Production queue displays correctly
   - ✓ Stages transition smoothly
   - ✓ Timeline tracks all data
   - ✓ Material auto-deducts
   - ✓ Inventory updated
   - ✓ Job completes successfully

---

## 📦 Scenario 6: Delivery Management

### Duration: 10 minutes

**Steps:**

1. **Login as Admin/Manager**
   - Can also be done by designated Driver

2. **Schedule Delivery**
   - Click Menu → Deliveries
   - Click "Schedule New Delivery"
   - Job Order: Select JO-2024-0001 (completed)
   - Delivery Address: ABC Print Solutions address
   - Scheduled Date: Select date
   - Driver: Select available driver
   - Vehicle: Select vehicle
   - Click "Schedule"

3. **Update Delivery Status**
   - Status: "In Transit"
   - Update GPS coordinates (mock)
   - Customer receives SMS notification

4. **Complete Delivery**
   - Delivered By: Driver name
   - Upload Photo: Take photo of delivered goods
   - Signature: Digital signature capture
   - Remarks: "Delivered to loading dock, Item OK"
   - Click "Mark as Delivered"
   - Status: "Delivered" ✓

5. **Verify in Dashboard**
   - Return to Dashboard
   - "Deliveries Today" widget updated
   - Shows "ABC Print Solutions - Delivered"

### 6.1 Expected Results
   - ✓ Delivery scheduled
   - ✓ Status updates
   - ✓ Photo uploaded
   - ✓ Signature captured
   - ✓ Dashboard updated

---

## 💰 Scenario 7: Billing & Payments (Cashier)

### Duration: 15 minutes

**Steps:**

1. **Login as Cashier**
   - Email: `cashier@jetprintpro.com`
   - Password: `Cashier@123456`

2. **Create Invoice**
   - Click Menu → Billing → Invoices
   - Click "New Invoice"
   - Job Order: Select JO-2024-0001
   - System auto-populates:
     - Customer: ABC Print Solutions
     - Items: From quotation
     - Amounts: Already calculated
   - Invoice Details:
     ```
     Subtotal: 5,500.00
     Discount: -550.00
     Subtotal after discount: 4,950.00
     VAT (12%): 594.00
     Delivery Charge: 500.00
     Total: 6,044.00
     ```
   - Invoice Date: Today
   - Due Date: [Select date]
   - Click "Generate Invoice"
   - System creates Invoice #INV-2024-0001

3. **Generate OR Number**
   - Click "Generate OR"
   - OR #: OR-2024-0001
   - Save

4. **Send Invoice**
   - Click "Send to Customer"
   - Email sent to customer
   - Status: "Sent"

5. **Record Payment**
   - Customer visits office
   - Click "Record Payment"
   - Payment Details:
     ```
     Payment Method: Cash
     Amount Paid: 6,044.00 (Full amount)
     Payment Date: Today
     Reference: CASH-001
     ```
   - Click "Record Payment"
   - Invoice Status: "Paid" ✓

6. **Partial Payment Option**
   - If customer pays partially:
     - Amount Paid: 3,000.00
     - Remaining Balance: 3,044.00
     - Status: "Partial"

7. **View Payment Summary**
   - Click Menu → Reports → Receivables
   - See:
     - Total Invoiced: 6,044.00
     - Total Paid: 6,044.00
     - Outstanding: 0.00
     - Collection Rate: 100%

### 7.1 Expected Results
   - ✓ Invoice created with correct calculations
   - ✓ OR number generated
   - ✓ Email sent to customer
   - ✓ Payment recorded
   - ✓ Status updated to "Paid"
   - ✓ Reports accurate

---

## 📊 Scenario 8: Reports & Analytics (Manager)

### Duration: 10 minutes

**Steps:**

1. **Login as Manager**
   - Email: `manager@jetprintpro.com`
   - Password: `Manager@123456`

2. **Daily Report**
   - Click Menu → Reports → Daily Report
   - Select today's date
   - View:
     - Total Orders: 1 (JO-2024-0001)
     - Completed Jobs: 1
     - Revenue Today: 6,044.00
     - Jobs by Status breakdown
     - Material consumption
   - Export to PDF/Excel

3. **Sales Report**
   - Click Menu → Reports → Sales Report
   - Date Range: Last 30 days
   - View:
     - Top Customers
     - Revenue by Product
     - Sales Trend Chart
     - Customer Concentration
   - Export options

4. **Material Report**
   - Click Menu → Reports → Material Consumption
   - Time Period: This month
   - See:
     - Material Used: 10oz Tarpaulin -100 sqft
     - Remaining Inventory: [Amount]
     - Low Stock Items alert
     - Suggested Purchase Order

5. **Employee Report**
   - Click Menu → Reports → Employee Productivity
   - Metrics:
     - Jobs completed per employee
     - Average processing time per stage
     - Quality metrics
     - Productivity ranking

6. **Profit Analysis**
   - Click Menu → Reports → Profit Report
   - See:
     - Gross Revenue: 6,044.00
     - Cost of Materials: [Calculated]
     - Labor Cost: [Calculated]
     - Gross Profit: [Calculated]
     - Profit Margin %: [Calculated]

### 8.1 Expected Results
   - ✓ All reports generate correctly
   - ✓ Charts display accurately
   - ✓ Export functions work
   - ✓ Data calculations correct

---

## 📱 Scenario 9: Mobile Responsiveness

### Duration: 5 minutes

**Test on Different Devices:**

1. **Desktop (1920x1080)**
   - Full layout displays
   - All features accessible

2. **Tablet (iPad - 768x1024)**
   - Responsive layout works
   - Touch controls responsive
   - Navigation sidebar becomes hamburger menu

3. **Mobile (iPhone - 375x667)**
   - Single column layout
   - Touch-friendly buttons
   - Bottom navigation works
   - Forms stack vertically

### 9.1 Expected Results
   - ✓ Layout adjusts correctly
   - ✓ No horizontal scroll on mobile
   - ✓ Touch targets > 44px
   - ✓ Performance acceptable

---

## 🎨 Scenario 10: Dark Mode Toggle

**Steps:**

1. **Click Theme Toggle**
   - Look for sun/moon icon
   - Click to toggle

2. **Verify Dark Mode**
   - Background dark
   - Text light
   - Charts readable
   - All colors accessible
   - Preference saved in localStorage

### 10.1 Expected Results
   - ✓ Dark mode switches correctly
   - ✓ All content readable
   - ✓ Preference persists on reload

---

## ✅ Complete Demo Checklist

- [ ] Dashboard displays all widgets
- [ ] Customer management CRUD works
- [ ] Quotation creation and approval
- [ ] Job order conversion
- [ ] Designer file uploads and approval
- [ ] Production queue stage transitions
- [ ] Material auto-deduction
- [ ] Delivery scheduling and completion
- [ ] Invoice generation and payment recording
- [ ] Reports generate correctly
- [ ] Mobile responsive
- [ ] Dark mode works
- [ ] No console errors
- [ ] Performance acceptable
- [ ] All role-based access correct

---

**Demo scenarios complete! System ready for use! 🎉**

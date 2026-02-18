---
title: "ZondaCore ERP System Overview"
category: "systems"
tags: ["system", "software"]
date: "2025-01-10"
author: "IT Department"
department: "IT"
version: "1.0"
access_level: "private"
---

# ZondaCore ERP System Overview

## Overview
ZondaCore is Zonda's enterprise resource planning (ERP) system that integrates core business processes including finance, accounting, procurement, inventory, human resources, and reporting. This system serves as the single source of truth for financial and operational data across the organization.

## System Access and Navigation

**Login:** Access ZondaCore at erp.zonda.com using your standard Zonda credentials. System requires multi-factor authentication for all financial system access.

**Role-Based Access:** User permissions configured based on job responsibilities. Access limited to modules and functions relevant to your role to maintain security and data integrity.

**Browser Requirements:** Best performance with Chrome or Edge. Clear browser cache weekly for optimal speed. Disable pop-up blockers to ensure reports and forms display correctly.

**Session Timeout:** Automatic logout after 30 minutes of inactivity for security. Save work frequently to avoid losing data.

## Main Modules and Functionality

### Financial Management

**General Ledger:**
The core accounting module tracking all financial transactions:
- Chart of accounts with standardized account coding structure
- Journal entries for accounting transactions
- Account reconciliations and adjustments
- Period-end close processes and controls
- Financial statement generation
- Budget vs. actual variance analysis

**Account Structure:**
- Division (2 digits): Business unit or location
- Department (3 digits): Cost center within division
- Account (4 digits): Natural account classification
- Project (4 digits optional): Specific project or initiative

Example: 01-250-6100-1023 (Austin office, Sales department, Travel expense, Project Alpha)

**Journal Entries:**
To create journal entry:
1. Navigate to Financials > Journal Entries > Create New
2. Enter header information (date, period, description, reference)
3. Add debit and credit lines ensuring balanced entry
4. Attach supporting documentation
5. Submit for approval (auto-routes based on amount thresholds)
6. Entry posts automatically after approval

**Period Close:**
Monthly close process follows standardized calendar:
- Day 1-3: Preliminary transactions and accruals
- Day 4-5: Department expense review and corrections
- Day 6-7: Final close procedures and reconciliations
- Day 8: Management reporting and variance analysis
- Day 10: External financial statement preparation (if required)

### Accounts Payable

Manages vendor payments and expense processing:

**Invoice Processing:**
1. Vendor invoice received via email (ap@zonda.com) or portal upload
2. System matches invoice to purchase order (if PO exists)
3. Three-way match validation: PO, receipt, invoice
4. Approval routing to department manager and AP team
5. Payment scheduled based on terms (Net 30, Net 45, etc.)
6. Check or ACH payment generated on payment run date

**Non-PO Invoices:**
For invoices without purchase orders:
- Employee submits invoice with expense justification
- Manager approves via email notification
- AP codes to appropriate GL account
- Payment processed in next payment cycle

**Payment Runs:**
Scheduled weekly on Thursdays:
- System selects invoices due within 7 days
- Vendor payment method applied (check or ACH)
- Checks printed and mailed or ACH file transmitted to bank
- Payment confirmation emailed to vendor
- General ledger automatically updated

**Vendor Management:**
- Vendor master database with W-9 and banking information
- Payment terms and discount configurations
- 1099 reporting for tax compliance
- Vendor performance tracking and spend analysis

### Accounts Receivable

Manages customer billing and collections:

**Invoicing:**
- Automated invoice generation from sales orders
- Custom invoice templates by customer or product line
- Electronic invoice delivery via email or EDI
- Invoice approval workflow for complex billing
- Recurring invoices for subscription customers

**Collections Management:**
Aging buckets: Current, 1-30 days, 31-60 days, 61-90 days, 90+ days

**Collection Process:**
- Day 30: Automated reminder email
- Day 45: Phone call from AR specialist
- Day 60: Escalation to collections agency or legal
- Day 90: Credit hold on account, no new orders accepted

**Cash Application:**
- Lockbox integration for automated payment processing
- Manual cash application for ACH and wire transfers
- Credit card payment processing through payment gateway
- Unapplied cash tracking and resolution

**Customer Statements:**
Monthly statements generated automatically on 1st of month showing open invoices, payments, and current balance.

### Procurement and Purchasing

**Purchase Requisitions:**
Employee workflow for requesting purchases:
1. Create requisition in ZondaCore specifying items and quantities
2. Add business justification and budget information
3. Submit for approval (routes based on dollar threshold)
4. Procurement converts approved requisition to purchase order
5. PO sent to vendor electronically or via email

**Purchase Orders:**
Formal commitment to purchase goods or services:
- PO number auto-generated for tracking
- Terms and conditions applied from vendor master
- Multi-line POs for multiple items or GL accounts
- Change orders for modifications to original PO
- PO acknowledgment tracking from vendor

**Receiving:**
Warehouse or employee confirms receipt:
- Scan PO barcode or enter PO number
- Confirm quantities received match PO
- Note any discrepancies or damages
- Receipt triggers invoice matching process
- Inventory updated automatically for stocked items

**Vendor Performance:**
Track on-time delivery, quality, and responsiveness metrics for strategic vendor management and sourcing decisions.

### Inventory Management

**Item Master:**
Centralized product catalog:
- SKU (stock keeping unit) identification
- Product descriptions and specifications
- Unit of measure and packaging information
- Standard cost and pricing
- Inventory locations and bin assignments
- Reorder points and safety stock levels

**Inventory Transactions:**
- Receipts from purchase orders
- Issues to sales orders or work orders
- Transfers between warehouses
- Cycle counts and physical inventory adjustments
- Scrap and obsolescence write-offs

**Inventory Valuation:**
- Standard costing method applied
- Inventory value tracked by location
- Month-end inventory reports for financial close
- Reserve for obsolete and slow-moving inventory

**Stock Status:**
Real-time visibility into inventory levels:
- On-hand quantity by location
- Allocated to sales orders (committed)
- On order from vendors
- Available to promise for new orders

### Fixed Assets

Asset tracking and depreciation:

**Asset Master:**
- Asset description and acquisition date
- Asset tag number and physical location
- Cost and accumulated depreciation
- Depreciation method and useful life
- Asset class and GL accounts

**Depreciation:**
- Automated monthly depreciation calculation
- Multiple depreciation books (GAAP, tax)
- Asset additions and disposals processing
- Depreciation schedules and projections

**Physical Inventory:**
Annual fixed asset verification:
- Scan asset tags to confirm location
- Identify missing or damaged assets
- Reconcile physical count to asset register
- Update records for transfers or retirements

### Human Resources and Payroll

**Employee Master:**
- Personal information and emergency contacts
- Position, department, and reporting structure
- Compensation and pay grade
- Benefits enrollment and deductions
- Tax withholding information

**Payroll Processing:**
Bi-weekly payroll cycle:
- Time entry from time tracking system imports automatically
- Salaried employees paid standard hours
- Overtime and premium pay calculated
- Bonuses and commissions added
- Deductions processed (taxes, benefits, garnishments)
- Direct deposit files transmitted to bank
- Pay stubs available electronically via employee portal

**Benefits Administration:**
- Medical, dental, and vision insurance enrollment
- 401(k) retirement plan contributions
- Life and disability insurance
- Paid time off accruals and balances
- Flexible spending accounts (FSA) and HSA

**Reporting:**
- Headcount and turnover reports
- Labor cost analysis by department
- Benefits utilization and costs
- Payroll tax filings and compliance

## Reporting and Analytics

### Standard Reports

**Financial Reports:**
- Balance sheet and income statement
- Cash flow statement
- Trial balance and general ledger detail
- Budget variance reports
- Aged accounts receivable and payable
- Revenue and expense trending

**Operational Reports:**
- Sales orders and backlog
- Inventory status and turns
- Purchase order status
- Vendor spend analysis
- Customer profitability

**Report Generation:**
1. Navigate to Reports module
2. Select report category and name
3. Enter parameters (date range, department, account)
4. Choose output format (PDF, Excel, CSV)
5. Run report or schedule for recurring delivery

### Custom Reports and Queries

**Report Builder:**
Power users can create custom reports:
- Drag-and-drop report designer
- Access to all database tables and fields
- Filtering, grouping, and sorting capabilities
- Formula and calculated field support
- Shared report library for team access

**Export to Excel:**
Most screens have "Export" button to download data:
- Exports current screen data to Excel spreadsheet
- Maintains formatting and column structure
- Useful for ad-hoc analysis and manipulation
- Large exports may take several minutes to generate

### Dashboards and KPIs

Executive and department dashboards display key metrics:
- Real-time updates from system data
- Drill-down capability to underlying transactions
- Customizable widgets and layouts
- Goal tracking and variance alerts
- Mobile-optimized for on-the-go access

**Common KPIs:**
- Revenue and bookings (actual vs. budget)
- Gross margin and operating profit
- Days sales outstanding (DSO)
- Inventory turns and days on hand
- Operating expense ratio
- Cash balance and burn rate

## Workflows and Approvals

Automated approval routing for financial transactions:

**Approval Hierarchies:**
- Purchase requisitions: Manager > Director (over $5K) > VP (over $25K)
- Expense reports: Manager > Director (over $1K)
- Journal entries: Accounting manager > Controller (over $10K)
- Invoice adjustments: AR manager > Controller

**Approval Process:**
1. User submits transaction for approval
2. Email notification sent to approver with link
3. Approver reviews details and supporting documents
4. Approver clicks "Approve" or "Reject" with comments
5. If approved, routes to next approver or auto-posts
6. If rejected, returns to originator for correction

**Delegation:**
Approvers can delegate to backup during absence:
- Set delegation in user preferences
- Specify date range for temporary delegation
- Delegated approvals tracked and auditable

## Integration with Other Systems

ZondaCore integrates with other Zonda applications:

**ZondaConnect CRM:**
- Customer master data synchronized
- Sales orders created from CRM opportunities
- Invoice history visible in CRM
- Credit status checks before order acceptance

**Time Tracking System:**
- Time entries import to payroll
- Project time tracking for billing and costing
- Labor cost allocation to projects and GL

**Expense Reporting Tool:**
- Approved expenses automatically create AP invoices
- Credit card transactions reconciled
- Employee reimbursements included in payroll or check run

**Banking Integration:**
- ACH payment file transmission
- Bank statement reconciliation import
- Credit card transaction feeds
- Treasury management and cash positioning

## Best Practices and System Guidelines

**Data Entry:**
- Use standard naming conventions and codes
- Complete all required fields before saving
- Enter descriptions that are clear and meaningful
- Attach supporting documentation for audit trail
- Review data before submitting for approval

**Security:**
- Never share your login credentials
- Log out when leaving workstation unattended
- Do not bypass controls or approval processes
- Report any suspicious activity to IT security
- Review system access periodically with manager

**Month-End Close:**
- Submit expense reports and invoices by 3rd business day
- Review department expenses for accuracy
- Respond promptly to accounting inquiries
- Complete assigned reconciliations on schedule
- Avoid non-essential transactions during close period

**Audit and Compliance:**
- Maintain proper segregation of duties
- Don't create and approve your own transactions
- Retain documentation per retention policy
- Cooperate with internal and external auditors
- Follow established financial policies and procedures

## Training and Support

**Help Resources:**
- In-system help accessible via F1 key or "?" icon
- User guides and process documentation: erp.zonda.com/help
- Training videos and tutorials by module
- Quick reference cards for common tasks

**Getting Support:**
- ERP Help Desk: erphelpdesk@zonda.com or extension 7300
- Submit support ticket via IT service portal
- Include screenshots and error messages
- Note transaction number or record ID if applicable

**Training Programs:**
- New user orientation (required for system access)
- Module-specific training (Finance, AP, AR, HR)
- Month-end close training for accounting staff
- Report writing and analytics workshops
- Annual refresher training on system updates

**Super Users:**
Each department has designated super user with advanced training:
- First point of contact for questions
- Assists colleagues with common issues
- Provides informal training and guidance
- Liaison between department and IT for system enhancements

For questions or assistance with ZondaCore ERP, contact the ERP Help Desk or your department super user.

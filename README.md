# TorqueDesk — Garage & Workshop Management SaaS

TorqueDesk is a garage and workshop management platform built for car and two-wheeler service centers, multi-brand garages, and multi-branch automotive workshops.

It helps workshops manage the complete vehicle service journey, from online booking and vehicle check-in to repair approval, technician work, quality checks, GST billing, payment collection, and customer follow-up.

**Live Website:** https://garage.checkthis.in

---

## 1. Problem Statement

Many garages still manage their daily work using paper job cards, registers, spreadsheets, phone calls, and separate billing or inventory tools.

This can create problems such as:

- Customer and vehicle information being stored in different places.
- Difficulty tracking the current status of vehicles under service.
- Delays in preparing estimates and receiving repair approvals.
- Poor coordination between service advisors, technicians, store staff, and accountants.
- Unclear spare-parts availability and stock movement.
- Missed service reminders and customer follow-ups.
- Errors in billing, payment collection, and daily cash reconciliation.

A workshop needs a connected process where every team can see the information required to complete its work.

## 2. Why We Built It

We built TorqueDesk to organize garage operations in one platform and reduce dependence on manual processes.

The goal is to make workshop activities easier to track, improve communication with customers, provide visibility into repair progress, and help owners monitor workshop performance.

The platform is designed around the responsibilities of different workshop roles, rather than treating every employee as the same type of user.

## 3. Our Solution

TorqueDesk connects the customer, service advisor, technician, store, manager, and accountant through a structured service workflow.

A typical vehicle journey works as follows:

1. **Booking:** A customer selects a service type and available appointment slot.
2. **Vehicle Check-In:** The service advisor records vehicle details, odometer, fuel level, customer complaints, belongings, damage marks, inspection photos, and checklist results.
3. **Job Card:** The system creates a job card and the vehicle is assigned to a workshop bay.
4. **Estimate & Approval:** The workshop prepares an itemized estimate and shares it with the customer for approval or rejection.
5. **Repair Work:** Technicians receive assigned tasks, track work progress, and report additional findings.
6. **Parts Management:** Store staff issue required parts against the relevant job card.
7. **Quality Check:** A supervisor completes the quality and road-test checklist before billing.
8. **Billing & Payment:** The workshop generates the invoice and records customer payments.
9. **Delivery & Follow-Up:** The vehicle is marked as delivered and the system supports feedback and future service reminders.

## 4. Key Features

### Booking & Customer Management
- Public service booking page.
- Appointment slot availability and booking confirmation.
- Optional pickup and drop workflow.
- Customer, vehicle, and service history.
- Customer enquiry and lead management.

### Digital Vehicle Check-In
- Vehicle check-in for two-wheelers and four-wheelers.
- Odometer and fuel-level recording.
- Customer complaint and vehicle-condition notes.
- Visual damage marking.
- Inspection photographs and checklist.
- Customer signature or OTP-based acceptance.

### Job Cards & Workshop Operations
- Automatic job-card creation and numbering.
- Live job board with status-based views.
- Workshop bay allocation and tracking.
- Promised delivery time and overdue visibility.
- Technician task assignment.
- Work timers to start, pause, and finish tasks.
- Additional repair findings with photos.

### Estimates & Customer Approvals
- Itemized labour and spare-parts estimates.
- Customer-facing estimate links.
- Approval or rejection of individual repair items.
- Recording of approvals received over phone.
- Visibility into pending customer approvals.

### Inventory & Vendor Purchasing
- Spare-parts catalogue and stock management.
- Rack and bin locations.
- Minimum and maximum stock levels.
- Serial or batch tracking for supported items.
- Low-stock alerts and purchase-order drafting.
- Purchase Orders, Goods Receipt Notes, purchase bills, returns, and vendor payments.
- Inter-branch stock transfers and physical stock audits.

### Quality Control
- Workshop quality-check workflow.
- Road-test and inspection checklist.
- Supervisor sign-off before billing.
- Separation between the technician performing the work and the person completing the final check.

### Billing, Payments & Accounting
- GST invoices for B2B and B2C customers.
- HSN/SAC details and printable invoice formats.
- Split billing for insurance-related jobs.
- Advance and split payments through Cash, UPI, Card, Bank, and Cheque.
- Credit notes, vendor bills, and vendor ledger.
- Expense tracking and daily cash reconciliation.
- Business reports and CSV/Tally export.

### Customer Retention
- Service reminders based on time or kilometres.
- Insurance, PUC, and warranty expiry reminders.
- WhatsApp/SMS communication workflows.
- Feedback collection after service.
- Complaint ticket creation for low feedback ratings.
- Loyalty points, coupons, AMC packages, and win-back campaigns.

### Multi-Branch & Role-Based Management
- Multi-branch workshop operations.
- Owner and manager dashboards.
- Role-specific access for advisors, technicians, store staff, accountants, and CRM teams.
- Approval controls for discounts, stock adjustments, and other sensitive operations.

### SaaS Platform Administration
- Garage company onboarding and management.
- Branch creation and company setup.
- Subscription plans and billing cycles.
- Trial, active, renewal, and suspended subscription tracking.
- Demo request and support ticket management.
- Platform analytics, audit logs, and internal team access.

## 5. Technology Stack

The current published README describes the product features and workflows but does not identify the implementation frameworks, database, or infrastructure.

To keep the documentation accurate, the technology stack should be filled in after checking the application's actual dependency files and source code.

## 6. Architecture

TorqueDesk is designed as a multi-company SaaS platform with separate experiences for platform administrators, garage teams, and customers.

### Main Application Areas

1. **Public Website:** Product information, demo requests, and customer-facing service booking.
2. **SuperAdmin Portal:** SaaS company onboarding, subscription management, support, and platform analytics.
3. **Garage Dashboard:** Workshop operations, job cards, inventory, finance, employees, and reports.
4. **Customer Self-Service:** Booking, estimate approval, repair progress, invoice access, payment, and feedback.

### Role-Based Workflow

The platform organizes access around workshop responsibilities:

- Owners monitor branches and business performance.
- Managers coordinate workshop operations and approvals.
- Service advisors handle check-in, estimates, and customer communication.
- Technicians work on assigned repair tasks.
- Store staff manage parts and stock issuance.
- Accountants handle billing, payments, expenses, and reports.
- Customers interact with booking, approval, status, and invoice features.

This role-based approach helps each user focus on the tasks relevant to their work.

## 7. Challenges & Learning

Developing a garage ERP requires understanding the complete service process and how each department depends on the others.

Important engineering and learning areas include:

- Modelling the vehicle service lifecycle from booking to delivery.
- Designing job-card and repair-status workflows.
- Managing customer approvals and changes to repair estimates.
- Connecting spare-parts inventory with technician jobs.
- Handling split billing and multiple payment methods.
- Supporting GST invoices and financial reporting.
- Designing permissions and approval controls for different roles.
- Building customer-facing workflows alongside internal workshop operations.
- Supporting multiple garages and branches in a SaaS product.

These areas provide practical experience in workflow design, business logic, inventory management, financial operations, and multi-tenant SaaS product development.

---

## Project Links

- **Live Website:** https://garage.checkthis.in
- **Documentation & Screenshots:** [docs/](./docs/)

## Repository Structure

```text
GarageERP_Saas/
├── README.md
└── docs/
    └── screenshots/
```

> **Repository note:** The current published repository contains the README and documentation directory. Application source code and verified local setup instructions are not currently present in the published repository.

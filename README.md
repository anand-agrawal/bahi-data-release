  BahiData v0.1.0 — Release Notes                                                                                                                                                                                                                                                                 
  Release Date: March 30, 2026                                                                                                                   
  Platform: Windows 10 / 11 (64-bit)                                                                                                                                                                                                                                                                ---                                                                                                                                              Overview                                                                                                                                       

  BahiData v0.1.0 is the first public release — an offline-first GST billing and accounting desktop app built for Indian small businesses. All   
  data is stored locally on your machine. No always-on internet required.

  ---
  What's Included

  Invoicing

  - Create GST-compliant sales and purchase invoices
  - Due date and payment terms fields on invoice form
  - Print invoices in formatted layout
  - Import invoices in bulk via CSV template (with per-invoice validation and draft/finalize flow)
  - View customer invoice history while creating a new invoice
  - Item selection restricted to pre-added master items

  Payments & Ledger

  - Record and track payments against invoices
  - Outstanding payments and payment history with CSV export
  - Lazy search for party/customer selection

  Inventory

  - Multi-level stock unit management (e.g. box → packet → piece with conversion rates)
  - Stock warning thresholds configurable from settings

  Reports & Accounting

  - Invoice register with import/export
  - Balance sheet with extended parameters
  - All dates in Indian format (DD/MM/YYYY)

  Subscription & Billing

  - Razorpay payment integration for plan purchase
  - Starter (free) and Pro plans
  - Mobile OTP verification to bind license to device
  - Subscription control plane for management
  - Offline grace window — no internet needed for daily operations

  Security & Auth

  - PIN-based login with lockout policy (failed attempt tracking + lockout window)
  - Change owner PIN from settings
  - GSTIN, PAN, and pincode validation with consistency checks (GSTIN ↔ state, GSTIN ↔ PAN)
  - Improved SQLite connection security
  - SMS API integrated for OTP delivery

  Backup

  - Create and restore local database backups
  - Delete old backup files from within the app

  Settings & Business Profile

  - Business profile setup (not always editable — requires deliberate edit mode)
  - Settings and business pages UI aligned and consistent

  Multi-language Support

  - UI strings available in: English, Hindi, Marhindi, Tamil, Bengali
  - Hindi font rendering fixed

  Testing

  - Automated test coverage at ~50% (Jest + React Testing Library)
  - Rust backend unit tests for auth, business validator, DB migrations

  ---
  Known Limitations

  - Windows only (macOS/Linux not yet supported)
  - GST e-filing integration not yet available (manual report export only)
  - Multi-user / multi-device sync not supported in this release

  ---
  System Requirements

  ┌──────────┬────────────────────────────────────────────┐
  │          │                  Minimum                   │
  ├──────────┼────────────────────────────────────────────┤
  │ OS       │ Windows 10 64-bit (build 1903+)            │
  ├──────────┼────────────────────────────────────────────┤
  │ RAM      │ 2 GB                                       │
  ├──────────┼────────────────────────────────────────────┤
  │ Storage  │ 200 MB (plus local database growth)        │
  ├──────────┼────────────────────────────────────────────┤
  │ Internet │ Only for subscription verification and OTP │
  └──────────┴────────────────────────────────────────────┘

  ---
  Installation

  1. Download BahiData_0.1.0_x64_setup.exe
  2. Run the installer — no admin rights required for most setups
  3. On first launch, complete business profile setup and mobile OTP verification

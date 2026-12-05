# Amo POS Ecosystem — Cashier, Storefront & Admin

> **Architecture & Engineering Case Study** | *Source code is maintained in private repositories to protect commercial IP.*

A multi-app Flutter retail ecosystem consisting of **three interconnected applications** sharing a unified backend and offline-tolerant operational model:
1. **`amo_kacher` (POS & Enterprise Cashier)** — Desktop & mobile point-of-sale, inventory, treasury, distributor/delivery tracking, and Saudi ZATCA e-invoicing.
2. **`stor_amo` (Customer Storefront)** — Multi-store e-commerce app with nearby store discovery, category-interest personalization, FCM notifications, and Sentry monitoring.
3. **`amo_admin` (Operations Console)** — Localized administrative dashboard for store and operations management.

---

## System Architecture

```mermaid
flowchart LR
    subgraph ClientApps["Flutter Cross-Platform Apps"]
        POS["amo_kacher (POS & Enterprise)"]
        Store["stor_amo (Customer Storefront)"]
        Admin["amo_admin (Admin Console)"]
    end

    subgraph LocalLayer["Offline-First & Hardware Layer"]
        SQLite["SQLite (sqflite / sqflite_common_ffi)"]
        Queue["SyncService (Sequential Task Queue)"]
        Hardware["Thermal Printer + Barcode Scanner"]
    end

    subgraph CloudServices["Cloud & Compliance"]
        Supabase["Supabase (DB, Auth, Storage)"]
        FCM["Firebase Cloud Messaging"]
        ZATCA["ZATCA E-Invoicing (UBL 2.1 XML + ECDSA)"]
        Sentry["Sentry Error Tracking"]
    end

    POS --> SQLite
    POS --> Queue
    POS --> Hardware
    Queue --> Supabase
    POS --> ZATCA
    Store --> Supabase
    Store --> FCM
    Store --> Sentry
    Admin --> Supabase
```

---

## Key Engineering Highlights

### 1. Saudi ZATCA E-Invoicing & Cryptography (`ZatcaIntegrationService`)
- Converts POS checkout snapshots into **UBL 2.1 XML** tax invoices.
- Generates cryptographic digital signatures using **`pointycastle`** (ECDSA) and **`crypto`**, constructs TLV-encoded QR payloads, and enforces cloud-connectivity guards (`OnlineAccessGuard`) before submitting to ZATCA endpoints.

### 2. Offline-First POS & Sequential Sync Queue (`SyncService`)
- Built local persistence with **`sqflite`** (mobile) and **`sqflite_common_ffi`** (desktop) so cashiers can process sales without internet interruption.
- Implemented a microtask-based **sequential FIFO `SyncService` queue** to prevent race conditions and out-of-order writes when reconciling offline transactions with Supabase.

### 3. Enterprise Retail & Hardware Integrations
- **Thermal Receipt & Invoice Printing:** Direct ESC/POS receipt output via `flutter_thermal_printer` alongside A4/PDF invoice export (`pdf`, `printing`).
- **Barcode & Analytics:** Camera and hardware barcode scanner support (`mobile_scanner`, `flutter_barcode_listener`, `syncfusion_flutter_barcodes`) and financial dashboards (`syncfusion_flutter_charts`).
- **Role-Based Access & Enterprise Modules:** Granular employee permissions (`EmployeeAccessController`), financial treasury tracking, recurring obligations, stock transactions, distributor models, and delivery driver workflows.

---

## Architecture & State Management Trade-offs

- **Why GetX?** Chosen for rapid development across 100+ screens, reactive dependency injection (`Get.put` / `Get.find`), and unified navigation/localization across mobile and desktop POS form factors.
- **Mitigating GetX Coupling (Trade-off):** To avoid tight UI-to-framework coupling and keep business logic verifiable, financial calculations, stock movements, barcode variance checks, sync queuing, and RBAC rules were isolated into pure Dart models, repositories, and testable controller methods.

---

## Automated Testing & Quality

- **24 Automated Test Suites** (`flutter_test`) covering mission-critical business logic:
  - **POS & Financial (`amo_kacher` — 19 suites):** `financial_totals_test`, `tax_service` / `product_discount_test`, `invoice_pdf_test`, `stock_transaction_test`, `recurring_financial_obligation_test`, `sync_service_test`, `employee_access_test`, `distributor_models_test`, `enterprise_customer_test`, `variance_barcode_test`, `saved_login_storage_test`.
  - **Storefront (`stor_amo` — 5 suites):** `category_interest_service_test`, `store_location_test`, `location_constractor_test`, `option_constractor_test`, `widget_test`.
- **Production Observability:** Integrated **Sentry** (`sentry_flutter`) for real-time crash and error reporting in `stor_amo`.

---

## Tech Stack
`Flutter` · `Dart` · `GetX` · `Supabase` · `SQLite (sqflite / FFI)` · `ZATCA UBL 2.1 XML` · `pointycastle` · `Thermal Printer` · `Syncfusion Charts & Barcodes` · `Firebase Messaging` · `Sentry` · `flutter_test`

---

*© Abdullah Khairy — All Rights Reserved. Public showcase for technical review only.*

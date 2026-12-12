# Rows & Columns: Student & Batch Operations Platform

A mobile-first **Power Apps** canvas application and **Power BI** reporting solution built to streamline daily student operations, installment fee tracking, and batch analytics in one unified workflow—backed by **OneDrive for Business (Excel)**[cite: 7, 8, 11].

> **Note:** Sample/anonymized data is used for illustration and portfolio demonstration purposes[cite: 8].

---

## Why I Built This (Problem & Workflow Automation)

Instead of treating Power Apps purely as a bare-bones form built from scratch or forcing staff to juggle disconnected spreadsheets, manual fee calculators, and separate messaging apps, I built this solution to **automate the end-to-end operational workflow** so users can manage everything from a single mobile app:

- **One-Stop Daily Operations:** Search students by name or batch, add/edit enrollments, record installment payments, and contact students via **WhatsApp** or **Phone** directly from one screen[cite: 7, 10]
- **Automated Calculations & Standardized Inputs:** Net fees (`CourseFee` minus `Discount`), lookup-driven dropdowns (`Dim_Batch`, `Dim_Channel`, `Dim_Installment`), and dynamic DAX metrics (`Total Collected`, `Pending Balance`, `Collection %`) eliminate manual entry errors and repetitive spreadsheet work[cite: 8, 10]
- **Instant Decision Visibility:** Staff can jump straight from daily data entry in Power Apps into the interactive **Power BI** report (desktop or mobile layout) to inspect batch-level collections and student installment histories[cite: 10, 11]

---

## Architecture & Screen Flow

![System Architecture Diagram](Student%20Management%20App%20%E2%80%93%20Architecture.jpg)[cite: 7]

![Rows & Columns Screen Flow](app_screen_flow_readme_2.png)[cite: 12]

### Additional Reference Files in Repo
- **Earlier Screen Flow Draft:** [app_screen_flow_readme.png](app_screen_flow_readme.png)[cite: 11]
- **System Architecture Blueprint (Latest PDF):** [Student Management App – Architecture_4.pdf](Student%20Management%20App%20%E2%80%93%20Architecture_4.pdf)[cite: 10]
- **Earlier Architecture Drafts (PDFs):** [Student Management App – Architecture.pdf](Student%20Management%20App%20%E2%80%93%20Architecture.pdf)[cite: 7]

---

## System Overview

### 1. Frontend Layer — Power Apps (Canvas App)
Here is how the app screens and forms work together:
- **Loading Screen:** Initial entry screen leading into the Home screen
- **Home Screen:** Central hub with navigation/launch actions
  - **View Students:** Opens the Student Profile screen to search by `StudentName`, filter by `BatchID`, inspect student details, and trigger quick actions (Home, WhatsApp chat, Phone call, or Edit)
  - **New Students:** Opens the Edit Student form in new-record mode
  - **View Payments:** Opens the Payment Record screen with filtering by `StudentName`, `BatchID`, and payment date, plus edit access into the payment form
  - **Add Payments:** Opens the Payment form in new-record mode
  - **View Dashboard:** Launches the Power BI report in Power BI Service / Power BI Mobile
- **Forms**
  - **Edit Student Form:** Captures or updates student records (`StudentID`, `StudentName`, `StudentPhone`, `StudentEmail`, `Channel`, `BatchID`, `BatchTime`, `Highest Qualification`, `Place`, `BloodGroup`, `ReferralSource`, `DateOfJoining`, `CourseFee`, `Discount`, `TotalFee`), with dropdowns driven by lookup tables and `Save` / `Cancel` actions writing to `Tb_Student`
  - **Payment Form:** Captures or updates installment entries (`PaymentID`, `BatchID`, `StudentName`, `PaymentDate`, `StudentID`, `ReceivedBy`, `PaymentMode`, `InstallmentNo`, `AmountPaid`, `InstallmentMode`, `Remarks`), with lookup-backed dropdowns writing to `Tb_Payments`[cite: 10]

### 2. Data Layer — OneDrive for Business (Excel)
The workbook organizes operational data and form dropdown options into separate tables:
- **Core Tables**
  - `Tb_Student` (1-side key: `StudentID`) — stores student profile, batch, enrollment, and net fee (`TotalFee`) records
  - `Tb_Payments` (many-side key: `StudentID`) — stores individual installment transactions linked to students
- **Lookup Dimension Tables**
  - `Dim_Batch` — feeds `BatchID` dropdowns (`BatchName`)
  - `Dim_Channel` — feeds `Channel` dropdowns (`Offline`, `Online BI`, `Online DA`, `Pre-Recorded`)
  - `Dim_Installment` — feeds `InstallmentNo` dropdowns (`Installment 1` through `Installment 5`)[cite: 10]

### 3. Analytics Layer — Power BI
Power BI connects to the workbook to provide reporting and drillthrough analysis:
- **Multi-Page & Mobile-Friendly Reporting:** Built on `Tb_Student` and `Tb_Payments` with dedicated mobile layouts and a drillthrough view (`Student Payment Details`) for inspecting a single student's installment history[cite: 6, 10, 11]
- **DAX-Driven Metrics:** Balance and collection KPIs (`Total Net Fee`, `Total Collected`, `Pending Balance`, `Collection %`, `Students With Dues`) are calculated dynamically in Power BI via DAX rather than stored manually in Excel[cite: 8, 10]
- **Refresh:** Supports scheduled or manual refresh from the OneDrive workbook in Power BI Service[cite: 10]

---

## Key Design Decisions

Key modeling and navigation choices across the app and report include:
- **Normalized 1:Many Relationship on `StudentID`:** Connects one `Tb_Student` record to multiple `Tb_Payments` installment rows so partial and multi-installment payments are tracked cleanly without duplicating student records
- **Lookup-Driven Dropdowns:** Uses `Dim_Batch`, `Dim_Channel`, and `Dim_Installment` to keep form inputs standardized across student and payment entries
- **Dynamic DAX KPIs & Non-Negative Pending Balance:** Computes fee collection and dues dynamically in DAX (clamping pending balance at `0` with `MAX([Total Net Fee] - [Total Collected], 0)`) to avoid stale manual balances in Excel
- **Full Report Launch + Mobile Layouts:** Pairs a mobile-first Power Apps experience with mobile-configured Power BI report views and drillthrough navigation[cite: 8, 10, 11]

---

## Repository Structure

```text
├── README.md
├── Student Management App – Architecture.jpg
├── Student Management App – Architecture.pdf
├── Student Management App – Architecture_4.pdf
├── app_screen_flow_readme.png
└── app_screen_flow_readme_2.png

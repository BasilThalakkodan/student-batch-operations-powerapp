# Student & Batch Operations Platform

A mobile-first **Power Apps** canvas app and **Power BI** reporting solution that streamlines daily student operations, installment fee tracking, and batch analytics in one workflow, backed by **OneDrive for Business (Excel)**[cite: 7, 8, 11].

> **Note:** All data shown is sample or anonymized data, used for illustration and portfolio purposes[cite: 8].

---

## Why I Built This

Staff often juggle disconnected spreadsheets, manual fee calculations, and a separate messaging app. This solution brings the whole workflow into one mobile app: search and enroll students, record payments, and contact students, all from one place[cite: 7, 8, 10, 11].

<img src="Home%20Screen.jpeg" alt="Home screen of the Power Apps app" width="260" />

- **One place for daily operations:** Search students by name or batch, add or edit enrollments, record installment payments, and contact students by WhatsApp or phone directly from the app[cite: 7, 10]
- **Automatic calculations:** Net fee (`CourseFee` minus `Discount`), lookup-driven dropdowns (`Dim_Batch`, `Dim_Channel`, `Dim_Installment`), and DAX measures (`Total Collected`, `Pending Balance`, `Collection %`) reduce manual entry and repetitive spreadsheet work[cite: 8, 10]
- **Direct path to insights:** Open the Power BI report from the app to review batch-level collections and each student's installment history[cite: 10, 11]

---

## Architecture & Screen Flow

![System architecture diagram](Student%20Management%20App%20%E2%80%93%20Architecture.jpg)[cite: 7]

The app opens to a Welcome screen, then the Home screen. From there, users go to Student Profile, Add New Students, Payment Records, Record Payment, or the Power BI dashboard[cite: 7, 10, 11].

---

## System Overview

### 1. Frontend Layer: Power Apps (Canvas App)

The app is organised into focused screens:

- **Welcome screen:** Entry screen that leads to the Home screen[cite: 10, 11]
- **Home screen:** Central hub with five buttons: **Find Students**, **Add New Students**, **View Payments**, **New Payments**, and **View Dashboard**[cite: 10, 11]
- **Student Profile:** Search by student name or batch, view details, and use quick actions: Home, WhatsApp, Phone, and Edit[cite: 10, 11]

<img src="View%20Student%20Record.jpeg" alt="Student Profile screen" width="260" />

- **Add New Students:** Form for new student records. Dropdowns come from lookup tables, and Save and Cancel write to `Tb_Student`[cite: 10, 11].

<img src="Add%20New%20Students.jpeg" alt="Add New Students form" width="260" />

**Key fields on Add New Students:** `StudentID`, `StudentName`, `StudentPhone`, `StudentEmail`, `Channel`, `BatchID`, `BatchTime`, `HighestQualification`, `Place`, `BloodGroup`, `ReferralSource`, `DateOfJoining`, `CourseFee`, `Discount`, `TotalFee`[cite: 10, 11].

- **Payment Records:** List of payments, filterable by `StudentName`, `BatchID`, and payment date, with access to each payment's details[cite: 10, 11].

<img src="VIew%20Payments.jpeg" alt="Payment Records screen" width="260" />

- **Record Payment:** Form for new installment entries. Dropdowns come from lookup tables, and Save writes to `Tb_Payments`[cite: 10, 11].

<img src="New%20Payment%20Record.jpeg" alt="Record Payment form" width="260" />

**Key fields on Record Payment:** `PaymentID`, `BatchID`, `StudentName`, `PaymentDate`, `StudentID`, `ReceivedBy`, `PaymentMode`, `InstallmentNo`, `AmountPaid`, `InstallmentMode`, `Remarks`[cite: 10, 11].

- **View Dashboard:** Opens the Power BI report[cite: 10, 11].

### 2. Data Layer: OneDrive for Business (Excel)

The workbook stores core records and the lookup values used by the forms[cite: 8, 10].

**Core tables**

| Table | Purpose |
|---|---|
| `Tb_Student` | One row per student (key: `StudentID`), with profile, batch, enrollment, and net fee (`TotalFee`) |
| `Tb_Payments` | One row per installment, linked to a student by `StudentID`[cite: 10] |

**Lookup tables**

| Table | Feeds |
|---|---|
| `Dim_Batch` | `BatchID` dropdowns (`BatchName`) |
| `Dim_Channel` | `Channel` dropdowns: `Offline`, `Online BI`, `Online DA`, `Pre-Recorded` |
| `Dim_Installment` | `InstallmentNo` dropdowns: `Installment 1` to `Installment 5`[cite: 10] |

> **Screenshot placeholder:** Add a picture of the Excel workbook's tables here.

### 3. Analytics Layer: Power BI

Power BI connects to the workbook for reporting, mobile viewing, and drillthrough[cite: 6, 8, 10, 11].

- **Pages:** Student & Enrollment Overview, Payments & Dues, and a drillthrough page, **Student Payment Details**, which shows one student's installment history[cite: 4, 5, 6]
- **Mobile layouts:** The report includes layouts for phone viewing[cite: 11, 12]
- **DAX measures:** `Total Net Fee`, `Total Collected`, `Pending Balance`, `Collection %`, and `Students With Dues` are calculated in Power BI, not stored in Excel[cite: 4, 5, 8, 10]
- **Refresh:** Scheduled or manual refresh from the OneDrive workbook in Power BI Service[cite: 8, 10]

<img src="Dash%201.jpeg" alt="Power BI dashboard" width="680" />

<img src="Dash%202.jpeg" alt="Payments & Dues dashboard" width="680" />

<img src="Dash%20DrillThrough.jpeg" alt="Student Payment Details drillthrough" width="680" />

---

## Key Design Decisions

- **One-to-many link on `StudentID`:** One `Tb_Student` row connects to many `Tb_Payments` rows, so partial and multi-installment payments are tracked without duplicating student records[cite: 10]
- **Lookup-driven dropdowns:** `Dim_Batch`, `Dim_Channel`, and `Dim_Installment` keep student and payment entries consistent[cite: 10]
- **Calculated balances:** Collections and dues are calculated by DAX rather than entered by hand. `Pending Balance` is `MAX([Total Net Fee] - [Total Collected], 0)`, so it never goes negative[cite: 8, 10]
- **Mobile-first app with a matching report:** The Power Apps screens and the Power BI mobile layout work together, with drillthrough from a batch to a single student[cite: 10, 11, 12]

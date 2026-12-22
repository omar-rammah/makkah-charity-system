# Makkah Charity Foundation: Beneficiary Management System

A Windows desktop application built for a charity foundation in Egypt: beneficiaries and their cases, distribution projects, Excel import with validation, reports, staff accounts with permissions, an audit log and backups, in a fully Arabic right-to-left interface. It runs offline on a local database, on the foundation's own PC.

![Dashboard](01-hero.jpg)

> This repository documents the project with screenshots. The source code is not published here.

---

## The problem

The hard part of charity work is not the distribution, it is the data. The same family appears twice under two spellings, national ID numbers are missing, and every month produces a new copy of the same spreadsheet. Reports for funders and for the board are rebuilt by hand each time, so the number on the dashboard, the number in the Excel sheet and the number in the printed report rarely agree.

This system puts the beneficiaries, the distribution projects, the staff accounts and the reporting on one database, so every figure comes from the same place.

## What it does

### Beneficiaries and cases
- A record for every beneficiary: name, national ID, phone, birth date, address down to village and center, family size, social status and case notes.
- The national ID is checked as it is typed: length, the governorate and century digits, and the birth date encoded inside it. A wrong ID is caught before the record is saved.

![Adding a beneficiary](02-add-beneficiary.jpg)

### Distribution projects
- A project per distribution round: the partner entity, the execution date, the quantity delivered and the distribution area.
- Extra columns can be added per project (serial number, receipt number, box size), so a project can carry the fields its funder asks for without changing the system.

![Creating a distribution project](03-distribution-project.jpg)

### Excel import with validation
The register usually arrives as a spreadsheet, so import is a first-class path rather than a hidden script.

| Step | Screen |
| --- | --- |
| Choose the columns to match | ![Column mapping](04-excel-mapping.jpg) |
| Every problem is named per row and column | ![Validation warnings](05-validation-warnings.jpg) |

- The user decides which spreadsheet column feeds which system field; the system suggests a match and shows its confidence, and the user can override it.
- Rows are validated before anything is written: a missing national ID, a 13-digit ID, an impossible birth date or a phone number that does not start with 010, 011 or 012 is reported with the sheet, row and column.
- The import report counts what was read, added, skipped, unchanged, empty or conflicting, and lists every warning.

| Import report | Import history |
| --- | --- |
| ![Import report](06-import-report.jpg) | ![Import log](07-import-log.jpg) |

- Each import is logged with the file, the user, the time and its counts, so a second import of the same sheet can be compared with the first.

### Reports and export
- Reports by project, village, center, governorate, social status or gender, a list of beneficiaries with no national ID, or any date range.
- Printed to Word, PDF or CSV, or shown on screen first.

| Report selection | Generated Excel sheet | Export options |
| --- | --- | --- |
| ![Reports](08-reports-export.jpg) | ![Excel output](09-excel-sheet.jpg) | ![Export options](10-excel-logos.jpg) |

- The Excel export can carry the foundation's logo and the partner's logo, the columns the user picks, blank columns for handwriting, and a second sheet with the statistical summary.
- The dashboard, the on-screen report and the Excel export read from the same query layer, so they cannot disagree.

### Users, roles and permissions
- A sign-in for every staff account, with permissions per user rather than per job title: add, edit, delete, import, export, print, backup, manage users, view reports.
- A user who may read the register is not automatically allowed to delete from it.

![Users and permissions](11-users-permissions.jpg)

### Audit log
- Every operation is recorded: who did it, when, on which record, and from which device, with the ability to search by user, operation or date.

![Audit log](12-audit-log.jpg)

### Backup and restore
- Backups are written to a chosen folder, with the list of existing backups and their sizes in front of the user, and a restore action per file.
- A scheduled backup runs while the program is open.

![Backup and restore](13-backup-restore.jpg)

### Arabic interface
- Fully right-to-left Arabic layout, with a light and a dark theme and font sizes of 12, 14 and 16 for staff who need larger text.

### Login and About
- A branded login screen, and an About page with the version, the database status, and the developer's contact details including a direct WhatsApp link.

| Login | About |
| --- | --- |
| ![Login](15-login.jpg) | ![About](16-about.jpg) |

## Stack

| Layer | Technology |
| --- | --- |
| Language | C# 12 |
| UI | WPF with MVVM (CommunityToolkit.Mvvm) |
| Runtime | .NET 8 |
| Data | EF Core 8 with SQLite |
| Architecture | Clean Architecture (domain, application, infrastructure, presentation) |
| Reporting | ClosedXML (Excel), QuestPDF (PDF) |
| Distribution | Single-file `win-x64` build |

## Engineering notes

![Export service](14-code.jpg)

- **Clean Architecture** kept the domain and the use cases independent of WPF and of the database. Reporting, permissions and beneficiary rules can be reasoned about and changed without touching the UI.
- **Validation belongs to the domain, not the form.** The national ID, the phone number and the import rules are enforced in one place, so a record entered by hand and a record imported from Excel go through the same checks.
- **One query layer behind every output.** The dashboard, the Excel export and the PDF report read from the same place, which is what makes the figures trustworthy.
- **Arabic by design.** RTL layout, Arabic typography and print output were requirements from the start rather than patches at the end; the two themes and the font-size control were built on the same styling foundation.
- **Single-file distribution.** The application ships as a self-contained `win-x64` single file, so it can be copied to a foundation PC and run without installing a runtime.

## Status

Built and in use at the foundation: beneficiaries, distribution projects, Excel import, users and permissions, dashboard, audit log, backups and Excel/PDF reporting, in Arabic, offline on a local database.

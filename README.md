# Makkah Charity Foundation — Beneficiary Management System

A Windows desktop application for a charity foundation: managing beneficiaries and their cases, staff accounts with permissions, an interactive dashboard, and Excel/PDF reporting — in a fully Arabic right-to-left interface.

> This repository documents the project. The source code is not published here.

---

## The problem

Charity foundations handle a large number of beneficiary files: registrations, family data, case status, and the reports that funders and boards ask for every month. When those live in spreadsheets and paper files, the same figure is calculated several times in different places, permissions are informal, and producing a report means hours of manual work.

This system puts the beneficiaries, the staff accounts and the reporting on one database, so the number on the dashboard, the number in the Excel export and the number in the printed PDF come from the same source.

## What it does

### Beneficiary management
- A record for every beneficiary and their case, with search and filtering across the register.
- Case data kept in one place, so the same beneficiary is not entered twice under two spellings.

### Users, roles and permissions
- Sign-in for staff accounts, each with its own role and permissions.
- Administrative actions are limited by role, not by convention.

### Interactive dashboard
- Live indicators for the foundation's work: beneficiary counts, case breakdowns and distribution.
- Every card on the dashboard opens the screen behind it — the dashboard is a way into the data, not a static picture.

### Excel and PDF reporting
- Reports exported to Excel for further work.
- Printable PDF reports for boards, funders and official paperwork.
- Exports and the dashboard share the same query layer, so they cannot disagree.

### Arabic interface
- Fully right-to-left Arabic layout, with a light and a dark theme and adjustable font sizes for staff who need larger text.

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

- **Clean Architecture** kept the domain and the use cases independent of WPF and of the database. Reporting, permissions and beneficiary rules can be reasoned about and changed without touching the UI.
- **One query layer behind every output.** The dashboard, the Excel export and the PDF report read from the same place, which is what makes the figures trustworthy.
- **Arabic by design.** RTL layout, Arabic typography, and print output were handled as requirements from the start rather than patched on at the end; the two themes and the font-size control were built on the same styling foundation.
- **Single-file distribution.** The application ships as a self-contained `win-x64` single file, so it can be copied to a foundation PC and run without installing a runtime.

## Status

Built as a complete desktop system: beneficiaries, users and permissions, dashboard, and Excel/PDF reporting, in Arabic, running offline on a local database.

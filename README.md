# Kilkari Attendance System

**A Windows desktop application for student information and attendance record management.**

**Developer:** RAVAN  
**Distribution package:** v1.0.0  
**Project status:** Initial binary package prepared; runtime verification and source-code publication are pending.

## Overview

Kilkari Attendance System is supplied as a Windows executable with an accompanying SQLite database.

Static inspection of the supplied database confirms two main tables:

- **students** — stores student name, roll number, phone, school, class, address, activity, two subject fields, and training duration.
- **attendance** — stores a student ID, attendance date, and status. A unique constraint applies to each (student_id, att_date) pair.

These details describe the supplied database schema. They are not a claim that every related screen or workflow in the application has been tested.

## Download

A ZIP archive named `Kilkari Attendence.zip` is currently present in the repository root as an uploaded project artifact. It has **not** been independently runtime-verified or published as a GitHub Release, so it should not be treated as a verified production release.

The intended distribution location is the project's **GitHub Releases** page. A release asset should be published there only after the package has completed its validation checks.

When a verified release is available, download the ZIP from **Releases** and follow the release-specific installation instructions. Do not assume that the application's database-path behaviour or first-run setup has been verified.

## Package contents

The intended Windows distribution package is documented as containing:

| File | Purpose |
|---|---|
| Kilkari_Attendance_System.exe | Windows x64 application binary |
| attendance.db | SQLite database supplied with the package; empty when inspected |
| CREDITS.txt | Developer attribution |
| VERSION.txt | Distribution package version |
| SHA256SUMS.txt | SHA-256 integrity hashes |

The contents of the uploaded ZIP have not been independently revalidated as part of this repository review.

## Technical inspection

Static inspection identifies the executable as a 64-bit Windows PE binary. Its embedded strings indicate a bundled Python 3.14 / PyInstaller runtime and Tcl/Tk components. The supplied data file is an SQLite database.

The executable has not been run as part of this review. Static inspection is not a malware scan and does not establish that the application is safe or that all features work as expected.

## Database and privacy

The supplied database passed an integrity check. Its students and attendance tables both contained zero records when inspected.

**Do not commit a live database containing real student information.** Student names, phone numbers, school details, addresses, and attendance records may be personal information. The repository's .gitignore excludes SQLite database files by default. Keep operational databases and backups in access-controlled locations.

## Source code and testing

The supplied files include the executable and database, but not the original Python source code or reproducible build files. Source code, dependency definitions, build instructions, automated tests, screenshots, and runtime verification can be added when available.

## Developer

Developed by **RAVAN**.

Copyright © 2026 RAVAN. All rights reserved unless a separate licence is published.

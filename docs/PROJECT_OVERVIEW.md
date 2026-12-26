# Project overview

## Product

Kilkari Attendance System is supplied as a Windows desktop executable with an SQLite database.

## Confirmed from supplied files

- Windows PE executable with x64 architecture.
- Embedded strings indicate Python 3.14 / PyInstaller and Tcl/Tk components.
- SQLite database with students and attendance tables.
- students contains name, roll, phone, school, class, address, activity, subject, and training-duration fields.
- attendance stores student ID, date, and status, with a uniqueness constraint on (student_id, att_date).
- Both application tables were empty in the supplied database.

## Not yet verified

- Screens and navigation.
- Actual application workflows and validation rules.
- Report or export capabilities.
- Runtime database location and first-run database creation behaviour.
- Installer behaviour, code signing, and automated tests.

These items should be verified before describing them as supported product features.

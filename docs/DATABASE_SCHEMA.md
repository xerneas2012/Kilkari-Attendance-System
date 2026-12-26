# Database schema

The supplied SQLite database defines two application tables.

## students

| Column | SQLite type | Constraint |
|---|---|---|
| id | INTEGER | Primary key, autoincrement |
| name | TEXT | Not null |
| roll | TEXT | Optional |
| phone | TEXT | Optional |
| school_name | TEXT | Optional |
| class_name | TEXT | Optional |
| address | TEXT | Optional |
| activity | TEXT | Optional |
| subject1 | TEXT | Optional |
| subject2 | TEXT | Optional |
| training_duration | TEXT | Optional |

## attendance

| Column | SQLite type | Constraint |
|---|---|---|
| id | INTEGER | Primary key, autoincrement |
| student_id | INTEGER | Not null |
| att_date | TEXT | Not null |
| status | TEXT | Not null |

A unique constraint applies to (student_id, att_date), allowing at most one attendance row per student per date.

The supplied schema does not declare a foreign-key constraint or an allowed-value list for status.

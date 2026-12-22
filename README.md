# Tuwaiq Academy Database

A relational database and Oracle APEX app for managing students, courses, grades, attendance, and schedules. University team project, King Saud University (IT222). Not affiliated with Tuwaiq Academy.

## Schema

| Table | Purpose |
|---|---|
| `STUDENT` | Student profile and major |
| `COURSE` | Course, day, time, and room |
| `FACULTY` | Instructors and specializations |
| `FACILITY` | Rooms and labs |
| `REGISTERS` | Links students to courses, with grade and attendance |
| `USES` | Links students to facilities |

## The app

Built in Oracle APEX with an editable student grid and a master-detail page showing each student's grades and attendance. The app itself is not included here.

## Run it

In an Oracle database, run `schema.sql`, then `queries.sql`. The SQL was reconstructed from the project report, and the sample data is invented.

## Team

- **Lina Alodhaybi:** Student, Course, and Faculty tables and data
- **Rose Alatawi:** Registers, Facility, and Uses tables and data
- **Leen Alsughayyir:** APEX app
- **Layan Altaweel:** team member

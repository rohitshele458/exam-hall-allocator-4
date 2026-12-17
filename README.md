# ExamFlow — Exam Hall Allocator (Updated Full-Stack Website)

A complete, high-concurrency **Exam Hall Allocator** web application built for **both College / University Examinations (Theory, Lab, Viva)** and **Competitive / Entrance Examinations (GATE, JEE, NEET, UPSC, SSC, CBT & OMR Centers)** — optimized for **50,000+ concurrent student accesses and records**.

## Main System Modules

1. **Login & Registration (First Screen)** — Role-Based Access Control (`Admin`, `Staff / Invigilator`, `Student`), PBKDF2 password hashing, Create Account, and Quick Demo Logins. Students see only their own assigned hall and seat for privacy.
2. **Dashboard** — Live KPIs (`Total Students`, `Exam Halls Used`, `Total Seat Capacity`, `Remaining Seats`), **Remaining Seats Overview** with per-hall availability bars, the **4-Step Working Process**, Branch/Stream distribution, and Recent Notifications.
3. **Student Management** — Upload **1 or multiple Excel/CSV files** (`.xlsx`, `.xls`, `.csv`) with validation for `Roll_No, Student_Name, Branch, Semester, Subject_Code`, duplicate `Roll_No` detection, downloadable `sample_students.xlsx` template (30 students across 3 branches), manual add/edit, search, and branch filter.
4. **Exam Halls (Room Configuration)** — Configure `Room_No`, `Total_Capacity`, `Benches_Per_Row`, Venue Type (`Exam Hall`, `Lab`, `CBT Center`, `Viva Room`), and Status (`Available` / `Maintenance`) with automatic row layout preview.
5. **Exam Schedule** — Create, edit, and filter schedules by Exam Type (`Theory`, `Lab`, `Viva`, `Competitive`) with `Exam Date`, `Exam Time`, `Subject`, and `Branch / Stream`.
6. **Seat Allocation** — Select schedule, choose or auto-match venues (`Match Exam Type`), run Capacity Exceeded validation checks, and execute anti-cheating / branch & subject-code interleaving allocation.
7. **Seating Plan** — Interactive room-by-room visual seat grids, **Final Seating Chart (Grouped by `Room_No`)**, Room-Wise Door Notice summary, search highlighting, **Export Excel (`.xlsx`)**, **Export CSV**, and **Print / Save PDF**.
8. **Reports & Conflicts** — Automatic Conflict Checker, Activity Notifications log, Central Database JSON Backup & Restore, and User Role Management.

## Demo Accounts

- **Admin:** `admin@examflow.edu` / `admin123` (or `admin@examhall.edu` / `admin123`)
- **Staff / Invigilator:** `staff@examflow.edu` / `staff123`
- **Student:** `student@examflow.edu` / `student123`

## How to Run

### Windows (Instant One-Click / Zero Extra Dependencies)
Double-click `start_server.bat` or run:
```powershell
.\backend\ExamFlowServer.exe 5000
```
Then open `http://127.0.0.1:5000` in your browser.

### Python + SQLite Mode (if Python 3 is installed)
```powershell
python backend/server.py
```
Then open `http://127.0.0.1:5000` in your browser.

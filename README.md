# library-management

## 📚 Library Management System

A modular, console-based Java application designed to automate day-to-day library operations for academic institutions. Built using Core Java 17, JDBC, and MySQL.

### 🚀 Key Features
- **Librarian Authentication**: Secure login mechanism.
- **Book & Member Management**: Full CRUD operations for books and members (Students & Faculty).
- **Transaction-Protected Borrowing**: ACID-compliant transactions with limit checks and stock management.
- **Book Return & Fine Calculation**: Dynamic fine calculation based on member category and overdue days.
- **Stream API Reporting**: Analytical reporting (filtering, grouping, partitioning) using Java Streams.
- **Persistent File Export**: Generates and exports comprehensive reports to file (`library_report.txt`).

### 🛠️ Tech Stack
- **Language**: Java 17+
- **Database**: MySQL
- **Driver**: MySQL Connector/J (JDBC, included in `lib/`)

### ⚙️ Prerequisites
1. **Java Development Kit (JDK) 17+** installed and added to `PATH`.
2. **MySQL Server** running on `localhost:3306`.

### 📂 Database Setup
1. Import the provided schema and sample data into your MySQL instance:
   ```bash
   mysql -u root -p < schema.sql
   ```
2. Verify the database credentials in `src/com/library/util/DBConnection.java` (defaults to `URL = jdbc:mysql://localhost:3306/library_db`, `USER = root`, `PASSWORD = 12345678`) and update them to match your local MySQL setup if needed.
3. Default librarian login credentials (from `schema.sql`):
   - **Username**: `admin`
   - **Password**: `admin123`

### 💻 How to Compile and Run
**Compile the project:**
- **Windows (PowerShell):**
  ```powershell
  javac -d bin -cp "lib/*" (Get-ChildItem -Recurse -Filter *.java src).FullName
  ```
- **Linux / macOS / Git Bash:**
  ```bash
  javac -d bin -cp "lib/*" src/com/library/*/*.java
  ```

**Run the application:**
- **Windows:**
  ```powershell
  java -cp "bin;lib/*" com.library.ui.Main
  ```
- **Linux / macOS:**
  ```bash
  java -cp "bin:lib/*" com.library.ui.Main
  ```

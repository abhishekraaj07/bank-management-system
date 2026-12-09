# Bank Management System (ATM Simulator)

[![GitHub Pages](https://img.shields.io/badge/Live_Demo-GitHub_Pages-blue?style=for-the-badge&logo=github)](https://abhishekraaj07.github.io/bank-management-system/)
[![Java](https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java)](https://www.java.com/)
[![License](https://img.shields.io/badge/Project-BCA_Final_Year-brightgreen?style=for-the-badge)](#)

A desktop-based **Bank Management System and Automated Teller Machine (ATM) Simulator** application developed for BCA Final Year Project using **Java Swing, AWT, and JDBC**.

🌐 **Live Project Website & Web Demo:**  
👉 **[https://abhishekraaj07.github.io/bank-management-system/](https://abhishekraaj07.github.io/bank-management-system/)**

---

## 📌 Features
- **User Authentication:** Login with Card Number and 4-digit PIN.
- **Account Registration:** 3-step signup wizard capturing personal details, KYC (PAN & Aadhaar), and facility choices.
- **Cash Deposit:** Real-time credit to user balance with transaction logging.
- **Cash Withdrawal:** Balance validation and cash debit.
- **Fast Cash:** One-click instant withdrawal amounts (₹100, ₹500, ₹1000, ₹5000, etc.).
- **Mini Statement:** View recent transaction history with running balance.
- **PIN Change:** Secure update of user PIN.
- **Dual Database Support:** Runs on SQLite out-of-the-box (zero configuration needed), or MySQL for academic submission.

---

## 🛠️ Tech Stack
- **Language:** Java (JDK 8+)
- **GUI Framework:** Java Swing & AWT
- **Database:** SQLite / MySQL
- **Connectivity:** JDBC (Java Database Connectivity)

---

## 🔐 Database configuration

Credentials are **never** hardcoded. Configure via environment variables:

| Variable | Meaning |
|---|---|
| `BANK_DB_URL` | JDBC URL, e.g. `jdbc:mysql://localhost:3306/bankmanagementsystem`. If unset/blank, the app falls back to embedded SQLite (`bank_database.db`). |
| `BANK_DB_USER` | Database username (empty if unset) |
| `BANK_DB_PASS` | Database password (empty if unset — use a local placeholder only for local dev, never commit a real password) |
| `BANK_DEMO_CARD` / `BANK_DEMO_PIN` | Optional: seed a local demo account on first SQLite run |

Copy the names into a local `.env` file (not committed) or export them in your shell. See `.env.example`.

## 🚀 How to Run

### Option 1: Quick Run (Windows)
Double-click `run.bat` in the root folder.

### Option 2: Command Line
```bash
# Compile
javac -cp "lib/sqlite-jdbc.jar;lib/jcalendar-1.4.jar;src" -d bin src/bank/management/system/*.java

# Run
java -cp "bin;lib/sqlite-jdbc.jar;lib/jcalendar-1.4.jar" bank.management.system.Login
```

---

## 🔑 Demo Login Credentials
- **Card Number:** `5040936012345678`
- **PIN:** `1234`
- *(Preloaded Opening Balance: ₹10,000)*


### Linux / macOS (classpath separator is `:`)

```bash
javac -cp "lib/sqlite-jdbc.jar:lib/jcalendar-1.4.jar:src" -d bin src/bank/management/system/*.java
java -cp "bin:lib/sqlite-jdbc.jar:lib/jcalendar-1.4.jar" bank.management.system.Login
```

> Known design-level remaining work (not fixed in this pass): PINs are still stored/compared in plaintext (hashing requires a migration), and money is still stored as `VARCHAR` and replayed as integers (moving to `DECIMAL`/BigDecimal requires a schema migration). Do not use with real money/PII.

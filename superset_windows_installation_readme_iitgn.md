# Apache Superset Installation & Configuration Guide (Windows)

## Overview
This document provides a step-by-step guide to install and configure Apache Superset on Windows using Python virtual environments.

---

# 1. Install Python

Install:
- Python 3.10 (Recommended)

Important during installation:
- Check: "Add Python to PATH"
- Prefer: "Install for all users"

Verify installation:

```bash
py -3.10 --version
```

Expected:

```bash
Python 3.10.x
```

---

# 2. Create Virtual Environment

Open Command Prompt:

```bash
py -3.10 -m venv superset-env
```

Activate environment:

```bash
superset-env\Scripts\activate
```

Expected:

```bash
(superset-env)
```

---

# 3. Upgrade pip Tools

```bash
python -m pip install --upgrade pip setuptools wheel
```

---

# 4. Install Microsoft C++ Build Tools

Download:
https://visualstudio.microsoft.com/visual-cpp-build-tools/

Install workload:
- Desktop development with C++

Required components:
- MSVC v143 (or latest)
- Windows SDK
- C++ CMake tools for Windows

Restart system after installation.

Verify compiler:

Open:
- x64 Native Tools Command Prompt for VS 2022

Run:

```bash
cl
```

Expected:

```bash
Microsoft (R) C/C++ Optimizing Compiler
```

---

# 5. Activate Environment Again

```bash
cd C:\Users\IITGN
superset-env\Scripts\activate
```

---

# 6. Install Apache Superset

```bash
pip install apache-superset
```

Verify installation:

```bash
pip show apache-superset
```

---

# 7. Configure SECRET_KEY

Create file:

```text
C:\Users\IITGN\superset_config.py
```

Add:

```python
SECRET_KEY = "IITGN_Analytics_8f9d7s6f5a4x3q2w1e0r_library_dashboard"
```

---

# 8. Set Environment Variable

Run in terminal:

```bash
set SUPERSET_CONFIG_PATH=C:\Users\IITGN\superset_config.py
```

---

# 9. Initialize Superset

Run commands one by one:

## Upgrade Database

```bash
superset db upgrade
```

## Create Admin User

```bash
superset fab create-admin
```

You will be prompted for:
- username
- firstname
- lastname
- email
- password

## Initialize Superset

```bash
superset init
```

---

# 10. Run Superset

```bash
superset run -p 8088 --with-threads --reload --debugger
```

Open browser:

```text
http://localhost:8088
```

---

# 11. Install MySQL Connector

```bash
pip install pymysql
```

---

# 12. Connect MySQL Database in Superset

Go to:

Settings → Database Connections → Add Database

Example connection string:

```text
mysql+pymysql://root:password@localhost/eresource
```

Replace:
- root
- password
- database name

according to your setup.

---

# 13. Recommended Dashboards

Suggested dashboards for library analytics:

- Acquisition statistics
- Vendor performance
- Budget utilization
- Periodicals received vs pending
- Course reading completion
- E-resource usage analytics
- Collection growth trends

---

# 14. Recommended Startup Script

Create file:

```text
start_superset.bat
```

Add:

```bat
@echo off
cd C:\Users\IITGN
call superset-env\Scripts\activate
set SUPERSET_CONFIG_PATH=C:\Users\IITGN\superset_config.py
superset run -p 8088 --with-threads --reload --debugger
```

Double-click this file whenever you want to start Superset.

---

# 15. Common Errors & Solutions

## Error:

```text
No module named superset.__main__
```

Solution:
Use:

```bash
superset db upgrade
```

instead of:

```bash
python -m superset db upgrade
```

---

## Error:

```text
Refusing to start due to insecure SECRET_KEY
```

Solution:
Create:

```text
superset_config.py
```

and define:

```python
SECRET_KEY = "your_secure_key"
```

---

## Error:

```text
Microsoft Visual C++ 14.0 or greater is required
```

Solution:
Install:
- Microsoft C++ Build Tools
- Desktop development with C++ workload

---

## Error:

```text
cl is not recognized
```

Solution:
Open:

```text
x64 Native Tools Command Prompt for VS 2022
```

instead of ordinary CMD.

---

# 16. Useful Commands

Activate environment:

```bash
superset-env\Scripts\activate
```

Run Superset:

```bash
superset run -p 8088
```

Upgrade database:

```bash
superset db upgrade
```

Initialize:

```bash
superset init
```

Create admin:

```bash
superset fab create-admin
```

---

# 17. Final Notes

Apache Superset works very well for:
- institutional dashboards
- library analytics
- acquisition monitoring
- usage statistics
- financial tracking
- collection assessment

Using Superset with MySQL provides a powerful open-source analytics platform for academic libraries.


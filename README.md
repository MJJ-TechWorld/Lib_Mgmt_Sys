# 📚 ***DIGITAL LIBRARY MANAGEMENT SYSTEM***

### 🏛️ ***Digital Library of Navi Mumbai***

> ***Catalogue. Rent. Return. Manage. Everything in one place.***

**Digital Library Management System** is a ***terminal-based library management application*** built with Python. It handles the daily work of a library, from ***book search and rentals*** to ***premium memberships, billing, stock tracking and staff notices***, all running ***offline*** on your own machine.

No database server. No internet connection. Just Python, a few Excel and CSV files, and a clean menu-driven interface.

---

# 🚀 ***GET STARTED***

## 💻 ***RUN IT LOCALLY IN 5 STEPS***

**1️⃣ Clone the repository**

**2️⃣ Install the dependencies**

**3️⃣ Point the scripts to your `Library_Data` folder**

**4️⃣ Run a portal**

**5️⃣ Log in with a staff account and start managing the library**

---

# ✨ ***FEATURES***

## 🔐 ***ROLE-BASED LOGIN***

**Each staff member logs in with a username and password, and can only access the portals their role allows.**

---

## 🔎 ***SMART BOOK SEARCH***

**Find any book by:**

- 🔢 ***Unique DDC code***
- 📖 ***Book name***
- ✍️ ***Author***
- 📅 ***Publish date***
- 🗂️ ***Genre***

---

## 📦 ***STOCK MONITORING***

**Quickly see which books have ***zero or low copies*** left, so the cataloguer can restock before shelves run empty.**

---

## 🔄 ***RENT & RETURN***

**Issue books to ***walk-in customers*** or ***premium members***, track due dates, and process returns that restore stock automatically.**

---

## ⭐ ***PREMIUM MEMBERSHIPS***

**Add or remove subscribers with ***subscription and renewal dates***, and rent books at member rates.**

---

## 💰 ***AUTOMATIC BILLING***

**Rental charges are calculated from each book's ***daily charge*** and the ***rental period***, and a bill is printed for every transaction.**

---

## 📢 ***NOTICE BOARD***

**Directors can post ***notices*** for circulation assistants and cataloguers, such as a change in rental rates.**

---

## 🧾 ***EXCEL-BACKED RECORDS***

**Books and transactions are stored in ***`.xlsx`*** and ***`.csv`*** files, so you can open, check and edit them in Excel at any time.**

---

# 🧭 ***THREE PORTALS, THREE ROLES***

**The app has three separate portals. An access flag in `Employee_details.csv` decides which portals each staff member can open.**

| Portal | File | Access Flag | Who Uses It | Main Actions |
|---|---|:---:|---|---|
| 🛎️ **Circulation Desk** | `Main_Library/Circulation_Desk.py` | `a` | Circulation assistant | Search books, rent to customers or members, return books, add premium members |
| 🗂️ **Accessioning** | `Main_Library/Accessioning.py` | `c` | Cataloguer | Check stock and availability, add genres, add books, add copies |
| 🏛️ **Director Panel** | `Main_Library/third.py` | `d` | Director | Add employees, grant or revoke access, post notices, manage subscriptions, set rental rates |

> 💡 ***One employee can hold several flags. For example, `acd` gives access to all three portals.***

---

# 🗂️ ***DATA FILES***

| File | Purpose |
|---|---|
| 📚 `Books_Data.xlsx` | ***Book catalogue***, with one sheet per genre |
| 🔄 `Data.xlsx` | ***Rental log***: issue and due dates, total rent and return status |
| 👥 `Employee_details.csv` | ***Staff records***: login details, full name, mobile number and access flags |
| ⭐ `Pre_members_info.csv` | ***Premium members*** with subscription and renewal dates |
| 🧑 `Users_info.csv` | ***Customer records*** |
| 📢 `Notice1.txt` / `Notice2.txt` | ***Notices*** for circulation assistants and cataloguers |

## 📖 ***GENRE CODES***

| Code | Genre | Code | Genre |
|---|---|---|---|
| `MYTH` | 🏺 ***Mythology*** | `HIS` | 🏰 ***History*** |
| `CRIMYS` | 🔍 ***Crime & Thriller*** | `NOV` | 📕 ***Novel*** |
| `ROMNC` | 💕 ***Romance*** | `ECOCIV` | 📊 ***Economics & Civics*** |
| `BIOGR` | 🧑‍🎓 ***Biography*** | `POET` | 🪶 ***Poetry*** |
| `POLYSC` | 🗳️ ***Politics & Society*** | `MOTV` | 🔥 ***Motivational*** |

---

# 🧠 ***HOW A RENTAL WORKS***

```text
        🔎 SEARCH THE BOOK
                │
                ▼
      🧑 ENTER CUSTOMER DETAILS
                │
                ▼
       📅 CHOOSE RENTAL PERIOD
                │
                ▼
      🧾 BILL PRINTED & LOGGED
                │
                ▼
     📦 STOCK UPDATED
                │
                ▼
     🔄 BOOK RETURNED LATER
                │
                ▼
    ✅ RETURN MARKED & STOCK RESTORED
```

---

# 🛠️ ***TECHNOLOGY***

| Technology | Role |
|---|---|
| 🐍 **Python 3** | Core programming |
| 📊 **openpyxl** | Reading and writing Excel files |
| 🎨 **colorama** | Colourful terminal interface |
| 🗃️ **CSV & XLSX** | Lightweight local storage |

---

# 📁 ***PROJECT STRUCTURE***

```text
Lib_Mgmt_Sys/
└── library/
    ├── requirements.txt          # Python dependencies
    ├── README.md
    ├── Main_Library/
    │   ├── Circulation_Desk.py   # Circulation assistant portal
    │   ├── Accessioning.py       # Cataloguer portal
    │   └── third.py              # Director portal
    └── Library_Data/             # All data files
        ├── Books_Data.xlsx
        ├── Data.xlsx
        ├── Employee_details.csv
        ├── Pre_members_info.csv
        ├── Users_info.csv
        ├── Notice1.txt
        └── Notice2.txt
```

---

# ⚙️ ***SETUP & RUN***

## 📋 ***PREREQUISITES***

- 🐍 ***Python 3.8 or newer***
- 📦 ***pip***
- 📊 ***Microsoft Excel or LibreOffice*** (to open the `.xlsx` files)

## 1️⃣ ***CLONE THE REPOSITORY***

```bash
git clone https://github.com/MJJ-TechWorld/Lib_Mgmt_Sys.git
cd Lib_Mgmt_Sys
```

## 2️⃣ ***INSTALL DEPENDENCIES***

```bash
pip install -r library/requirements.txt
```

## 3️⃣ ***SET YOUR DATA PATHS***

**The scripts currently use hard-coded Windows paths. Open each file in `library/Main_Library/` and update the path variables near the top, such as `emp_data_path`, `books_data_path`, `data_path`, `premium_mem_path` and `notice_path_1` / `notice_path_2`, so they point to your own `Library_Data` folder.**

```python
emp_data_path = r"C:\Users\<you>\Lib_Mgmt_Sys\library\Library_Data\Employee_details.csv"
```

> ⚠️ ***Keep the `Library_Data` folder together. If a path is wrong, the app shows a warning naming the variable to fix.***

## 4️⃣ ***RUN A PORTAL***

```bash
# Circulation Desk (from the repository root)
python -m library.Main_Library.Circulation_Desk

# Director Panel (from the repository root)
python -m library.Main_Library.third

# Accessioning / Cataloguer (from inside Main_Library)
cd library/Main_Library
python Accessioning.py
```

**Log in with a username and password from `Employee_details.csv`.**

---

# 🔒 ***SECURITY NOTES***

**This project is built for ***learning and small-scale local use***. Before you deploy it anywhere:**

- 🚫 ***Never commit real staff passwords.*** `Employee_details.csv` and `Login_details.txt` should contain only sample data.
- 🔐 ***Passwords are stored in plain text.*** Hashing them with `hashlib` or `bcrypt` is the first upgrade to make.
- 🛡️ ***Keep `Library_Data` out of public repositories*** if it holds real member information.

---

# 🔮 ***FUTURE POSSIBILITIES***

- 🔐 ***Hashed passwords*** instead of plain text
- ⚙️ ***Relative paths or a `config.py`*** instead of hard-coded Windows paths
- 🧭 ***A single launcher menu*** to choose a portal
- ⏰ ***Automatic late fees and overdue reminders***
- 📄 ***PDF export*** for bills and reports
- 🧪 ***Unit tests*** for search, billing and access checks
- 🗄️ ***SQLite backend*** in place of Excel and CSV

---

# 🤝 ***CONTRIBUTE***

**Contributions are welcome!**

1. 🍴 ***Fork*** the repository
2. 🌿 ***Create*** a feature branch: `git checkout -b feature/amazing-idea`
3. 💾 ***Commit*** your changes: `git commit -m "Add amazing idea"`
4. 🚀 ***Push*** the branch: `git push origin feature/amazing-idea`
5. 📬 ***Open*** a Pull Request

---

# 📄 ***LICENSE***

**This project is released under the ***MIT License***. See the `LICENSE` file for details.**

---

# 👨‍💻 ***AUTHOR***

**MJJ-TechWorld**

**Built with ❤️ using Python.**

---

⭐ ***LIKE THE PROJECT?***

***GIVE IT A ⭐ STAR ON GITHUB!***

📚 ***Read. Rent. Return. Repeat.***

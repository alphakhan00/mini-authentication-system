<h1 align="center">🔑 PYTHON LOGIN SYSTEM</h1>

<h2 align="center">Registration, login and activity logging in the command line</h2>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white&style=for-the-badge" alt="Python 3">
  <img src="https://img.shields.io/badge/Topic-Authentication-red?style=for-the-badge" alt="Authentication">
  <img src="https://img.shields.io/badge/Storage-Text%20Files-orange?style=for-the-badge" alt="Text files">
  <img src="https://img.shields.io/badge/Interface-CLI-black?style=for-the-badge" alt="Command line">
</p>

<p align="center">
  <img src="YOUR-LOGIN-SCREENSHOT.png" alt="Login System running in the terminal" width="700">
</p>

---

<h1 align="center">📌 OVERVIEW</h1>

<h3 align="center">How does a website know who you are? This project builds the basic idea.</h3>

This is a command-line **login system** that I built to practise how authentication works. Users can register, log in, log out, view the activity log, check who is logged in, and exit. User accounts are stored in `users.txt`, and every registration, login and logout is written to `log.txt` with a time stamp.

---

<h1 align="center">✨ FEATURES</h1>

<h3>

- 📝 User registration
- 🔤 Username rules: 6 to 12 characters, not empty
- 🔁 Password confirmation
- 🔒 Password rules: at least 3 letters and 5 numbers
- 🚫 Duplicate username detection
- 🔑 Login authentication
- 3️⃣ Three login attempts per try
- 🚪 Logout, and only one user logged in at a time
- 📋 Activity log with time stamps
- 👤 Current-user display
- 🛡️ Handling of missing files and wrong input

</h3>

---

<h1 align="center">⚙️ HOW IT WORKS</h1>

```mermaid
flowchart TD
    A[Start] --> B{Menu}
    B -->|1 Register| C[Enter username, password, confirmation]
    C --> D{Rules passed and username unused?}
    D -->|No| B
    D -->|Yes| E[Save to users.txt and write a log entry]
    E --> B
    B -->|2 Login| F[Enter username and password]
    F --> G{Correct?}
    G -->|No, tries left| F
    G -->|No, 3 tries used| B
    G -->|Yes| H[Log in and write a log entry]
    H --> B
    B -->|3 View Logs| J[Show log.txt]
    J --> B
    B -->|4 Logout| I[Log out and write a log entry]
    I --> B
    B -->|5 Show Current User| L[Show who is logged in]
    L --> B
    B -->|6 Exit| K[End]
```

---

<h1 align="center">🧰 TECHNOLOGIES USED</h1>

| Technology | Purpose |
|---|---|
| **Python 3** | Main language |
| **`datetime` module** | Time stamps for the activity log |
| **File handling** | Storing users (`users.txt`) and logs (`log.txt`) |
| **Functions, loops, conditions** | Program logic |
| **Exception handling** | Handling missing files safely |
| **String methods** | Cleaning and checking input |

---

<h1 align="center">🔐 SECURITY NOTE</h1>

<h3 align="center">This is a learning project, not for real accounts.</h3>

Passwords are stored as **plain text** in `users.txt`, which is not safe for real use. A real system must **hash** passwords. Never use your real passwords with this program. Hashing is the first improvement on my list.

---

<h1 align="center">🚀 HOW TO RUN</h1>

<h3>Step 1: Clone the repository</h3>

```bash
git clone https://github.com/alphakhan00/[REPOSITORY-NAME].git
```

<h3>Step 2: Open the folder</h3>

```bash
cd [REPOSITORY-NAME]
```

<h3>Step 3: Run the program</h3>

```bash
python [MAIN-FILE-NAME].py
```

<h3>Step 4: Use the menu</h3>

```text
===== LOGIN SYSTEM =====
1. Register
2. Login
3. View Logs
4. Logout
5. Show Current User
6. Exit
```

---

<h1 align="center">📚 WHAT I LEARNED</h1>

<h3>

- How registration and login work step by step
- Reading and writing files in Python
- Checking usernames and passwords against rules
- Limiting login attempts
- Keeping an activity log with `datetime`
- Why storing plain-text passwords is a security risk

</h3>

---

<h1 align="center">🔮 FUTURE IMPROVEMENTS</h1>

- [ ] Hash the passwords (for example with `hashlib`) instead of storing plain text
- [ ] Really lock the account after 3 failed attempts, and log failed logins
- [ ] Only let a logged-in user view the logs
- [ ] Stop commas in a username or password from breaking `users.txt`
- [ ] Use a database such as SQLite instead of text files
- [ ] Add a password reset option

---

<h1 align="center">👤 AUTHOR</h1>

<h2 align="center">Muhammad Arshad</h2>

<p align="center">Computer Science student, interested in cybersecurity.</p>

<p align="center">GitHub: <a href="https://github.com/alphakhan00">@alphakhan00</a></p>

---

<p align="center"><b>⭐ If you found this project useful, give it a star!</b></p>

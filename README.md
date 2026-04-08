# Personal-Expense-Tracker---cet252
# 💸 Expense Tracker — Client Application

> A clean, responsive client-side application for managing personal expenses. Built with vanilla HTML, CSS, and JavaScript, connected to a Node.js/Express REST API.

---

## 📌 Overview

This is the client-side application for the **Expense Tracker** project (CET252 Portfolio Task B2). It communicates with a REST API built using Node.js and Express to perform full CRUD operations on expense records.

---

## 🚀 Features

- ✅ View all expenses in a responsive dashboard
- ✅ Add a new expense with title, amount, category and date
- ✅ Edit an existing expense inline
- ✅ Delete an expense with confirmation
- ✅ Fetch data from REST API using the Fetch API

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and markup |
| CSS3 | Styling, layout, animations |
| JavaScript (Vanilla JS) | DOM manipulation and logic |
| Fetch API | HTTP requests to the REST API |
| TestCafe | Functional/end-to-end testing |

---

## 📁 Project Structure


CET252/                       # Root Folder
│
├── API/                 
│   ├── .gitignore            # Ignore node_modules, .env
│   ├── package.json          # Project dependencies & scripts
│   ├── package-lock.json     # Auto-generated lock file
│   ├── expenses.db           # SQLite database (20+ records)
│   ├── apidoc.json           # APIDOC configuration
│   ├── src/                  # Source code
│       ├── app.js            # Main Express server
│       ├── database.js       # Database connection & setup
│               
├── CLIENT/
│   ├── index.html            # Main UI                    
│   ├── tests/                # TestCafe tests
│   │   └── test.js
│   └── README.md             # How to run client (this file)
│
├── APIDOC/                   # (Optional copy of API docs)
    ├── index.html
    └── assest/
        └── index.html
```
---

## ▶️ How to Run the Application

### Step 1 — Start the API Server

Navigate to the API folder and install dependencies:

```bash
cd ../API
npm install
npm start
```

The API will run on:

```
http://localhost:3001
```


## 🔗 API Endpoints Used

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/expenses` | Fetch all expenses |
| `POST` | `/expenses` | Create a new expense |
| `PUT` | `/expenses/:id` | Update an existing expense |
| `DELETE` | `/expenses/:id` | Delete an expense |

All endpoints return and accept **JSON** data.

---

## 🧪 Testing

Functional tests are implemented using **TestCafe**.

### Install TestCafe (if not already installed):

```bash
npm install -g testcafe
```

### Run the tests:

```bash
npx testcafe chrome CLIENT/tests/test.js  / npx testcafe chromium CLIENT/tests/test.js
```

> ⚠️ Make sure both the **API server is running** and **Chrome is installed** before running tests.

---

## 📌 Notes

- The application runs **fully locally** and does not require any cloud services.
- Ensure the API server is running on `http://localhost:3001` before using the client.
- The database used is **SQLite** and is included in the API folder.
- All data is stored persistently in the local `.db` file.

---

## 👨‍💻 Author

**[Anil Aryal "bi96dy"]**
CET252 — Portfolio Task B2


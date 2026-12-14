# User Database Manager (Qt + SQLite)

> A Qt Widgets practice project for managing a `login` table (username, password) in SQLite through Qt SQL: a `DbManager` class with create, add, check, delete and delete-all queries, plus insert and delete dialogs.

> **Status: incomplete.** `appDb.pro` and several sources include `mainwindow.h` and call `MainWindow::InsertData()` / `MainWindow::DeleteUser()`, but `mainwindow.cpp` and `mainwindow.h` are not in the repository, so the project does not build as committed. `mainwindow.ui` (the layout) is here.

## What the code contains

- **`DbManager`** (`dbmanager.cpp/.h`) – opens a SQLite file with the `QSQLITE` driver and runs prepared queries:
  - `createTable()` – `CREATE TABLE login(id INTEGER PRIMARY KEY, username TEXT, password TEXT)`
  - `addUser(username, password)` – `INSERT` with bound values, rejects an empty username
  - `userExists(name)` – `SELECT` by username
  - `removeUsername(username)` – `DELETE` one user if it exists
  - `removeAllUsers()` – `DELETE FROM login`
- **Main window layout** (`mainwindow.ui`) – a `QTableView` and Insert, Update, Delete and Delete All buttons.
- **Insert dialog** (`inserdata.*`) – reads a username and a password and calls `MainWindow::InsertData()`.
- **Delete dialog** (`deleteuser.*`) – asks for confirmation in a `QMessageBox`, then calls `MainWindow::DeleteUser()`.
- **Drafts not in the build** – `adduser.*` (button handler is empty), `tableview.*` (a `QStandardItemModel` demo), `form.*` (empty form).

Passwords are stored in plain text; this is a Qt SQL exercise, not an authentication system.

## Architecture

```mermaid
flowchart TB
    MW["MainWindow (mainwindow.ui)<br/>QTableView · Insert · Update · Delete · Delete All<br/>⚠ mainwindow.cpp/.h missing"]
    INS["inserData dialog<br/>username + password"]
    DEL["deleteuser dialog<br/>username + confirm"]
    DBM["DbManager<br/>QSqlDatabase (QSQLITE)"]
    DB[("SQLite file<br/>table login")]

    MW --> INS
    MW --> DEL
    INS -- "InsertData(name, pass)" --> MW
    DEL -- "DeleteUser(name)" --> MW
    MW --> DBM
    DBM -- "prepared QSqlQuery" --> DB
```

### Delete flow

```mermaid
sequenceDiagram
    actor U as User
    participant D as deleteuser dialog
    participant M as MainWindow
    participant DB as DbManager
    U->>D: type username, click button
    D->>U: confirmation box (OK / Cancel)
    U->>D: OK
    D->>M: DeleteUser(name)
    M->>DB: removeUsername(name)
    DB->>DB: userExists(name)?
    DB-->>M: true / false
```

## Database schema

```sql
CREATE TABLE login (
    id       INTEGER PRIMARY KEY,
    username TEXT,
    password TEXT
);
```

## Tech stack

- C++11, Qt 5 Widgets
- Qt SQL with the SQLite driver (`QSQLITE`)
- qmake (`appDb.pro`), Qt Creator

## Build and run

Once `mainwindow.cpp` and `mainwindow.h` are added back:

1. Install Qt 5.12 or newer with the Qt SQL module.
2. Open `appDb.pro` in Qt Creator, choose a kit, then build and run (Ctrl+R).

## Project structure

```
├── main.cpp                   # Creates and shows MainWindow
├── mainwindow.ui              # Main window layout (sources missing)
├── dbmanager.cpp/.h           # SQLite connection and queries
├── inserdata.cpp/.h/.ui       # Insert dialog
├── deleteuser.cpp/.h/.ui      # Delete dialog with confirmation
├── adduser.cpp/.h/.ui         # Draft, not in appDb.pro
├── tableview.cpp/.h           # Draft, not in appDb.pro
├── form.cpp/.h/.ui            # Draft, not in appDb.pro
└── appDb.pro                  # qmake project
```

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)

# User Database Manager (Qt)

A Qt desktop application to manage user accounts stored in a local SQLite database. I built it to practice Qt Widgets and the Qt SQL module.

## Features

- Create the `login` table automatically
- Add users with a username and password
- Check if a user already exists
- Delete a single user or all users
- Insert data through dedicated forms
- Display records in a table view

## Tech Stack

- C++
- Qt 5 (Widgets, SQL)
- SQLite (`QSQLITE` driver)

## Project Structure

```
├── main.cpp                 # Entry point
├── dbmanager.cpp/.h         # Database connection and queries
├── form.cpp/.h/.ui          # Main form
├── adduser.cpp/.h/.ui       # Add user dialog
├── deleteuser.cpp/.h/.ui    # Delete user dialog
├── inserdata.cpp/.h/.ui     # Data insertion dialog
├── tableview.cpp/.h         # Table view of records
└── appDb.pro                # qmake project file
```

## Database Schema

```sql
CREATE TABLE login (
    id       INTEGER PRIMARY KEY,
    username TEXT,
    password TEXT
);
```

## Getting Started

### Requirements
- Qt 5.12 or newer with the SQL module
- Qt Creator

### Build and Run
1. Clone the repository:
   ```bash
   git clone https://github.com/RmidaAlaa/Manage-DataBase-with-QT.git
   ```
2. Open `appDb.pro` in Qt Creator.
3. Select a kit, then build and run (Ctrl+R).

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)

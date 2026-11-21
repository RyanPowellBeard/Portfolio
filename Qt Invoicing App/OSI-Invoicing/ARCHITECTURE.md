# OSI Invoicing — Application Architecture

This diagram describes the Qt/C++ desktop application in this directory. The application is a local, single-user desktop program: its business data is persisted in SQLite on the user's machine; the architecture does not include an application server or network API.

## Component diagram

```mermaid
flowchart TB
    User[User]

    subgraph App[OSI Invoicing desktop application — C++ / Qt 6]
        Entry[main.cpp<br/>QApplication and startup]
        Main[MainWindow<br/>navigation and MDI tabs]

        subgraph UI[Presentation — Qt Widgets, windows, and dialogs]
            Customers[Customer screens]
            Invoices[Invoice screens]
            Payments[Payment screens]
            Catalog[Products and services screens]
            Company[Company profile and tax settings]
            Dashboard[Dashboard and chart widgets]
            Reports[Reports and summaries]
            ImportUI[CSV import dialog]
        end

        subgraph Logic[Application and data-access layer — C++]
            DAOs[DAO components<br/>clients, invoices, items, payments,<br/>tax, company, dashboard, reports, services]
            Import[CSV import pipeline<br/>CSV reader → column matcher → entity mapper]
            Models[Domain/data types<br/>client, invoice, invoice item, payment, item]
        end

        DBManager[DatabaseManager<br/>SQLite initialization, schema, connection lifecycle]
    end

    subgraph Persistence[Local persistence]
        SQLite[(SQLite database<br/>OSIinvoices.db)]
    end

    User -->|interacts with| Main
    Entry -->|creates and initializes| DBManager
    Entry -->|starts event loop and opens| Main
    DBManager -->|database connection| Main
    Main --> UI
    UI -->|user actions / display results| DAOs
    DAOs -->|read and write through Qt SQL| DBManager
    DAOs <-->|map records to and from| Models
    ImportUI --> Import
    Import -->|validated and mapped records| DAOs
    DBManager -->|Qt SQL / QSQLITE| SQLite
```

## Runtime flow

1. `main.cpp` creates `QApplication` and `DatabaseManager`.
2. `DatabaseManager::initDatabase()` initializes the local SQLite database and schema. On failure, startup stops with an error message.
3. `MainWindow` receives the initialized manager by reference and opens the application interface.
4. Screens and dialogs handle user interaction. Their feature operations are delegated to the corresponding `DAO_*` components rather than issuing SQL in the UI.
5. DAOs use Qt SQL to read or update SQLite; results are represented in the application's C++ data types and presented by the UI. Dashboard and report components assemble data for their views.
6. CSV import reads input, matches columns, maps imported values to application entities, and passes the mapped data into the relevant data-access operations.

## Main responsibilities

| Area | Responsibilities | Representative files |
|---|---|---|
| Startup and navigation | Initialize Qt and storage, create the main window, route to feature screens | `main.cpp`, `mainwindow.*` |
| Presentation | Customer, invoice, payment, catalog, settings, dashboard, and reporting screens | `*.ui`, corresponding window/dialog `.cpp` and `.h` files |
| Data access | Encapsulate SQL operations by feature area | `DAO_Client.*`, `DAO_Invoice.*`, `DAO_Items.*`, `DAO_Payment.*`, `DAO_Tax.*`, `DAO_Company.*`, `DAO_Dashboard.*`, `DAO_Reports.*`, `DAO_Services.*` |
| Database management | Set up the database, schema, and Qt SQL connection lifecycle | `DatabaseManager.*` |
| Import | Read CSV input, match columns, and map imported rows to application data | `csvreader.*`, `columnmatcher.*`, `entitymapper.*`, `clientimportmapper.*`, `universalimportdialog.*` |
| Persistence | Store business records in a platform-local database file | SQLite (`OSIinvoices.db`) |

## Technology boundary

- **Language:** C++
- **UI:** Qt 6 Widgets
- **Database access:** Qt SQL (`QSQLITE`)
- **Persistence:** Local SQLite database
- **Build:** CMake

The diagram is a logical component view, not a depiction of the OSI networking model. The application is designed around local persistence; network communication is not shown because it is not part of this application's described runtime architecture.

# Proposed workflow
```mermaid
flowchart TD
    U[Student browser] <-->|Local HTTP forms and responses| F[Flask routes and validation]
    F <-->|Parameterized SQL| D[(SQLite tasks database)]
    D --- V[Persistent Docker volume]
```
The student enters task details. Flask validates inputs and performs database operations. The browser receives updated HTML or errors. Only the backend accesses SQLite directly. The database stays local; no third-party transfer is planned.

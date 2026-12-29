# UML Use Case Diagram — Library Management System

## Actors
- Librarian
- Member

## Use Cases
- Search Catalog
- Borrow Book
- Return Book
- Add Book

## Diagram

```mermaid
flowchart LR
    Member([Member])
    Librarian([Librarian])

    subgraph LMS[Library Management System]
        Search((Search Catalog))
        Borrow((Borrow Book))
        Return((Return Book))
        Add((Add Book))
    end

    Member --- Search
    Member --- Borrow
    Member --- Return
    Librarian --- Add
    Librarian --- Search
```
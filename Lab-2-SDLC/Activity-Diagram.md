# UML Activity Diagram — User Login Process

## Process Description
The user enters login credentials. The system validates them. If they are correct, the user accesses the dashboard. Otherwise, an error message is displayed.

## Activity Diagram

```mermaid
flowchart TD
    Start([Start])
    Enter[Enter username and password]
    Validate[Validate credentials]
    Decision{Are credentials correct?}
    Dashboard[Access dashboard]
    Error[Display error message]
    End([End])

    Start --> Enter
    Enter --> Validate
    Validate --> Decision
    Decision -->|Yes| Dashboard
    Decision -->|No| Error
    Dashboard --> End
    Error --> End
```
# UML Class Diagram — To-Do List Application

## 1. Task Class
**Attributes:**
- id
- description
- isCompleted

**Method:**
- markComplete()

## 2. User Class
**Attributes:**
- id
- name
- email

**Methods:**
- addTask()
- removeTask()

## 3. Class Diagram

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +addTask()
        +removeTask()
    }

    class Task {
        +int id
        +string description
        +bool isCompleted
        +markComplete()
    }

    User "1" --> "0..*" Task : manages
```
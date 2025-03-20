# ER Diagram

```mermaid
erDiagram
    COURSE ||--o{ "C-I" : "n"
    INSTITUTE ||--o{ "C-I" : "1"
    STUDENT ||--o{ "S-I" : "n"
    STUDENT ||--o{ "S-C" : "m"
    COURSE ||--o{ "S-C" : "n"
    COURSE {
        string name
        string code
    }
    INSTITUTE {
        string name
    }
    STUDENT {
        string name
        string number
        string grade
    }
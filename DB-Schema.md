![DB Schema - Clickr](https://github.com/sornamvairavan/clickr-app/blob/main/DB%20Schema%20-%20Clickr%20app.png)

## Users 

| Column Name    | DataType      | Details          |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| fullName       | STRING(100)   | NOT NULL         |
| username       | STRING(30)    | NOT NULL, UNIQUE |
| email          | STRING(256)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |
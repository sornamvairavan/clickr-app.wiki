![DB Schema - Clickr](https://github.com/sornamvairavan/clickr-app/blob/main/DB%20Schema%20-%20Clickr%20app.png)

## Users 

| Column Name    | DataType      | Details          |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| fullName       | STRING(100)   | NOT NULL         |
| username       | STRING(30)    | NOT NULL, UNIQUE |
| email          | STRING(256)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |


## Photos

| Column Name | DataType | Details      |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| userId      | INTEGER  | NOT NULL, FK |
| photoUrl    | TEXT     | NOT NULL     |
| caption     | TEXT     |              |
| isPublic    | BOOLEAN  | NOT NULL     |

- `userId` references `Users` table
- `isPublic` has a default value of `true`

## Comments

| Column Name | DataType | Details      |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| userId      | INTEGER  | NOT NULL, FK |
| photoId     | TEXT     | NOT NULL, FK |
| content     | TEXT     | NOT NULL     |

- `userId` references `Users` table
- `photoId` references `Photos` table

## Likes
| Column Name | DataType | Details      |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| userId      | INTEGER  | NOT NULL, FK |
| photoId     | TEXT     | NOT NULL, FK |

- `userId` references `Users` table
- `photoId` references `Photos` table

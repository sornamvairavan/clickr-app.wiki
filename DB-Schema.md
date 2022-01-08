![DB Schema - Clickr](https://github.com/sornamvairavan/clickr-app/blob/main/DB%20Schema%20-%20Clickr%20app.png)

## Users 

| Column Name    | DataType      | Details          |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| fullName       | STRING(100)   | NOT NULL         |
| username       | STRING(30)    | NOT NULL, UNIQUE |
| email          | STRING(256)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |

Relationships:
- `User` hasMany relationship with `Photo`
- `User` hasMany relationship with `Comment`
- `User` hasMany relationship with `Like`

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
Relationships:
- `Photo` belongsTo relationship with `User`
- `Photo` hasMany relationship with `Comment`

## Comments

| Column Name | DataType | Details      |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| userId      | INTEGER  | NOT NULL, FK |
| photoId     | TEXT     | NOT NULL, FK |
| content     | TEXT     | NOT NULL     |

- `userId` references `Users` table
- `photoId` references `Photos` table
Relationships:
- `Comment` belongsTo relationship with `User`
- `Comment` belongsTo relationship with `Photo`

## Likes
| Column Name | DataType | Details      |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| userId      | INTEGER  | NOT NULL, FK |
| photoId     | TEXT     | NOT NULL, FK |

- `userId` references `Users` table
- `photoId` references `Photos` table
Relationships:
- `Like` belongsTo relationship with `User`
- `Like` belongsTo relationship with `Photo`

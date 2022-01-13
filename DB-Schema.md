<img width="933" alt="DB Schema - Clickr app" src="https://user-images.githubusercontent.com/80495013/149426935-8945f8b5-898b-44c1-8079-fbe1172a2804.png">
d1-aa6e38420e5a.pn

## Users 

| Column Name    | DataType      | Details          |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| fullName       | STRING(100)   | NOT NULL         |
| username       | STRING(30)    | NOT NULL, UNIQUE |
| email          | STRING(256)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |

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
- `Photo` belongsTo relationship with `User`
- `Photo` hasMany relationship with `Comment`
- `Photo` hasMany relationship with `Like`

## Comments

| Column Name | DataType | Details      |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| userId      | INTEGER  | NOT NULL, FK |
| photoId     | TEXT     | NOT NULL, FK |
| content     | TEXT     | NOT NULL     |

- `userId` references `Users` table
- `photoId` references `Photos` table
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
- `Like` belongsTo relationship with `User`
- `Like` belongsTo relationship with `Photo`

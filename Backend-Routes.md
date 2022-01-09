This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
- `Signup` - POST `/api/users`
- `Login` - POST `/api/session`
- `Logout` - DELETE `/api/session`

## Photos
- View photos - GET `/api/photos`
- View a specific photo - GET `/api/photos/:photoId`
- Add photos - POST `/api/photos`
- Edit photos - PUT `/api/photos/:photoId`
- Delete photo - DELETE `/api/photos/:photoId`

## Comments
- View comments on a photo - GET `/api/photos/:photoId/comments`
- Add comment on a photo - POST `/api/photos/:photoId/comments`
- Delete comment - DELETE `/api/comments/:commentId`

## Likes
- View likes on a photo - GET `/api/photos/:photoId/likes`
- Add like on a photo - POST `/api/photos/:photoId/likes`
- Delete like - DELETE `/api/likes/:likeId`
# Backend Music API

This backend project is a Node.js + Express API for user authentication, artist music uploads, and album management. It uses MongoDB for storage and ImageKit for media uploads.

## Features

- User registration and login
- JWT authentication with cookies
- Role-based access control for `user` and `artist`
- Upload music files via multer and ImageKit
- Create albums with music references
- Fetch music and album data

## Tech stack

- Node.js
- Express
- MongoDB / Mongoose
- JWT (`jsonwebtoken`)
- Bcrypt (`bcryptjs`)
- Multer
- ImageKit
- dotenv

## Environment variables

Create a `.env` file from `.env.example` and set values for:

- `MONGO_URI` - MongoDB connection URI
- `JWT_SECRET` - secret key for signing JWT tokens
- `IMAGEKIT_PRIVATE_KEY` - private key for ImageKit file uploads

## Installation

1. Clone or copy the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create `.env` from `.env.example` and provide values.

## Running the app

- Start in development mode with Nodemon:

  ```bash
  npm run dev
  ```

- Start normally:

  ```bash
  npm start
  ```

The server currently listens on port `3000`.

## API endpoints

### Auth

- `POST /api/auth/register`
  - Body: `username`, `email`, `password`, optional `role` (`user` or `artist`)
  - Registers a new user and returns user data.

- `POST /api/auth/login`
  - Body: `username` or `email`, and `password`
  - Authenticates and sets a cookie token.

- `POST /api/auth/logout`
  - Clears the auth token cookie.

### Music

- `POST /api/music/upload`
  - Protected route: `artist`
  - Multipart form upload field: `music`
  - Body: `title`

- `POST /api/music/album`
  - Protected route: `artist`
  - Body: `title`, `musics` (array of music IDs)

- `GET /api/music/`
  - Protected route: `user`
  - Returns a list of music entries with artist info.

- `GET /api/music/albums`
  - Protected route: `user`
  - Returns a list of albums with artist and music info.

- `GET /api/music/albums/:albumId`
  - Protected route: `user`
  - Returns one album by ID.

## Data models

### User

- `username`: string, required, unique
- `email`: string, required, unique
- `password`: string, required (stored hashed)
- `role`: string, `user` or `artist` (default: `user`)

### Music

- `uri`: string, upload URL returned by ImageKit
- `title`: string, required
- `artist`: ObjectId reference to `User`

### Album

- `title`: string, required
- `artist`: ObjectId reference to `User`
- `musics`: array of `Music` ObjectId references

## Example requests

### Register user

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"artist1","email":"artist1@example.com","password":"Password123","role":"artist"}'
```

### Login

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"artist1@example.com","password":"Password123"}'
```

### Upload music (artist only)

```bash
curl -X POST http://localhost:3000/api/music/upload \
  -H "Content-Type: multipart/form-data" \
  -F "music=@path/to/song.mp3" \
  -F "title=My Song" \
  --cookie "token=YOUR_JWT_TOKEN"
```

### Create album (artist only)

```bash
curl -X POST http://localhost:3000/api/music/album \
  -H "Content-Type: application/json" \
  -d '{"title":"My Album","musics":["<musicId1>","<musicId2>"]}' \
  --cookie "token=YOUR_JWT_TOKEN"
```

### Fetch all music (user only)

```bash
curl -X GET http://localhost:3000/api/music/ \
  --cookie "token=YOUR_JWT_TOKEN"
```

### Fetch album by ID (user only)

```bash
curl -X GET http://localhost:3000/api/music/albums/<albumId> \
  --cookie "token=YOUR_JWT_TOKEN"
```

## Response examples

### Successful login

```json
{
  "message": "Login successful",
  "user": {
    "id": "64c2a8e3f0a5dd7c7a123456",
    "username": "artist1",
    "email": "artist1@example.com",
    "role": "artist"
  }
}
```

### Successful music upload

```json
{
  "message": "Music created successfully",
  "music": {
    "id": "64c2a8e3f0a5dd7c7a123abc",
    "title": "My Song",
    "uri": "https://ik.imagekit.io/your_path/music123.mp3",
    "artist": "64c2a8e3f0a5dd7c7a123456"
  }
}
```

## Notes

- Auth is cookie-based using the `token` cookie.
- `authArtist` middleware only allows artists to upload or create albums.
- `authUser` middleware allows regular users to fetch music and album data.
- Make sure `IMAGEKIT_PRIVATE_KEY` is valid for uploads to succeed.

## Project structure

- `server.js` - app bootstrap and DB connection
- `src/app.js` - Express app configuration
- `src/db/db.js` - MongoDB connection logic
- `src/routes/` - route definitions
- `src/controllers/` - request handlers
- `src/middlewares/` - auth middleware
- `src/models/` - Mongoose schemas
- `src/services/` - external service integration

## Troubleshooting

- If the server fails to connect to MongoDB, verify `MONGO_URI`.
- If auth fails, verify `JWT_SECRET` is set and consistent.
- If uploads fail, verify `IMAGEKIT_PRIVATE_KEY` and ImageKit account settings.

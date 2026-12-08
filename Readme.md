# Node.js Backend

A modular Express and MongoDB backend built as part of the Namaste Node.js learning series. It provides the foundation for a user and video platform, with Mongoose models, JWT configuration, media upload support, and reusable API utilities.

> The repository is still under active development. The only route currently implemented is a placeholder user registration route.

## Features

- Express 5 HTTP server with JSON and form-urlencoded request parsing
- MongoDB connection through Mongoose
- CORS support with credentials enabled
- User and video schemas
- Password hashing and JWT access/refresh token helpers
- Cloudinary integration for media uploads
- Multer temporary file storage
- Shared API error, response, and async-handler utilities
- Environment-based configuration

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express 5
- **Database:** MongoDB with Mongoose
- **Authentication:** bcrypt and JSON Web Tokens
- **Media:** Cloudinary and Multer
- **Development:** Nodemon and Prettier

## Project Structure

```text
Nodejs-backend/
├── public/
│   └── temp/          # Temporary uploaded files
├── src/
│   ├── controllers/   # Request handlers
│   ├── db/            # MongoDB connection setup
│   ├── middlewares/   # Express middleware
│   ├── models/        # Mongoose data models
│   ├── routes/        # Express route definitions
│   ├── utils/         # API and media helpers
│   ├── app.js         # Express application setup
│   ├── constants.js   # Shared application constants
│   └── index.js       # Application entry point
├── .env.sample
├── package.json
└── package-lock.json
```

## Prerequisites

- Node.js and npm
- A MongoDB database or MongoDB Atlas cluster
- A Cloudinary account for media uploads

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Create a local environment file:

```bash
cp .env.sample .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.sample .env
```

3. Replace the placeholder values in `.env`.

4. Start the development server:

```bash
npm run dev
```

The server starts on `http://localhost:8000` by default.

## Environment Variables

| Variable | Description |
| --- | --- |
| `PORT` | HTTP server port. Defaults to `8000`. |
| `CORS_ORIGIN` | Allowed browser origin, for example `http://localhost:3000`. |
| `MONGODB_URI` | MongoDB connection string without a database path. The app adds `backend-db` from `src/constants.js`. |
| `ACCESS_TOKEN_SECRET` | Secret used to sign access JWTs. |
| `ACCESS_TOKEN_EXPIRY` | Access-token lifetime, for example `1d`. |
| `REFRESH_TOKEN_SECRET` | Secret used to sign refresh JWTs. |
| `REFRESH_TOKEN_EXPIRY` | Refresh-token lifetime, for example `10d`. |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret. |

Example `.env`:

```env
PORT=8000
CORS_ORIGIN=http://localhost:3000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-host>

ACCESS_TOKEN_SECRET=replace-with-a-long-random-secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=replace-with-a-different-random-secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

Do not commit `.env` or real credentials. `.env` is already excluded by `.gitignore`.

## API

All routes are mounted under `/api/v1`.

### Users

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/v1/users/register` | Placeholder registration endpoint; currently returns `{ "message": "ok" }`. |

Example:

```bash
curl -X POST http://localhost:8000/api/v1/users/register
```

## Data Models

### User

Stores unique usernames and email addresses, a full name, password, avatar, optional cover image, refresh token, and watch history. It includes bcrypt password helpers and JWT access/refresh token helpers.

### Video

Stores a Cloudinary video URL, thumbnail, title, description, duration, view count, owner reference, and timestamps. It also supports Mongoose aggregate pagination.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the app with Nodemon and loads environment variables from `.env`. |

## Development Notes

- Upload files are temporarily written to `public/temp/`.
- The database name is `backend-db`, defined in `src/constants.js`.
- Request bodies are limited to 16 KB.
- Static files are served from `public/`.
- The project uses ES modules through `"type": "module"` in `package.json`.
- There is currently no automated test suite.

## License

ISC
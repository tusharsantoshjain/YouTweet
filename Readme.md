# YouTweet - Backend

REST API backend for a video-sharing and microblogging platform: users upload and watch videos, post tweets, comment, like, subscribe to channels and build playlists.

## Features

* **Authentication:** JWT access and refresh tokens sent in HTTP-only cookies, with passwords hashed by bcrypt.
* **Media uploads:** Multer handles multipart uploads and Cloudinary stores videos, thumbnails, avatars and cover images.
* **Data:** MongoDB with Mongoose; aggregation pipelines for channel profiles, watch history and the channel dashboard, and paginated video and tweet listings.
* **Rate limiting:** express-rate-limit on every endpoint.
* **Consistent responses:** shared `ApiError`, `ApiResponse` and `asyncHandler` utilities.
* **9 modules:** users, videos, tweets, comments, likes, playlists, subscriptions, dashboard and health check, each with its own model, controller and routes.

## Tech Stack

Node.js, Express.js, MongoDB, Mongoose, Multer, Cloudinary, JSON Web Tokens, bcrypt, ESLint, Prettier

## Preview of APIs
Some Screenshot of the API Response are given below:
* User Login API Response
  
![User Login API Response](https://github.com/user-attachments/assets/f3543f0e-3f92-4e12-bb1f-cfdc9fba0bbc)

* Update User Account Details API Response
  
![Update User Account Details API Response](https://github.com/user-attachments/assets/fe27a4eb-a5c0-4cb5-9f95-17b8bdbdac9b)

* Get All Videos API Response

![Get All Videos API Response](https://github.com/user-attachments/assets/44d41ea1-1e60-4843-adea-673e5ce5d937)

* Get Video By Id API Response
  
![Get Video By Id API Response](https://github.com/user-attachments/assets/f0c31513-9520-4f8f-8ff5-33f16f24da95)

## Run Locally

Clone the project

```bash
  git clone https://github.com/tusharsantoshjain/YouTweet.git
```

Go to the project directory

```bash
  cd YouTweet
```

Install dependencies

```bash
  npm install
```

Start the server

```bash
  npm run dev
```
## Environment Variables

Create a `.env` file in the project root with:

```
PORT=
MONGODB_URI=
CORS_ORIGIN=
ACCESS_TOKEN_SECRET=
ACCESS_TOKEN_EXPIRY=
REFRESH_TOKEN_SECRET=
REFRESH_TOKEN_EXPIRY=
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

## Additional Documentation
- [Node.js](https://nodejs.org/docs/latest/api/) 
- [Express.js](https://expressjs.com/) 
- [Multer](https://www.npmjs.com/package/multer)
- [JSON Web Tokens](https://www.npmjs.com/package/jsonwebtoken)
- [MongoDB and mongoose](https://www.mongodb.com/docs/)
- [Cloudinary](https://cloudinary.com/documentation)

# Social Network API

A social network backend in Node.js and Express, with REST routes and a GraphQL endpoint side by side.

## Features

- Register and login, bcrypt passwords, JWT access and refresh tokens
- Email activation link and OTP verification, forget and reset password
- Posts: create and update with images, freeze and unfreeze, list, like and unlike
- Comments nested under a post, create and update, one image each
- Profile and profile picture upload
- Images go to Cloudinary through Multer
- Helmet, CORS, and a rate limit of 3 requests per 2 minutes on `/auth`
- Joi validation on every write route
- GraphQL at `/graphql`: read one post or list all posts, authenticated through the Authorization header

## REST endpoints

| Method | Route | Access |
| --- | --- | --- |
| POST | `/auth/register` | public |
| POST | `/auth/login` | public |
| GET | `/auth/activate/:token` | public |
| POST | `/auth/verify` | public |
| POST | `/auth/forget-password` | public |
| POST | `/auth/reset-password` | public |
| POST | `/auth/refresh-token` | public |
| GET | `/user/profile` | signed in |
| POST | `/user/profilePic` | signed in |
| POST | `/post/addpost` | signed in |
| PATCH | `/post/updatepost/:id` | signed in |
| PATCH | `/post/freezePost/:id` | signed in, admin |
| PATCH | `/post/unfreezePost/:id` | signed in, admin |
| GET | `/post/posts` | signed in, admin |
| PATCH | `/post/:id/like_unlike` | signed in |
| POST | `/post/:postId/comment` | signed in |
| PATCH | `/post/:postId/comment/:commentId` | signed in |

## GraphQL

`POST /graphql`

- `onePost`
- `getAllPosts`

Both resolve against the same MongoDB collections and read the JWT from the `Authorization` header.

## Stack

Node.js, Express 5, MongoDB with Mongoose, graphql and graphql-http, JWT, bcrypt, Joi, Cloudinary, Multer, Helmet, express-rate-limit.

## Run it locally

```bash
git clone https://github.com/ahmedelhabet900/social-network-api.git
cd social-network-api
npm install
npm start
```

Add a `.env` file with your MongoDB connection string, JWT secrets, Cloudinary credentials and mail credentials.

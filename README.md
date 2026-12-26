# Simple Bloging

A full-stack blog application built with Node.js, Express, MongoDB, and EJS. Users can create accounts, sign in, publish blog posts with cover images, read posts, update their content, delete posts, and add comments.

## Features

- User signup, signin, and logout
- Password hashing and JWT-based authentication using cookies
- Create, read, update, and delete blog posts
- Upload cover images for blog posts
- View posts and comments from other users
- Add comments to blog posts
- Responsive EJS-based interface

## Tech Stack

- Node.js
- Express
- MongoDB with Mongoose
- EJS
- Multer
- JWT and cookie-parser
- Bootstrap (view templates)

## Prerequisites

- Node.js and npm
- A running local MongoDB server

## Installation

1. Clone the repository:

   ```sh
   git clone https://github.com/m-abrar-se/Simple-Bloging.git
   ```

2. Change into the project directory:

   ```sh
   cd Simple-Bloging
   ```

3. Install dependencies:

   ```sh
   npm install
   ```

4. Make sure MongoDB is running locally. The application connects to:

   ```text
   mongodb://localhost:27017/Bloging
   ```

5. Create the upload directory required for blog cover images:

   ```sh
   mkdir public/uploads
   ```

   On Windows PowerShell, use:

   ```powershell
   New-Item -ItemType Directory -Force public/uploads
   ```

## Running the Application

Start the server normally:

```sh
npm start
```

Or use Nodemon during development:

```sh
npm run dev
```

Open <http://localhost:8000> in a browser.

## Application Routes

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/` | View all blog posts |
| `GET` | `/user/signup` | Open the signup page |
| `POST` | `/user/signup` | Create a user account |
| `GET` | `/user/signin` | Open the signin page |
| `POST` | `/user/signin` | Sign in a user |
| `GET` | `/user/logout` | Sign out the current user |
| `GET` | `/blog/add-new` | Open the create-post page |
| `POST` | `/blog` | Create a post with a cover image |
| `GET` | `/blog/:id` | View a post and its comments |
| `POST` | `/blog/comment/:blogId` | Add a comment to a post |
| `GET` | `/blog/delete-blog` | View posts belonging to the signed-in user |
| `POST` | `/blog/delete/:blogId` | Delete a post and its comments |
| `GET` | `/blog/update/:id` | Open the post-edit page |
| `POST` | `/blog/update/:id` | Update a post |

## Project Structure

```text
Simple-Bloging/
├── index.js
├── package.json
├── routes/
│   ├── blog.js
│   └── user.js
├── models/
│   ├── blog.js
│   ├── comments.js
│   └── user.js
├── middlewares/
│   └── authentication.js
├── services/
│   └── authentication.js
├── public/
│   ├── images/
│   └── uploads/
└── views/
    ├── partials/
    └── *.ejs
```

## Notes

- Uploads are saved in `public/uploads` and served statically by Express.
- The authentication secret and MongoDB connection URL are currently configured directly in the source code. Moving them to environment variables is recommended for deployment.

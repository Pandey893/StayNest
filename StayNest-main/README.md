# StayNest

StayNest is a full-stack accommodation listing platform inspired by Airbnb. It allows users to browse stay listings, view details, add reviews, and create accounts to manage their own property posts.

## Features

- Browse accommodation listings
- View individual listing details and images
- Add reviews for listings
- User signup and login
- Session-based authentication with Passport.js
- Flash messages for success and error feedback
- Cloudinary integration for image uploads
- MongoDB database storage for users, listings, and reviews

## Tech Stack

- Node.js
- Express.js
- MongoDB with Mongoose
- EJS templating
- Passport.js for authentication
- Cloudinary + Multer for image handling
- Bootstrap-based UI styling

## Project Structure

```text
StayNest-main/
├── app.js
├── cloudConfig.js
├── middleware.js
├── migrate.js
├── package.json
├── schema.js
├── controllers/
│   ├── listing.js
│   ├── reviews.js
│   └── users.js
├── init/
│   ├── data.js
│   └── index.js
├── models/
│   ├── listing.js
│   ├── review.js
│   └── user.js
├── public/
│   ├── css/
│   └── js/
├── routes/
│   ├── listing.js
│   ├── review.js
│   └── user.js
├── utils/
│   ├── ExpressError.js
│   └── wrapAsync.js
├── views/
│   ├── includes/
│   ├── layouts/
│   ├── listings/
│   └── users/
└── .env
```

## Prerequisites

Before running the app, make sure you have:

- Node.js installed
- MongoDB running locally or a MongoDB Atlas connection string
- A Cloudinary account for image uploads

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd StayNest-main
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in the project root with the following values:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

## Running the App

Start the server:

```bash
node app.js
```

Then open your browser at:

```text
http://localhost:8080
```

## Notes

- The app listens on port `8080`.
- Some configuration depends on environment variables, so make sure your `.env` file is correctly populated.
- The project is structured as a learning/demo accommodation booking app and is ready to extend with more features such as search, filters, user dashboards, or payment integration.

## License

This project is currently unlicensed unless otherwise stated in the repository.

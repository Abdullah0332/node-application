# node-application

An online shop built with Node.js, Express, EJS and MongoDB. Pages are rendered on the server, and users can both sell and buy products.

## Features

- Sign up, log in and log out, with sessions stored in MongoDB
- Password reset request by email through SendGrid
- Add, edit and delete your own products, with image upload
- Product list with pagination and product detail pages
- Cart, checkout with Stripe, and order history
- PDF invoice for each order
- Form validation, CSRF protection, security headers, compression and request logging

## Built with

- Express, EJS, Mongoose
- express-session, connect-mongodb-session, connect-flash, bcryptjs, csurf, express-validator, helmet
- Multer, PDFKit, Stripe, Nodemailer with the SendGrid transport
- compression, morgan, nodemon

## Project structure

- `app.js`: entry point. Sets up Express, the sessions and the MongoDB connection
- `routes/`: shop, admin and authentication routes
- `controller/`: request handlers
- `models/`: Mongoose schemas for users, products and orders
- `views/`: EJS pages
- `public/`: CSS and browser JavaScript
- `middleware/isAuth.js`: checks that the user is logged in
- `util/`: path and file deletion helpers
- `data/invoices/`: generated invoices
- `images/`: uploaded product images

## Getting started

1. Create a MongoDB Atlas cluster and a database user. The cluster host is hardcoded in `MONGODB_URI` in `app.js`, so replace it with your own.
2. Fill in the environment variables below in `nodemon.json`. The file is tracked by Git, so do not commit real values.
3. Replace the Stripe publishable key in `views/shop/checkout.ejs` and the sender address in `controller/auth.js` with your own.
4. Install and start:

```bash
npm install
npm start
```

The app listens on port 8080 unless `PORT` is set. `npm run start-server` runs it without nodemon, in which case the variables have to be set in the shell.

## Environment variables

- `MONGO_USER`: MongoDB user name
- `MONGO_PASSWORD`: password of that user
- `MONGO_DATABASE`: database name
- `MONGO_STRIPE_KEY`: Stripe secret key
- `SENDGRID_API_KEY`: SendGrid API key. It is not listed in `nodemon.json` and has to be added
- `PORT`: optional port

## Status and limitations

- Learning project from 2020. It uses older library versions.
- The session secret is hardcoded in `app.js`.
- The last step of the password reset refers to an undefined variable, so a new password is not saved.
- Removing a cart item calls an undefined `Cart` object after the item is removed, which leads to the error page.
- `package.json` also lists packages the app does not use, such as Sequelize, mysql2, Pug and Handlebars.

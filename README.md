# EComm-NodeJs

An e-commerce REST API built with Node.js, Express and MongoDB, with JWT authentication, file uploads and scheduled jobs.

## What it is

A backend for an online store: users register and sign in, browse products by category, brand and subcategory, add items to a cart, apply coupons and place orders, then review what they bought. Every route that changes data is protected and role-aware.

## Features

- **Authentication and roles** - register, sign in and confirm email, with JWT access tokens, bcrypt password hashing and role-based authorization.
- **Catalog** - categories, subcategories, brands and products, each with its own module (routes, controller, validation).
- **Cart** - per-user cart with add, update and remove operations.
- **Coupons** - coupon validation applied to the cart total before checkout.
- **Orders** - order creation from the cart with a stored order record.
- **Reviews** - product reviews tied to the user who wrote them.
- **File uploads** - product and category images through Multer, stored locally or on Cloudinary.
- **Validation** - request schemas with Joi, so bad input is rejected before it reaches the database.
- **Email** - transactional email through Nodemailer.
- **Scheduled jobs** - coupon and cart cleanup with node-schedule.
- **Pagination and filtering** - a shared API-features helper for sorting, field selection, pagination and search.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js (ES modules) |
| Framework | Express |
| Database | MongoDB with Mongoose |
| Auth | JWT, bcrypt |
| Validation | Joi |
| Uploads | Multer, Cloudinary |
| Email | Nodemailer |
| Jobs | node-schedule |

## Project layout

```
index.js              app entry point
DB/Models/            Mongoose models (user, product, category, brand, cart, order, coupon, review)
src/modules/          one folder per resource: routes, controller, validation
src/middlewares/      auth and validation middleware
src/services/         file upload (local and Cloudinary), email
src/utils/            error handling, tokens, pagination, cron jobs, role helpers
```

## Running it locally

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `config/config.env` with your MongoDB URI, JWT secret, mail credentials and Cloudinary keys.
4. Start the server:

   ```bash
   npm start
   ```

## Notes

`config/config.env` and `node_modules` are committed in the repository. Move them out of version control and use a `.env.example` before sharing the project further.

## Author

Omar Mahmoud AbdElHamied - [LinkedIn](https://www.linkedin.com/in/omar-mahmoud-89030a277)

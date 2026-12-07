# Vedic Scriptures Admin Dashboard

This Express application manages user records in MongoDB. Its Handlebars views let an administrator browse, search, add and edit records and see their status and usage counts.

For scripture texts, use the [public API directory and playground](https://vedicscriptures.github.io/) or go directly to the [Bhagavad Gita reader and endpoints](https://vedicscriptures.github.io/docs/bhagavad-gita/).

## Application layout

| Path | Purpose |
| --- | --- |
| [app.js](app.js) | Loads environment variables, connects to MongoDB and starts the HTTP server |
| [routes/routes.js](routes/routes.js) | Handles the dashboard's forms and database queries |
| [models/user.model.js](models/user.model.js) | Defines the fields stored for each user |
| [views/](views/) | Contains the dashboard templates |

`npm start` runs `node app.js`. The app reads the MongoDB connection string from `MONGOURI` and the HTTP port from `PORT` (default `80`). The current lockfile specifies Mongoose 8, while the database calls use the older callback API.

## License

The dashboard uses the [ISC License](LICENSE) declared in [package.json](package.json).

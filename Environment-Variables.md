Environment variables allow you to configure secrets or app-specific values **without hardcoding them into the source code.**

## Setting the `.env` file

To create your `.env` file from the example template, run:

``bash
npm run env
```

> This will copy the contents of `.env.example` into a new `.env.`

## What's in it?

The `.env.example` file provides a template for required environment variables.

```env
# apps/api/.env.example
DB_NAME=employees
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=secret
PORT=3000
```

```env
# apps/ui/.env.example
VITE_BACKEND_URL=http://localhost:3000
```

## ❌ DO NOT COMMIT `.env`

The `.env` files are excluded from version control using `.gitignore`

This prevents secrets like database passwords, API keys, or other sensitive configurations from being pushed to the source code.

Always make sure:

- Only `.env.example` is tracked by Git
- You **never commit your actual `.env.` file**
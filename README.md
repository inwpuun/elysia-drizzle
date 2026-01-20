# Bun with Elysia & Drizzle

This is a template repo for the base of a Bun server using Elysia for the API and Drizzle ORM for a Postgres DB.

## Development

1. Install dependencies

```
bun install
```

2. Start a Docker container for the Postgres database

```
bun compose-up
```

3. Add the `DATABASE_URL` env variable to a _.env_ file

```
DATABASE_URL="postgresql://username:password@localhost:5432/postgres?schema=public"
```

4. Generate migrations

```shell
bun generate
```

5. Run migrations

```shell
bun migrate
```

6. To start the development server run:

```bash
bun dev
```

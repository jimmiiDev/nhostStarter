# Nhost + Next.js Starter

A small starter for building Next.js apps on [Nhost](https://nhost.io), with login, protected routes and a GraphQL client in place.

## What is included

- Magic-link login with Nhost Auth
- Middleware that sends signed-out visitors to `/login`
- Apollo Client setup and provider
- Example `todos` query, used from a hook and from an API route
- TypeScript and Tailwind CSS

## Get started

You need Node.js and an Nhost project with a `todos` table that has a `title` column.

```bash
git clone https://github.com/jimmiiDev/nhostStarter.git
cd nhostStarter
npm install
```

Create `.env.local`:

```env
NEXT_PUBLIC_NHOST_SUBDOMAIN=your_subdomain
NEXT_PUBLIC_NHOST_REGION=your_region
NEXT_PUBLIC_NHOST_GRAPHQL_URL=your_graphql_url
```

Then run `npm run dev` and open http://localhost:3000.

## Before you use it

`lib/apolloClient.ts` sends a placeholder, `Bearer {YourToken}`. Replace it with the signed-in user's access token so that GraphQL requests are authorised.

## Structure

| Path | Purpose |
|:--|:--|
| `app/login` | Magic-link login page |
| `app/api/getTodos` | API route that runs a GraphQL query |
| `middleware.ts` | Route protection |
| `lib` | Nhost and Apollo clients |
| `providers` | React context providers |
| `hooks`, `graphql` | Example hook and query |

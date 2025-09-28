# Training App

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Tech Stack Used

- **Next.js 15** – React framework for building web applications
- **React** – UI library
- **Lucia Auth** – Modern authentication library for user/session management ([Lucia Auth Docs](https://lucia-auth.com/))
- **@lucia-auth/adapter-sqlite** – SQLite adapter for Lucia Auth
- **BetterSqlite3** – SQLite database driver
- **CSS Modules** – Scoped CSS styling
- **Next.js App Router** – File-based routing
- **Server Actions** – Next.js server-side logic
- **Vercel** – Deployment platform

## Important Note About Deployment

> **This project is not deployable on Vercel as it uses SQLite for database storage. Vercel's serverless environment does not support persistent local databases like SQLite. For production deployment, consider using a platform that supports persistent storage, or switch to a cloud database solution.**

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.js`. The page auto-updates as you edit the file.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
- [Lucia Auth Documentation](https://lucia-auth.com/) - learn about authentication with Lucia Auth.

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

# Usage

Run the script with `npx generate-routes` or `bunx generate-routes` or other equivalent runners.

# Development

## Setup

1. [Install bun](https://bun.sh/docs/installation)
2. Create GitHub App with `Repository:Webhooks:Read&Write` permissions
> 1. Add `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` environment variables
3. Create IAM roles with `AmazonRDSFullAccess` and `DatabaseAdministrator` permissions
> 1. Add `AWS_MASTER_USERNAME` and `AWS_MASTER_PASSWORD` environment variables
> 2. Add `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` environment variables.

## Timeline

### Proof of Concept

* A user can use the CLI tool to instantiate Prisma and their choice of Prisma Client (Typescript, Go, Python, etc.)
* A user can deploy to the cloud automatically with GitHub SSO authentication
* A user can push changes to their repository and have changes automatically migrated

### Minimum Viable Product

* A user can deploy different databases for different branches with automatic schema migrations using webhooks
* A user can view/manage the projects and their database instances on an authenticated dashboard

### Stable Release

* A user is prevented from overusing and/or abusing the system (e.g. rate-limiting of requests, databases, etc.)
* A user can automatically generate sample data generator based on the Prisma schema. 

# T3 Information

This is a [T3 Stack](https://create.t3.gg/) project bootstrapped with `create-t3-app`.

## What's next? How do I make an app with this?

We try to keep this project as simple as possible, so you can start with just the scaffolding we set up for you, and add additional things later when they become necessary.

If you are not familiar with the different technologies used in this project, please refer to the respective docs. If you still are in the wind, please join our [Discord](https://t3.gg/discord) and ask for help.

- [Next.js](https://nextjs.org)
- [NextAuth.js](https://next-auth.js.org)
- [Prisma](https://prisma.io)
- [Drizzle](https://orm.drizzle.team)
- [Tailwind CSS](https://tailwindcss.com)
- [tRPC](https://trpc.io)

## Learn More

To learn more about the [T3 Stack](https://create.t3.gg/), take a look at the following resources:

- [Documentation](https://create.t3.gg/)
- [Learn the T3 Stack](https://create.t3.gg/en/faq#what-learning-resources-are-currently-available) — Check out these awesome tutorials

You can check out the [create-t3-app GitHub repository](https://github.com/t3-oss/create-t3-app) — your feedback and contributions are welcome!

## How do I deploy this?

Follow our deployment guides for [Vercel](https://create.t3.gg/en/deployment/vercel), [Netlify](https://create.t3.gg/en/deployment/netlify) and [Docker](https://create.t3.gg/en/deployment/docker) for more information.

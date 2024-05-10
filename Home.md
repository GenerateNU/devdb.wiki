# Generate Routes
Automating CRUD route generation and deployment of shared development databases.

## Development Timeline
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
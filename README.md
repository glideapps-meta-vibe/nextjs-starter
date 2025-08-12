# Glide App Template

This is the starter template for all Glide applications. When users create a new project, this template is cloned as the foundation.

## Structure

- **apps/main** - The main Next.js application
- **packages/database** - Shared Prisma database schema and client

## Claude Customization

When Claude works on this template, it will:
1. Modify the database schema based on user requirements
2. Create pages and components in the Next.js app
3. Add additional apps to the monorepo as needed
4. Install necessary dependencies

## Development

```bash
# Install dependencies
pnpm install

# Run development server
pnpm dev

# Build for production
pnpm build
```

## Environment Variables

Create a `.env` file with:

```
DATABASE_URL=your_database_url_here
```
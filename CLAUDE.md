# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**mysite** is a personal homepage built with Next.js. This is a Korean-language personal website project.

## Tech Stack

- **Framework**: Next.js (React-based)
- **Language**: TypeScript (recommended) / JavaScript
- **Styling**: TBD (common options: Tailwind CSS, CSS Modules, styled-components)
- **Package Manager**: npm or yarn

## Project Structure (Expected)

```
mysite/
├── app/                    # Next.js App Router (if using App Router)
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Homepage
│   └── [route]/            # Additional routes
├── pages/                  # Next.js Pages Router (if using Pages Router)
│   ├── _app.tsx            # Custom App component
│   ├── _document.tsx       # Custom Document
│   ├── index.tsx           # Homepage
│   └── api/                # API routes
├── components/             # Reusable React components
├── lib/                    # Utility functions and libraries
├── public/                 # Static assets (images, fonts, etc.)
├── styles/                 # Global styles and CSS modules
├── types/                  # TypeScript type definitions
├── next.config.js          # Next.js configuration
├── package.json            # Dependencies and scripts
├── tsconfig.json           # TypeScript configuration
└── .env.local              # Environment variables (not committed)
```

## Development Workflow

### Getting Started

```bash
# Install dependencies
npm install
# or
yarn install

# Run development server
npm run dev
# or
yarn dev

# Build for production
npm run build
# or
yarn build

# Start production server
npm run start
# or
yarn start
```

### Common Scripts

| Script | Description |
|--------|-------------|
| `dev` | Start development server (usually on port 3000) |
| `build` | Create production build |
| `start` | Start production server |
| `lint` | Run ESLint for code quality |
| `test` | Run tests (if configured) |

## Code Conventions

### File Naming
- **Components**: PascalCase (e.g., `Header.tsx`, `BlogPost.tsx`)
- **Pages/Routes**: kebab-case (e.g., `about-me.tsx`, `blog-post.tsx`)
- **Utilities**: camelCase (e.g., `formatDate.ts`, `apiClient.ts`)
- **Styles**: Match component name (e.g., `Header.module.css`)

### Component Structure
- Use functional components with hooks
- Keep components focused and single-purpose
- Extract reusable logic into custom hooks (`hooks/` directory)

### TypeScript Guidelines
- Define explicit types for props and state
- Use interfaces for object shapes
- Place shared types in `types/` directory
- Avoid `any` type; use `unknown` when type is uncertain

### Styling Conventions
- Prefer CSS Modules or Tailwind CSS for scoped styling
- Keep global styles minimal (`styles/globals.css`)
- Use consistent spacing and color variables

## Git Conventions

### Branch Naming
- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates

### Commit Messages
Use clear, descriptive commit messages in the format:
```
type: brief description

- Detailed change 1
- Detailed change 2
```

Types: `feat`, `fix`, `refactor`, `docs`, `style`, `test`, `chore`

## Environment Variables

Environment variables should be stored in `.env.local` (not committed):
```
# Example variables
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_API_URL=https://api.example.com
```

- `NEXT_PUBLIC_` prefix: Exposed to browser
- Without prefix: Server-side only

## Important Files

| File | Purpose |
|------|---------|
| `next.config.js` | Next.js configuration (redirects, rewrites, env) |
| `tsconfig.json` | TypeScript compiler options |
| `.gitignore` | Files excluded from git |
| `package.json` | Dependencies and npm scripts |

## AI Assistant Guidelines

### When Working on This Project

1. **Read before modifying**: Always read existing files before suggesting changes
2. **Follow existing patterns**: Match the coding style already in use
3. **Korean language support**: Content may be in Korean; preserve language consistency
4. **Next.js best practices**: Use App Router patterns (Next.js 13+) unless project uses Pages Router
5. **Type safety**: Prefer TypeScript with proper type definitions

### Common Tasks

- **Adding a new page**: Create file in `app/` (App Router) or `pages/` (Pages Router)
- **Creating components**: Add to `components/` with accompanying styles
- **API routes**: Create in `app/api/` or `pages/api/`
- **Static assets**: Place in `public/` directory

### Security Considerations

- Never commit sensitive data (API keys, secrets)
- Use environment variables for configuration
- Sanitize user inputs
- Follow Next.js security best practices

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

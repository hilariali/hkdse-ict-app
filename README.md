# hkdse-ict-app

This repository is a minimal Next.js starter for a project named `hkdse-ict-app`. The current application renders a single `Hello world!` message at the root route.

## Current functionality

- Serves a root page from `src/app/page.tsx`.
- Uses a root layout with the Geist font and default Next.js metadata.
- Includes a reusable button component and shared class-name utility from the shadcn-style setup, although the current root page does not use the button component.

No HKDSE or ICT-specific workflow, data model, API, authentication, or content is implemented in the current source tree.

## Technology stack

- Next.js `16.2.2` with the App Router
- React `19.2.4` and React DOM `19.2.4`
- TypeScript
- Tailwind CSS 4 through `@tailwindcss/postcss`
- `tw-animate-css`
- shadcn configuration with Base UI React, Class Variance Authority, `clsx`, `tailwind-merge`, and Lucide React
- ESLint with the Next.js Core Web Vitals and TypeScript configurations

## Running locally

The repository contains a `package-lock.json` and defines these npm scripts in `package.json`:

```bash
npm run dev
npm run build
npm run start
npm run lint
```

After the project dependencies are installed, run `npm run dev` and open [http://localhost:3000](http://localhost:3000). Use `npm run build` to create a production build, `npm run start` to start that build, and `npm run lint` to run ESLint.

## Current limitations

- The application only displays `Hello world!`.
- The page title and description are still the default Create Next App values.
- No project-specific features, tests, data sources, backend routes, or deployment configuration are present.
- The npm package name in `package.json` and `package-lock.json` is still `scratch`.
- The repository does not include installed dependencies, so commands require a dependency installation before they can run.

## Security reminder

No environment files, private keys, database files, or log files were found in the repository working tree during review. Keep secrets in environment variables and do not commit them. The existing `.gitignore` excludes environment files, PEM files, common debug logs, `node_modules`, and Next.js build output.

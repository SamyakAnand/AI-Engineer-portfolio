# AI Engineer Portfolio

Samyak Anand's personal portfolio for presenting applied AI engineering, machine learning, and software projects. The site is built with **Next.js, React, TypeScript, and Tailwind CSS**.

The repository includes the portfolio content, public assets, and a cinematic frame-sequence experience.

## Requirements

- Node.js compatible with the version supported by the installed Next.js release
- npm
- The server-side API configuration required by the application

## Run locally

```bash
npm install
cp .env.example .env.local
```

Add the required server-side API values to `.env.local`, then start the development server:

```bash
npm run dev
```

Open the local URL printed by Next.js.

> Keep credentials and private API keys in server-side environment variables. Never commit `.env.local` or expose secret values through variables prefixed for client-side use.

## Quality checks

Run the repository checks before proposing changes:

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

- **Lint** runs ESLint against the application source.
- **Type check** catches TypeScript errors.
- **Unit tests** exercise the project's tested behavior.
- **Production build** checks that the application can be compiled for deployment.

A successful build does not replace browser-based review. Check the experience at desktop and mobile viewport sizes when changing layout, animation, navigation, or frame rendering.

## Repository contents

- Application source for the portfolio website.
- Portfolio project content and supporting public assets.
- Cinematic frame-sequence assets used by the experience.
- Example environment configuration in `.env.example`.

Consult the source and example environment file for the exact configuration required by the current revision.

## Making changes

1. Create a focused branch from `main`.
2. Keep changes scoped to one user-visible improvement or maintenance concern.
3. Run linting, type checking, unit tests, and the production build.
4. For visual changes, include before/after screenshots and verify mobile behavior.
5. Describe any environment, browser, or deployment assumptions in the pull request.

## Scope and limitations

This repository is the portfolio website, not the implementation repository for every project linked from the site. Project capabilities and deployment status should be verified in their respective repositories. Do not infer that a linked demo is production-ready solely because it appears in the portfolio.

The site requires its configured server-side API environment for API-backed features. Local development without those values may leave those features unavailable.

## License

No license is declared in this repository. Contact the repository owner before reusing its source code or assets.

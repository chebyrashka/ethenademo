# Ethena Video Hero Prototype

An Astro + Vue prototype for a new top-of-page Ethena hero component. The page borrows the current goethena.com typography, spacing, colors, logo, and media style, then adds an interactive video hero where the CTA panel overlaps the video before playback.

## Scripts

- `npm install` installs dependencies.
- `npm run dev` starts the local Astro server.
- `npm run build` verifies the production build.
- `npm run preview` previews the built site locally.

## Component

The hero lives at `src/components/HeroVideo.vue`. It is configurable with props for the copy, CTA URL, Vimeo ID, poster image, and default light/dark text panel theme. By default it uses Ethena's current hero Vimeo ID and poster asset. On play, the text panel compresses while the video grows within the same hero stage.

## Deploy Notes

This project is ready for Netlify static hosting. The included `netlify.toml` builds with `npm run build` and publishes `dist`.

## Environment

No environment variables are required. Use `.env.example` as the starting point if deployment-specific keys are added later.

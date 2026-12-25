# Dookie · Interior design portfolio

A gallery for **Dookie’s** interior design projects, from a textile-inspired cultural center in Bangkok to residential spaces and office concepts. The designs, artwork and project imagery are credited to Dookie. This repository contains the website implementation.

[Explore the portfolio](https://interior-design-portfolio-lac.vercel.app/) · [View Tread of Tradition](https://interior-design-portfolio-lac.vercel.app/projects/tourist)

[![Dookie’s Tread of Tradition textile-inspired cultural center](public/projects/tourist/textiles.png)](https://interior-design-portfolio-lac.vercel.app/projects/tourist)

## How the gallery works

- [Projects](src/components/Projects.tsx) groups work by category and links each project to its own Next.js route.
- [Project pages](src/app/projects/) present the design process and images. The shared [lightbox](src/components/ImageLightbox.tsx) supports keyboard navigation.
- The interface uses TypeScript, Tailwind CSS, Next.js Image and Framer Motion.

## Run locally

With Node.js and npm installed, run these commands in the repository root.

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000/). For a production check, run `npm run build` followed by `npm start`.

## Quick check

Choose **View Portfolio**, open a project with multiple images and enlarge one. Press the right and left arrows to move between images. Press Escape and confirm that the same project remains open.

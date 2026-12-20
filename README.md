# Portfolio

A single-page engineering portfolio built with Next.js App Router, TypeScript,
Tailwind CSS, Three.js, React Three Fiber, and Framer Motion. It presents project
case studies, stack information, and contact links. The repository already contains
project content and gallery assets.

## Local development

Use Node.js and the pnpm version pinned in [package.json](package.json).

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:3000](http://localhost:3000). The site does not require an API
key or a separate database for local preview.

```sh
pnpm lint
pnpm build
pnpm start
```

Run the last command after a successful build to preview the production output.
If a clean build cannot download fonts, check network access for the fonts
configured through `next/font`.

## Content and design

| Where | What to edit |
| --- | --- |
| [src/lib/data.ts](src/lib/data.ts) | Profile, project entries, screenshot metadata, skills, and navigation |
| [src/app/layout.tsx](src/app/layout.tsx) | Page metadata and fonts |
| [src/app/globals.css](src/app/globals.css) | Palette, typography tokens, and global styles |
| [public/images/projects](public/images/projects) | Static project screenshots |
| [src/components/three/HeroScene.tsx](src/components/three/HeroScene.tsx) | React Three Fiber hero scene |

See [DESIGN.md](DESIGN.md) for visual rules and [PRODUCT.md](PRODUCT.md) for the
audience and content model. Check project galleries and keyboard navigation on a
narrow viewport after editing content. The 3D hero respects reduced-motion
settings and pauses when outside the viewport.

## Deploy

Deploy as a Next.js application on a compatible host. Run the production build
first, confirm the metadata and contact routes for the intended domain, and open
each gallery to verify its asset paths. Keep the Node.js and pnpm versions
consistent with the development and build environments.

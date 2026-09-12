# Preflight — landing page

A single-page marketing site for [Preflight](https://github.com/Ali0600/preflight), the
keyless dependency pre-flight tool. Built with **Next.js** and **Tailwind CSS**.

This README is also a **beginner walkthrough**. If you have never built a Next.js + Tailwind
site, read it top to bottom and you will see how every piece fits together. Every source file
is heavily commented for the same reason.

---

## Run it

```bash
npm install     # install dependencies (once)
npm run dev     # start the dev server → http://localhost:3000
npm run build   # produce the optimized production build
npm run lint    # check code style
```

`npm run dev` gives you hot reload: save a file and the browser updates at once.

---

## The 5-minute mental model

### 1. Next.js App Router — files *are* the routing

There is no router config. In the **App Router**, the folder structure decides the pages:

- `app/layout.tsx` — the outer shell every page renders inside. It defines `<html>`/`<body>`,
  loads the fonts, and sets the page title and social-preview metadata.
- `app/page.tsx` — the home page (the `/` route). A file called `page.tsx` in a folder
  automatically becomes a page. Ours just lists the sections in order.
- `app/globals.css` — the one stylesheet (see Tailwind below).

Our whole site is one page, so `page.tsx` is really a table of contents.

### 2. Server vs Client components

By default, App Router components are **Server Components**. They run once on the server and
send finished HTML to the browser. That is perfect for static content (fast, light), but they
cannot use browser features like `onClick`.

To make a component interactive, add `"use client"` at the very top of its file. That turns it
into a **Client Component**, which also runs in the browser. We do this in **one** place only:
[`components/CopyButton.tsx`](components/CopyButton.tsx) (the copy-to-clipboard button). Everything
else stays a light Server Component. The lesson: put `"use client"` only on the small
interactive leaves, not the whole tree.

### 3. Tailwind CSS — styling with utility classes

Instead of writing separate CSS, you style elements by stacking small **utility classes** right
in the markup:

```tsx
<div className="rounded-2xl border border-line bg-surface p-6">
```

That reads as: rounded corners, a border in our `line` colour, a `surface` background, and
padding. Each class is one CSS rule. Responsive variants use a screen-size prefix.
`md:grid-cols-3` means "3 columns on medium screens and up" (mobile-first: no prefix means the
smallest screen).

Tailwind **v4** is set up in CSS, not in a JS file. In `app/globals.css`:

- `@import "tailwindcss";` pulls in all the utility classes.
- `@theme { --color-accent: #85b7eb; ... }` defines our design tokens. Every token becomes a
  class: `--color-accent` gives us `text-accent`, `bg-accent`, `border-accent`, and so on.

So our whole colour palette lives in one `@theme` block. The components just use it by name
(`text-fg`, `bg-surface`, `border-line`, `text-accent`).

---

## Folder map

```
app/
  layout.tsx        outer shell: <html>, fonts, page metadata
  page.tsx          the home page — lists the sections in order
  globals.css       Tailwind import + the colour/theme tokens
components/
  ui.tsx            shared building blocks: Container, Section, SectionHeading, CtaLink
  Nav.tsx           sticky top navigation bar
  Hero.tsx          the headline + pitch + buttons + terminal mock
  TerminalMock.tsx  the fake CLI-output window in the hero
  HowItWorks.tsx    the three-step "how it works"
  Explainer.tsx     plain-English "the idea in 60 seconds"
  Surfaces.tsx      CLI / GitHub Action / dashboard cards
  Features.tsx      the 8-card feature grid
  DataSources.tsx   the "where the data comes from" section
  CTA.tsx           the final call-to-action
  Footer.tsx        the footer
  CommandLine.tsx   the copy-able "$ npx ..." pill
  CopyButton.tsx    the only interactive (client) component
  icons.tsx         a hand-rolled GitHub logo (see gotchas)
lib/
  config.ts         all the links + text in one place (edit here)
```

Read `app/page.tsx` first. It names every section in order, and each name is a file above.

---

## How to change things

- **Wording, links, the install command** → [`lib/config.ts`](lib/config.ts). One file, used
  everywhere.
- **Colours / theme** → the `@theme` block in [`app/globals.css`](app/globals.css).
- **A section's content** → its file in `components/`. Most sections keep their content in a
  small data array near the top and render it once. Change the array, and the page changes.
- **Add a new section** → make `components/MySection.tsx`, then drop `<MySection />` into
  `app/page.tsx` where you want it.

---

## Deploy

It is a fully static site, so it deploys anywhere. The easiest host is **Vercel** (the makers of
Next.js): push this folder to a GitHub repo, import it at [vercel.com/new](https://vercel.com/new),
and Vercel builds and hosts it for you. No configuration needed.

---

## Gotchas we hit (so you don't)

- **`lucide-react` removed brand logos.** The `Github` icon no longer exists in the icon library
  (trademark reasons), so the GitHub logo is a small hand-written SVG in
  [`components/icons.tsx`](components/icons.tsx).
- **Flex/grid children can overflow on mobile.** A flex child defaults to `min-width: auto`, which
  refuses to shrink below its content. A long command that would not wrap was pushing the hero
  off the side of the screen. The fix is `min-w-0` on the child, which lets `overflow-x-auto`
  scroll it instead. See the comment in [`components/CommandLine.tsx`](components/CommandLine.tsx).

---

## Tech

Next.js 16 (App Router) · React 19 · Tailwind CSS v4 · TypeScript · lucide-react (icons).

## Experience Gained

- Added a build workflow (`.github/workflows/build.yml`) that lints and builds on every push and PR, plus 1 scheduled run a week (Mondays 07:00 UTC) to catch toolchain drift.
- Made a broken build visible without spam: a failed run opens 1 deduplicated `build-failure` issue, a green run closes it, and the self-healing pipeline ([Ali0600/self-healing-script](https://github.com/Ali0600/self-healing-script)) picks the issue up.
- Pinned the first-party `Ali0600/preflight` action to a 40-character commit SHA in `preflight.yml`, so PRs fail on newly introduced CVEs (published security holes in dependencies).

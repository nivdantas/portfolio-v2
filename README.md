# Portfolio

Personal portfolio site for Nivaldo Dantas: a bilingual (Portuguese and English) Next.js app that shows work experience, the newest public GitHub repositories, and blog posts.

The blog posts come from [portfolio-back](https://github.com/nivdantas/portfolio-back), a separate Bun + Elysia API.

<p align="center">
  <img src="./public/Phos.gif" alt="Phos" width="320">
</p>

## Features

- Portuguese (default) and English, with an EN | PT switch that stays on the current page.
- Light and dark themes that follow the operating system setting.
- A Projects section with up to six of the newest public GitHub repositories, read from the GitHub GraphQL API.
- A blog whose posts are written in both languages and stored as Markdown.
- `/` and `/portfolio` are prerendered at build time for both languages. Post pages render on request.
- A site-wide title and description, plus a title, description and Open Graph image for each post.
- Responsive layout built with Tailwind CSS breakpoints.

## Tech stack

- Next.js 16 (App Router, Turbopack) and React 19
- TypeScript 5
- Tailwind CSS 4
- next-intl 4 for translations and locale routing
- next-themes for the light and dark themes
- react-markdown for post content
- Vercel Analytics
- Bun as the package manager and script runner

## How it works

### Pages

| Path | What it shows |
| --- | --- |
| `/` | A landing page that redirects to `/portfolio` (meta refresh, with a link as a fallback). |
| `/portfolio` | The main page: intro and contact links, experience and education, Projects, and Blog. |
| `/blog/[slug]` | One blog post. |

The page text, including experience and education, lives in `messages/en.json` and `messages/pt.json`.

### Languages

The app uses next-intl with two locales, `pt` (default) and `en`. The locale is not part of the URL (`localePrefix: "never"`).

The next-intl middleware in `src/proxy.ts` (Next.js 16's name for `middleware.ts`) picks the locale from the `NEXT_LOCALE` cookie, then from the browser's `Accept-Language` header, and falls back to `pt`. It then rewrites the request to the matching `src/app/[locale]` route. The EN | PT button sets the cookie and re-renders the current page in the other language.

### Theme

`next-themes` sets a `data-theme` attribute on `<html>` from the operating system's color scheme (`defaultTheme="system"`). `globals.css` maps Tailwind's `dark:` variant to `[data-theme=dark]`. There is no manual toggle.

### Blog data from portfolio-back

[portfolio-back](https://github.com/nivdantas/portfolio-back) stores each post with an English and a Portuguese title and body.

- The Blog section on `/portfolio` loads in the browser from this app's `/api/posts` route. That route fetches `$BLOG_API_URL/posts` on the server. The section shows the newest post and up to three more.
- `/blog/[slug]` fetches `$BLOG_API_URL/posts/<slug>` on the server and shows the post in the current language. The body is Markdown, rendered with react-markdown. `generateMetadata` sets the page title, description and Open Graph image from the same post.

### GitHub repositories (`/api/repos`)

`src/app/api/repos/route.ts` sends one GraphQL query to `https://api.github.com/graphql` with the `MY_TOKEN` token. It asks for the account's public repositories, newest first, with name, description, URL, primary language, topics and Open Graph image.

The Projects section loads this route in the browser and shows up to six repositories, skipping the `nivdantas` profile repository. Each card links to the repository on GitHub.

Both API routes keep the token and the API URL on the server. Server-side fetches use `revalidate: 3600`, so responses are reused for up to an hour.

## Run locally

You need Bun and Node.js 20.9 or newer (Next.js runs on Node).

```sh
bun install
cp .env.example .env.local   # then fill in the values
bun run dev
```

Open http://localhost:3000. It redirects to `/portfolio`.

| Command | What it does |
| --- | --- |
| `bun run dev` | Starts the dev server (`next dev --turbopack`). |
| `bun run build` | Builds for production (`next build`). |
| `bun run start` | Serves the production build (`next start`). |

To lint, run `bunx eslint src`. The `lint` script still calls `next lint`, which Next.js 16 removed, so `bun run lint` fails.

### Environment variables

| Name | Read by | Value |
| --- | --- | --- |
| `BLOG_API_URL` | `src/app/api/posts/route.ts`, `src/app/[locale]/blog/[slug]/page.tsx` | Base URL of a running portfolio-back API, without a trailing slash. |
| `MY_TOKEN` | `src/app/api/repos/route.ts` | A GitHub personal access token. The query reads public repositories only. |

`bun run build` does not need these variables. It does download the Archivo and Poppins fonts from Google Fonts, so it needs network access. Without the variables, the app still starts, but the Projects and Blog sections show an error message.

portfolio-back also listens on port 3000. To run both on one machine, start this app on another port:

```sh
PORT=3001 bun run dev
```

## Project structure

```text
.
├── messages/                 UI text: en.json, pt.json
├── public/                   images and icons
├── next.config.ts            next-intl plugin and path rewrites
└── src/
    ├── proxy.ts              next-intl middleware: picks the locale, rewrites to [locale]
    └── app/
        ├── [locale]/
        │   ├── layout.tsx    fonts, theme, data providers, metadata, locale params
        │   ├── page.tsx      "/" landing page, redirects to /portfolio
        │   ├── portfolio/    main page
        │   └── blog/[slug]/  post page
        ├── api/
        │   ├── posts/        post list from portfolio-back
        │   └── repos/        GitHub GraphQL query for public repositories
        ├── components/       layout, portfolio sections, UI pieces
        ├── context/          BlogContext and RepoContext load data in the browser
        └── i18n/             next-intl routing, request config, navigation helpers
```

## Em português

Site de portfólio pessoal, bilíngue (português e inglês), feito com Next.js 16, React 19, TypeScript e Tailwind CSS 4. A página principal mostra experiência, formação, os repositórios públicos mais recentes do GitHub (rota `/api/repos`, que usa a API GraphQL do GitHub) e os posts do blog, que vêm da API [portfolio-back](https://github.com/nivdantas/portfolio-back) (Bun + Elysia). O idioma não aparece na URL: vem do cookie `NEXT_LOCALE` ou do idioma do navegador, com português como padrão. O tema claro ou escuro segue o sistema operacional.

Para rodar localmente, você precisa de Bun e Node.js 20.9 ou mais recente:

```sh
bun install
cp .env.example .env.local   # preencha BLOG_API_URL e MY_TOKEN
bun run dev
```

## License

MIT. See [LICENSE](LICENSE).

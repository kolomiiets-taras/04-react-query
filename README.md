# 04-react-query — Movie Search with TanStack Query & pagination

Movie search application built with Vite + React + TypeScript. Refactor of the
previous movie-search project to use TanStack Query for data fetching and
`react-paginate` for pagination.

## Features

- Search movies through the TMDB API.
- Data fetching, loading and error states handled by `@tanstack/react-query`
  (`useQuery` with `placeholderData: keepPreviousData`).
- Paginated results via `react-paginate` (shown only when there is more than one
  page); the `page` parameter is sent to the API.
- Movie details in a modal (portal), toast notifications for empty queries and
  empty results.

## Tech stack

TypeScript, Vite, React, CSS Modules, `@tanstack/react-query`, `react-paginate`,
`axios`, `react-hot-toast`, `modern-normalize`.

## Setup

```bash
npm install
```

Create a `.env` file in the project root with your TMDB API read access token:

```
VITE_TMDB_TOKEN=your_tmdb_read_access_token
```

```bash
npm run dev      # start the dev server
npm run build    # type-check and build for production
npm run preview  # preview the production build
```

On Vercel the `VITE_TMDB_TOKEN` value is set in Settings → Environment Variables.

# BOP ops console

The browser UI for BOP's HTTP API. See
[docs/05-operations.md](../docs/05-operations.md#http-api-and-web-ui) for
how it's served in production.

This directory is the source. `vite.config.ts` writes the build to
`../internal/webui/dist`, which `internal/webui` embeds with
`//go:embed`. That way `bop controller` serves the UI itself, with no
separate deployment or Node.js runtime.

Stack: React, TypeScript, Vite, react-router, and plain CSS Modules. I
skipped Tailwind and component libraries to keep full control over the
look. The UI only talks to BOP's own `/v1/*` API on the same origin.

## Design

Dark theme, built around dense tables instead of card grids. IBM Plex
Sans/Mono for the interface and data, Fraunces for headings.

The job detail page shows a "seal" ring (`src/components/Seal.tsx`). How
much of it fills in depends on which verification events have fired for
that job: `ArtifactCreated`, `RepositoryVerificationCompleted` and
`RestoreVerificationCompleted`. It's driven by real data, not just
decoration.

Fonts are self-hosted with `@fontsource` (latin subset only), so the UI
works on an air-gapped network without a CDN.

## Developing

```bash
npm install
npm run dev
```

The dev server proxies `/v1` to `http://127.0.0.1:9091` (see
`vite.config.ts`), so run a real `bop controller` with
`api.enabled: true` next to it. There's no mock API. You log in by pasting
a bearer token, which is kept in `sessionStorage` for that tab only (see
`src/state/auth.tsx` and `src/api/client.ts`).

## Building

```bash
npm run build
```

This writes to `../internal/webui/dist`. From the repo root,
`make build-web` does the same (`npm ci && npm run build`), and
`make build` runs it before compiling the Go binary.

**Commit the output** after changing anything under `web/`. The built
files are checked in so `go build` and `go install` work without Node.js.
CI rebuilds the frontend and fails if the committed `dist` doesn't match.

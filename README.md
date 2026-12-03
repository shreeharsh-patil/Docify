# Docify

A browser-based PDF workspace for editing, organizing, compressing and inspecting documents. Most document operations use JavaScript or WebAssembly in the browser. Optional AI and iLovePDF actions use separate server routes and external providers.

## Run locally

Install a Node.js version supported by the project's Next.js release. From the repository root:

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Core PDF tools do not require a database, a separate Python worker or a vector search service.

## How it is organized

- [PDF workspace](components/PdfWorkspace.tsx): file selection, tool controls and previews.
- [PDF libraries](lib/): document operations, compression, font subsetting and security helpers.
- [Provider routes](app/api/): optional AI and iLovePDF integrations. Review each route's configuration before enabling it, keep secrets server-side, and use non-sensitive samples when testing external processing.
- [Public assets](public/): local assets, including lazy-loaded WebAssembly binaries where used.

Run `npm run lint` to check the code and `npm run build` for a production build. The root also contains focused PDF verification scripts; inspect their fixture requirements before running them.

# Astro portfolio — standalone

A portfolio starter for designers and developers. It includes a homepage with a project grid, separate Markdown case studies, an About section, and a direct email link. The published site needs no server, database, or Azure services other than the host.

[View the hosted demo](https://starter-portfolio-standalone-969c9238.app.westus2.builderapps.dev).

## Run locally

Clone your fork (or this repository) and run these commands from the repository root with Node.js 24 and npm:

```sh
npm ci
npm run dev
```

Open the URL printed by Astro. To check the project, run `npm run lint`, `npm run build`, then `npm test`. The tests read the built pages in `dist/`; run `npx astro preview` to browse that build locally.

## Make it yours

1. Edit `src/profile.json` to set your name, bio, availability, and email. Replace `public/mark.svg` with your own favicon.
2. Replace the illustrative case studies in `src/content/projects/` with your own Markdown. The file name becomes the project URL. Set `order` to control the grid and pick an `artwork` key defined in `src/components/Artwork.astro` (or replace the supplied illustrations there).
3. Set your colors and fonts in `src/styles/site.css`. Check the homepage and case studies at phone and desktop widths before publishing.

## Deploy

1. Use an Azure development/test subscription with permission to create Builder apps in [West US 2](https://builder.appservice.azure.com/docs/resources/regions/). Commit and push your changes to your fork, keeping `builder.yaml` and `package-lock.json` at its root.
2. Follow the [Builder Portal quickstart](https://builder.appservice.azure.com/docs/quickstarts/portal/) to create and deploy an app from your fork and branch. Grant the Builder GitHub App access to your fork when prompted. Builder runs the build and publishes `dist/`.
3. When **Versions** shows that deployment succeeded, open **Browse** from the app's Overview. Open a case study and check that the contact link uses your email address.

No managed identity, connection, or environment variables are required. You can also deploy `dist/` to another static host. Project links use explicit `.html` paths so they work on static hosts that don't resolve nested directory indexes.

For local source, follow the [Builder CLI ZIP walkthrough](https://builder.appservice.azure.com/docs/guides/deploy-zip-source/). Put `builder.yaml` at the ZIP root and exclude `.env*`, `node_modules/`, `.astro/`, and `dist/`. In `builder app deploy`, pass both `--source-archive` for the ZIP and `--manifest` for the separate `builder.yaml`, which must match the archived file byte for byte. ZIP-only requests aren't ready in the shared preview.

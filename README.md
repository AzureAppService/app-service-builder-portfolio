# Astro portfolio — standalone

A portfolio starter for designers and developers. It includes a homepage with a project grid, separate Markdown case studies, an About section, and a direct email link. The published site needs no server, database, or Azure services other than the host.

[View the hosted demo](https://starter-portfolio-standalone-969c9238.app.westus2.builderapps.dev).

## Run locally

With Node.js 24 and npm:

```sh
npm ci
npm run dev
```

To check the project, run `npm run lint`, `npm run build`, then `npm test`. The tests read the built pages in `dist/`.

## Make it yours

1. Edit `src/profile.json` to set your name, bio, availability, and email. Replace `public/mark.svg` with your own favicon.
2. Replace the illustrative case studies in `src/content/projects/` with your own Markdown. The file name becomes the project URL. Set `order` to control the grid and pick an `artwork` key defined in `src/components/Artwork.astro` (or replace the supplied illustrations there).
3. Set your colors and fonts in `src/styles/site.css`. Check the homepage and case studies at phone and desktop widths before publishing.

## Deploy

Create your own repository with these files or make a ZIP of the source. Keep `builder.yaml` and the lockfile at the root; exclude `.env*`, `node_modules/`, `.astro/`, and `dist/`. Deploy using [App Service Builder](https://builder.appservice.azure.com/docs/) and choose your repository or [upload the ZIP](https://builder.appservice.azure.com/docs/guides/deploy-zip-source/). Builder compiles Astro and publishes `dist/`. You can also deploy `dist/` to another static host.

Project links use explicit `.html` paths so they work on static hosts that don't resolve nested directory indexes.

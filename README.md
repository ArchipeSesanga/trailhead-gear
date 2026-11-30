# Trailhead Gear

A Shopify theme for the Trailhead Gear storefront, built on the
[Skeleton Theme](https://github.com/Shopify/skeleton-theme). Pages are composed
directly in Liquid from blocks, snippets, and inline markup. There are no
sections and no JSON templates.

## Prerequisites

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (LTS), required by Shopify CLI
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli)
  (`npm install -g @shopify/cli`)
- Access to the Shopify store you want to preview against (a development store
  or the live store, as a staff or collaborator account)

## Run the theme locally

1. Clone the repository and move into it:

   ```bash
   git clone https://github.com/ArchipeSesanga/trailhead-gear.git
   cd trailhead-gear
   ```

2. Start the local development server, replacing the store domain with yours:

   ```bash
   shopify theme dev --store your-store.myshopify.com
   ```

   The first run opens a browser window so you can log in to Shopify. After
   that, the CLI uploads a temporary development theme and prints a local
   preview URL (usually `http://127.0.0.1:9292`). Edits to files in this
   repository reload the preview automatically.

3. Stop the server with `Ctrl+C`. The temporary development theme is removed
   from the store when the session ends.

### If the storefront asks for a password

If the store has password protection turned on, the preview shows a password
page. Get the password from the store owner or from the Shopify admin under
**Online Store → Preferences → Restrict access**. It is intentionally not
stored in this repository, so never commit it to any file here.

## Useful commands

| Command | What it does |
| --- | --- |
| `shopify theme dev --store <store>` | Live preview with hot reload |
| `shopify theme check` | Lint the theme (Theme Check) |
| `shopify theme push --unpublished` | Upload this code as a new unpublished theme |
| `shopify theme pull` | Download theme changes made in the theme editor |
| `shopify theme list` | List the themes on the store |

## Project layout

```
assets/      CSS, JavaScript, and other static files
blocks/      Reusable UI blocks (container, header, footer, ...)
config/      Global theme settings
layout/      Document shells (theme.liquid, password.liquid)
locales/     Translation files
snippets/    Internal Liquid utilities
templates/   One Liquid file per page type, each composing blocks
```

## Notes for contributors

- Keep to this theme's conventions: no `sections/` folder, no JSON templates,
  and no `{% stylesheet %}` or `{% javascript %}` tags. Put CSS and JavaScript
  in `assets/`. [`AGENTS.md`](./AGENTS.md) lists the full rules.
- Every user-facing string goes through a translation key (`{{ 'key' | t }}`).
- `shopify theme check` must pass with no errors before you open a pull
  request.
- The `{% partial %}` tag only renders on stores where the agentic editor
  feature is enabled. On other stores it raises `Unknown tag 'partial'`. This
  affects the `liquid-tips` demo block.

## License

Released under the [MIT License](./LICENSE.md).

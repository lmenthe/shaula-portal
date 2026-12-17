# Shaula Systems portal

The splash page at **https://shaula.systems**, with links to the three Shaula services:

- Datanet: https://datanet.shaula.systems
- Comms: https://comms.shaula.systems
- System Map: https://map.shaula.systems

It is one self-contained static page, `public/index.html`, in the apps' shared look (colours, fonts, logo and buttons copied by value from Comms and Datanet).

## How it is published

The site is a Cloudflare Worker named `shaula-portal`, connected to this GitHub repository. **Every push to `main` publishes the page by itself**, usually about a minute later. Nothing needs doing in the Cloudflare dashboard.

1. Edit `public/index.html`.
2. Commit and push.
3. Watch it go live on the Worker's **Deployments** tab in Cloudflare, which can also roll back to an earlier version.

Files:

| File | What it is |
|---|---|
| `public/index.html` | The page. Everything in `public/` is published, so put nothing private there. |
| `wrangler.jsonc` | Cloudflare's settings: the Worker's name (it must match the name in the dashboard), serve the files in `public/`, and no `*.workers.dev` test address. There is no code. |
| `README.md`, `.gitignore` | Not published. |

`index-old.html` (the first draft) sits beside this README on disk but is left out of the repository by `.gitignore`, so it is never published.

To check the settings before a push (uploads nothing): `npx wrangler deploy --dry-run`

## Easter egg: the coordinates in the top bar

The top bar's right side reads:

```
SOL-ECL · VII :: -052.27E · -551.97S · -136.08N
```

These are the real position of the star **Shaula A** (λ Scorpii), as Cartesian coordinates centred on the Sun, in **light-years**:

- **SOL-ECL**: the frame is the solar ecliptic, measured from the Sun.
- **E**: the axis towards the vernal equinox.
- **S**: the axis towards the summer solstice.
- **N**: ecliptic north.
- **VII**: orthant 7, the one where all three coordinates are negative (−, −, −).

The coordinates are hidden on screens narrower than 680px, where they would not fit beside the logo.

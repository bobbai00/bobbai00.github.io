# bobbai.me

One HTML page, one CSS file, no build step. Hosted free on GitHub Pages.

| File | What it is |
|---|---|
| `index.html` | All the content. To add an entry, copy an `<li>` block. |
| `style.css` | All the styling, light and dark. Colors are at the top. After changing it, raise the number in `style.css?v=2` in `index.html`; otherwise recent visitors see the old styles for up to 10 minutes. |
| `resume.pdf` | Linked from the page. Replace the file to update it. |
| `videos/` | The BobFlow demo compressed for the web, plus its poster frame. The original `bobflow.MP4` stays local (it's in `.gitignore`). |
| `images/` | Your photo (`photo.jpg`, also used for link previews), the previous photo (`photo-beach.jpg`, not shown), your personal email drawn as a picture (`email.svg`), and screenshots such as `texera.webp`. This repo is public, so never type that email address in any file or commit message. |
| `favicon.svg` | Browser tab icon. |
| `CNAME` | Tells GitHub Pages to serve the site at bobbai.me. |

## Edit and preview

Open `index.html` in a browser. Edit, save, refresh.

Compress a new video before adding it (keeps text sharp at a fraction of the size):

    ffmpeg -i input.mov -c:v libx264 -crf 27 -preset slow -pix_fmt yuv420p -c:a aac -movflags +faststart videos/name.mp4

## Publish

Push to `main`. GitHub Pages updates https://bobbai.me in about a minute.

One-time setup:

1. On GitHub, open the repo's Settings → Pages. Set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
2. In GoDaddy's DNS settings for bobbai.me:
   - Delete the old `A @ 143.198.53.40` record.
   - Add four `A @` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - Point `CNAME www` to `bobbai00.github.io`.
3. When the DNS check passes in Settings → Pages, tick "Enforce HTTPS".

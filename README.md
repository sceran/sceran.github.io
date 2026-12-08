# sceran.github.io

Domain root for GitHub Pages. Good Puppy Points now lives at <https://goodpuppypoints.com/> (Cloudflare Pages); this repo keeps the old address working:

- `index.html` redirects `sceran.github.io/` to the new domain.
- `good-puppy-points/` holds redirect pages for the old site's addresses (home, privacy, terms, invites), keeping the query string so invite codes survive. `404.html` catches any other old `/good-puppy-points/…` path.
- `.well-known/apple-app-site-association` lets invite links the app has already sent (`sceran.github.io/good-puppy-points/join/…`) open the app. Keep it as long as app versions that create those links are in use.
- `robots.txt` and `llms.txt` point crawlers and AI assistants to the new domain.

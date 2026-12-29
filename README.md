# Jacobs' Organic Farm

Static showcase site for Jacobs' Organic Farm in Sriramapuram, Dindigul, Tamil Nadu. Tagline: Nurturing Nature, Harvesting Health.

The site is plain HTML, CSS, and a small script. There is no build step. `index.html` lives in the repository root, next to `styles.css`, `script.js`, and `images/`.

Photo credits, licenses, and source links are in [`images/CREDITS.md`](images/CREDITS.md). The gallery photographs are Tamil Nadu or crop photographs, not photos taken on this farm. No public farm phone or email is listed here.

## Local preview

Serve the repository root so `index.html`, `styles.css`, `script.js`, and `images/` resolve together.

```bash
python3 -m http.server 8080
```

Then open [http://127.0.0.1:8080/](http://127.0.0.1:8080/).

Opening `index.html` as a `file://` URL can break the map embed and some relative asset paths. Use a local HTTP server.

## Deploy on Cloudflare Pages

Cloudflare Pages is the free host for this static site. Static asset requests on Pages are free.

This environment cannot log into the user's Cloudflare account, so the dashboard connect step has to be done by the account owner. The site itself is ready to import.

1. Create a free Cloudflare account.
2. Open **Workers & Pages**, continue to Pages, and import `VjSinghR/jofodcwebsite`.
3. Set the production branch to `main`.
4. Set the framework preset to **None**.
5. Leave the build command empty.
6. Set the output directory to `/`, or to the folder that contains `index.html`.
7. Save and Deploy. Cloudflare gives a `*.pages.dev` URL.

Attaching a custom domain such as `jofodc.com` is a later dashboard step in Pages. Replacing DNS for `jofodc.com` is out of scope until that step is requested.

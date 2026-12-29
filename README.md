# Jacobs Organic Farm

A simple showcase website for Jacobs Organic Farm in Sriramapuram, Dindigul, Tamil Nadu.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://127.0.0.1:8000

## Host for free on Cloudflare Pages

1. Create a free Cloudflare account at https://dash.cloudflare.com
2. Open **Workers & Pages**
3. Choose **Create application**, then continue to **Pages**
4. Import the GitHub repository `VjSinghR/jofodcwebsite`
5. Use these build settings:
   - Production branch: `main`
   - Framework preset: None
   - Build command: leave empty
   - Build output directory: `/`
6. Select **Save and Deploy**

Cloudflare will publish the site on a `*.pages.dev` address. A custom domain such as `jofodc.com` can be added later in the Pages project.

Vercel can host the same files, but Vercel’s free Hobby plan is limited to personal or non-commercial use. Cloudflare Pages is the free host chosen for this farm site.

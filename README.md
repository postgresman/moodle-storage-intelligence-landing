# Moodle Storage Intelligence — landing page

Static, responsive landing page for early demand validation. No backend, analytics, cookies, or payment flow.

## Preview locally

Open `index.html` in a browser, or run a local static server from this directory:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy to Cloudflare Pages

1. Create a GitHub repository and push the contents of this folder to its root.
2. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Select the repository and use:
   - Framework preset: **None**
   - Build command: leave empty
   - Build output directory: `/` (repository root)
4. Deploy. No environment variables are required.

Alternatively, use Cloudflare Pages Direct Upload and upload this folder's contents.

## Important

- The page clearly labels the project as a concept under validation; no software is currently available.
- The pricing figures ($199/year and $499/year) are research hypotheses, not an offer or checkout.
- Survey CTA points to https://tally.so/r/o9BkPx.
- The dashboard graphic is an illustrative mockup, not actual product output.
- Moodle is a trademark of its respective owner; this concept is not affiliated with or endorsed by Moodle.

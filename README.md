# DOUBLE X — Official Music Label Website

A responsive, static website for DOUBLE X, founded by Naseem Subhani and Asad Saleem. Built with HTML, CSS and vanilla JavaScript. No paid hosting or build tools required.

## Files
- `index.html` — website content and SEO metadata
- `styles.css` — responsive styling and animations/interactions
- `script.js` — mobile navigation and current year
- `assets/` — favicon and social preview artwork
- `robots.txt` and `sitemap.xml` — search engine discovery files

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account at https://github.com/
2. Click **New repository**.
3. Name the repository exactly `YOUR-GITHUB-USERNAME.github.io` (replace this with your actual GitHub username). This creates the cleanest free address.
4. Set visibility to **Public** and create the repository.
5. Click **Add file → Upload files**.
6. Upload everything inside this folder (upload the files and `assets` folder, not the outer ZIP).
7. Click **Commit changes**.
8. Open **Settings → Pages**.
9. Under **Build and deployment**, choose **Deploy from a branch**.
10. Select branch **main**, folder **/(root)**, then **Save**.
11. Wait for the deployment to finish. Your website address will be:
   `https://doublex.github.io/`

If you prefer a project repository instead, name it `double-x-official`; its address will be `https://YOUR-USERNAME.github.io/double-x-official/`. Update the URL in `sitemap.xml` and the sitemap line in `robots.txt` to match.

## Before launch: personalize the content
- Replace the NS and AS portrait placeholders with approved artist photographs.
- Add official artist biographies.
- Add each released song's title, cover artwork, release date and verified Spotify/Apple Music/YouTube links.
- Add official Instagram, TikTok, Facebook and business contact links.
- Update the website URL in `sitemap.xml` to your actual GitHub Pages URL.
- Update the Open Graph image URL in `index.html` after you publish if you use a different social preview image.

## Add artist photographs
Put your images in `assets/`, for example:
- `naseem-subhani.jpg`
- `asad-saleem.jpg`

Then in `styles.css`, add:
`.portrait-one { background: linear-gradient(#0004,#0008), url('assets/naseem-subhani.jpg') center 35%/cover; }`
`.portrait-two { background: linear-gradient(#0004,#0008), url('assets/asad-saleem.jpg') center 35%/cover; }`
Remove or override the existing portrait background declarations.

## Google Search
1. After the site is live, open https://search.google.com/search-console/
2. Add a **URL-prefix** property using the exact live website URL, including `https://`.
3. Complete one of the verification methods offered by Search Console. For a GitHub Pages site, an HTML file or HTML tag verification method may be available; follow the exact instructions shown by Google.
4. Submit your sitemap URL: `https://YOUR-USERNAME.github.io/sitemap.xml`
5. Use URL Inspection to request indexing for the homepage.

Google indexing is free but not instant and is not guaranteed. A site can be live before it appears in search results.

## Important
The contact section currently links to the official YouTube channel because no public booking email or social handles were supplied. There is no fake contact form or invented contact information.

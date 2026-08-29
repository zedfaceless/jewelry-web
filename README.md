# LUMIÈRE — Fine Jewellery

A luxury jewellery storefront concept built around restrained product
presentation, a collections browse and a bespoke-commission path.

**Live:** https://jewelry-design.vercel.app

## Stack

Hand-written HTML and CSS with vanilla JavaScript for the cart counter and
navigation. No build step, no dependencies:

```bash
python3 -m http.server 8000
```

## Structure

```
index.html                 the entire site
images/diamond-rings.jpg   self-hosted product photography
images/featured.jpg
favicon.svg
```

## Notes on imagery

Most photography is hotlinked from Unsplash. Two images 404'd after the
upstream photos were removed; their replacements are committed under
`images/` rather than hotlinked, so they cannot break again.

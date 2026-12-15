# Applied College Club Website (Multaqa) — Static Web & CDN Deployment

Static website for the Applied College Student Club (**ملتقى**), designed with an editorial layout to showcase club events, chess tournament updates, student achievements, and projects, delivered globally via **Cloudflare Pages** and **Cloudflare CDN**.

## 1. Overview & Purpose
Small student clubs and static sites often lack a fast, reliable, and custom-branded web presence. This project builds a clean multi-page static website with custom error handling (`404.html`), HTTPS delivery, and performance benchmarking before and after image optimization.

## 2. Architecture & Deployment Flow
The site is hosted from a GitHub repository and deployed continuously to Cloudflare Pages with edge caching:

- **Source Control:** GitHub repository containing static HTML, CSS, image assets, and documentation.
- **Hosting & CDN:** Cloudflare Pages serves static files over HTTPS through Cloudflare's edge network and caching layer.
- **Custom Error Handling:** `404.html` handles missing routes while keeping club branding and navigation back to the home page.

```text
Visitor (Browser) ---> Cloudflare CDN / Cache (HTTPS) ---> Cloudflare Pages ---> GitHub Repository
```

## 3. Project Structure
| File / Folder | Description |
|---|---|
| `index.html` | Landing page highlighting club identity, featured sections, and quick links |
| `news.html` | Club news, activities, and chess tournament coverage |
| `projects.html` | Student projects and achievements |
| `about.html` | Overview of the club, mission, and vision |
| `contact.html` | Contact and membership information |
| `404.html` | Custom not-found page with a link back to `index.html` |
| `css/style.css` | Shared stylesheet for layout, typography, colors, and responsiveness |
| `images/` | Visual assets used across pages and cards |

## 4. Deployment Steps (GitHub & Cloudflare Pages)
1. Create a repository on GitHub and upload the project files (`index.html`, supporting HTML pages, `404.html`, `css/`, and `images/`) to the repository root.
2. Open Cloudflare and create a new **Pages** project connected to the GitHub repository.
3. Configure build settings for a static site (`Framework preset: None`, empty `Build command`, root output).
4. Deploy the project and verify the live `*.pages.dev` URL over `HTTPS`.

## 5. Performance Testing & Image Optimization
Performance was evaluated using **Lighthouse** (and/or PageSpeed Insights on the live URL) before and after compressing images in `images/`:

| Metric | Before Image Compression | After Image Compression | Notes |
|---|---|---|---|
| **Performance** | - | - | - |
| **Accessibility** | - | - | - |
| **Best Practices** | - | - | - |
| **SEO** | - | - | - |
| **LCP** | - | - | Largest Contentful Paint |
| **FCP** | - | - | First Contentful Paint |

> **Live URL:** `https://<your-project>.pages.dev`

## 6. Verification Checklist
| # | Check | Expected Result | Status |
|---|---|---|---|
| T1 | Local & live page navigation | All pages (`index.html`, `news.html`, `projects.html`, `about.html`, `contact.html`) load cleanly | Pending |
| T2 | Image rendering | All images in `images/` display properly without broken paths | Pending |
| T3 | Custom 404 route | Requesting a non-existent path displays `404.html` and returns to home | Pending |
| T4 | HTTPS & CDN delivery | Site loads over `https://` via Cloudflare Pages | Pending |
| T5 | Lighthouse comparison | Before/after metrics recorded after image compression | Pending |

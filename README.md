# Kama Travels

Marketing website for Kama Travels, an India-based travel agency. It is a single-page React app with tour packages, destinations, services, a booking enquiry form, contact details and legal pages.

Live site: https://kamatravels.in

## Tech stack

| | |
|---|---|
| Framework | React 18 |
| Build tool | Vite 8 |
| Routing | React Router 6 (`BrowserRouter`) |
| Styling | styled-components 6, with shared theme tokens in `src/styles/GlobalStyles.js` |
| Animation | GSAP 3 with ScrollTrigger |

There is no backend, database or CMS. All content is stored in the source files.

## Getting started

Requires **Node.js 20.19+ or 22.12+**.

```bash
npm install
npm run dev       # dev server at http://localhost:3000
npm run build     # production build into dist/
npm run preview   # serve the production build locally
```

## Pages

| Route | File |
|---|---|
| `/` | `src/pages/HomePage.jsx` (built from the files in `src/sections/`) |
| `/packages` | `src/pages/PackagesPage.jsx` |
| `/packages/:slug` | `src/pages/PackageDetailPage.jsx` |
| `/destinations` | `src/pages/DestinationsPage.jsx` |
| `/services` | `src/pages/ServicesPage.jsx` |
| `/locations` | `src/pages/LocationsPage.jsx` |
| `/booking` | `src/pages/BookingPage.jsx` |
| `/contact` | `src/pages/ContactPage.jsx` |
| `/faq` | `src/pages/FAQPage.jsx` |
| `/privacy-policy` | `src/pages/PrivacyPolicyPage.jsx` |
| `/terms-conditions` | `src/pages/TermsConditionsPage.jsx` |
| `/cancellation-policy` | `src/pages/CancellationPolicyPage.jsx` |

All routes are declared in `src/App.jsx`.

## Project structure

```
public/
  assets/images/     hero background images for the inner pages
  assets/logo/       site logo
  assets/videos/     home page hero video
  404.html           GitHub Pages SPA redirect (see Deployment)
  CNAME              custom domain for GitHub Pages
src/
  App.jsx            router, global styles, first-load splash screen
  main.jsx           entry point
  components/        Header, Footer, shared HeroSection, page transition wrapper
  sections/          home page sections: Hero, Services, Destinations, Testimonials, Contact
  pages/             one component per route
  data/packages.js   tour package data for the list and detail pages
  hooks/             useHeroReveal: fades in hero text after the splash screen
  styles/            theme tokens (colours, fonts, breakpoints) and the Container component
```

### How the app works

- On first load, `App.jsx` shows a 2-second branded splash screen. `AppReadyContext` then switches to `true`, and `useHeroReveal` fades in the hero heading on the pages that use it.
- Each route is wrapped in `AdvancedPageTransition` for the transition between pages.
- Most components define their styles with styled-components in the same file and read colours and breakpoints from `theme`.
- Files in `public/` are referenced with `import.meta.env.BASE_URL`, so the site still works if it is deployed under a sub-path.

## Editing content

| Content | Where |
|---|---|
| Tour packages (price, itinerary, inclusions) | `src/data/packages.js`. Each entry's `slug` becomes its `/packages/:slug` URL. |
| Destinations | `destinations` array in `src/pages/DestinationsPage.jsx` and a shorter list in `src/sections/Destinations.jsx` |
| Services | `services` array in `src/pages/ServicesPage.jsx` and in `src/sections/Services.jsx` |
| Testimonials | `testimonialData` in `src/sections/Testimonials.jsx` |
| Cities served | `src/pages/LocationsPage.jsx` |
| Colours, fonts, breakpoints | `theme` in `src/styles/GlobalStyles.js` |

The phone number and email address are typed directly into several files: `src/sections/Contact.jsx`, `src/pages/ContactPage.jsx`, `src/pages/BookingPage.jsx`, `src/pages/PrivacyPolicyPage.jsx` and `src/pages/CancellationPolicyPage.jsx`. When they change, update all of these files.

## Deployment

The site is currently hosted on **GitHub Pages**. `.github/workflows/deploy.yml` builds and deploys it every time someone pushes to `master`.

Three files exist only for GitHub Pages:

- `public/CNAME` sets the custom domain.
- `public/404.html` and the inline script in `index.html` work together. Without them, refreshing or deep-linking a URL like `/packages/goa-beach-paradise` would give a 404 on GitHub Pages.

**To host somewhere else:** run `npm run build`, upload `dist/`, and set the host to serve `index.html` for every route (SPA fallback). After that, the three files above and the workflow can be deleted.

## Known gaps before production use

- **Forms don't send anything.** The booking form and both contact forms only show a success message and then clear themselves. To receive enquiries, connect them to a form service or backend.
- **Some images are hotlinked.** Destination, package and service images load from Unsplash URLs, and the footer's background images and animated GIFs load from a third-party Blogger address. Either can disappear without notice, so download them into `public/assets/`.
- **Placeholders are still in the code:**
  - The FAQ page shows the phone number `+91-XXXX-XXXX-XX`.
  - The header's social links go to the generic home pages of Instagram, Facebook, YouTube and LinkedIn.
  - The footer's social icons (Facebook, Instagram, X, YouTube) link to `#`.
- **Some referenced files are missing:** `/vite.svg` (the favicon set in `index.html`) and `assets/images/hero-fallback.jpg` (used in `Header.jsx`).
- **There are no tests and no linter set up.**

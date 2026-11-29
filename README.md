# Atharva Thakare — Portfolio with Web Analytics Tracking

A personal portfolio website with click tracking built in, from the code behind each button to the reports in Google Analytics 4.

**Live site:** https://atharva-portfolio-snowy.vercel.app

---

## What this project is

On the surface this is a portfolio. It also has analytics tracking built in: every important click (resume downloads, project links, contact links, navigation) sends a structured event through the **dataLayer → Google Tag Manager → Google Analytics 4** pipeline.

The focus of the project is the instrumentation layer: writing `dataLayer.push()` calls directly in the React code instead of relying on generic GTM click detection.

## Tech stack

| Layer | Tool |
|---|---|
| Frontend | React + Vite + TypeScript (UI scaffolded with Lovable) |
| Hosting | Vercel |
| Version control | GitHub |
| Tag management | Google Tag Manager |
| Analytics | Google Analytics 4 |

## How the tracking works

```
User clicks a button
      ↓
React onClick handler
      ↓
window.dataLayer.push({ event, parameters })
      ↓
GTM Custom Event trigger + Data Layer Variables
      ↓
GA4 Event tag
      ↓
GA4 reports / Explore
```

The website describes what happened, GTM routes the event, and GA4 stores it for analysis.

## Event tracking plan

The full tracking plan (events, parameters and purpose) is in [`Portfolio.xlsx`](./Portfolio.xlsx).

| Event | Parameters | What it tracks |
|---|---|---|
| `resume_download` | `button_position` | Resume downloads from the top button, bottom button, or mobile menu |
| `HB` | — | Mobile hamburger menu opened |
| `nav_click` | `section`, `button_position` | Which section was selected from mobile navigation |
| `hero_cta_click` | `button_name` | "View projects" vs "Contact me" |
| `project_click` | `button_name` | Which project's GitHub link was opened (value = project title) |
| `contact_click` | `button_name` | Email, LinkedIn or GitHub contact link |

### Example push

```js
window.dataLayer.push({
  event: "resume_download",
  button_position: "top"
});
```

### Reusable by design

Projects are rendered through a shared `ProjectCard` component that sends `project_click` with the project's title. Adding a new project to the project data tracks it automatically, with no new code, GTM trigger or GA4 tag needed.

## QA process

Every event went through the same checks:

1. Add `dataLayer.push()` in the code
2. Verify the push in the browser console
3. Create the GTM trigger, variables and GA4 event tag
4. Test in GTM Preview / Debug mode
5. Publish the GTM container and deploy to Vercel
6. Confirm the event on the live site in GA4 Realtime

## Run locally

```bash
git clone https://github.com/co21atharvathakare-gif/atharva-portfolio.git
cd atharva-portfolio
npm i
npm run dev
```

## Contact

- LinkedIn: [atharva-thakare1207](https://www.linkedin.com/in/atharva-thakare1207)
- Email: co21atharvathakare@gmail.com

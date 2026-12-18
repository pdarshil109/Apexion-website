# Apexion Electronics redesign — handoff notes

## What changed
- Retained the existing Astro 5 project and original `public/logo.png`.
- Preserved the navy-blue and golden-ochre brand direction using CSS design tokens.
- Replaced the rotating generic stock-photo hero with a responsive engineering hero and an original conceptual SVG exploded-PCB illustration.
- Rebuilt the shared navigation, footer and page layout.
- Reworked Home, About, Services, Portfolio and Contact.
- Added Industries and Resources pages.
- Added six individual service detail routes.
- Added responsive styling, reduced-motion support, metadata, canonical URLs, robots.txt and sitemap.xml.
- Removed unused starter components/sections that contained generic stock imagery, unverified testimonials or invented sample projects.

## Important content and launch gates
1. Confirm that the service descriptions accurately represent Apexion's deliverable capabilities.
2. Replace the conceptual PCB illustration with a genuine approved Apexion product render or a commissioned 3D model when available. The current SVG is clearly conceptual.
3. Add real, approved project photographs and case studies. The redesign intentionally does not invent project examples or present stock images as Apexion work.
4. Add approved team profiles and photographs if the company wants a team section.
5. Verify all contact details before publishing. The current details were retained from the supplied website source.
6. The Contact form currently prepares an email in the visitor's default email client. It is not a server-side form submission system. Connect a secure backend or approved form provider for lead tracking, file uploads and reliable submission.
7. Confirm company metrics, testimonials, certifications and industry experience before publishing any such claims. They were omitted rather than repeated without evidence.
8. Add analytics and consent handling if required by the company's privacy policy and target markets.

## Build verification
A production build could not be completed in this environment because dependencies could not be installed within the available execution window (`astro` executable was unavailable after the install timeout). Run the following locally after extracting the project:
```bash
npm ci
npm run build
npm run dev
```
Resolve any environment-specific dependency or build errors before deployment.

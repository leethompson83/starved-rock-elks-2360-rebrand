# Starved Rock, Illinois Lodge No. 2360 — Complete Brand & Digital Transformation

![Status](https://img.shields.io/badge/Status-Launched-success?style=flat-square)
![Platform](https://img.shields.io/badge/CMS-WordPress%20%2F%20Kadence-162B4D?style=flat-square)
![Workflow](https://img.shields.io/badge/AI%20Workflow-Google%20AI%20Assisted-D4A147?style=flat-square)

**Live Website:** [starvedrockelks2360.org](https://starvedrockelks2360.org/)  
**Official Facebook:** [@starvedrockelks2360](https://www.facebook.com/starvedrockelks2360)

---

## 📋 Project Overview
A full-scale organizational rebrand, visual identity overhaul, and web platform migration transitioning **Oglesby, Illinois Lodge No. 2360** to **Starved Rock, Illinois Lodge No. 2360** (Benevolent and Protective Order of Elks). 

Following member brainstorming, board alignment, and official national approval via **Grand Lodge Executive Order No. 26-004**, this project modernized the Lodge's digital presence, print collateral, and community communications while preserving its heritage at **800 East Walnut St., Oglesby, IL**.

### 🎯 Key Objectives
* **Regional Alignment:** Update the Lodge's name and visual identity to reflect the broader Illinois Valley and Starved Rock community served by its members.
* **Legacy Web Modernization:** Replace an outdated, placeholder-heavy site (`oglesbyelks.org`) with a fast, mobile-responsive WordPress build on a new primary domain (`starvedrockelks2360.org`) with 301 SEO redirects.
* **Repeatable Officer Workflows:** Build plug-and-play Gutenberg block templates and print/digital systems so volunteer officers can publish news recaps, event flyers, and service programs independently.
* **Cohesive Cross-Channel Rollout:** Synchronize the brand launch across the web, Meta Business Suite (Facebook Page name/URL migration), print programs, and in-lodge displays.

---

## 🎨 Brand Identity & Design System
The visual system pairs traditional B.P.O.E. iconography (the Eleven O'Clock Roman numeral dial and *"Elks Care – Elks Share"* motto) with the sandstone bluffs, pine canopy, and winding Illinois River of Starved Rock State Park.

### Color Palette (`brand-guidelines/kadence-global-palette.json`)
| Swatch Role | Color Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| **Primary Brand** | Elks Deep Navy | `#162B4D` | Headers, footers, dark hero bands, H1–H3 headings |
| **Primary Accent** | Canyon Gold | `#D4A147` | Primary CTAs, eyebrow tags, borders, highlight stats |
| **Hover Accent** | Rich Amber Gold | `#B8862D` | Interactive button and link hover states |
| **Secondary Accent** | Sandstone Terracotta | `#B5784B` | Badges, canyon artwork highlights |
| **Nature Accent** | Starved Rock Pine | `#2E4A36` | Youth & outdoor community highlights |
| **Classic Accent** | B.P.O.E. Crimson | `#9E2A2B` | Official Elks star & patriotic accents |
| **Surface Tint** | Warm Sandstone Tint | `#F7F5F0` | Alternating section backgrounds |
| **Base Surface** | Crisp White | `#FFFFFF` | Main content canvas and program cards |
| **Body Copy** | Charcoal Slate | `#222933` | High-contrast readable body typography |

---

## 💻 Technical Implementation & Architecture

### 1. WordPress & Kadence Block Engineering
* **Hosting & Security:** Deployed on InterServer with Let's Encrypt SSL, clean post-name permalinks, domain-matched officer emails (`info@starvedrockelks2360.org`), and permanent 301 redirects from `oglesbyelks.org`.
* **Custom JSON Design Tokens:** Engineered a 15-slot Kadence Global Color Palette JSON configuration (`brand-guidelines/kadence-global-palette.json`) to enforce strict color consistency across all blocks and starter layouts.
* **Reusable Gutenberg Block Templates (`/wordpress-blocks`):**
  * **Home Page (`home-page.html`):** Full responsive layout featuring a split hero banner, Executive Order notice bar, 3-pillar mission cards, milestone counters, 8-program grid, 4-step participation guide, and community partner testimonials (Illinois Veterans' Home, Oglesby PD, LaSalle PD).
  * **Community Programs (`programs-page.html`):** Categorized showcase covering Youth & Scholarships (*Hoop Shoot, Americanism Essay, Teen of the Month*), Family Traditions (*Kids Christmas Party, Easter Egg Hunt, 8th Grade Ball*), and Civic/Veteran Support (*Flag Day, Appreciation Dinner, Law Enforcement & Veteran Partnerships*).
  * **Membership (`membership-page.html`):** Eligibility breakdown, sponsor welcome callout, and 4-step application journey.
  * **Contact Us (`contact-page.html`):** Lodge directory, open hours, built-in Kadence contact form, and embedded Google Map.
  * **News & Impact (`news-page.html` & `news-post-template.html`):** Dynamic 3-column post grid and standardized officer recap snippet enabling non-technical officers to publish charitable donation recaps in under two minutes.

### 2. Print & Social Collateral
* **Social Media Transition:** Executed a phased Meta Business Page migration (visual alignment -> Title Case name verification with redacted Executive Order documentation -> custom URL transition to `/starvedrockelks2360`).
* **Print & Event Systems:** Designed a print-ready, short-edge duplex landscape booklet for the annual **Elks Memorial Service** alongside reusable event flyers for recurring Lodge events (*Thursday Queen of Hearts*, *1st & 3rd Tuesday Lodge Meetings*, *Kids Christmas Party*).

---

## 🤖 AI-Assisted Workflow & Methodology
This project applied frameworks from **Google AI trainings in writing, communication, and content creation**, treating generative AI as a strategic collaborator across the lifecycle:
1. **Stakeholder & Member Communication:** Drafting clear member announcements, redacted public notices for Executive Order No. 26-004, and LinkedIn/Facebook rollout copy.
2. **Iterative Visual Prototyping:** Exploring multiple emblem concepts before refining the final navy-and-gold circular crest and safe-zone-compliant social banners.
3. **Rapid Front-End Assembly:** Translating wireframes directly into structured Kadence/Gutenberg HTML block markup and JSON theme configurations.

---

## 📂 Repository Contents
* [`/brand-guidelines`](./brand-guidelines) — Kadence JSON palette file and typography/color documentation.
* [`/wordpress-blocks`](./wordpress-blocks) — Raw Gutenberg/Kadence HTML block code for core pages and post templates.
* [`/assets`](./assets) — Placeholder directory for high-resolution crest artwork, social banners, and print/event flyer exports.

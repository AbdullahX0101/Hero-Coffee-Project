# Hero-Coffee-Project
A Frontend University Project using reactjs with a professional UI/UX Design 
☕  HERO COFFEE
README — Phase 2  ·  CSCI390 Web Programming  ·  Spring 2025–2026

1.  Project Description
Hero Coffee is a fully responsive, production-grade frontend web application built with React 18 + Vite. It is Phase 2 of the CSCI390 project, evolving the plain HTML/CSS Phase 1 site into a modern, component-based single-page application (SPA) that provides a coffee shop with a complete digital presence.
What the App Does
•	Interactive Menu — browse 16 drinks & pastries across 3 categories; add items to a live shopping cart with quantity controls and one-click order placement.
•	Home Page — animated hero banner, featured signature drinks, loyalty reward tiers (Green / Gold / Purple), and career listings.
•	About Page — company story, four core-value cards, milestone timeline (2018–2024), and team member profiles.
•	Contact Page — real-time validated form (name, email, subject, message), info cards, and an FAQ accordion.
Pages at a Glance
Route	Page	Key Features
/	Home	Hero section · Featured drinks · Rewards tiers · Career listings
/about	About	Company story · Core values · Milestone timeline · Team profiles
/menu	Menu	Category tabs · 16 items · Live cart · Order placement
/contact	Contact	Validated form · Info cards · FAQ accordion

2.  Technologies Used
Technology	Purpose
React 18	Component-based UI; useState & useEffect hooks for state management
React Router DOM v6	Client-side routing — BrowserRouter, Routes, Route, Link, useLocation
Vite 8	Instant dev server (HMR) and optimised production build
CSS Custom Properties	Design tokens (colors, radii, font sizes) shared across all files
Google Fonts	Miniver (display headings) + Poppins (body text) via @import
Git + GitHub	Version control; deployment to GitHub Pages / Vercel / Netlify

3.  Setup Instructions
Prerequisites
•	Node.js v18+ — https://nodejs.org
•	npm v8+ (bundled with Node.js)
•	Git — https://git-scm.com
Local Development
Step 1 — Clone the repository
git clone https://github.com/AbdullahX0101/hero-coffee.git
cd hero-coffee
Step 2 — Install dependencies
npm install
Step 3 — Start the dev server
npm run dev
Open http://localhost:5173 in your browser.
Production Build
npm run build        # outputs to dist/
npm run preview      # serve dist/ locally

Deployment Options
•	Vercel (recommended) — import the GitHub repo at vercel.com; Vite is auto-detected.
•	Netlify — drag-and-drop the dist/ folder onto netlify.com/drop, or link via GitHub.
•	GitHub Pages — set base: '/hero-coffee/' in vite.config.js, then push dist/ to the gh-pages branch.

4.  Project Structure
hero-coffee/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx / Navbar.css
│   │   └── Footer.jsx / Footer.css
│   ├── pages/
│   │   ├── Home.jsx / Home.css
│   │   ├── About.jsx / About.css
│   │   ├── Menu.jsx  / Menu.css
│   │   └── Contact.jsx / Contact.css
│   ├── App.jsx          ← Router + layout wrapper
│   ├── App.css
│   ├── index.css        ← CSS variables & global reset
│   └── main.jsx         ← ReactDOM entry point
├── vite.config.js
├── package.json
└── README.md

5.  Screenshots of the UI
Home Page
Animated hero section with floating coffee graphic, three signature drink cards, loyalty reward tiers (Green / Gold / Purple), and a careers section.
 <img width="1838" height="902" alt="Screenshot 2026-05-16 182400" src="https://github.com/user-attachments/assets/e775c474-d73a-478a-81bd-49b867c4c5fd" />


Menu Page
Category tabs (Hot Drinks · Cold Drinks · Pastries) switch the item grid. Each card has an Add button that feeds the floating cart FAB — with live quantity controls and order placement.
<img width="1719" height="778" alt="Screenshot 2026-05-16 182432" src="https://github.com/user-attachments/assets/831a2963-8f5f-458c-9ab4-1850328fd90b" />

 
About Page
Company origin story alongside a two-column layout. Four core-value cards, a vertical milestone timeline (2014–2024), and team member profiles complete the page.
<img width="1681" height="773" alt="Screenshot 2026-05-16 182537" src="https://github.com/user-attachments/assets/4643fca7-0d97-493d-9434-2cc73229a192" />

Contact Page
Left column shows location, phone, email, and opening-hours info cards. Right column holds the contact form with real-time validation and a success state on submission.
<img width="1654" height="676" alt="Screenshot 2026-05-16 182507" src="https://github.com/user-attachments/assets/0a810c42-82c1-436f-9539-3d7ca647c9f6" />
 

6.  Author
Name: Abdallah Zaitoun
Course: CSCI390 — Web Programming
Term: Spring 2025–2026
Submitted: May 2026


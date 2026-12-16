# Netflix Clone

A responsive, multi-page Netflix streaming platform UI built with pure **HTML**, **CSS**, and lightweight vanilla **JavaScript** (for interactive carousels, search filtering, and preview modals).

## Pages

- **`signup.html`** — Landing & signup page featuring a tilted movie collage hero, curved horizon divider, Top 10 Trending carousel, "More reasons to join" cards, interactive FAQ accordion, and footer.
- **`index.html`** — Sign In page with floating-label input, autofill styling, collapsible "Get Help" menu, and reCAPTCHA notice.
- **`browse.html`** — Home browse interface with a featured hero billboard, horizontal scrollable content rows, Top 10 ranked shows, live navbar search filter, and detail preview modal.
- **`tv-shows.html`** — Dedicated TV Shows page with featured *Stranger Things* hero banner, carousel indicator dots, and series rows.
- **`movies.html`** — Dedicated Movies page featuring *Drishyam: The Conclusion*, *Blockbuster Movies*, *Action & Adventure*, and *Horror & Thrillers* rows.
- **`new-popular.html`** — Dedicated New & Popular page featuring *Squid Game* hero banner, *New on Netflix*, and *Top 10 in India Today*.
- **`my-list.html`** — Personal saved library grid with title counter, live search, and preview modal.

## Features:

- **Pure HTML & CSS Design System** (`css/common.css`, `css/signup.css`, `css/login.css`, `css/browse.css`) with zero external UI frameworks.
- **Interactive Preview Modal** — Click any movie/show card or hero button to view its title, match score, age rating, duration, and description.
- **Live Navbar Search** — Expandable search bar that filters titles in real time and automatically collapses when clicking outside.
- **Responsive Layout** — Adapts cleanly across desktop, tablet, and mobile screens.

## Project Structure

```text
Netflix project/
├── signup.html          # Landing / Signup page
├── index.html           # Sign In page
├── browse.html          # Home browse page
├── tv-shows.html        # TV Shows category page
├── movies.html          # Movies category page
├── new-popular.html     # New & Popular category page
├── my-list.html         # My List library page
├── css/
│   ├── common.css       # Shared variables, reset, logo & footer grid
│   ├── signup.css       # Signup/landing page styles
│   ├── login.css        # Sign In page styles
│   └── browse.css       # Browse, category & My List styles
├── images/              # Local logos, favicon, hero backdrops & posters
└── README.md
```

## How to Run Locally

Open `signup.html` directly in your browser, or serve the folder over HTTP using Node.js:

```bash
npx serve .
```

Then open `http://localhost:3000/signup.html` in your browser.

## Credits

- **JAY SINGH RAJPUT**
- **JAYESH SHARMA**
- **JAYANT INDANIYA**
- **JANHVI JAIN**

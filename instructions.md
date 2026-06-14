# NexaPlay - Online Gaming Hub Website Design

## Project Context

NexaPlay is a casual gaming community platform that hosts browser-based games,
player rankings, and community activity. The platform has an active internal player
base but no public-facing website. The founding team wants a static multi-page
website that acts as the public entry point for the platform. The website covers
game discovery, player rankings, and new player registration. The audience is
casual gamers aged 16 to 35. Every page must work correctly on both desktop and
mobile screens and must load without errors in a standard browser.

---

## Input Assets

The following assets are supplied and must be used in the website exactly as named.

| File Name | Format | Purpose |
|---|---|---|
| nexaplay_hero_background.jpg | JPG | Hero section background image on index.html |
| nexaplay_game_thumbnails.png | PNG | Source image containing four game card thumbnails |
| nexaplay_color_palette.png | PNG | Visual reference for the NexaPlay brand colour palette |

All assets are placed in the data folder. Do not rename any asset file. Reference
each asset in the HTML and CSS files using the exact file names listed above.

---

## Deliverables

Deliver exactly six files in a single submission folder.

| File Name | Format | Description |
|---|---|---|
| index.html | HTML | Homepage |
| games.html | HTML | Games Catalogue page |
| leaderboard.html | HTML | Leaderboard page |
| register.html | HTML | Player Registration page |
| style.css | CSS | Shared stylesheet for all four pages |
| script.js | JS | Shared JavaScript file for all interactive behaviour |

---

## Brand Guidelines

### Colour Palette

Use these colours across all pages. Do not substitute other colours.

| Colour Name | Hex Code | Usage |
|---|---|---|
| Void Black | #0D0D0D | Page backgrounds, dark sections |
| Neon Cyan | #00F5FF | Primary buttons, active states, highlights |
| Electric Purple | #7B2FBE | Accent elements, genre tags, hover states |
| Off White | #F0F0F0 | Body text, card text |
| Dark Card | #1A1A2E | Card backgrounds, navigation background |
| Muted Gray | #6B7280 | Placeholder text, secondary labels |

### Typography

Use the system font stack: Arial, Helvetica, sans-serif. Do not import external fonts.

| Element | Weight | Size |
|---|---|---|
| Page headings (h1) | Bold | 36px |
| Section headings (h2) | Bold | 24px |
| Card titles (h3) | Bold | 16px |
| Body text | Regular | 14px |
| Button labels | Bold | 14px |
| Navigation links | Regular | 14px |

### Naming Rules

- Use "NexaPlay" (mixed case) in all visible text on the website.
- The copyright line in the footer must read exactly: "NexaPlay 2025. All rights reserved."
- Genre labels must use exactly these five values: Action, Puzzle, Strategy, Sports, Arcade.
- Navigation links must use exactly these four labels: Home, Games, Leaderboard, Register.

---

## Technical Requirements

### Shared File Rules

All four HTML pages must link to style.css using a `<link>` tag in the `<head>`.
All four HTML pages that use JavaScript must link to script.js using a `<script>`
tag before the closing `</body>` tag. No inline styles are permitted inside any
HTML file. All CSS must be written in style.css only. No inline JavaScript event
handlers (onclick, onchange attributes) are permitted inside any HTML file. All
JavaScript event listeners must be attached inside script.js only.

No external CSS framework is permitted. No external JavaScript library is permitted.
All styling must use plain CSS. All interactivity must use plain JavaScript.

### Responsive Behaviour

Every page must be tested at two viewport widths:

| Viewport | Width | Layout behaviour |
|---|---|---|
| Desktop | 1280px | Full layout as designed |
| Mobile | 375px | Single column layout, hamburger nav, horizontal scroll on game strip |

Use CSS media queries in style.css to control responsive behaviour. Do not use
JavaScript to toggle layout changes.

---

## Part 1: Homepage (index.html)

### Navigation Bar

Place a navigation bar at the top of the page. The navigation bar must contain:
- The text "NexaPlay" styled as the site logo on the left side.
- Four navigation links on the right side in this order: Home, Games, Leaderboard, Register.
- Home must link to index.html.
- Games must link to games.html.
- Leaderboard must link to leaderboard.html.
- Register must link to register.html.

On a 375px viewport, the four navigation links must be hidden and replaced by a
hamburger icon (three horizontal lines). Clicking the hamburger icon must toggle
a vertical dropdown menu showing the four links. This toggle behaviour must be
handled in script.js.

The navigation bar background colour must be Dark Card (#1A1A2E).

### Hero Section

Place a hero section directly below the navigation bar. The hero section must:
- Use nexaplay_hero_background.jpg as the CSS background-image of the section.
- Contain an h1 heading with the text "Your Game. Your Rank. Your World."
- Contain a subheadline paragraph with the text "Discover, play, and compete on NexaPlay."
- Contain one button labelled "Browse Games" that links to games.html.
- The button background colour must be Neon Cyan (#00F5FF).
- The button text colour must be Void Black (#0D0D0D).
- The hero section minimum height must be 500px.

### Featured Games Strip

Place a featured games strip below the hero section. The strip must:
- Display exactly four game cards arranged in a horizontal row.
- Each card must have a background colour of Dark Card (#1A1A2E).
- Each card must display a game title (h3), a genre tag, and a thumbnail image
  sourced from nexaplay_game_thumbnails.png.
- The four game titles must be: Void Runner, Cube Tactics, Neon Striker, and
  Pixel Realm. The genre tags must be: Action, Strategy, Sports, and Puzzle
  respectively.
- On a 375px viewport the strip must overflow horizontally and be scrollable.
  Do not wrap the cards onto a second row on mobile.

### Footer

Place a footer at the bottom of every page. The footer must contain:
- The text "NexaPlay" as a logo label on the left.
- The copyright line "NexaPlay 2025. All rights reserved." in the centre.
- Four links on the right in this order: Home, Games, Leaderboard, Register.
- Footer background colour must be Dark Card (#1A1A2E).

The footer structure must be identical across all four pages. Do not create
separate footer code for each page. Use the same HTML structure and the same
CSS classes on all four pages.

---

## Part 2: Games Catalogue Page (games.html)

### Genre Filter Bar

Place a genre filter bar above the game grid. The filter bar must contain six
buttons in this order: All, Action, Puzzle, Strategy, Sports, Arcade.

- Clicking any genre button must hide all game cards whose genre does not match
  that genre and show only matching cards.
- Clicking "All" must show all game cards regardless of genre.
- The active filter button must have a background colour of Neon Cyan (#00F5FF)
  and text colour of Void Black (#0D0D0D).
- Inactive filter buttons must have a background colour of Dark Card (#1A1A2E)
  and text colour of Off White (#F0F0F0).
- All filter behaviour must be handled in script.js using plain JavaScript.

### Game Card Grid

Below the filter bar, display at least eight game cards in a CSS grid.

- On a 1280px viewport the grid must show four columns.
- On a 375px viewport the grid must show two columns.
- Each card must contain:
  - An h3 game title.
  - A genre tag displayed as a small label. The genre tag text must match one of
    the five genre values exactly: Action, Puzzle, Strategy, Sports, or Arcade.
  - A short description. The description must not exceed 20 words.
  - A button labelled "Play Now".
- Card background colour must be Dark Card (#1A1A2E).
- "Play Now" button background colour must be Electric Purple (#7B2FBE).
- "Play Now" button text colour must be Off White (#F0F0F0).

The eight game titles, genres, and descriptions must be hardcoded in games.html.
Do not load them from an external file or API.

---

## Part 3: Leaderboard Page (leaderboard.html)

### Search Bar

Place a search input field above the ranking table.

- The input field must have a placeholder text of "Search player name...".
- As the user types into the field, the visible rows in the table below must
  update in real time to show only rows where the Player Name column contains
  the typed text. The match must be case-insensitive.
- Rows that do not match must be hidden, not removed.
- This behaviour must be handled in script.js.

### Ranking Table

Below the search bar, display a table with the following structure:

- The table must have exactly four columns in this order: Rank, Player Name,
  Score, Country.
- The table must contain at least ten data rows. All player data must be
  hardcoded in leaderboard.html.
- The Score column header must be clickable. Clicking it once must sort the
  visible rows in descending order of Score. Clicking it again must sort in
  ascending order. This sort behaviour must be handled in script.js.
- The first three rows (Rank 1, Rank 2, Rank 3) must have a background colour
  of Electric Purple (#7B2FBE) to visually distinguish them from other rows.
- All other rows must have a background colour of Dark Card (#1A1A2E).
- Table text colour must be Off White (#F0F0F0).
- The table must have a visible border between rows.

---

## Part 4: Player Registration Page (register.html)

### Registration Form

Place one HTML form on the page. The form must contain the following six fields
in this exact order:

| Field Label | Input Type | Notes |
|---|---|---|
| Username | text | Required |
| Email Address | email | Required |
| Password | password | Required |
| Confirm Password | password | Required |
| Date of Birth | date | Required |
| Favourite Genre | select (dropdown) | Options: Action, Puzzle, Strategy, Sports, Arcade |

Each field must have a visible `<label>` element whose `for` attribute matches
the `id` of the corresponding input element.

The submit button must be labelled "Create Account". Its background colour must
be Neon Cyan (#00F5FF) and its text colour must be Void Black (#0D0D0D).

### Client-Side Validation

Validation must run when the user clicks "Create Account". It must be handled
entirely in script.js using plain JavaScript. No HTML5 `required` attribute
validation alone is sufficient. Custom validation logic must be present in script.js.

The following rules must be enforced:

- If any field is empty when the form is submitted, the form must not submit.
- If the Password field value does not exactly match the Confirm Password field
  value, the form must not submit.
- For every field that fails validation, a visible error message must appear
  directly below that field. The error message text must describe what is wrong.
- Error messages must disappear when the user corrects the field and resubmits.
- On successful validation (all fields filled and passwords match), the form
  must not actually submit to any server. Instead, replace the form with a
  success message reading "Account created successfully. Welcome to NexaPlay!"

---

## Scope Boundaries

The following are out of scope and must not be included in the delivery:

- Any backend server, database, or server-side scripting
- Any user session management or authentication system
- Any payment, subscription, or e-commerce functionality
- Any external API call or third-party data integration
- Any live deployment or hosting configuration
- Any page not listed in the Deliverables table above
- Any external CSS framework or JavaScript library

---

## File Naming Convention

All files must use the exact names listed below. No variation in casing or
spelling is accepted.

| File | Correct name |
|---|---|
| Homepage | index.html |
| Games Catalogue | games.html |
| Leaderboard | leaderboard.html |
| Registration | register.html |
| Shared stylesheet | style.css |
| Shared JavaScript | script.js |

---

## Folder Structure

Submit all six files inside one folder. The folder structure must match exactly:

```
NexaPlay_Website/
├── index.html
├── games.html
├── leaderboard.html
├── register.html
├── style.css
└── script.js
```

Do not create subfolders. Do not add extra files. Do not rename the folder.

---

## Final Deliverables Checklist

Total files to submit: 6

| # | File Name | Format | Part |
|---|---|---|---|
| 1 | index.html | HTML | Homepage |
| 2 | games.html | HTML | Games Catalogue |
| 3 | leaderboard.html | HTML | Leaderboard |
| 4 | register.html | HTML | Registration |
| 5 | style.css | CSS | Shared stylesheet |
| 6 | script.js | JS | Shared JavaScript |

---

## Reference Information

### Genre Values (use exactly as listed)

Action, Puzzle, Strategy, Sports, Arcade

### Navigation Link Labels (use exactly as listed)

Home, Games, Leaderboard, Register

### Hardcoded Game Titles and Genres for games.html

| Title | Genre |
|---|---|
| Void Runner | Action |
| Cube Tactics | Strategy |
| Neon Striker | Sports |
| Pixel Realm | Puzzle |
| Shadow Dash | Action |
| Tower Command | Strategy |
| Ring Blitz | Sports |
| Loop Maze | Puzzle |

Use these titles and genres exactly. Do not change spelling or casing.

### Leaderboard Sample Data (minimum 10 rows required)

| Rank | Player Name | Score | Country |
|---|---|---|---|
| 1 | ZenithX | 98450 | India |
| 2 | NovaByte | 91200 | USA |
| 3 | PixelWolf | 87300 | Brazil |
| 4 | StormRider | 74100 | Germany |
| 5 | QuasarKid | 68900 | Japan |
| 6 | IronClash | 61500 | UK |
| 7 | ArcLight | 57200 | Canada |
| 8 | CryptoFox | 49800 | South Korea |
| 9 | NeonPulse | 43600 | France |
| 10 | VoidGhost | 38100 | Australia |

Use these values exactly as listed in the hardcoded table rows.

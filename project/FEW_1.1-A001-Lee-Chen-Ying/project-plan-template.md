# Project plan

Use this plan before and during project week. Keep the notes short, so that you can change them while you build.

## My Portfolio

| Decision | Your plan |
| --- | --- |
| Site purpose | Showcase myself |
| Audience | Forward College instructor |
| Five pages or five sections | five sections |
| Colors and fonts | peach, ivory, orange and Arial, Helvetica, sans-serif & Georgia, 'Times New Roman', Times, serif |
| Layout method | boostrap flexbox, bootstrap grid, bootstrap navbar|
| Main responsive change | Navbar collapse and column turn into 1 column on narrower width |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1 | Introduction | none |
| 2 | skills | bootstrap.jpg, css.png, html.png |
| 3 | My hobbies | none |
| 4 | My highschool | smk_hamid_khan.jpg |
| 5 | Contact | none |

## Website of Interest

| Decision | Your plan |
| --- | --- |
| Topic | League of Legends |
| Site purpose | Giving some info about the game |
| Audience | New or casual gamers and League of Legends fans |
| Five pages or five sections | five pages |
| Colors and fonts |dark blue and gold and Arial, Helvetica, sans-serif & Georgia, 'Times New Roman', Times, serif |
| Layout method | Boostrap flexbox, bootstrap grid, bootstrap navbar, css flexbox |
| Main responsive change | Navbar collapse and column changes on narrower width |

| Page or section | Main content | Asset needed |
| --- | --- | --- |
| 1 | introduction and overview | League-of-Legends-icon.svg, Locke-2.jpg, League of Legends styled.webp |
| 2 | showing some info about the highest winrate of the roles |120px-Top_icon.webp,Anivia.jpg,120px-Jungle_icon.webp,Sion.jpg,120px-Middle_icon.webp,Riven.jpg,120px-Bottom_icon.webp,karthus.jpg,120px-Support_icon.webp,Taric.jpg |
| 3 | showing the main gamemode of the game | aram.jpg, arena.jpg, Summoner's_Rift_Map_Preview.jpg |
| 4 | showing some of the popular e-sports team | 120px-T1_2019_full_allmode.png, 120px-Dplus_full_darkmode.png, 600px-Gen.G_Esports_2026_allmode.png, DRX.png, 120px-Bilibili_Gaming_2021_full_allmode.png, 97px-Top_Esports_full_allmode.png, 120px-Invictus_Gaming_full_darkmode.png, 120px-Royal_Never_Give_Up_allmode.png, 799px-Fnatic_2020_full_darkmode.png, G2_Esports_2020_full_darkmode.png |
| 5 | other league of legends content | tft.jpg, 2xko.jpg, LOR.jpg, wildrift.jpg, riftbound.jpg, question-mark.png |

## Asset list

Write each image, icon, font or other asset that you use from another source.

| Site | File name or asset | Where it came from | Permission or license note | How it is used |
| --- | --- | --- | --- | --- |
| My Portfolio | `html.png`, `css.png`, `bootstrap.jpg` | Web / official tech logos | Non-commercial educational/student portfolio use | Skill icons inside cards in `#skills` |
| My Portfolio | `smk_hamid_khan.jpg` | Google images | Non-commercial educational/student portfolio use | Full-width background image in `.highschool-section` |
| Website of Interest | `League-of-Legends-icon.svg`, `League of Legends styled.webp`, `Locke-2.jpg` | League of Legends Wiki / Riot Games | Riot Games Legal Jibber Jabber (non-commercial fan/student project) | Navbar brand mark, hero title logo, and hero background image |
| Website of Interest | `120px-Top_icon.webp`, `120px-Jungle_icon.webp`, `120px-Middle_icon.webp`, `120px-Bottom_icon.webp`, `120px-Support_icon.webp`, `Anivia.jpg`, `Sion.jpg`, `Riven.jpg`, `karthus.jpg`, `Taric.jpg` | League of Legends Wiki / Riot Games | Riot Games Legal Jibber Jabber (non-commercial fan/student project) | Role icons and champion portraits on `champion.html` |
| Website of Interest | `Summoner's_Rift_Map_Preview.jpg`, `aram.jpg`, `arena.jpg` | League of Legends Wiki / Riot Games | Riot Games Legal Jibber Jabber (non-commercial fan/student project) | Gamemode preview images on `gamemode.html` |
| Website of Interest | `120px-T1_2019_full_allmode.png`, `120px-Dplus_full_darkmode.png`, `600px-Gen.G_Esports_2026_allmode.png`, `DRX.png`, `120px-Bilibili_Gaming_2021_full_allmode.png`, `97px-Top_Esports_full_allmode.png`, `120px-Invictus_Gaming_full_darkmode.png`, `120px-Royal_Never_Give_Up_allmode.png`, `799px-Fnatic_2020_full_darkmode.png`, `G2_Esports_2020_full_darkmode.png` | Liquipedia League of Legends Wiki  | Non-commercial educational/student project reference | Team logos grouped by region (LCK, LPL, LEC) on `e-sports.html` |
| Website of Interest | `tft.jpg`, `2xko.jpg`, `LOR.jpg`, `wildrift.jpg`, `riftbound.jpg`, `question-mark.png` | League of Legends Wiki / Riot Games / google images | Riot Games Legal Jibber Jabber (non-commercial fan/student project) | Card header images on `other.html` |


## Problems to check early

| Problem | How you check it | Fix or backup plan |
| --- | --- | --- |
| Broken image paths | open the html file in browser | ensure all the file path is correct |
| Navigation links | click every navigation link, anchor link and external link, check whether it link to what or it's working or not | look through the code to make sure every href matches the correct id and link |
| Mobile layout | Use browser DevTools responsive mode at different width or the phone and tablet model given | Fix the grid or flex in the code. |
| Missing content | Read through every pages and sections to check for any missing content | Add the missing content and check it again |

## Presentation notes

Keep these notes with your submission. They help you in your presentation. In the presentation, you must also answer questions and do a live code task without AI help.

### My Portfolio

- **Purpose of the site:** A personal single-page portfolio introducing myself as a software engineering student at Forward College, highlighting my web development skills, hobbies, high school background, and contact details.
- **One design choice:** Using warm cream, peach, and gold tones (`#fff0d3`, `#ffe6b8`, `#ffecc7`) with rounded cards (`.hobby-card`) and a dark linear-gradient overlay over my high school photo (`smk_hamid_khan.jpg`) so white text remains readable.
- **The HTML or CSS that I show, and why it gives this result:** In `index_2.html` and `portfolio.css`, the `.highschool-section` uses `background-image: linear-gradient(rgba(4, 15, 25, 0.45), rgba(4, 15, 25, 0.55)), url("images-portfolio/smk_hamid_khan.jpg")` combined with `display: flex; align-items: center; justify-content: center;` and `min-height: calc(100dvh - 80px)`, which layers a dark tint over the full-screen background photo and centers the card vertically and horizontally.

### Website of Interest

- **Purpose of the site:** A 5-page informational fan site introducing League of Legends, covering game basics, top win-rate champions per role, main gamemodes, top esports teams by region, and related Riot games.
- **One design choice:** Matching League of Legends' signature dark navy (`rgb(5, 7, 85)` and `rgb(4, 5, 61)`) and metallic gold (`rgb(200, 170, 110)`) color palette across the sticky navbar, cards, and pill-shaped `.primary-button` links.
- **The HTML or CSS that I show, and why it gives this result:** In `e-sports.html` and `other.html`, Bootstrap's responsive grid (`row-cols-1 row-cols-md-2 row-cols-lg-3` and `col-6 col-md-3 col-lg-3`) automatically adjusts how many cards or team logos appear per row depending on screen width, stacking cleanly on mobile phones and expanding into multi-column grids on desktop.

### One technical fix

- **The site, and the layout or responsive problem:** On the Website of Interest (`web.css`), on small mobile screens (`max-width: 450px`), the navbar brand logo and the "Menu" toggle button were cramped or overflowed horizontally.
- **The code that I changed, and why:** Added a `@media (max-width: 450px)` media query in `web.css` to shrink `.brand-mark` to `max-width: 70px; max-height: 70px`, constrain `.navbar-brand` to `max-width: 220px`, and style `.navbar-toggler .secondary-button` with `min-width: 90px; padding: 10px 18px` so both fit side-by-side cleanly.
- **How I checked it in the browser, and what I saw:** Opened the site in Chrome DevTools Device Toolbar at 375px–450px width; the logo scaled down proportionally, the Menu button stayed aligned on the right without wrapping awkwardly, and there was no horizontal scrollbar.
# Parroquia San Juan Pablo II · Albacete — Website Prototype

A prototype website for the **Parroquia San Juan Pablo II**, a Catholic parish in Albacete, Spain (Diócesis de Albacete). The site is written in Spanish and built from information the parish shares on Facebook, Telegram and its printed posters.

> **Status: prototype.** Anything still highlighted in yellow on the page is placeholder content waiting to be confirmed with the parish.

![Home page on desktop](docs/screenshots/desktop-home.jpg)

<p align="center">
  <img src="docs/screenshots/mobile-home.jpg" alt="Home page on a phone" width="260">
  &nbsp;&nbsp;
  <img src="docs/screenshots/mobile-menu.jpg" alt="Phone menu open" width="260">
</p>

## What's on the site

| Section | Contents |
|---|---|
| **Inicio** | Parish logo, motto «Todos sois bienvenidos», quick buttons for Mass times, directions and WhatsApp |
| **Horario de Misas** | Saturday 10:30 · Sunday 12:00 · Monday–Friday 19:30 · Hora Totus Tuus (Eucharistic Adoration) Monday 20:00 |
| **Nuestra Parroquia** | About the parish and a photo of its temporary premises on Ctra. de Madrid, 29 |
| **Sacramentos** | Baptism, First Communion, Confirmation and Marriage |
| **Ministerios** | Parish choir, catechesis, Confirmation groups, Orden de Caballeros de San Juan Pablo II |
| **Adviento y Navidad 2026/27** | Full Advent and Christmas programme; past events grey out automatically |
| **Carteles** | Swipeable gallery of the parish's posters with a full-screen viewer |
| **Vida Parroquial** | Photo posts from parish life (text, hashtags and a photo mosaic that opens full screen), with links to Instagram and Facebook |
| **Peregrinaciones 2027** | Rome & Assisi, Scotland, Región de Murcia and the Holy Land, with sign-up details |
| **Visítanos** | Address, phone, email, Google Maps link and social media buttons (Facebook, Instagram, Telegram, WhatsApp) |

## Screenshots

### Mass times
![Horario de Misas](docs/screenshots/mass-times.png)

### Advent and Christmas calendar
Events are listed as date cards. Each card greys out with the label "Celebrado" once its date has passed, so the calendar stays current without manual edits.

![Adviento y Navidad](docs/screenshots/events.jpg)

### Poster gallery
The original parish posters sit in a horizontal gallery. Tapping one opens it full screen, with arrows (or ← → keys) to move between posters and Esc or × to close. Matching events also have a **"Ver cartel"** button that opens the right poster.

![Carteles de la Parroquia](docs/screenshots/poster-gallery.jpg)
![Full-screen poster viewer](docs/screenshots/poster-viewer.jpg)

### Parish life posts
Each post shows its date, title and text (with a "Leer más" button for long posts) next to a photo mosaic. Tapping a photo opens all of the post's photos full screen.

![Vida Parroquial](docs/screenshots/vida-parroquial.jpg)

### Pilgrimages 2027
![Peregrinaciones 2027](docs/screenshots/pilgrimages.jpg)

### Contact
![Visítanos](docs/screenshots/contact.png)

## Viewing it

No build step or server is needed: it's a single HTML page.

- **Locally:** download or clone the repository and open `index.html` in any browser.
- **Online with GitHub Pages:** in the repository go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. The site appears at `https://brendanwebdeveloper.github.io/Church_Website_Prototype/` after a minute or two. Get the parish's permission before publishing it publicly.

## Project structure

```
index.html                 The whole site: content, styles and scripts
img/
  logo.png, logo-sm.png    Round parish logo (hero and menu bar)
  fachada.jpg              Photo of the parish entrance
  carteles/                Parish posters: <name>.jpg (full size) and <name>-mini.jpg (gallery)
  vida/<date>-<name>/       Photos for each parish-life post: 01.jpg, 01-mini.jpg, 02.jpg …
docs/screenshots/          Images used in this README
```

## Editing the content

Everything lives in `index.html`.

- **Mass times:** the `<section id="misas">` block. Each line is an `<li>` with the day and time.
- **Events:** each event is a `<div class="event" data-end="YYYY-MM-DD">` card inside `<section id="eventos">`. The `data-end` date is the last day of the event; after it passes, the card greys out automatically.
- **Posters:** add the image to `img/carteles/` (a full-size and a `-mini` version), add a `<button class="poster" data-i="…">` to the gallery, and add the file to the `P` list in the script at the bottom of the page. The `data-i` number is the poster's position in that list.
- **Parish life posts:** put the photos in a new folder under `img/vida/` (a full-size `NN.jpg` and a `NN-mini.jpg` for each), then add an entry at the top of the `POSTS` list in the script with its `date`, `title`, `text` (one string per paragraph), `tags` and `photos` (paths without `.jpg`). Newest posts go first.
- **Placeholders:** anything wrapped in `class="placeholder"` shows with a yellow highlight. Remove the class once the information is confirmed.

### Colour scheme
The colours are taken from the parish logo and defined once at the top of the stylesheet:

| Variable | Colour | From the logo |
|---|---|---|
| `--navy` | `#34518f` | Blue lettering of "SAN JUAN PABLO II" |
| `--gold` | `#bf9a66` | Tan lettering of "PARROQUIA" |
| `--red` | `#b5352c` | Red underline beneath the name |
| `--cream` | `#faf2e5` | Logo background |

## Still to confirm with the parish

- Confession and Rosary times
- Parish office (despacho) hours
- Parish priest's name and the history of the parish
- Any other parish groups (Cáritas, youth group, etc.)

## Credits

Content, logo, photos and posters belong to the **Parroquia San Juan Pablo II (Albacete)** and are used here for a prototype. Ask the parish before publishing the site publicly.

Contact the parish: Ctra. de Madrid, 29 bajo · 02005 Albacete · 648 49 15 79 · sanjuanpablo@diocesisalbacete.org

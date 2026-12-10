# Violetune — Design Notes

## Project overview
Violetune is a multi-page music discovery website. It introduces the site and provides pages for music genres, artists, playlists, discovery, and contact information.

## Visual theme
- Theme: Dark / black
- Main visual direction: A clean music-focused interface with a dark background, readable text, and accent styling defined in `css/style.css`.
- Shared styling: All pages load the same stylesheet from the `css/` folder.

## Page structure
- `index.html` — Homepage
- `pages/about.html` — About page
- `pages/genres.html` — Music genres
- `pages/artists.html` — Artist cards and external artist links
- `pages/playlists.html` — Playlist selections and external playlist links
- `pages/discover.html` — Genre-based music discovery and song links
- `pages/contact.html` — Contact page

## Navigation and media
The navigation links connect the local pages within this project. Some artist, playlist, and song destinations open external music services. Several decorative images are loaded from externally hosted image URLs; the `images/` and `media/` folders are included for any local assets added later.

## File organization
The project follows the required handoff structure: the homepage is at the project root, secondary HTML pages are in `pages/`, shared CSS is in `css/`, and documentation is in `docs/`.

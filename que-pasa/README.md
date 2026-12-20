# Qué Pasa

Community events calendar for San Marcos La Laguna and Tzununá, Lake Atitlán. Personal project, nothing here is Grizzly.

Published with GitHub Pages (see ../README.md):
https://tylerreidg.github.io/que-pasa/

- `index.html` is the whole app. It loads the data files beside it.
- `events.json` comes from the WhatsApp inbox sheet. `events-web.json` comes from venue pages and flyers.
- `posters.json`, `blurbs.json`, `contacts.json` and `contacts-venues.json` add a poster, a short description and a contact to an event, by event id.
- `posters/` holds the event posters.

The data files are kept up to date by Claude scheduled tasks in the cloud, which push here directly.
The page has `noindex`, but anyone with the link can open it. The printed posters in town carry this link as a QR code, so the folder name must not change.

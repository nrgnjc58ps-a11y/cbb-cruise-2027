# Cruise Setlist Requests

A one-page request form for guests on the Rock & Romance Cruise, 16 to 20 March 2027.
Fans pick songs, say where they are from, and can opt in to email. Everything is in `index.html`.

## Launch checklist

1. **Edit the songs.** Open `index.html` and change `CONFIG.songs` to the songs you will actually play.
2. **Create the form inbox.** Make a free form at formspree.io (or a similar form service), then paste its endpoint into `CONFIG.endpoint`. Until you do, the page says it is not connected and sends nothing.
3. **Add a contact email** in `CONFIG.contactEmail` so fans know who to ask about their data.
4. **Turn on GitHub Pages.** Repo Settings > Pages > Deploy from a branch > `main` > `/ (root)`. The page appears at `https://nrgnjc58ps-a11y.github.io/cbb-cruise-2027/`.
5. **Test it yourself.** Submit one vote and check it reaches your form inbox.
6. **Share the link only with guests.** The page asks search engines not to list it, but anyone with the link can open it.

## Data and privacy

- This repository is public. Never commit fan answers or email addresses here.
- Responses are stored by the form service, not by GitHub.
- Email is only collected with an unticked consent box. Use those addresses only for what the box says.
- Check the form service's free limits and where it stores data before launch.

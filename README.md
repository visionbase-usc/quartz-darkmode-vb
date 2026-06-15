# quartz-darkmode-vb

VISION BASE fork of [`quartz-community/darkmode`](https://github.com/quartz-community/darkmode).

**Only change:** the site **defaults to the dark ("night") theme** when a visitor has
no saved preference, instead of following the OS `prefers-color-scheme`. The light/dark
toggle still works and the choice is remembered in `localStorage`.

See `src/components/scripts/darkmode.inline.ts`.

Used by [`visionbase-usc/vision-base-quartz`](https://github.com/visionbase-usc/vision-base-quartz).

---

Adds a dark mode toggle button that switches between light and dark themes. MIT licensed.

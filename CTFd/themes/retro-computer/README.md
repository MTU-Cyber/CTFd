# CyberCTFHub retro computer theme

A standalone CTFd participant theme based on the bundled `core` theme. It uses the CyberCTFHub logo palette and keeps CTFd's page templates and JavaScript flows.

It supports light and dark palettes through CTFd's built-in theme toggle. The chosen mode is saved by CTFd in the browser and defaults to the operating system preference.

## Enable

Select **retro-computer** in **Admin Panel → Config → Theme**. This only changes the participant-facing theme; CTFd's admin panel has its own theme.

The folder is mounted into the running local CTFd container by `docker-compose.yml`. A deployment that does not mount this checkout must include `CTFd/themes/retro-computer/` in its image or volume.

## Edit

- `static/css/retro-theme.css`: stylesheet served by CTFd
- `assets/img/emblem.png`: source logo emblem cropped from the reference logo in `dev-temp`
- `static/img/emblem.png`: served emblem
- `templates/base.html` and `templates/components/navbar.html`: desktop frame and navigation
- `assets/` and `static/`: complete core theme sources and built assets, copied so the theme does not depend on a core-theme fallback

Edit `static/css/retro-theme.css` directly. `yarn build` rebuilds the standard CTFd assets and copies the emblem into `static/`.

# NowWeather

NowWeather is retired as a page (December 2026) and the repo no longer serves one: `/NowWeather/` is a 404. Current conditions live on the [Standard Weather home page](https://standardweather.net/#now).

This repo still collects lightning: `collect_glm.py` summarizes NOAA GOES Geostationary Lightning Mapper files into `site/data/glm.json` every ~5 minutes (`.github/workflows/pages.yml`). The home page's "Storms now" tile and the status page read it from `/NowWeather/data/glm.json`, so keep the workflow running.

Pushing to `main` deploys `site/` (only `data/glm.json`) to GitHub Pages.

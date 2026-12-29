# Profile maintenance

## Statistics

README embeds committed statistics images to avoid broken GitHub image proxies when an external renderer fails. Run `python -m unittest discover -s tests -v` and `python scripts/refresh_cards.py` to validate and refresh them. The daily **Refresh profile cards** workflow does the same. Existing images and successful timestamps are retained if a provider returns an error. The activity graph provider currently returns HTTP 402, so its image remains an older snapshot.

## Spotify connection

Source: https://github.com/EricN2907/spotify-github-profile-ericn

The Spotify widget is connected again after replacing the refresh token and deploying the updated Production environment. The endpoint was verified to return HTTP 200 and a valid music SVG. Earlier diagnostics identified `invalid_grant`; that error alone did not establish why the previous token was rejected.

README embeds the standalone Spotify widget below the Discord/Lanyard card. Music is fetched directly from Spotify, independently of Discord presence. With `show_status=true`, the widget distinguishes current playback from a recently played track. Clicking it opens `/redirect` to the track. GitHub's image proxy may delay image updates; this is not a continuous live player.

If authentication fails again, check safe token-refresh diagnostics in Vercel. Keep `SPOTIFY_CLIENT_ID`, `SPOTIFY_SECRET_ID` (or `SPOTIFY_CLIENT_SECRET`) and `SPOTIFY_REFRESH_TOKEN` (or `REFRESH_TOKEN`) associated with the same app. Preferred variable names take precedence over aliases. Save changes for Production and create a new deployment. Never put credentials in source, screenshots, logs, or chat.

## Snake colors

`.github/workflows/snake.yml` sets five contribution colors. The first is the zero-contribution color, made brighter for both light and dark themes. This changes the generated snake only, not contribution counts or GitHub's built-in calendar. Options follow https://github.com/Platane/snk#usage .

## Holiday edition and commit dates

The profile uses a slate and indigo palette. The Tết footer is a self-contained SVG. The Profile Views badge uses the existing Komarev counter for `EricN2907` directly so it can update independently of the daily statistics workflow.

The original holiday edition was implemented on **2026-12-20**. At the owner's request, its feature commits use earlier author dates for contribution-calendar placement; committer dates retain the actual time of work. The author dates are not a historical work log.

# Profile maintenance

## Statistics

README embeds committed statistics images to avoid broken GitHub image proxies when an external renderer fails. Run `python -m unittest discover -s tests -v` and `python scripts/refresh_cards.py` to validate and refresh them. The daily **Refresh profile cards** workflow does the same. Existing images and successful timestamps are retained if a provider returns an error. The activity graph provider currently returns HTTP 402, so its image remains an older snapshot.

## Spotify connection

Source: https://github.com/EricN2907/spotify-github-profile-ericn

The deployed `/api` endpoint returns HTTP 401. Its SVG reports a Spotify token endpoint HTTP 400. In `api/spotify.py`, `SpotifyTokenManager._refresh_token()` fails before fetching playback; `api/orchestrator.py` turns that error into an SVG response. The generic error does not establish whether the refresh token was revoked or app configuration mismatches.

In the Vercel project, check that `SPOTIFY_CLIENT_ID`, `SPOTIFY_SECRET_ID` (or `SPOTIFY_CLIENT_SECRET`) and `SPOTIFY_REFRESH_TOKEN` (or `REFRESH_TOKEN`) belong to the same Spotify app and authorized account. If needed, reconnect the account and update the refresh token through the project's private environment-variable interface. Never put credentials in this README, commits, logs, or chat.

After the deployed endpoint returns a valid music SVG, replace `./assets/spotify.svg` in README with `https://spotify-github-profile-ericn.vercel.app/api?background_color=282a36&border_color=44475a&show_status=true` (escape ampersands as `&amp;` in HTML). Update the alt text and use `/redirect` for the surrounding link. The temporary status card intentionally claims no song or playback state.

## Snake colors

`.github/workflows/snake.yml` sets five contribution colors. The first is the zero-contribution color, made brighter for both light and dark themes. This changes the generated snake only, not contribution counts or GitHub's built-in calendar. Options follow https://github.com/Platane/snk#usage .

## Holiday edition and commit dates

The Christmas header and Tết footer are self-contained SVGs. The statistics keep their validated data and use a green/gold palette; Discord and the music connection status remain visible.

This holiday edition was implemented on **2026-12-20**. At the owner's request, its feature commits use earlier author dates for contribution-calendar placement; committer dates retain the actual time of work. The author dates are not a historical work log.

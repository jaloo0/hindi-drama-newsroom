# Drama newsroom pipeline

Headlines -> Hindi script (Gemini) -> voice and subtitles (edge-tts) -> 1080p video (FFmpeg) -> YouTube.

## Setup
1. Create a **private** repo and add these files, including `.github/`.
2. Rotate your Google OAuth client secret and refresh token (the old ones were shared in chat).
3. Settings > Secrets and variables > Actions > Secrets:
   `GEMINI_API_KEY`, `YT_CLIENT_ID`, `YT_CLIENT_SECRET`, `YT_REFRESH_TOKEN`
4. Actions > drama-pipeline > Run workflow (pick a show, dry run on). Download the artifact and watch it.
5. Run again with dry run off. The video uploads as private.

## Schedule (daily)
| PKT | Show |
|---|---|
| 09:17 | TV Serial Trending |
| 13:07 | Vasudha |
| 13:37 | Tum Se Tum Tak |
| 14:07 | Ganga Mai Ki Betiyan |
| 14:37 | Yeh Fitoor Tera |
| 20:17 | Oh Humnava Tum Dena Saath Mera |
| 21:17 | Dil Ki Bewafaiyaan |
| 21:47 | Yeh Rishta Kya Kehlata Hai |
| 22:17 | Anupamaa |

Evening slots follow StarPlus air times (8:00, 9:00, 9:30, 10:00 PM IST). The afternoon slots are news windows, not air times. GitHub may start scheduled runs late. Edit `shows.json` and the workflow to add or remove shows.

## Going public
- API uploads from unaudited Google Cloud projects are locked to private. Request the
  YouTube API compliance audit, then set the Actions *variable* `UPLOAD_PRIVACY` to `public`.
  Setting the OAuth screen to "In production" does not replace the audit.

## Your content
- `assets/<show>/`: only images you made or are licensed to use.
- `notes/<show>.txt`: your own take, added to the script. Update or delete it often.
- Monetization is not guaranteed: templated, mass-produced uploads can be refused.

Private repos have a monthly limit on free Actions minutes; check usage after the first runs.

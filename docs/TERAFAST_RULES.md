# TeraFast Play — Category & Media Rules (source of truth)

## Categories
- **Midnight** = long adult features (~1h+), real films, full JAV codes (HBAD/JUL/…). Not short clips.
- **Uncut Short Film** = story/short porn under ~1h (web uncut, short VivaMax episodes under ~50m).
- **Movie** = non-adult only.
- **Porn Vids** genres = Desi, English, Russian, Chinese, Indonesian, Japanese short clips.
- Kids = never adult content.

## Duration moves
- Uncut ≥55 min → Midnight
- Midnight <50 min (except known full features like Hypnotized) → Uncut Short Film

## TMDB images
- Prefer **backdrop** with language: tl → en → ko → ja → zh → hi → ru → …
- URL form: `https://media.themoviedb.org/t/p/w1000_and_h563_face{path}`
- Set **both** `thumb` and `landscape` to that landscape URL for search cards.
- Do **not** set vertical poster as thumb.
- If no language-tagged backdrop exists → leave empty (do not use xx-only unless forced).

## 8upload rename prefixes
- mov_ Movie | mid_ Midnight | s_ Series | anms_ Anime | uc_ Uncut | pv_desi_ / pv_ru_ …

## Stream APIs
- Worker: POST movie-proxy.../terabox + X-Practice-Key
- freeteraboxdownloader.com/api/extract
- apiwala.teradownloader.pro/web/api/terabox

## Repo
- Production: mdnazmul582379/Site-Check → data/video.json

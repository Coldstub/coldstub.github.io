# ripwned.link

The ripwned Brain: entry point and knowledge index. Research and write-ups live at
https://ripwned.rip; founded and maintained by @coldstub.

Single-file page. No build step, no dependencies.

## Edit

- identity / manifesto: `index.html` → `#whoami`, `#manifesto` (the shell's `whoami` and
  `cat manifesto.txt` clone these, so edit them once)
- links: `index.html` → `<ul class="links">` (pad with spaces so descriptions start at column 19)
- colors / spacing: `index.html` → `:root` (Matrix Balanced: green = prompt / cursor only)
- font: IBM Plex Mono, self-hosted latin subset `fonts/` (OFL). Japanese (`:lang(ja)`) uses
  IBM Plex Sans JP, subset to the kana ふゆのりつ only (unused right now, so never downloaded) —
  if Japanese text comes back, re-fetch the subset (Google Fonts css2 `&text=`) and update `unicode-range`.
- background art: none. `art.webp` (from Coldstub-Blog `art.png`) is kept in the repo but is not
  referenced by `index.html` or `og.html`. To bring it back, restore the `.art` layer from git history.
- shell commands: `index.html` → `commands` in the script
- OG image: edit `og.html`, then re-render `og.png`:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --screenshot="$PWD\og.png" "file:///$($PWD -replace '\\','/')/og.html"
```

## Local preview

```sh
python3 -m http.server 8000   # open http://localhost:8000
```

## Deploy (GitHub Pages)

Repo `Coldstub/coldstub.github.io`, `main` at root. Push to `main` and Pages rebuilds.
`CNAME` maps it to https://ripwned.link (DNS on Cloudflare, DNS-only).

## Rules

- `main` is always deployable; unfinished work stays on a branch.
- One TODO item per session; update `TODO.md` before stopping.
- No docs beyond README + TODO. Git log is the changelog.

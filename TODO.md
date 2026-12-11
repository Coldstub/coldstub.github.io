# TODO

## Last session

- 2026-11-26 — tokens synced to blog Style_Guide_v2; real hrefs for github / telegram / soundcloud (old `n3koraana` was 404) + [contact]; OG image; GhostBg layer; shell input (`help` / `ls` / `open` / `whoami` / `clear`). Deployed to https://coldstub.github.io/. Then: dropped [blog] placeholder (shortcuts 1–4), kana name + `:lang(ja)` font, tagline "reverse engineer · security researcher", animation types only the first `whoami` (once per session; links visible ~0.4s), background geometry moved right of the text column (≥1100px only), OG image re-rendered. Resume: blog link.
- 2026-11-27 — ported 0002-matrix-balanced.patch by hand (its base commit — pure-Matrix palette + `art.webp` — never landed here): Matrix Balanced tokens; IBM Plex Mono self-hosted; name = kana + romaji only; [discord] added as 4, [contact] → 5; background lines kept, recolored green (no `art.webp` yet); OG image re-rendered. Resume: blog link; art.webp if wanted.
- 2026-11-27 — art.webp from Coldstub-Blog art.png (1000px grayscale, 44 KB), replaces the background lines (≥1100px, right of text, fades left/bottom); kana in IBM Plex Sans JP (2 KB subset); OG image re-rendered with art. Resume: blog link.
- 2026-11-29 — intro types both commands at 55 ms/char (`whoami` → output → 240 ms → `cat links.txt` → links); links visible at ~1.4 s (1 s rule dropped by choice). Phone + runtime event tests passed. Resume: blog link.
- 2026-11-29 — shell: `cat [file]` (links.txt; missing file → stderr `cat: x: No such file or directory`; no file → reads stdin, echo + stdout per line, ^D ends / ^C cancels, tappable [^D] on touch); `open` errors → `No such site or link.` / usage; help, links and ls copy/paste as aligned plain text (no CSS grid). 0002 patch file deleted. Resume: blog link.
- 2026-12-08 — character art set aside: `.art` layer and `--art-opacity` removed from `index.html`, art removed from `og.html`, `og.png` re-rendered without it. `art.webp` stays in the repo, unreferenced. Blog is live at https://ripwned.rip. Resume: blog link.
- 2026-12-08 — [blog] back as entry 1 → https://ripwned.rip/ ("writeups, notes · ripwned.rip"); other links renumbered 2–6; hint now "press 1–6"; help example is `open blog`; `[blog]` added to `og.html` and `og.png` re-rendered. Checked at 1280 and 320: columns aligned, `ls` lists blog, no horizontal scroll. Resume: backlog.
- 2026-12-09 — page reworked from personal intro into the ripwned Brain: `ripwned@lab`, window bar "ripwned.link — brain", `whoami` = ripwned / knowledge hub, new `cat manifesto.txt` step (also a shell file), links = research · github · telegram · discord · maintainer (1–5; soundcloud dropped, [contact] → [maintainer] @coldstub → t.me/imwfso); OG image re-rendered. Intro now types 3 commands (~2.5 s to links). Resume: backlog.
- 2026-12-10 — [maintainer] and the "Founded and maintained by @coldstub" link now → https://x.com/Coldstub (was t.me/imwfso); "— brain" dropped from `<title>`, window bar and `og.html`; `og.png` re-rendered. Then: link descriptions shown on phones (<480px) on their own line under the bracket — alignment spaces moved into `.pad`, hidden there. Resume: backlog.

## Now (MVP)

- [x] add [blog] back once the blog is live (removed rather than left as a dead `#` link), then renumber the 1–N shortcuts and the hint text — https://ripwned.rip/, shortcuts 1–6
- [x] fill real hrefs: github, telegram (t.me/ripwned), discord, maintainer (x.com/Coldstub)
- [x] deploy to GitHub Pages — live at https://ripwned.link/
- [x] test: phone on 4G, every link opens
- [x] test: JS disabled, links still visible

## Backlog — pick one per weekend, any order

- [x] OG image (1200×630) for Telegram / Discord link previews — `og.png`, source `og.html`
- [x] custom domain: ripwned.link (CNAME file; DNS on Cloudflare, DNS-only)
- [x] background layer: ~~inline SVG geometry~~ → character art `art.webp` (neutral grayscale)
- [x] fake shell input: `help` / `ls` / `open <name>`
- [ ] Discord presence via Lanyard (user ID 1574971631200243784; account must join the Lanyard server)
- [ ] view counter via Cloudflare Workers + KV (only backend item)

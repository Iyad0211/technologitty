# Technologitty تكنولوجيتي — website

Live: https://iyad0211.github.io/technologitty/

Static site (GitHub Pages). `index.html` renders everything from `posts.json`.
Article URL: `?p=<YouTube video id>`.

## Adding a daily article
Prepend one object to `posts.json` (newest first is not required; the page sorts by date):

| key | meaning |
|---|---|
| v | YouTube video id (11 chars) — the video is embedded at the top |
| d | date `YYYY-MM-DD` |
| t | `news` or `tip` |
| ar / en | Arabic and English titles |
| lead | opening paragraph (Arabic) |
| steps | list of steps (tips) |
| facts | list of key details (news) |
| prompt | prompt to copy (tips, optional) |
| note | caution / tip box (optional) |
| q | question to the audience (optional) |
| src | source line (news, optional) |
| enp | English paragraph |

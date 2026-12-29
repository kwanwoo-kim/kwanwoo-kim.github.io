# kwanwoo-kim.github.io

Personal academic website of Kwanwoo Kim, built with the
[Hugo Blox Academic CV](https://github.com/HugoBlox/theme-academic-cv) template.
It is published to https://kwanwoo-kim.github.io by GitHub Actions on every push to `main`.

## Where to edit things

| What | File |
| --- | --- |
| Name, role, bio, links, education, experience, skills, awards | `data/authors/me.yaml` |
| Profile photo | `assets/media/authors/me.jpg` (replace the file, keep the name) |
| Homepage sections (order, titles, Conferences & Press list, contact) | `content/_index.md` |
| Publications (one folder each) | `content/publications/<name>/index.md` |
| Projects (one folder each, with its images and clips) | `content/projects/<name>/index.md` |
| Experience page layout | `content/experience.md` |
| Top menu | `config/_default/menus.yaml` |
| Site title, colors, analytics, footer | `config/_default/params.yaml` |

To add a publication, copy one of the folders in `content/publications/`, rename it, and edit the
front matter. A `featured.jpg` placed in the folder becomes its thumbnail. You can also add an
`abstract:` and the exact publication date.

To add a "Download CV" button, put your CV at `static/uploads/resume.pdf` and uncomment the
`button:` lines in `content/_index.md`.

Each project folder holds its `index.md`, its images, and its animations. Images go in with
`![Alt text](slide-2.png)`. Animations are MP4 files (converted from GIFs, about a tenth of the
size) shown with `{{< clip src="overview.mp4" alt="Alt text" >}}`, which plays them muted and
looping like a GIF. To convert a new GIF:

```bash
ffmpeg -i in.gif -an -c:v libx264 -crf 25 -pix_fmt yuv420p -vf "scale='min(1280,iw)':-2" -movflags +faststart out.mp4
```

`featured.png` / `featured.jpg` in a project folder is its thumbnail for link previews and card
views (`image: preview_only: true` keeps it off the project page itself).

You can edit any file directly on github.com (open the file, click the pencil icon, commit), or
press `.` on the repository page to open a full editor in the browser. The site rebuilds in about a
minute; progress shows in the **Actions** tab.

## Preview on your own computer (optional)

Requires [Hugo extended](https://gohugo.io/installation/) (see `hugoblox.yaml` for the version),
Go, Node.js and pnpm.

```bash
pnpm install
hugo server
```

Newer Hugo releases than the pinned one (0.172, for example) refuse to run Tailwind unless it is
allowed. With one of those, start the preview with:

```bash
HUGO_SECURITY_EXEC_ALLOW='^((dart-)?sass|go|git|node|postcss|tailwindcss)$' hugo server
```

## Local fix

`layouts/_partials/functions/build_links.html` overrides one theme file to fix a crash
("assignment to entry in nil map") on pages that have `links`. Delete it once the Hugo Blox theme
fixes this upstream.

`layouts/_partials/views/card.html` overrides the theme's card view so reading time can be switched
off (the theme turns `show_read_time: false` back into true). Delete it once that is fixed upstream.

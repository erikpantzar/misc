# misc

Grab bag of one-off static pages, served via GitHub Pages.

Each page lives in its own folder as `index.html`, so it gets a clean URL:

| Page | URL |
| --- | --- |
| Octane Racing 2.0 — #general-chat stage report | https://erikpantzar.github.io/misc/octane-chat-report |
| Toxic Table Tennis — Stage Report | https://erikpantzar.github.io/misc/toxic-table-tennis |
| From developer to AI builder — talk draft, script and rehearsal coach (work in progress) | https://erikpantzar.github.io/misc/work-in-progress |
| Sim rig challenge — shifter and handbrake mounting (Excalidraw) | https://erikpantzar.github.io/misc/sim-rig-challenge |
| Context is the job — talk deck with speaker notes | https://erikpantzar.github.io/misc/talks/context |
| RBR Runby–Kairo — drive the stage route in Google Street View | https://erikpantzar.github.io/misc/rbr-streetview-runby-kairo |
| Making a voice: what you actually need — voice models, cloning and training guide | https://erikpantzar.github.io/misc/voice-models |
| Short stories — eleven draft stories from Varo Tesk and beyond | https://erikpantzar.github.io/misc/stories |

Pages here are set to `noindex, nofollow` and the repo root carries a
blanket-disallow `robots.txt` — the URLs work when shared, but search
engines are asked to stay out.

## Adding a page

```sh
mkdir my-page
cp /path/to/thing.html my-page/index.html
git add my-page && git commit -m "add my-page" && git push
```

Live at `https://erikpantzar.github.io/misc/my-page` a minute or two later.

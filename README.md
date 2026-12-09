# Achroma Browser

A whole web browser and proxy in one page. Tabs, bookmarks, saved sessions and a
proxy that works, with a **Wisp relay you can serve from your own domain**.

<br>

![Node](https://img.shields.io/badge/node-20%2B-5b21b6?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-7c3aed?style=for-the-badge)
![License](https://img.shields.io/badge/license-GPL--3.0-06b6d4?style=for-the-badge)

<br>

## What this is

Achroma is a static unblocker: one HTML page that is the browser UI, one service
worker (`sw.js`) that fetches and rewrites every page, and one small Worker
(`wisp-relay/`) that keeps the transport on a name the school network already
reaches. It is built from the same proxy engine as Knoiren Browser, with the
Achroma look and start page.

All of the browser works with no server of its own:

- **Tabs**: new, close, reopen closed (`Ctrl/Cmd+Shift+T`), pin, drag to reorder
- **Address bar**: URL or search, suggestions, back / forward / reload
- **App shortcuts**: YouTube, Discord, Google, Spotify, Instagram, Khan Academy,
  each opened through the proxy
- **Linkgen**: turn any site into a shareable proxied link
- **Bookmarks bar**: star a page, bookmarklets run inside the page
- **Per-site cookies and sessions**, and a control to sign out of one site
- **Mute per tab**, with mute memory per site
- **Settings**: relay, page-load limit, background motion, launcher copy, mute
  list and cookie manager
- **Close warning** and a start page that looks like a classroom site

## Layout

```
achroma-browser/
├── index.html      Whole UI, in one file
├── sw.js           Main proxying logic (Peekaboom)
├── vendor/         libcurl.js + libcurl.wasm, served from this host
├── open.svg        Launcher: opens the UI and installs sw.js
├── wisp-relay/     Cloudflare Worker that serves the relay on your domain
├── serve.js        Zero-dependency local static server
├── _headers        Cache and MIME rules for Cloudflare Pages
└── vercel.json     The same rules for Vercel
```

## Run it

```bash
npm start            # http://localhost:3000
```

Or open it from any static host. The service worker needs `http://localhost` or
HTTPS, so opening `index.html` from disk does not work.

Static hosts that fit:

- **Cloudflare Pages**: connect the repo, build command empty, output `/`.
  `_headers` is applied.
- **Vercel**: import the repo, framework preset "Other", output `/`.
  `vercel.json` is applied.
- **GitHub Pages**: works, but the repo must be served at the domain root or the
  page must be opened through `open.svg` (relative paths and the worker scope
  follow the path).

## Make the proxy work on a filtered network

The browser dials one WebSocket: the Wisp relay. The default is the public
`wss://anura.pro/`. A network that blocks that name leaves the page loaded and
every site in it broken. Two steps fix that:

1. Deploy the relay Worker, so the relay answers on the site's own registrable
   domain:

   ```bash
   cd wisp-relay
   npx wrangler deploy
   ```

   Put your site's domain in `routes` first:

   ```jsonc
   "routes": [{ "pattern": "wisp.example.com", "custom_domain": true }]
   ```

   Change `WISP_UPSTREAM` to forward to another relay if you use one.

2. Open the site. On load the UI probes `/wisp/` on its own host and
   `wisp.<your-domain>`; the first that answers a Wisp handshake becomes the
   default and appears in **Settings → Wisp relay** as *This site*. A saved
   relay that is one of the public ones gives way to it. No setting to change.

If you host the page on a subdomain, the relay goes on `wisp.` of the same
registrable domain: `browse.example.com` needs `wisp.example.com`.

## Configuration

Everything is optional:

| Setting | Default | What it does |
| --- | --- | --- |
| Wisp relay | auto, else `wss://anura.pro/` | the socket every fetch travels through |
| Page-load limit | 50 per 5 minutes | keeps a runaway page from hammering the relay |
| Start muted | off | new tabs start silent |
| Background motion | on | the animated backdrop |

The relay Worker reads one variable, `WISP_UPSTREAM`, and one optional
`ALLOW_ORIGIN` (comma separated, or `*`) for local development. Without it only
the site's own origin, or a sibling host on the same registrable domain, may
use the relay.

## Notes

- **Security**: in this static build the proxied pages and the browser UI share
  one origin. The injected runtime separates them; the browser does not. Treat
  it as a compatibility proxy, not a security boundary.
- **Sign-in**: Google and some other providers refuse OAuth in an embedded or
  proxied browser. Use email/password or app passwords where offered.
- **DRM video** (Netflix, Spotify, many YouTube videos) cannot work through a
  proxy. Ordinary HTML5 video and audio do.
- **Achroma's server features**: the original site's games library, movies,
  music, AI chat, chat rooms, VMs and account sync run on its own servers and
  API. They are not part of this repo, and this build does not fake them. It
  keeps the browser, the proxy and the launcher, which are what can work from
  static files.

## Credits

The proxy engine is Peekaboom, as shipped in
[Knoiren Browser](https://github.com/NOTAM-bobk/knoiren-browser). libcurl.js and
libcurl.wasm are part of that engine. The UI and this build are GPL-3.0.

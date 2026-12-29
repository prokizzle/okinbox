# OkInbox

A small desktop app from 2016–2017 for clearing out an OkCupid inbox in bulk. It wraps the OkCupid website in an Electron window, counts the kinds of messages that pile up, and deletes a whole kind with one click.

> **Archived and no longer working.** OkCupid has changed its site many times since 2017. OkInbox finds messages by the old page's CSS classes and placeholder image, so it doesn't work against the current site. The code is here for reference.

## What it did

You logged in to OkCupid inside the app. A panel beside the site showed counts for four kinds of message, each with a **Delete All** button and an **Auto-delete** switch:

| Kind | How it was recognized |
|---|---|
| No photos | The sender's thumbnail was OkCupid's placeholder image |
| Match notices | The preview line said "it's a match" |
| Weak openers | The preview line contained "hi", "hey", "what's up" or a similar greeting |
| Replied to | Threads OkCupid marked as replied to |

With Auto-delete on, the app deleted that kind again whenever new messages of it arrived. Deletions were spaced a second apart, through OkCupid's own delete links.

A command bar added **Load More**, **Refresh**, **Next Message** (open the next unreplied thread) and **Not Interested** (hide or pass on the open profile). The app also kept the inbox loaded by scrolling and reloading the page on a timer.

## How it worked

- `main.js` starts Electron and opens `index.html`.
- `src/components/` is the React UI (written with `React.createClass`), compiled by Babel into `lib/`.
- `src/scripts/inject.js` runs inside the OkCupid page through a `<webview>` preload. It reads the inbox, sends counts to the UI over Electron IPC, and clicks delete links when told to.

## Running it

It needs a 2017-era toolchain (Electron 1.4, Babel 6), and it won't work against today's OkCupid site.

```bash
npm install
npm run build   # compile src/ into lib/
npm start
```

## Known limits

- **Weak openers matched loosely:** a preview counted if it merely *contained* a greeting, so "hi" also matched words like "this". Use Delete All on that kind with care.
- **No undo:** deleted messages were gone from OkCupid.
- **Unofficial:** it automated the website. OkCupid never offered an API for this.
- `package.json` still carries the name and metadata of the Electron quick-start it was built from.

## License

The repository's `LICENSE.md` is the CC0 1.0 dedication that came with the Electron quick-start template.

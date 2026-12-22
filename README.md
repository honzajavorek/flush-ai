# flush-ai 🚽
Bookmarklet which deletes all your AI chat sessions except the pinned ones.

Click the button while in an AI chat interface and it goes through your past sessions and deletes them all, except the pinned ones. Supported chats: ChatGPT (incl. Codex tasks), Claude, Claude Code.

**Install:** open https://honzajavorek.github.io/flush-ai/ and drag the button to your bookmarks bar.

**Extension (Chrome), if you prefer it over the bookmarklet:** download [flush-ai-extension.zip](https://honzajavorek.github.io/flush-ai/flush-ai-extension.zip) and unzip it, or build it yourself with `npm install && npm run build` (the folder is `dist/extension`). Then open `chrome://extensions`, turn on Developer mode, click **Load unpacked** and pick the folder. Pin the icon, or set a shortcut at `chrome://extensions/shortcuts`. After rebuilding, click the reload icon on the extension's card. Don't delete the folder while the extension is in use.

## How it works

- Runs in the page and uses the chat's own internal API with your logged-in session.
- **Claude:** lists all chats, keeps starred ones, deletes the rest.
- **Claude Code:** run it on claude.ai/code. Lists all sessions including archived ones, keeps pinned ones, deletes the rest.
- **ChatGPT:** lists all chats and Codex tasks, keeps pinned ones, deletes the rest.
- Asks for confirmation first, then deletes one by one (800 ms apart) and shows a summary. Details are logged to the browser console.
- Deletion can't be undone.

## Development

Edit `src/flush-ai.js`. On push to `main`, GitHub Actions minifies it into a bookmarklet and publishes a page with a draggable link to GitHub Pages.

Build locally with `npm install && npm run build`, then open `dist/index.html`.

One-time setup: in the repo **Settings → Pages**, set **Source** to **GitHub Actions**.

# Super Designer

A browser tool that generates full-page HTML and Tailwind CSS designs from a text prompt and refines them in a chat.

**Live demo:** https://super-designer-one.vercel.app

## What it does

- Generates a complete, self-contained HTML page with Tailwind CSS from a prompt, using Claude through your own Anthropic API key.
- Refines the current design over several chat turns, so you can ask for changes instead of starting again.
- Offers a gallery of 25 starting points: four visual styles plus page templates such as landing pages, dashboards, pricing pages, onboarding flows and UI component sets.
- Previews the design at mobile (375 px), tablet (768 px) and desktop widths.
- Copies the HTML, downloads it as a file or opens it in a new tab.

## How it works and where your data goes

The app is a static front end. There is no server of ours and no database.

- Your prompt, the chat history of the open design and the current HTML are sent from your browser directly to the Anthropic API (`api.anthropic.com`) with your own API key. Anthropic processes that request under your account and its own terms.
- Your API key is stored in your browser's `localStorage` (key `agenticsis_super_designer_api_key`) and is sent only to Anthropic. Anyone with access to your browser profile can read it, so use a key with a spend limit and remove it on shared computers.
- Designs and chat history are held in memory in the open tab. They are not saved: refreshing or closing the tab erases them, so download what you want to keep.
- The preview runs in a sandboxed iframe. The generated pages ask the browser to load Tailwind CSS (cdn.tailwindcss.com), Lucide icons (unpkg.com), Google Fonts and, sometimes, placeholder images (placehold.co). Those third parties therefore see a request from your browser when you preview a design. The same applies when you open the downloaded file.
- The repository contains no analytics code.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # type-check and production build into dist/
npm run preview  # serve the production build
```

No environment variables are needed: the key is entered in the app. Node.js 18 or newer is recommended.

## Stack

React 19, TypeScript, Vite, Tailwind CSS, lucide-react. Calls the Anthropic Messages API directly from the browser.

## Limitations

- Needs your own Anthropic API key; each generation or refinement costs tokens on your account. The model (`claude-sonnet-4-6`) is hard-coded and output is capped at 16,384 tokens, so very large pages can be cut off.
- The output is a single static HTML file that relies on CDN scripts. It is a design starting point, not production code with components, state or accessibility testing.
- Because the chat history is sent with every request, long sessions get slower and more expensive.
- There are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).

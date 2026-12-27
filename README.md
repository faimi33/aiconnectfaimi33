# Swahili Phrasebook

A one-page Swahili phrasebook with an AI chat, built with [AI Connect](https://github.com/tensorpass/aiconnect).

The chat runs on the visitor's own AI account, so the page has no server and no API key.

## How it works

- `PHRASES` is a list of English and Swahili phrases inside `index.html`.
- The same list fills the table on the page.
- The chat gets one tool, `search_phrases`, through the element's `tools` property. When a visitor asks a question, the AI calls the tool, the page searches the list, and the AI answers from the result.

## Run it

1. The site key in `index.html` works on https://faimi33.github.io and on localhost. For another domain, create your own at https://plan.tensorpass.app/sites.
2. Serve the folder, for example `python3 -m http.server 8000`, and open http://localhost:8000.
3. Open the chat and ask "How do I say thank you?"

## Built with

- `@tensorpass/aiconnect-elements` (Web Components), loaded from jsDelivr
- Plain HTML and JavaScript, no build step

# AI Connect Study Buddy

A small static page that adds an AI study-buddy chat with [TensorPass AI Connect](https://github.com/tensorpass/aiconnect). Visitors connect their own AI account, so this site needs no API key or backend.

## Run it

Open `index.html` in a browser, or serve this folder with any static file server. If prompted, connect with the AI Wallet extension or the TensorPass app.

## How it works

`index.html` loads the AI Connect web-components bundle from jsDelivr and places an `<aiconnect-chat>` element with a study-buddy system prompt. Try asking it to explain a topic, turn notes into flashcards, or quiz you one question at a time.

## Next steps

- Add subject-specific starter prompts.
- Test the connect flow on mobile.

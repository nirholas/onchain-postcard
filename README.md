# Onchain Postcard

Onchain Postcard is a static browser tool that wraps a text you write in a SHA-256 hashed JSON envelope (the text under `content`, plus a fixed `render` label and a `createdAt` timestamp) and shows the envelope size against the 4,096-byte Solana transaction v1 limit.

Open it at https://nirholas.github.io/onchain-postcard/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it has no postcard layout. There are no message, sender or place fields: all of it is one free-text string. Nothing is signed. The only timestamp is `createdAt`, the time your browser generated the preview, not a block time. Nothing is posted anywhere.

## What it does

1. You edit a text box. Any text. The default is a one-sentence placeholder (a "tiny monochrome artifact about being early"), not a postcard.
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`art`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and `render: "svg-or-data-uri"`, a fixed label (nothing is rendered or previewed), and `content`, your trimmed text included whole.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `onchain-postcard-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not lay out a postcard, sign a message, or post anything to a chain. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/onchain-postcard
cd onchain-postcard
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Onchain Postcard?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores a message under `content` in a SHA-256 hashed JSON envelope and shows how it sizes against the Solana transaction v1 and legacy limits.

### Does it have sender, place or message fields?

No. The envelope has `content` (your whole text), `render`, `createdAt`, `contentHash`, and a few fixed header fields. If you want a sender or a place recorded, write it into the text.

### Is the postcard signed?

No. The code never asks a wallet to sign. Connect wallet only connects and reports whether the wallet supports v1 transactions. The output carries no signature and no wallet address.

### What is the timestamp in the JSON?

`createdAt` is the browser clock at the moment the preview was generated (the page also generates one on load). It is not recorded anywhere, and it is why two runs on the same text give different JSON but the same `contentHash`.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as one `content` string and nothing is parsed, so lines like `From:` or `Place:` have no special meaning.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/onchain-postcard&type=Date)](https://www.star-history.com/#nirholas/onchain-postcard&Date)

<!-- three.ws:growth -->
## Support the project

If onchain-postcard saves you time, **[star it on GitHub](https://github.com/nirholas/onchain-postcard)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=onchain-postcard%3A%20Wrap%20a%20message%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fonchain-postcard) · [Share on Bluesky](https://bsky.app/intent/compose?text=onchain-postcard%3A%20Wrap%20a%20message%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fonchain-postcard) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fonchain-postcard) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fonchain-postcard&t=onchain-postcard%3A%20Wrap%20a%20message%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fonchain-postcard&title=onchain-postcard%3A%20Wrap%20a%20message%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/onchain-postcard` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/onchain-postcard/issues) or [start a discussion](https://github.com/nirholas/onchain-postcard/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/onchain-postcard)](https://github.com/nirholas/onchain-postcard/graphs/contributors)

<!-- /three.ws:growth -->

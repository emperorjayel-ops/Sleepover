# Sleep Over — Open-Source Stack

Created by OPS' Broker
Assembled 2026-11-25 at Jay's direction: pull the best of the family's open-source
code into Sleep Over, survey all open-source help for a stays app, keep every
license with the code, and keep it fast on a Galaxy S9.

Everything vendored lives in `~/workspace/marketplace-apps/sleep-over/vendor/`
with its license in the file header or noted below. Nothing is published.

---

## In the app

| Piece | Version / source | License | Where | What it earns |
|---|---|---|---|---|
| **QR Code Generator for JavaScript** (Kazuhiko Arase) | vendored from the Excalibur Line game project (`vendor/qrcode.js`) | MIT (header in file) | Booking sheet | Builds the payment-slip QR — for BTC it now encodes a proper BIP21 payment request (below); for Counterparty/gold payments, the asset slip. Scanned by the guest's own wallet app. ~57 KB, no network. |
| **GSAP** (GreenSock) | 3.15.1, `vendor/gsap.min.js` | GSAP Standard License — free for commercial use (not OSI; terms at gsap.com/standard-license) | Listing grid | One job only: soft card entrances, disabled on low-power devices and reduced-motion. If it fails to load, the app is unchanged. |
| **Adaptive layer** (family pattern) | From the family's hologram/adaptive work, re-implemented inline | Created by OPS' Broker | Inline script | Runtime device detection (cores / memory / screen / motion preference) driving animation quality — Galaxy S9 and iPhone get a scaled experience, nothing excluded. |
| **Cross-app family sidebar** | The five apps' pop-out rail pattern | Created by OPS' Broker | Header rail | One family: Clear Magic Mall, Spirit, Sleep Over, Excalibur Line, FinSwap, HIIYAH, Dominion Network, PMI God's Eye — one tap away. |
| **Photo handling** (Dominion pattern) | Browser-native Canvas/Image APIs, following Dominion Network's member-upload design | Created by OPS' Broker | Host listing form | Host picks photos; each is resized to ≤1000 px and JPEG-compressed in the browser, then rides with the listing into its gallery. No upload library needed at this size. |
| **Messaging** (HIIYAH style) | In-app member messaging, following HIIYAH / PMI God's Eye member↔admin pattern | Created by OPS' Broker | Messages tab | Guest members ↔ host members, and any member → Administrator, inside the app. |
| **Member / Administrator protocol** | PMI God's Eye / Dominion pattern | Created by OPS' Broker | Member + Administrator tabs | Members on both sides (guests and hosts are members), Jay as Administrator with the back office: approve/suspend listings, all bookings, platform share. |
| **Availability calendar + reviews** | Hand-built on native Date APIs | Created by OPS' Broker | Listing sheet, Trips | Two-month calendar with booked nights marked from live bookings (double-booking is blocked at request time); star reviews from completed stays update listing ratings. |
| **PWA installability** | Web standards: `manifest.json` + `sw.js` service worker | Created by OPS' Broker | App root | Installable, cache-first shell for fast repeat opens and offline shell on phones. |
| **Sleep Over Assistant — local lane** | Hand-built conversational engine over the live catalog | Created by OPS' Broker | Assistant tab | Finds stays by plain words, opens bookings, computes host pricing from live listings, answers platform questions. Always on, offline, free. |
| **Sleep Over Assistant — open-model lane** | **WebLLM** runtime (`@mlc-ai/web-llm`), loaded on member request from CDN | Apache-2.0 (WebLLM / MLC) | Assistant tab | Runs open-weights models (Llama / Qwen / Mistral class) in-browser on WebGPU — the open-source answer to a hosted AI: no paid API, no key, model runs on the member's own device. Wired with WebGPU detection; if the device or network can't carry it, the local lane keeps working. |

## The Bitcoin stack (added 2026-11-25, Jay's direction: "everything from the Bitcoin blockchain that's open source")

Every piece below is open source or an open standard, and every status is stated
plainly: **wired** = working in this build · **staged** = built and verified
against live chain data, exercised outside the sandbox browser · **production
step** = what a live deployment adds, not present (and not faked) here.

| Piece | Source / license | Status | What it does in Sleep Over |
|---|---|---|---|
| **BIP21 payment requests** | BIP21 open standard (Bitcoin Improvement Proposal) | **Wired** | The BTC payment slip's QR is a real `bitcoin:address?amount=…&label=Sleep Over — <stay>&message=…` URI, shown as text under the QR, and the **Open in my wallet** button is that same URI — any standard wallet app opens it with payee and amount filled in. |
| **Esplora API** (chain reads) | Blockstream Esplora — open source (MIT); public endpoint mempool.space (itself open source) | **Wired** (code) — live reads verified from this sandbox by direct API calls and by running the app's own read/build code in Node against live data; the sandbox's headless Chrome cannot tunnel to the egress proxy (`ERR_TUNNEL_CONNECTION_FAILED`), so the in-browser live call itself was not exercised here | **Check payment on chain** (My Trips, BTC bookings): reads the host address's recent transactions, computes what actually arrived and its confirmations against the live tip height, and says plainly whether a payment matching the stay's total is found — real data only, source labeled, and a clear "couldn't reach the chain reader" state instead of guesses. Also feeds UTXO + fee reads to the PSBT builder. Production step: self-host Esplora + Bitcoin Core so even the reader is ours. |
| **BIP174 PSBT hand-off** (member-signed sends) | BIP174 open standard; construction follows the bitcoinjs-lib `Psbt` pattern (bitcoinjs-lib is MIT) — built in-app, no library vendored, so no extra weight | **Staged — verified live in Node** (real UTXO selection, real previous-transaction fetch, real fee estimate → valid PSBT out; unit-checked against BIP173/base58 test vectors). In-browser exercise blocked by the same sandbox browser networking as above | **Prepare unsigned payment (PSBT)** on the booking sheet: the app reads the guest member's own coins via Esplora, selects them, estimates the fee, and builds an unsigned PSBT paying the host. The member imports it into their own wallet (Electrum / Sparrow / BlueWallet class) and signs there. The app never holds keys and never asks for a seed phrase or private key — there is no field for one anywhere in Sleep Over. |
| **Counterparty API** (asset reads) | Counterparty (counterparty-core) — open source; public node `api.counterparty.io:4000` | **Wired** (code) — endpoint and response shape verified live from this sandbox; in-browser live call not exercised (same sandbox browser limit) | PERFECTCERTS and WEALTHTICKET stay as payment choices. **Check my asset balance** (booking sheet) and **Check on Counterparty** (My Trips) read the address's asset balance live from the Counterparty ledger and show it exactly as the ledger reports it. Production step: run our own Counterparty node. |
| **Bitcoin Core** (own node) | Bitcoin Core — open source (MIT) | **Production step** | Not run by this client build: reads come from the public Esplora endpoint. A live deployment runs our own Core node + Esplora backend so the whole read path is ours. |
| **BTCPay Server** (invoicing / payment watching) | BTCPay Server — open source (MIT) | **Production step** | The pattern is already followed client-side (per-booking payment slip + on-chain detection via Esplora). Server-side invoices and automatic payment watching land with BTCPay on our own host at production time. |
| **Gold-backed currency (Alpine)** | — | **Payment choice kept; no explorer read wired** | Gold-backed stays remain bookable. My Trips' Payment details button says plainly that a public explorer read for gold-backed transfers is a production step, and shows no invented chain data. |

## Surveyed and left out — on purpose

| Candidate | Why it's out |
|---|---|
| Three.js / PixiJS / tsParticles / A-Frame (the game's effects stack) | Heavy 3D/particle weight buys a stays app nothing a guest or host can use; S9 performance budget spent on search, photos, and booking instead. |
| Leaflet + OpenStreetMap tiles | Real maps cost network tiles on every view and break offline; stays are found by place search here. Revisit when listings carry real coordinates at scale. |
| Fuse.js (fuzzy search) | The catalog is small; native place/type/guest filtering is instant and weighs 0 KB. Revisit at thousands of listings. |
| flatpickr / date libraries | Native date inputs are accessible, S9-friendly, and already styled; a picker library adds weight without adding a capability. |
| tus / Uppy chunked uploads (Dominion's server pattern) | Built for large files to a server; listing photos are small and browser-compressed in-session. The pattern is the documented upgrade path when a server lands. |
| Hosted AI APIs (any vendor) | Paid, keyed, and against Jay's direction: the AI layer must be free to run. Open models + local lane only. |

## Performance honesty

Total vendored weight: ~130 KB (QR 57 KB + GSAP 73 KB), both deferrable and
failure-tolerant. Everything else is hand-built on native browser APIs.
The app's heaviest cost is host photos, which are capped by in-browser
resizing before they ever render.

Created by OPS' Broker

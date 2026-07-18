---
format: 1920x1080
message: "x402, but the payment is a zero-knowledge proof — pay per call, reveal nothing."
arc: Hook → Problem → Reveal → Mechanism → Proof → CTA
audience: AI-agent builders & x402 / crypto-payments developers
language: en
music: minimal electronic, premium fintech — confident, restrained, low-hype; a quiet pulse, no drops
mix: BGM 5% · SFX 20% (transitions/clicks only) · voice leads
---

## Video direction

- **Palette (from frame.md):** near-black ground `#0A0C10`; off-white `#E8ECF1` for all type, hairlines, the permanent graph-grid, and diagram strokes. **One accent — signal green `#54F0A6`** rationed to the live caption word and exactly four meaning-beats: "valid" (F4), "200 / Paid" (F6), the verify check (F7), "Reveal nothing" (F10). On a green fill, text is `#06140C`. No other hue, anywhere. Graph-paper grid + top/bottom hairlines sit under every frame.
- **Motion grammar + reveal model:** one camera; smooth long-tail settles (`power3` default — never bouncy/overshoot). **VO-paced reveal** — at t=0 only what the narrator is saying enters; every further piece reveals on its spoken cue, weighted into the back ~50%. Hierarchy by size, not weight.
- **Aliveness / holds:** prefer stillness. A settled frame holds; at most a low-amplitude **subtle jitter** (`sine-wave-loop`, low register) or a live SVG internal. No breathing scale-loops, no back-half pans/pushes.
- **Held / breather frames (deliberate):** F7 (titlecard) is a full held read; F3's name-resolve and F10's lockup hold ~1s before settling. Everything else reveals to the VO.
- **Type:** Space Grotesk display/body (size makes hierarchy); JetBrains Mono for code, hashes, on-chain data, and all chrome.
- **Caption band:** all load-bearing content lives in the top ~83%; the bottom ~17% is the karaoke pill (near-black active word on a green block).
- **Negative list:** no second hue; no white-on-green captions; no pasted screenshots / browser chrome / real cursors (except F6's authored terminal reconstruction); no floating bokeh or purple-blue "AI" gradients; no slideshow front-load-then-freeze; no screensaver independent floating; no bouncy/elastic eases.

## Frame 1 — The leak

- scene: Three leaked facts punch in one at a time on the bare grid; a faint ledger line underneath
- voiceover: "Every on-chain payment is public — who paid, how much, what for."
- duration: 4.373s
- poster: 3s
- transition_in: cut
- status: animated
- src: compositions/frames/01-the-leak.html
- type: hook
- persuasion: Pain validation
- beat: exposure → unease
- blueprint: kinetic-type-beats (Reproduce)
- focal: none — authored kinetic typography
- roles: none (typography-only)
- sfx: soft-tick — one dry mono tick as each of the three facts slams in
- asset_candidates: none — authored kinetic typography on the hairline grid

Scene 1 (0.0–1.4s): near-black + grid; the line "Every on-chain payment is public" enters via per-word staggered reveal (`dynamic-content-sequencing`) on a smooth `power3` settle — centered upper-third, ~55% width; a faint mono ledger hairline draws beneath. Rule-of-thirds, off-white only.
Scene 2 (1.4–3.7s): as the VO names them, three facts hard-cut in on a shared percussive beat — "who paid", "how much", "what for" — kinetic beat-slam (`kinetic-beat-slam`), each landing on its own row left-aligned to a mono index (01·02·03); stacked, no overlap with the band.
Scene 3 (3.7–5.0s): all three held; a thin off-white emphasis underline sweeps under "public" (`css-marker-patterns`). Still — subtle jitter only. No green.

narrativeRole: Open cold on the uncomfortable truth — on-chain means in-the-open. No product yet.
keyMessage: On-chain payments expose who, how much, and what for.

## Frame 2 — A trail of every move

- scene: Recognisable leaked fields (WALLET · AMOUNT · ENDPOINT · TIME) accrue and crowd toward the viewer, framed as one agent's repeated calls
- voiceover: "For an agent paying per call, that's a trail of every move it makes."
- duration: 4.181s
- poster: 3s
- transition_in: crossfade
- status: animated
- src: compositions/frames/02-trail.html
- type: pain_point
- persuasion: Pain agitation
- beat: unease → overwhelm
- blueprint: overwhelm-surround (Adapt)
- focal: none — authored typography (repeating ledger rows)
- roles: none (typography-only)
- sfx: none (the accumulation carries it visually)
- asset_candidates: none — authored typography (repeating ledger rows / field chips)

Adapt: keep the close-in-from-all-sides signature, but instead of app logos the SAME leaked-field row repeats and accumulates — one agent's identical calls piling into a trail. No avatar morph.
Scene 1 (0.0–1.6s): grid; a single mono ledger row `[ WALLET · AMOUNT · ENDPOINT · TIME ]` types in dead-center (`discrete-text-sequence`) — one call. Centered, off-white.
Scene 2 (1.6–4.0s): on "a trail of every move," the row duplicates and copies cascade inward from top, bottom, and sides (`center-outward-expansion`, inverted to surround), accumulating into a dense stack of identical rows — density rising, layered depth (3+ rows deep).
Scene 3 (4.0–5.5s): the stack crowds ~70% of the canvas and holds; outer rows fall to a soft depth blur (`depth-of-field-blur`) pressing the eye to the crowded center. Still.

narrativeRole: Agitate — for an autonomous agent the leak compounds into a behavioural trail.
keyMessage: Per-call payments turn into a public trail of an agent's behaviour.

## Frame 3 — Introducing null-402

- scene: The crowd of leaks clears; the wordmark null-402 resolves dead-center with the one-line thesis assembling beneath
- voiceover: "Introducing null-402 — x402, where the payment is a zero-knowledge proof."
- duration: 6.72s
- poster: 3.5s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/03-intro.html
- type: product_intro
- persuasion: Future pacing
- beat: tension → intrigue
- blueprint: kinetic-type-beats (Reproduce)
- focal: none — authored wordmark + tagline typography
- roles: none (typography-only)
- sfx: none
- asset_candidates: none — authored wordmark + tagline typography

Scene 1 (0.0–1.0s): the F2 stack clears (harness zoom-through); bare near-black + grid; a small mono kicker "INTRODUCING" types upper-center (`discrete-text-sequence`).
Scene 2 (1.0–2.6s): the wordmark **null-402** resolves dead-center via a smooth settle (`spring-pop-entrance`, long-tail, no overshoot) at display-hero scale; holds the name ~1s (deliberate held beat).
Scene 3 (2.6–5.0s): the thesis assembles in two cues beneath — "x402," then "where the payment is a zero-knowledge proof" — per-word staggered reveal (`dynamic-content-sequencing`); "zero-knowledge proof" stays off-white (green is reserved). Held read.

narrativeRole: Name the product and its single thesis — the payment becomes a proof.
keyMessage: null-402 replaces the x402 payment with a zero-knowledge proof.

## Frame 4 — Reveal nothing

- scene: Comparison split — left, the four public fields crossed out one by one; right, a single line resolves: a proof that reads "valid" (the one green hit)
- voiceover: "No wallet. No amount. No endpoint — just a proof that says valid."
- duration: 4.608s
- poster: 3.5s
- transition_in: push-slide LEFT
- status: animated
- src: compositions/frames/04-reveal-nothing.html
- type: benefit_highlight
- persuasion: Negative contrast
- beat: intrigue → relief
- blueprint: comparison-split (Adapt)
- focal: none — authored split layout
- roles: none (typography-only)
- sfx: strike-tick — a dry tick on each of the three cross-outs; a soft confirm on "valid"
- asset_candidates: none — authored split layout; "valid" in accent green

Adapt: keep the two-panel split + mirrored book-open entry + inner-edge badge pop. Left panel = the public leaks, struck out one per cue; right panel = one proof line resolving to "valid". Keep the signature book-open tilt + badge spring-pop.
Scene 1 (0.0–1.0s): two panels enter from opposite wings with mirrored book-open tilts (`split-tilt-cards`), settling side by side; left titled "PUBLIC", right titled "null-402" (mono). Split-screen, even weight.
Scene 2 (1.0–3.2s): the left panel lists wallet / amount / endpoint; each strikes through on its VO cue — "No wallet", "No amount", "No endpoint" — an off-white strike sweep (`css-marker-patterns`).
Scene 3 (3.2–5.0s): on "valid," the right panel's single line resolves and an inner-edge pill badge **valid** spring-pops in green `#54F0A6` (`#06140C` text), keyword glow (`asr-keyword-glow`) — the one green hit. Held.

narrativeRole: The payoff of the reveal — strike the leaks, leave only a valid proof.
keyMessage: The chain learns nothing but a single "valid".

## Frame 5 — The loop

- scene: A panned four-station timeline on the grid — DEPOSIT → PROVE → VERIFY → SETTLE — each station drawing in as the narrator names it; a hairline connects them
- voiceover: "Deposit once into a shielded pool. Prove you own a note — locally. Verify on Avalanche. Settle privately."
- duration: 7.168s
- poster: 6s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/05-the-loop.html
- type: feature_showcase
- persuasion: Show-don't-tell proof
- beat: curiosity → clarity
- blueprint: spatial-pan-stations (Reproduce)
- focal: none — authored four-station diagram
- roles: none (diagram)
- sfx: none
- asset_candidates: none — authored four-station diagram (deposit/prove/verify/settle)

Signature: one virtual camera pans across pre-placed stations on an oversized canvas, centering each as its callout reveals. Full-width strip; a hairline connector runs through all four.
Scene 1 (0.0–2.2s): wide oversized grid canvas; camera centered on station 1 DEPOSIT — a note→pool glyph self-draws (`svg-path-draw`), callout "deposit once" reveals; connector extends right.
Scene 2 (2.2–4.4s): camera pans right (`viewport-change`) to station 2 PROVE — a lock/proof glyph self-draws, callout "prove — locally"; connector extends.
Scene 3 (4.4–6.4s): pan to station 3 VERIFY — a Soroban verifier glyph self-draws, callout "verify on Avalanche" (off-white; green saved for F7).
Scene 4 (6.4–9.0s): pan to station 4 SETTLE — a payout glyph self-draws, callout "settle privately"; camera eases out to frame all four linked on the grid; held still — no back-half re-push beyond the settle landing.

narrativeRole: Show the whole mechanism as one developing left-to-right march.
keyMessage: Four steps — deposit, prove, verify, settle — and only you hold the secret.

## Frame 6 — The handshake

- scene: A styled terminal/request surface: GET /v1/price → 402 Payment Required → X-PAYMENT: <zk-proof> → 200 OK. Lines type/advance in sync with VO; "200" + "Paid" land in green
- voiceover: "A request gets four-oh-two. Your agent replies with a proof in one header. Two hundred. Paid."
- duration: 6.251s
- poster: 4.5s
- transition_in: crossfade
- status: animated
- src: compositions/frames/06-handshake.html
- type: feature_showcase
- persuasion: Show-don't-tell proof
- beat: clarity → confidence
- blueprint: cursor-ui-demo (Adapt)
- focal: none — authored mono terminal surface
- roles: none (authored UI reconstruction)
- sfx: key-click — low dry mono key-clicks under the typing; a soft confirm on 200
- asset_candidates: none — authored mono terminal surface (JetBrains Mono)

Adapt: keep the surface-advances-through-states signature, but the surface is an authored mono request panel (no cursor) whose lines advance through the 402→200 exchange. Keep the state-to-state progression as the spine.
Scene 1 (0.0–1.6s): a mono request panel (JetBrains Mono) seats center on the grid; `GET /v1/price/BTC` types in, then `← 402 Payment Required` flashes (`discrete-text-sequence` + caret `context-sensitive-cursor`); off-white. Centered, ~60% width, kept above the band.
Scene 2 (1.6–4.0s): on "a proof in one header," the reply types — `→ X-PAYMENT: zkπ{ … }` — a long mono proof string streams in behind the caret; the `X-PAYMENT` key carries a faint off-white emphasis.
Scene 3 (4.0–6.5s): on "Two hundred. Paid," `← 200 OK` resolves and **200** + a small **paid** badge spring-pop in green (`#06140C` text), keyword glow (`asr-keyword-glow`); the rest stays off-white. Held.

narrativeRole: Ground the abstract loop in the real HTTP exchange devs already know.
keyMessage: 402 → proof in the X-PAYMENT header → 200, paid privately.

## Frame 7 — Real Groth16, on Avalanche

- scene: A calm two-line value title; a small mono badge "BN254 · pairing_check" ticks to a green check — the pairing runs on-chain
- voiceover: "The proof is real Groth16 — verified by the pairing on Avalanche itself."
- duration: 5.589s
- poster: 3.5s
- transition_in: blur-crossfade
- status: animated
- src: compositions/frames/07-groth16.html
- type: feature_showcase
- persuasion: Authority by association
- beat: confidence → trust
- blueprint: titlecard-reveal (Reproduce)
- focal: none — authored title + mono verifier badge
- roles: none (typography)
- sfx: none
- asset_candidates: none — authored title + mono verifier badge

Held breather — exactly one restrained move, then stillness.
Scene 1 (0.0–1.4s): near-black + grid; a clean two-line value title slides up + crossfades once (`titlecard-reveal`'s single move) — line 1 "Real Groth16" at display scale, centered upper-third.
Scene 2 (1.4–3.2s): line 2 "verified on Avalanche itself" reveals beneath on its cue; a mono badge `BN254 · pairing_check()` settles below it.
Scene 3 (3.2–5.0s): the badge ticks to a green check ✓ (`svg-path-draw`, accent green — the sanctioned verify meaning-beat); then fully still. Low motion is the payload; subtle jitter at most.

narrativeRole: Establish technical credibility — not a scaffold; the real pairing on-chain.
keyMessage: Real Groth16/BN254 verification runs on Avalanche itself.

## Frame 8 — One pool, untraceable

- scene: Many deposit nodes ring a single center (the shared root); a spend pulses out — the line back to its deposit fades to nothing. Camera eases in on the hub
- voiceover: "Every payment shares one pool — so a spend can't be traced back to a deposit."
- duration: 4.821s
- poster: 4s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/08-one-pool.html
- type: benefit_highlight
- persuasion: Show-don't-tell proof
- beat: trust → control
- blueprint: constellation-hub (Reproduce)
- focal: none — authored node-ring / shared-root diagram
- roles: none (diagram)
- sfx: none
- asset_candidates: none — authored node-ring / shared-root diagram

Signature: nodes spring into a ring around a center, connectors to the hub, camera push-IN resolves on the core.
Scene 1 (0.0–2.2s): many small deposit nodes spring into an elliptical ring (`orbit-3d-entry`) around a single mono center labelled "root"; off-white SVG connectors link each node to the hub (`avatar-cloud-network`). Centered, layered depth.
Scene 2 (2.2–4.2s): on "can't be traced," one node emits a spend pulse toward the center; its connector line fades to nothing — the link to a specific deposit dissolves; the ring drops to depth blur (`depth-of-field-blur`), focus on the hub.
Scene 3 (4.2–6.0s): camera eases IN on the hub "root" (`coordinate-target-zoom`); all deposits read as one indistinguishable ring; held still.

narrativeRole: Explain the anonymity set visually — shared root = unlinkable spends.
keyMessage: All deposits share one root, so a spend can't be linked to a deposit.

## Frame 9 — Any agent

- scene: Three tool pills snap into a small stack — create_wallet · deposit · pay — under a Claude / "any agent" label; mono, grid-aligned
- voiceover: "Drop it into Claude, or any agent. Create a wallet. Deposit. Pay."
- duration: 4.736s
- poster: 3.5s
- transition_in: push-slide LEFT
- status: animated
- src: compositions/frames/09-any-agent.html
- type: feature_showcase
- persuasion: Friction reduction
- beat: control → ease
- blueprint: grid-card-assemble (Reproduce)
- focal: none — authored tool pills
- roles: none (typography pills)
- sfx: none
- asset_candidates: none — authored tool pills (MCP: create_wallet/deposit/pay)

Scene 1 (0.0–1.4s): a mono label "MCP · any agent" with a small "Claude / ◇ / ▢" client row reveals upper-center (per-word staggered reveal). Rule-of-thirds.
Scene 2 (1.4–3.8s): three tool pills self-assemble in a staggered cascade into one row — `create_wallet` → `deposit` → `pay` — each popping into its slot on its VO cue (`center-outward-expansion`), JetBrains Mono, off-white, sharp corners.
Scene 3 (3.8–5.0s): the three pills hold as one set; a small settle; still.

narrativeRole: Show how little it takes to adopt — an MCP server any agent can call.
keyMessage: It's an MCP server — three tools, any agent, Claude included.

## Frame 10 — Pay per call. Reveal nothing.

- scene: Leftover chrome clears off every edge; the null-402 mark draws itself in, the tagline snaps under it beat by beat, the repo URL settles on the bottom hairline. "Reveal nothing" carries the one green hit
- voiceover: "null-402. Pay per call. Reveal nothing."
- duration: 3.861s
- poster: 4s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/10-cta.html
- type: cta
- persuasion: Value stacking → call to act
- beat: ease → conviction
- blueprint: logo-assemble-lockup (Reproduce)
- focal: none — authored logo lockup + URL
- roles: none (typography)
- sfx: lock-click — one soft click as the mark locks in
- asset_candidates: none — authored logo lockup + URL (github.com/shinothelegend)

Final frame — the one allowed gentle exit/hold.
Scene 1 (0.0–1.6s): any leftover chrome clears off all four edges; the **null-402** wordmark draws itself in / assembles from parts (`svg-path-draw` + smooth `spring-pop-entrance`) dead-center at display scale; holds ~0.8s.
Scene 2 (1.6–3.4s): the tagline snaps under it beat by beat — "Pay per call." then "Reveal nothing." (`kinetic-beat-slam`); "Reveal nothing" carries the final green hit (`asr-keyword-glow`, accent green).
Scene 3 (3.4–6.0s): the repo URL `github.com/shinothelegend` settles on the bottom hairline (mono); everything holds in a slow final settle.

narrativeRole: Land the identity and the single memorable promise; point to the repo.
keyMessage: null-402 — pay per call, reveal nothing. Open-source on GitHub.

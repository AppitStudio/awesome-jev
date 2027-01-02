# Apps powered by Jev

[All projects](../README.md) · [Tools and integrations](../tools/README.md) · [Share your app](../../../CONTRIBUTING.md#list-a-jev-powered-app)

Discover applications that use Jev to power a real user workflow. Each app has its own full page explaining what it does, how to access it, and where Jev fits. Hosted products and source-built apps are both welcome; other models may power additional features.

Read the [tag guide](../../APP_TAGS.md): **Open source** describes source licensing; **Commercial** marks a paid offering. Both can apply to the same app. Closed-source products are welcome with public Jev evidence and a clear source-review disclosure. Pricing unknowns stay visible.

## Web apps

### 1 Million Emojis

`Open source` · `Free` · `BYOK`

Shared 1,000×1,000 emoji canvas where humans paint and TypeSafe Jev paints alongside them from local stroke context.

**Access:** try [chriswijnia.com/lab/emoji](https://chriswijnia.com/lab/emoji) (no account) or clone the [MIT source](https://github.com/cwdx/1-million-emojis). No app purchase fee; hosted Jev strokes use the site path; self-host needs a TypeSafe key. Source inspected; live paint not run on the review host.

[Try 1 Million Emojis](https://chriswijnia.com/lab/emoji) · [Full 1 Million Emojis guide](1-million-emojis.md) · [Source](https://github.com/cwdx/1-million-emojis)

### A2UI decision-model playground by Shahriar Bijoy (voice-driven generative UI where Claude builds each screen and Jev handles the follow-up edits)

`Source available` · `Free source build` · `BYOK`

Voice playground for generative UI: ask for something and Claude answers with a screen built from a fixed catalog of 27 A2UI components; follow-ups such as "we're six, and later" go to Jev, which decides whether the request changes the current screen and picks the new values, so the screen updates in about 0.2 seconds without calling the large model. Shown at AI Tinkerers Bremen on 25 November 2026.

**Jev's role:** One Jev request per utterance decides change versus new screen and, for a change, picks the new values from those the screen allows; while you speak it also guesses which components the request is about.

**Platform:** Web app on Cloudflare Workers (Bun, React, shadcn/ui); run locally with `bun run dev`.

**Product:** [github.com/ShahriarBijoy/A2ui](https://github.com/ShahriarBijoy/A2ui)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full A2UI decision-model playground by Shahriar Bijoy (voice-driven generative UI where Claude builds each screen and Jev handles the follow-up edits) guide](a2ui-decision-playground.md) · [Source](https://github.com/ShahriarBijoy/A2ui)

### Aftertone 余音 by Emanon4 (open-source music discovery site where Jev scores candidate songs to pick the next seven)

`Open source` · `Free`

Give it one song you like and Aftertone recalls candidates from a 145,000-track Deezer metadata index, pre-ranks 600 of them by metadata links, then has Jev score each one to return two sets of seven songs (one per artist). Feedback steers the next round, favourites stay in the browser, and you can open each pick in Spotify, Apple Music, NetEase and other services. Chinese and English UI; installable as a PWA.

**Jev's role:** Scorer: Jev (`jev-latest` by default) scores each pre-ranked candidate against the seed song's metadata and your stated preferences. It does not analyse audio. Users can switch to an OpenAI, DeepSeek or Qwen OpenAI-compatible model.

**Platform:** Web app (GitHub Pages front end, Cloudflare Worker + D1 + Durable Object back end); PWA.

**Product:** [emanon4.github.io/aftertone/](https://emanon4.github.io/aftertone/)

**Pricing / access:** The public site is free to use and runs on the maintainer's Jev key with daily round limits; you can paste your own Jev key or an OpenAI-compatible key instead. Self-hosting needs a TypeSafe key and a Cloudflare account. The README notes the Deezer API terms allow non-commercial use only. Checked 2026-12-14. Source inspected; live app not run on the review host.

[Full Aftertone 余音 by Emanon4 (open-source music discovery site where Jev scores candidate songs to pick the next seven) guide](aftertone.md) · [Source](https://github.com/Emanon4/aftertone)

### Agent Warren by AmishKakka (a multi-agent stock research app where Jev decides which research agents and data calls each question needs before Gemini writes the note)

`Source available` · `Free`

A LangGraph web app that turns a question, with an optional NASDAQ ticker, into an investment research note. Jev acts as the supervisor: it scores whether the question needs news, financial statements, analyst outlook or sector agents, and only those above the threshold run in parallel. The statement and outlook agents ask Jev again which yfinance calls to make, and SEC EDGAR figures are pulled when a specific quarter is named. Gemini writes the final note from the evidence, and a side panel shows the supervisor scores and raw tool responses.

**Jev's role:** Scores each research agent with a yes/no question (run at 0.53 or above) and, inside agents, picks which data calls to make (run at 0.65 or above).

**Platform:** Web app (FastAPI, deployed on Vercel); also runs locally with uvicorn.

**Product:** [finance-agent-uno-f70a.vercel.app](https://finance-agent-uno-f70a.vercel.app)

**Pricing / access:** Hosted demo loads without an account (HTTP 200, checked 2026-12-07). Self-hosting needs your own Gemini, TypeSafe and Tavily keys (free tiers per the README). Source inspected; live app not run on the review host.

[Full Agent Warren by AmishKakka (a multi-agent stock research app where Jev decides which research agents and data calls each question needs before Gemini writes the note) guide](agent-warren.md) · [Source](https://github.com/AmishKakka/finance-agent)

### AI Incident Atlas

`Source unverified` · `Free source build` · `BYOK`

Portuguese and English map and timeline that uses Jev to classify public news about AI security incidents and group reports of the same event.

**Jev's role:** Jev classifies each news item by incident type, severity, confirmation, company, country and timing, and decides whether pairs of reports concern the same incident.

**Platform:** Static website; build from source with Python, or publish the site directory to Vercel.

**Pricing / access:** Readable source with no license file; live classification requires your own TypeSafe API key and may incur inference and hosting charges. Checked 2027-01-01. License: No license file.

[Full AI Incident Atlas guide](ai-incident-atlas.md) · [Source](https://github.com/prof-fabiosantos/ai-incident-atlas)

### AI;DR

`Source available` · `Free`

Ranked daily AI-news site and digest whose importance scoring can use Jev through AnyRouter, with a chat-model rubric as backup.

**Jev's role:** Jev is one importance-scoring path for ranking stories; a chat-model rubric is the backup.

**Platform:** Web (hosted) · Chrome extension · Telegram · RSS

**Product:** [aidr.today](https://aidr.today)

**Pricing / access:** Hosted site free to read without an account (checked 2026-10-14). Self-hosting incurs your own Cloudflare and AnyRouter/TypeSafe costs. Source inspected; live app not run on the review host.

[Full AI;DR guide](aidr.md) · [Source](https://github.com/duyet/aidr)

### Ailerix by tylerjharden (OpenAI-compatible model router where Jev classifies each request before a cost frontier picks the model)

`Source available` · `Pricing unverified` · `Commercial`

A hosted model router with one public model slug, `ailerix/auto`. Jev sorts each request into one of seven task families (intelligence, coding, agents, vision, factual, long context, professional), then a cost-per-task walk along an Artificial Analysis snapshot picks the model. It offers OpenAI-style chat, a route endpoint that returns the decision, a System One-compatible endpoint, an OAuth MCP server, a playground and a Cursor plugin. Developer preview.

**Jev's role:** Classifier: Jev (`jev-latest`) answers typed task-family questions for each request; the router code then picks the cheapest model on the frontier for that family. Without a TypeSafe key, a local heuristic engine (`ailerix-local`) returns the same answer shapes.

**Platform:** Web service and API (Next.js on Vercel, Neon Postgres); MCP server at `https://ailerix.com/api/mcp`; Hugging Face demo Space.

**Product:** [ailerix.com](https://ailerix.com)

**Pricing / access:** Anonymous callers get 25 routed requests per day (per the [docs](https://ailerix.com/docs)); routing, completions and credit purchases otherwise need a Clerk sign-in, and credits are prepaid through Stripe. No public price list was found (`/pricing` returned 404). The docs say completions stay mocked until provider credentials are added. Checked 2026-12-13. Source inspected; live app not run on the review host.

[Full Ailerix by tylerjharden (OpenAI-compatible model router where Jev classifies each request before a cost frontier picks the model) guide](ailerix.md) · [Source](https://github.com/tylerjharden/ailerix)

### Allowance by Sele / Nuntio (personal agent with an allowance on a Fly.io Sprite: the model proposes, your rules decide, Jev checks it is what you asked for)

`Open source` · `Free source build` · `BYOK`

Personal agent that lives on a Fly.io Sprite. You ask in plain words, an Ollama model proposes an action, a rulebook the model cannot see decides it (caps, merchants, a $500 hard limit no approval can lift), and Jev scores whether the proposed action is what you actually asked for, so a same-price swap (a notebook for headphones) waits for you. Anything outside the rules waits for approval and every action leaves a receipt. No API keys on the Sprite; services go through Sprites connectors. Built for Fly.io Hacksgiving 2026; demo purchases are in test mode.

**Jev's role:** Jev checks the proposed action matches your request; deterministic rules decide everything else.

**Platform:** Web app and agent on a Fly.io Sprite.

**Product:** [nuntio.finance](https://nuntio.finance)

**Pricing / access:** Free MIT source; you run it on your own Fly.io Sprite with your own Ollama Cloud and TypeSafe connectors (purchases in the demo use test mode). Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full Allowance by Sele / Nuntio (personal agent with an allowance on a Fly.io Sprite: the model proposes, your rules decide, Jev checks it is what you asked for) guide](nuntio-allowance.md) · [Source](https://github.com/SeventhOdyssey71/nuntio-allowance)

### Anyhour (open-source AI for your website that answers visitors, catches leads and pings you on WhatsApp, with Jev cleaning crawled page text)

`Open source` · `Free source build` · `BYOK`

Open-source website assistant that answers customers from your pages, files and notes, catches leads (who they are and what they want), pings you on your own WhatsApp or Slack, and shows monthly proof from visitors to chats to leads to won. Jev is used in its website text cleanup: each crawled text block gets a knowledge, action, noise or uncertain decision, and only confident noise is removed; a retrieval script also compares search with and without Jev reranking.

**Jev's role:** Optional classifier that labels crawled text blocks and removes confident noise before indexing.

**Platform:** Self-hosted web app and API with a WhatsApp or Slack channel; a hosted instance may exist (not verified).

**Product:** [github.com/mshahbazm/anyhour.app](https://github.com/mshahbazm/anyhour.app)

**Pricing / access:** Free source build under AGPL-3.0; you supply providers, hosting and database. Any hosted plan or pricing was not verified. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Anyhour (open-source AI for your website that answers visitors, catches leads and pings you on WhatsApp, with Jev cleaning crawled page text) guide](anyhour.md) · [Source](https://github.com/mshahbazm/anyhour.app)

### Aperture (ranked reading feed)

`Open source` · `Free`

Single-user, self-hosted intelligence feed that imports Readwise Reader documents and optional public sources (Reddit, GitHub Trending, YouTube, reports, CVEs), has Jev rate each item for quality, personal utility and actionability, and shows a ranked, explainable reading queue with summaries.

**Jev's role:** Jev rates each item on the ranking rubric; Aperture orders the queue from those ratings.

**Platform:** Self-hosted on a server or VPS; use in any browser.

**Product:** [github.com/richfairhurst/aperture](https://github.com/richfairhurst/aperture)

**Pricing / access:** Free MIT source; you pay for your own Jev and summary-model calls and hosting. Checked 2026-10-20. Source inspected; live app not run on the review host.

[Full Aperture (ranked reading feed) guide](aperture-reading-feed.md) · [Source](https://github.com/richfairhurst/aperture)

### Aplausômetro

`Open source` · `Free source build` · `BYOK`

Paste a post and watch a simulated audience react with TypeSafe Jev calibrated probabilities.

**Access:** Try [aplausometro.rafaelcamillo.com.br](https://aplausometro.rafaelcamillo.com.br). Clone the [MIT source](https://github.com/rf-camillo/jev-aplausometro) and follow upstream setup. No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live install/inference not tested on the review host.

[Try Aplausômetro](https://aplausometro.rafaelcamillo.com.br) · [Full Aplausômetro guide](jev-aplausometro.md) · [Source](https://github.com/rf-camillo/jev-aplausometro)

### Apparite (jev2ui)

`Open source` · `Free source build` · `BYOK`

Local design-mock lab where TypeSafe Jev chooses information architecture and component anatomy, Gemini writes copy, and code assembles A2UI-inspired mocks painted by a DESIGN.md.

**Access:** clone the [Apache-2.0 source](https://github.com/dglazkov/jev2ui) (Node.js) with `JEV_API_KEY` / TypeSafe credentials and a Gemini key for full mock generation. No app purchase fee; provider usage is separate. Offline `npm run typecheck` and `npm run build` passed on the review host; live mock generation was not run.

[Full Apparite (jev2ui) guide](jev2ui.md) · [Source](https://github.com/dglazkov/jev2ui)

### Ask Your Data by royharden (plain-English questions to SQL; Jev decides if the question is answerable and picks the tables and columns first)

`Source available` · `Free source build` · `BYOK`

Two-system natural-language-to-SQL app. Jev checks whether a question can be answered from the schema at all, picks the main table and selects relevant columns; a TypeScript policy with Strict/Balanced/Loose presets refuses, asks for clarification or proceeds; an LLM then writes SQL using only that schema slice and explains the result with a chart. SQL is validated as a single SELECT and runs under a read-only Postgres role with a timeout and row limit.

**Jev's role:** Jev is the router before the LLM: answerability, table and column selection; thresholds live in code.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/ask-your-data-nl-sql](https://github.com/royharden/ask-your-data-nl-sql)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Ask Your Data by royharden (plain-English questions to SQL; Jev decides if the question is answerable and picks the tables and columns first) guide](ask-your-data-nl-sql.md) · [Source](https://github.com/royharden/ask-your-data-nl-sql)

### AskJev (openconstruct)

`Open source` · `Free` · `BYOK`

Tiny static web app for yes/no questions via TypeSafe Jev Noul through OpenRouter Decisions. Key stored in browser `localStorage`; no backend. Distinct from the [askjev MCP (pZacca)](https://github.com/pZacca/askjev) MCP server.

**Access:** open or host the MIT [`index.html`](https://github.com/openconstruct/askjev) and paste an OpenRouter key. No app purchase fee; Decisions/Jev usage can incur charges. Source inspected; live OpenRouter calls not run on the review host.

[Full AskJev (openconstruct) guide](openconstruct-askjev.md) · [Source](https://github.com/openconstruct/askjev)

### AssetCurators OS by Hafid Baslam (self-hosted domain-portfolio CRM; Jev recommends renew, review or drop and buy, watch or skip)

`Source available` · `Free source build` · `BYOK`

Self-hosted CRM for domain investors, built in Python/Flask on SQLite: it syncs six registrars and six marketplaces into one console, runs sales landers and a storefront, and includes an AI agent with 91 tools behind explicit confirmation cards for risky actions. Jev handles the portfolio judgments: renew, review or drop for owned domains and buy now, watchlist or skip for acquisitions, with confidence, saved to the database for the agent to apply. Free for personal, noncommercial use; commercial use needs a separate licence.

**Jev's role:** Scores each domain for renewal or acquisition and stores the decision and confidence; the agent proposes applying it.

**Platform:** Self-hosted web app (Docker Compose demo, or Windows install scripts).

**Product:** [github.com/peacehritik/assetcurators-os](https://github.com/peacehritik/assetcurators-os)

**Pricing / access:** Source available under PolyForm Noncommercial 1.0.0 (personal and noncommercial use free; commercial licence from the author). BYOK TypeSafe and Gemini costs. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full AssetCurators OS by Hafid Baslam (self-hosted domain-portfolio CRM; Jev recommends renew, review or drop and buy, watch or skip) guide](assetcurators-os.md) · [Source](https://github.com/peacehritik/assetcurators-os)

### Atmosphere (animate a rigged 3D character from a plain-language action, with Jev judging each pose)

`Open source` · `Free source build`

Web app built for the Devpost Build With AI: Basics hackathon: upload a rigged 3D character, describe an action, and an OpenAI model plans the timing, beats and poses while Jev judges and polishes each pose before the result plays back.

**Jev's role:** Pose judge: scores and picks pose refinements during the animation pipeline.

**Platform:** Run locally from source (Node.js).

**Product:** [github.com/JackMerma/atmosphere](https://github.com/JackMerma/atmosphere)

**Pricing / access:** Open source (MIT); free source build. OpenAI and TypeSafe usage is billed to your own keys. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full Atmosphere (animate a rigged 3D character from a plain-language action, with Jev judging each pose) guide](atmosphere-3d-animation.md) · [Source](https://github.com/JackMerma/atmosphere)

### Auro UI

`Open source` · `Free source build` · `BYOK`

Self-hosted chat application where Jev selects whether each answer appears as text, a table, a chart or an interactive interface.

**Jev's role:** Jev (jev-latest) chooses the presentation and renderer for every user turn; an OpenAI model writes the answer and generates interactive content.

**Platform:** Web; self-hosted from source.

**Pricing / access:** [Source repository](https://github.com/aurotrone/auro-ui); self-hosting has no app purchase fee, while OpenAI and TypeSafe usage is billed to your provider accounts. Checked 2027-01-02. License: MIT.

[Full Auro UI guide](auro-ui.md) · [Source](https://github.com/aurotrone/auro-ui)

### Beat Jev

`Open source` · `Free source build` · `BYOK`

Penalty shootout against TypeSafe Jev on Render Workflows with Python and TypeScript examples.

**Jev's role:** Jev decides shoot/save outcomes in the match workflow.

**Platform:** Web / Render Workflows

**Product:** [github.com/ojusave/beat-jev](https://github.com/ojusave/beat-jev)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Beat Jev guide](beat-jev.md) · [Source](https://github.com/ojusave/beat-jev)

### beebots

`Open source` · `Free source build` · `BYOK`

Three AI trading bees on OKX perpetual futures race on paper by default: TypeSafe Jev makes every trade decision; plain code owns the risk layer and orders. OpenAI is used only to design bee personas and portraits.

**Access:** Clone the [MIT source](https://github.com/imikerussell/beebots) and run via Docker Compose, or follow upstream deploy docs. Bring a TypeSafe Jev key (and OpenAI key for bee design). Paper trading is the default; live exchange use is operator-controlled and not recommended as advice. No app purchase fee; provider and infra costs are separate. Source inspected; live trading and live Jev not run on the review host.

[Full beebots guide](beebots.md) · [Source](https://github.com/imikerussell/beebots)

### Besidka (open-source BYOK AI chat that adds seven optional Jev checks on your own TypeSafe key)

`Open source` · `Free`

Bring-your-own-key AI chat on Nuxt and Cloudflare Workers that shows the price of every message and puts all your models in one chat, with no subscription. With your own TypeSafe key, Jev adds optional yes/no checks such as prompt-injection screening, memory checks and reranking, each with its own threshold and toggle; the chat works without it.

**Jev's role:** Runs optional yes/no checks such as injection screening, memory checks and reranking.

**Platform:** Web (hosted at besidka.com); self-host on Cloudflare.

**Product:** [besidka.com](https://besidka.com)

**Pricing / access:** Free hosted app with no subscription or markup; you pay AI providers (and TypeSafe for Jev checks) through your own keys. Free source build under MIT. Checked 2026-11-02. Source inspected; live app not run on the review host.

[Full Besidka (open-source BYOK AI chat that adds seven optional Jev checks on your own TypeSafe key) guide](besidka.md) · [Source](https://github.com/besidka/besidka)

### Best of Go by Mike Fridman (daily star rankings of 35,000 Go repositories, sorted into categories by Jev)

`Closed source` · `Free`

Free site that ranks Go repositories on GitHub by stars and recent star gains; its maker says Jev sorted over 14,000 repos into categories.

**Jev's role:** Maker's claim: picks one category per repository from a fixed list, with a confidence; low-confidence repositories stay uncategorised.

**Platform:** Web (hosted).

**Product:** [bestofgo.dev](https://bestofgo.dev)

**Pricing / access:** Free public website, no account needed (checked 2026-11-19). Closed source — implementation not inspected; Jev evidence is the vendor's public [X post](https://x.com/_mfridman/status/2123405034192839011). Not an endorsement.

[Full Best of Go by Mike Fridman (daily star rankings of 35,000 Go repositories, sorted into categories by Jev) guide](best-of-go.md) · [Source](https://bestofgo.dev) · [Product homepage](https://bestofgo.dev)

### BlockSurvey (privacy-first survey platform that uses Jev to judge answers before its AI follow-ups and to check surveys)

`Closed source` · `Freemium` · `Commercial`

Privacy-first survey platform; its engineering blog describes Jev judging answers before AI follow-ups, checking anonymity, picking question types and scoring surveys.

**Jev's role:** Per the vendor: decides whether an answer deserves an AI follow-up, whether a question asks for identifying information, which question type a label needs, and how a draft survey scores on rubric items. A language model still writes the follow-ups and summaries.

**Platform:** Web (hosted).

**Product:** [blocksurvey.io](https://blocksurvey.io)

**Pricing / access:** Free plan with 10 responses; paid plans from $49/month ([pricing](https://blocksurvey.io/pricing), checked 2026-11-19). Closed source — implementation not inspected; Jev evidence is the vendor's public [X post](https://x.com/blocksurvey/status/2123409857227235550). Not an endorsement.

[Full BlockSurvey (privacy-first survey platform that uses Jev to judge answers before its AI follow-ups and to check surveys) guide](blocksurvey.md) · [Source](https://blocksurvey.io) · [Product homepage](https://blocksurvey.io)

### BOOLS (Breakout played live by Jev in the browser)

`Open source` · `Free` · `BYOK`

Browser Breakout game where a System One decision model steers the paddle: while the ball falls the page sends its state and one Choice question over eight zones, and the paddle moves to the pick; on-screen stats show latency, accuracy by distance and per-zone probabilities.

**Jev's role:** Core: every paddle move comes from the model's answer; the game never predicts the ball itself. Default model `typesafe/jev-latest` through Requesty.

**Platform:** Web, at bools.iteratory.com; or run the single `public/index.html` locally.

**Product:** [bools.iteratory.com](https://bools.iteratory.com)

**Pricing / access:** Open source (MIT); free to play. Decisions are billed to your own Requesty or provider key (about 400 input tokens each, a few per second). Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full BOOLS (Breakout played live by Jev in the browser) guide](bools.md) · [Source](https://github.com/neovibrant/BOOLS)

### Bot Derby (Jev and OpenAI Decisions compete in a paper-trading experiment)

`Open source` · `Free`

Public paper-trading experiment: Ferdi (TypeSafe Jev) and Bodi (OpenAI Decisions) each get $50,000 of simulated cash, the same stock evidence and the same legal action menu for five large US stocks, and a public scoreboard tracks how their portfolios diverge.

**Jev's role:** Core: Jev is one of the two competing decision engines and picks an action from the legal menu each cycle.

**Platform:** Public web scoreboard; self-hosted engine from source.

**Product:** [botderby.dayinthecountry.co](https://botderby.dayinthecountry.co)

**Pricing / access:** Open source (MIT); the public scoreboard is free to view. Running your own needs your TypeSafe, OpenAI and Alpaca paper keys. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Bot Derby (Jev and OpenAI Decisions compete in a paper-trading experiment) guide](bot-derby.md) · [Source](https://github.com/Day-in-the-Country-LLC/bot-derby)

### Box Score by jevplay.games (Dots and Boxes against a server-side Jev opponent, with deterministic replays and a stat sheet for every move)

`Open source` · `Free source build` · `BYOK`

Classic Dots and Boxes on a 4×4 board in one page against Jev. On Jev's turns the server lists the admissible edges and Jev picks one with a Choice question; each match keeps a deterministic replay, hash-linked evidence for every decision and exports of the box score. Without a key the game runs in clearly labelled local-practice mode, and Discord sign-in needs your own Discord application.

**Jev's role:** Chooses Jev's edge from the server's admissible list; code enforces captures, extra moves and scoring.

**Platform:** Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02.

**Product:** [github.com/jevplay-games/jev-dots-and-boxes](https://github.com/jevplay-games/jev-dots-and-boxes)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Box Score by jevplay.games (Dots and Boxes against a server-side Jev opponent, with deterministic replays and a stat sheet for every move) guide](box-score.md) · [Source](https://github.com/jevplay-games/jev-dots-and-boxes)

### Break Glass by OoJae (family emergency agent on Fly.io Sprites: the only computer allowed to open the medical binder exists only during an incident; Jev decides what it may do without asking)

`Source available` · `Free source build` · `BYOK`

Emergency agent for one family. Scanning the card on the fridge and entering the family PIN pages everyone on call and creates a computer just for that incident; the Box connector is granted only to Sprites with that name prefix, so only it can open the family's medical binder, and it is deleted when the emergency is resolved. A second Sprite, the desk, plans the response: Jev decides what it may do without asking and Pinecone remembers what the family learned before. Only typed records cross between the two. Built for Fly.io Hacksgiving 2026; the live drill uses a made-up family.

**Jev's role:** Jev decides which actions the desk may take without asking a family member.

**Platform:** Web app and agents on Fly.io Sprites.

**Product:** [bg-door-b642d.sprites.app/drill](https://bg-door-b642d.sprites.app/drill)

**Pricing / access:** Free source build and a live drill with a demo family; real use needs your own Fly.io Sprites, Box, TypeSafe, Pinecone and Pushover. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full Break Glass by OoJae (family emergency agent on Fly.io Sprites: the only computer allowed to open the medical binder exists only during an incident; Jev decides what it may do without asking) guide](break-glass-family-emergency.md) · [Source](https://github.com/OoJae/break-glass)

### Broccoli (open-source employee operations system that uses Jev decisions to read imported HR files and set up time-off rules)

`Open source` · `Free source build` · `BYOK`

Self-hosted Employee Operations System (people records, time off and related HR workflows) by Minari Limited, built for teams that work alongside agents. Its AI layer asks only multiple-choice decision questions: when you import a spreadsheet, Jev decides which row is the header and which column holds which field, and during time-off setup it answers questions about your locations. Personal values are masked as placeholders before a request leaves the install, and answers under a confidence floor are treated as no answer.

**Jev's role:** Jev answers the multiple-choice decisions behind file imports (header row, column mapping) and time-off setup.

**Platform:** Web (self-hosted with Docker Compose; hosted version via waitlist)

**Product:** [getbroccoli.com](https://getbroccoli.com)

**Pricing / access:** Self-hosting is free under AGPL-3.0; bring an OpenRouter key or use a free Broccoli AI token (the code references a free period, so terms may change). Hosted pricing not published (waitlist). Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full Broccoli (open-source employee operations system that uses Jev decisions to read imported HR files and set up time-off rules) guide](broccoli.md) · [Source](https://github.com/getbroccoli/broccoli)

### Call Coach

`Open source` · `Free source build` · `BYOK`

Local live sales-call coach: TypeSafe Jev judges next-best actions and buying stage from transcript turns; UI applies confidence gates (mic or sample call).

**Access:** clone the [MIT source](https://github.com/ZeroGold/call-coach-ai) (Node.js ≥ 18) with `TYPESAFE_API_KEY` and run `node server.mjs` → `http://localhost:3000`. No app purchase fee; TypeSafe usage is separate. Optional Electron overlay not required for the web demo. `node --check server.mjs` clean on the review host; live mic/TypeSafe not run.

[Full Call Coach guide](call-coach-ai.md) · [Source](https://github.com/ZeroGold/call-coach-ai)

### ChatJev by JamesANZ (ask Jev to judge a document or web lookup in plain language)

`Open source` · `Free source build`

Web app where you upload a document or ask about the web: a fast LLM turns your question into Jev yes/no, choice or score judgments, can attach web excerpts as evidence, and then restates only Jev's numbers, with a verdict card showing each judgment.

**Jev's role:** Core: every verdict comes from Jev; the LLM only writes the questions and restates the numbers.

**Platform:** Web; hosted demo plus self-hosting from source.

**Product:** [chatjev.vercel.app](https://chatjev.vercel.app)

**Pricing / access:** Open source (MIT); free source build with your own keys. A hosted demo is at chatjev.vercel.app (reachable 2026-10-24; access terms not verified). Source inspected; live app not run on the review host.

[Full ChatJev by JamesANZ (ask Jev to judge a document or web lookup in plain language) guide](chatjev-jamesanz.md) · [Source](https://github.com/JamesANZ/ChatJev)

### ChatJevPT

`Open source` · `Free source build` · `BYOK`

Chat app that makes TypeSafe Jev 'generate' an answer one character at a time by asking the same choice question over and over (next character or END), shows each letter's top-five probabilities, lets Jev grade its own answer, and meters cost; several 'model levels' compare naive and fuller pipelines.

**Access:** clone the [MIT source](https://github.com/samkoosh/ChatJevPT) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full ChatJevPT guide](chatjevpt.md) · [Source](https://github.com/samkoosh/ChatJevPT)

### CheckMyBrandName (free brand-name checker where rules gather evidence and Jev judges what rules can't)

`Closed source` · `Free`

Free web app, no sign-up, that tests a proposed brand name for spelling and pronunciation, distinctiveness and trademark strength, meaning in six languages, naming fashions, unwanted associations and availability across 22 domain extensions, and gives separate name and availability scores. Rules collect the evidence and Jev judges what rules cannot, such as whether listeners in the US, UK, Canada and Australia would spell the name right; report sentences are written in advance. Also usable from AI agents through a no-key MCP server.

**Jev's role:** vendor claim: Jev judges the questions rules cannot, such as how listeners would spell and say the name.

**Platform:** web browser; MCP server for AI agents.

**Product:** [checkmybrandname.com](https://www.checkmybrandname.com/)

**Pricing / access:** free, no sign-up or key, with usage limits. Closed source; public pages reviewed 2026-10-28, implementation not inspected. Not affiliated with the maker.

[Try CheckMyBrandName](https://www.checkmybrandname.com/) · [Full CheckMyBrandName guide](checkmybrandname.md) · [Source](https://www.checkmybrandname.com/)

### Cheese Toast

`Open source` · `Free`

Jim Bumgardner's teapot-in-space arcade game ported to JavaScript and canvas; TypeSafe Jev moderates new high-score names and can play the game as a bot.

**Jev's role:** Jev checks new score-table names for PG-13 compliance (moderator override available) and, as an optional bot policy, reads a symbolic game view and picks controls.

**Platform:** Web (play at ct.krazydad.com; self-host with Python score server)

**Product:** [ct.krazydad.com](https://ct.krazydad.com)

**Pricing / access:** Free to play online; self-hosting the score server with Jev moderation needs your own TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Try Cheese Toast](https://ct.krazydad.com) · [Full Cheese Toast guide](cheese-toast.md) · [Source](https://github.com/jbum/cheesetoast)

### Chess with Jev

`Source available` · `Free source build` · `BYOK`

Browser chess where your opponent is TypeSafe Jev: every move is a short chain of choice questions (focus, piece, destination) whose options are the legal moves, so illegal moves cannot be expressed; you can read each answer chain and rewrite the questions in an in-app workflow editor.

**Access:** clone the [No LICENSE source](https://github.com/vlaier/chessWithJev) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Chess with Jev guide](chess-with-jev.md) · [Source](https://github.com/vlaier/chessWithJev)

### Chopin (GitHub Next research prototype for writing plans and specs with a repository-grounded agent, with Jev optionally judging chat turns and cards)

`Open source` · `Free source build` · `BYOK`

Self-hosted research prototype where people and a hosted agent write one repository-grounded document together, with chat, decisions and research briefs. A decisions classifier, either OpenAI's Decisions API or TypeSafe's Jev (via `JEV_API_KEY`), judges when the agent should speak in group chat, proposes optional conversation cards, and routes explanatory visuals. GitHub calls it experimental research software, not a supported product, and offers no public instance.

**Jev's role:** Optional decisions classifier for group-chat turn-taking, conversation cards and visual routing.

**Platform:** Self-hosted web app (run locally or on your own server); no hosted instance is offered.

**Product:** [github.com/githubnext/chopin](https://github.com/githubnext/chopin)

**Pricing / access:** Free source build under MIT; you provide hosting, a GitHub App and your own model keys, and no hosted instance is offered. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Chopin (GitHub Next research prototype for writing plans and specs with a repository-grounded agent, with Jev optionally judging chat turns and cards) guide](chopin.md) · [Source](https://github.com/githubnext/chopin)

### Clean Code Review

`Open source` · `Free source build` · `BYOK`

Hosted and source-built PR reviewer: TypeSafe Jev judges changed files against Clean Code questions; Luna writes evidence-first prose; MCP endpoint for agents.

**Access:** try [clean-code-review.vercel.app](https://clean-code-review.vercel.app) (operator budgets) or clone the [MIT source](https://github.com/frostney/clean-code-review) with Bun and provider keys. No app purchase fee; provider usage is separate. Offline `bun test`: 70 passed on the review host; live PR review not run.

[Full Clean Code Review guide](clean-code-review.md) · [Source](https://github.com/frostney/clean-code-review) · [Product homepage](https://clean-code-review.vercel.app)

### Clef homelab decision engine

`Open source` · `Free source build`

Self-hosted homelab dashboard where open Clef-flash (GGUF on a 6 GB laptop GPU) answers System One questions over llama.cpp's `/v1/systemone` endpoint — the same request shape as Jev — to triage Gmail, filter news, watch ~2,350 company job boards for internships and push matches to your phone through ntfy.

**Access:** clone the [MIT source](https://github.com/NikhileshThiru/clef) and self-host with llama.cpp and the open Clef-Flash GGUF. No fee and no TypeSafe key; local GPU required. Source inspected; not run on the review host.

[Full Clef homelab decision engine guide](clef-homelab.md) · [Source](https://github.com/NikhileshThiru/clef)

### Cockpit G2 by oblomovunleashed (voice-first three-mind assistant for Even Realities G2 glasses; Jev routes each thought to Work, Personal or Interests)

`Source available` · `Free source build` · `BYOK`

Hackathon app for Even Realities G2 smart glasses: hold to speak, and Jev routes each utterance to one of three minds (Work, Personal, Interests) in a few hundred milliseconds, so quick notes go straight to Notion without waiting on an LLM, while research questions wake a slower DeepSeek pass that returns one sourced card. Includes two-way Notion sync with one-swipe undo, a read-only equity-research example workflow and a zero-key mock mode.

**Jev's role:** Router. Each transcribed utterance gets a Jev decision on mind and action type that picks the tier (local save, async enrichment or blocking synthesis); code handles dates, storage and Notion writes.

**Platform:** Even Realities G2 via Even Hub (Vite/TypeScript WebView app) with a local Python FastAPI backend; tested in the Even Hub Simulator.

**Product:** [github.com/oblomovunleashed/Cockpit-G2](https://github.com/oblomovunleashed/Cockpit-G2)

**Pricing / access:** Free source build with a prebuilt simulator `.ehpk` on GitHub Releases; no licence file. Live mode needs your own OpenRouter key (Jev, Whisper, DeepSeek) and a Notion token. Checked 2026-11-28. Source inspected; live app not run on the review host.

[Full Cockpit G2 by oblomovunleashed (voice-first three-mind assistant for Even Realities G2 glasses; Jev routes each thought to Work, Personal or Interests) guide](cockpit-g2.md) · [Source](https://github.com/oblomovunleashed/Cockpit-G2)

### CodeOtter by Dharmesh Gurnani (self-hosted AI code review where a System One model such as Jev answers the scores and yes/no merge gates)

`Open source` · `Free source build` · `BYOK`

Self-hosted pull-request reviewer for GitHub, Bitbucket, Azure DevOps, Forgejo and Gitea. A System One model answers six 0-100 rubric scores and nine yes/no merge gates in one pass, while a language model writes the review text and inline fixes. Runs fully offline with local GGUF models or with your own API keys.

**Jev's role:** With the TypeSafe Jev provider selected, Jev answers the score rubrics (five levels mapped to 0-100) and the yes/no merge gates; CodeOtter applies the pass/fail rules. Jev can be swapped for local System One-compatible runtimes or Jev via OpenRouter.

**Platform:** Self-hosted Node.js web app (Docker, Render, Railway, Azure templates, or local `pnpm dev`).

**Product:** [codeotter.io](https://codeotter.io)

**Pricing / access:** Free AGPL-3.0 self-hosted build; the README says there is no paid tier (GitHub Sponsors only). Jev scoring needs your own TypeSafe key (or OpenRouter key) and is billed to that account; local GGUF models avoid API costs. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full CodeOtter by Dharmesh Gurnani (self-hosted AI code review where a System One model such as Jev answers the scores and yes/no merge gates) guide](codeotter.md) · [Source](https://github.com/dharmeshgurnani/CodeOtter)

### ComForce MKE Community Hub by Blaze (MAIC Hacksgiving community-aid app; Jev is a second-opinion forum moderator and matches donated items)

`Source available` · `Free source build` · `BYOK`

Community response hub built at the 4th MAIC Hacksgiving hackathon (Milwaukee School of Engineering) with Community Task Force MKE: residents find aid, connect with volunteers and report needs, and coordinators organize the response. Jev is an optional second opinion: a Choice question over abuse categories for forum posts that passed local PII and keyword checks, and catalog matching for inventory items. It never gates a post by itself.

**Jev's role:** Optional second-opinion moderator and inventory matcher; no key, mock mode or a failed call means no verdict and the local outcome stands.

**Platform:** Web plus Android/iOS shells (Capacitor); FastAPI backend.

**Product:** [github.com/BlazeXYZ/2026-MAIC-Hacksgiving](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving)

**Pricing / access:** Free source build; Gemini/OpenAI and TypeSafe keys are optional and yours. No public hosted version verified. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full ComForce MKE Community Hub by Blaze (MAIC Hacksgiving community-aid app; Jev is a second-opinion forum moderator and matches donated items) guide](comforce-mke.md) · [Source](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving)

### Crammed

`Closed source` · `Freemium` · `Commercial`

Hosted flashcard service that uses Jev to offer subject-specific symbol keys and to rank plausible wrong answers during study.

**Jev's role:** For signed-in users, Jev classifies a flashcard set to choose useful on-screen symbols, and ranks possible wrong answers in Learn and Test. The vendor says these requests go through OpenRouter.

**Platform:** Hosted web app; the privacy policy also refers to mobile apps.

**Pricing / access:** All study modes are free; a free account is required for the Jev features. An optional paid Early Founder plan adds extras; see [Crammed pricing](https://crammed.study/pricing). Commercial service with an optional paid plan; this is not an endorsement. Checked 2026-12-31. Closed source; implementation not inspected.

[Full Crammed guide](crammed.md) · [Source](https://crammed.study/)

### CrawlHive

`Open source` · `Pricing unverified`

Swarm of user-owned crawlers that watch X accounts, Telegram channels and new Solana pairs for memecoin signals; TypeSafe Jev rates every crawler find before a safety scan and an optional Grok Bot review.

**Jev's role:** Jev scores each crawler find ("concrete memecoin signal worth a trader's attention?"); low-probability finds are skipped, the rest are scanned most-promising first, and Jev's look/watch/avoid take is final above 70% before Grok is called.

**Platform:** Web (Next.js) · Solana / Robinhood Chain wallets

**Product:** [crawlhive.xyz](https://crawlhive.xyz)

**Pricing / access:** Live app at crawlhive.xyz; pricing and the planned project-token mechanics are not documented as of 2026-10-13. MIT source can be self-hosted with your own OpenRouter/TypeSafe and Grok keys.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Try CrawlHive](https://crawlhive.xyz) · [Full CrawlHive guide](crawl-hive.md) · [Source](https://github.com/h100envy/crawl-hive)

### Creature Forge

`Open source` · `Free` · `BYOK`

Web app that turns a sentence describing a creature, or just an idea, into an animated 3D creature, with a view of every Jev decision that shaped it.

**Jev's role:** Jev answers typed questions about the description; code builds the 3D creature from the chosen answers.

**Platform:** Web app, hosted or self-hosted with Docker or Python.

**Product:** [forge.aminelg.com](https://forge.aminelg.com/)

**Pricing / access:** Hosted ready-made creatures are free; new hosted creatures have a daily limit. Local use with your own Jev key has no daily limit, checked 2026-12-25. MIT license.

[Try Creature Forge](https://forge.aminelg.com/) · [Full Creature Forge guide](creature-forge.md) · [Source](https://github.com/Amine-LG/jev-creature-forge)

### Croma + TypeSafe AI by Croma Labs (open GovTech Hackathon 2026 template where Jev triages Colombian public records)

`Open source` · `Free source build`

An open template from the GovTech Hackathon 2026: Croma's API pulls official Colombian public records (court rulings, public contracts, government procedures, employment programmes), Jev answers short yes/no questions about each record with a probability, and a readable rules table decides what to do. Records Jev is unsure about go to a human-review queue, with a slider for how sure Jev must be and a link to the official document for every case. Spanish UI and docs.

**Jev's role:** Answers yes/no questions about each official record (for example, did the Court protect a right?) with a probability; written rules turn the answers into an action, and anything Jev is unsure about goes to a person.

**Platform:** Web (Next.js); hosted demo at typesafe.usecroma.com, or run locally with Node.js 22+ and pnpm. Spanish-language UI.

**Product:** [typesafe.usecroma.com](https://typesafe.usecroma.com)

**Pricing / access:** The hosted demo page loaded without sign-in on 2026-12-12. Self-hosting is a free source build that needs a Croma API key (Croma credits) and your own TypeSafe key for live questions. Source inspected; live app not run on the review host.

[Full Croma + TypeSafe AI by Croma Labs (open GovTech Hackathon 2026 template where Jev triages Colombian public records) guide](croma-jev.md) · [Source](https://github.com/croma-labs/croma-jev)

### Crush Monitor

`Open source` · `Free source build` · `BYOK`

Local WeChat-style chat analyzer: TypeSafe Jev labels emotion and intent, scores affinity, and rates replies on localhost with your own key.

**Access:** clone the [MIT source](https://github.com/FerryCorleone/crush-monitor) (Node.js 22.12+) with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. Offline `npm test`: 36 passed; live analysis not run on the review host.

[Full Crush Monitor guide](crush-monitor.md) · [Source](https://github.com/FerryCorleone/crush-monitor)

### Crush Monitor with Jev

`Open source` · `Free source build` · `BYOK`

MIT derivative of Crush Monitor: WeChat-style affinity analysis UI with TypeSafe Jev emotion/intent/affinity judgments, plus productized trial/account surfaces described upstream.

**Access:** clone the [MIT source](https://github.com/zhengge6/crush-monitor-with-jev) (Node.js 22.12+) and configure a TypeSafe (or compatible) key via `npm run setup`. No app purchase fee for the source build; provider/trial features billed per upstream docs. Source inspected; live analysis not run. Distinct from the original Crush Monitor listing (FerryCorleone).

[Full Crush Monitor with Jev guide](crush-monitor-with-jev.md) · [Source](https://github.com/zhengge6/crush-monitor-with-jev)

### CryptoCadence

`Open source` · `Free source build` · `BYOK`

Transparent AI-driven paper-trading and backtest platform for crypto with a calibrated TypeSafe Jev decision layer, hard risk vetoes, and an append-only journal. Simulation only.

**Jev's role:** Calibrated trade/decision judgments in `src/judgment/jev.py`.

**Platform:** Web dashboard / Python lab

**Product:** [GitHub README](https://github.com/KarelTestSpecial/crypto-trading-lab#readme)

**Pricing / access:** Free MIT source; TypeSafe key for live Jev (billed). No live exchange trading. Checked 2026-10-12.

**Access:** Run from source per README. Source inspected; app not run on the review host.

[Full CryptoCadence guide](crypto-cadence.md) · [Source](https://github.com/KarelTestSpecial/crypto-trading-lab)

### Ctrl+F for Meaning by royharden (vectorless long-document search: Jev points to the exact lines that answer a question)

`Source available` · `Free source build` · `BYOK`

Load a long document (terms of service, lease, handbook, PDF) and ask a question. Lines are tagged with IDs; Jev picks the line that answers it with a Choice and says whether the document answers it at all with a Noul, using a two-pass section-then-line flow for long documents. An LLM writes a short answer with line citations, and a toggle runs an OpenAI embeddings baseline side by side.

**Jev's role:** Jev finds the lines and the "not in this document" signal; code ranks; the LLM only writes the cited answer.

**Platform:** Web app on Supabase (edge functions).

**Product:** [github.com/royharden/ctrl-f-for-meaning](https://github.com/royharden/ctrl-f-for-meaning)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys (OpenAI key for the optional embeddings baseline). Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Ctrl+F for Meaning by royharden (vectorless long-document search: Jev points to the exact lines that answer a question) guide](ctrl-f-for-meaning.md) · [Source](https://github.com/royharden/ctrl-f-for-meaning)

### Curalink (medical research assistant where Jev routes each question to live PubMed and trial search or to saved conversation evidence and picks the 8B or 70B answer model)

`Open source` · `Free source build` · `BYOK`

Medical research assistant for patients and caregivers: enter a condition and goal once, then ask questions, compare findings and open the PubMed, OpenAlex and ClinicalTrials.gov sources behind each answer. When a TypeSafe key is set, Jev decides whether a question needs fresh retrieval or can be answered from the saved conversation, whether the form's disease still applies, and whether an 8B or 70B Llama writes the answer; without a key the original single-model pipeline runs.

**Jev's role:** Optional router that chooses retrieval or saved-evidence answering and the 8B or 70B answer model.

**Platform:** Self-hosted web app; a hosted demo is linked from the repository.

**Product:** [curalink-medical-assistant-frontend.onrender.com](https://curalink-medical-assistant-frontend.onrender.com)

**Pricing / access:** Free source build under MIT; you supply Hugging Face or Cloudflare keys and a TypeSafe key for Jev routing, plus hosting. The hosted demo's terms were not verified. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full Curalink (medical research assistant where Jev routes each question to live PubMed and trial search or to saved conversation evidence and picks the 8B or 70B answer model) guide](curalink.md) · [Source](https://github.com/VIVPM/curalink-medical-assistant)

### d20-oracle (one-page Go demo where Jev scores your name, profession and a d20 roll against the twelve D&D classes)

`Open source` · `Free source build` · `BYOK`

One-page Go web demo: type a name and profession, roll a d20 for destiny and a d6 for a little weirdness, and Jev scores your identity and roll against the twelve core 5e classes in one choice question. The highest probability wins, up to two runners-up show as close calls, and a local d6 picks a quirk.

**Jev's role:** Scores the user's name, profession and roll against the twelve D&D classes.

**Platform:** Self-hosted Go server (browser UI); Docker image supported.

**Product:** [github.com/amscotti/d20-oracle](https://github.com/amscotti/d20-oracle)

**Pricing / access:** Free source build under MIT; you pay TypeSafe through your own key and cover any hosting. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full d20-oracle (one-page Go demo where Jev scores your name, profession and a d20 roll against the twelve D&D classes) guide](d20-oracle.md) · [Source](https://github.com/amscotti/d20-oracle)

### Dealflow Triage by Honey Chawla (local read-only inbox for Instagram DMs, Gmail, Proton Mail and LinkedIn, sorted by Jev)

`Open source` · `Free source build` · `BYOK`

One local inbox for Instagram DMs, Gmail, Proton Mail and LinkedIn messages that only reads (never sends or changes anything). For each conversation Jev answers nine typed questions (category, real opportunity, deal value, sender credibility, urgency, written for you, reply expected, states terms, scam risk), which become a category such as Brand deal or Vendor pitch, a 0–100 score, a priority and a Needs review flag when Jev was unsure. The rubric is editable in Settings. Python standard library only, one SQLite file.

**Jev's role:** Classifies and scores every conversation with nine typed questions in one request; uncertain calls are flagged for review instead of filed silently.

**Platform:** Self-hosted local web app (`http://127.0.0.1:4747`); no hosted instance

**Product:** [github.com/honeyychawla/Dealflow](https://github.com/honeyychawla/Dealflow)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Dealflow Triage by Honey Chawla (local read-only inbox for Instagram DMs, Gmail, Proton Mail and LinkedIn, sorted by Jev) guide](dealflow-triage.md) · [Source](https://github.com/honeyychawla/Dealflow)

### DeciFlow

`Open source` · `Free source build` · `BYOK`

Self-hosted log triage: groups log events into chunks and classifies each one as Normal, Warning, Error, Security or Other with urgency and a needs-a-ticket probability, using self-hosted Laya by default or TypeSafe Jev; batch scans, live follow and a dashboard with probabilities.

**Jev's role:** Optional engine: Jev (or Laya) classifies each log chunk by category, urgency and ticket need.

**Platform:** Linux server (Docker Compose, self-hosted)

**Product:** [github.com/call518/deciflow](https://github.com/call518/deciflow)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full DeciFlow guide](deciflow.md) · [Source](https://github.com/call518/deciflow)

### Decision Lab

`Open source` · `Free source build` · `BYOK`

Local visual System One playground for building decisions, comparing Jev, OpenJEV, and Laya, and exploring what-if evidence changes.

**Access:** Clone the [MIT source](https://github.com/Amine-LG/decision-lab); demos run without a key. Connect hosted Jev/OpenJEV or local Laya for live models. No app purchase fee; live providers may charge. Source inspected; live Jev not run.

[Full Decision Lab guide](decision-lab.md) · [Source](https://github.com/Amine-LG/decision-lab)

### Dice Chess bot (Jev)

`Open source` · `Free source build` · `BYOK`

Experimental Dice Chess webhook bot: TypeSafe Jev picks among legal turns without heuristic pre-ranking (AGPL-3.0).

- Full guide: [dicechess-bot-jev.md](dicechess-bot-jev.md)
- Source: [fortemate/dicechess-bot-jev](https://github.com/fortemate/dicechess-bot-jev)
- Access: free source build; BYOK TypeSafe/provider keys when live

### Did They Answer?

`Open source` · `Free`

Web app that scores how thoroughly the UK government engages with the petitions it answers: Jev rates each response against a published rubric, with a hand-labelled gold set split into tune and holdout to keep prompt changes honest.

**Jev's role:** Jev rates each government response against the rubric; the app stores and displays the scores.

**Platform:** Web (hosted site; self-hostable)

**Product:** [petitions.thegoated.dev/](https://petitions.thegoated.dev/)

**Pricing / access:** Free public site; MIT source if you self-host with your own OpenRouter key. Checked 2026-10-18. Source inspected; live app not run on the review host.

[Full Did They Answer? guide](did-they-answer.md) · [Source](https://github.com/TheGoatedDev/Did-They-Answer)

### Doom or Bloom

`Open source` · `Free` · `BYOK`

Free web interview that maps your AI worldview (doom↔bloom) using many TypeSafe Jev Choice/Score/Noul judgments; TypeScript owns routing and presentation.

**Access:** try [www.doom-or-bloom.com](https://www.doom-or-bloom.com) or clone the [MIT source](https://github.com/transitive-bullshit/doom-or-bloom). No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live session not run on the review host.

[Try Doom or Bloom](https://www.doom-or-bloom.com) · [Full Doom or Bloom guide](doom-or-bloom.md) · [Source](https://github.com/transitive-bullshit/doom-or-bloom)

### Double11 Radar by Yang (self-hosted Chinese deal-alert matcher that asks Jev whether each new deal fits your shopping needs)

`Source available` · `Free source build` · `BYOK`

Write shopping needs such as "tissues, not wet wipes" and the worker keeps collecting posts from the Xianbaoku deal feeds, asks Jev whether each new deal matches each need, and pushes confirmed matches to Bark and Feishu. Uncertain results wait in the web UI; failures are kept apart from "no match". Chinese README and UI.

**Jev's role:** One Jev request per deal carries two questions per enabled need (is it relevant, is it an offer for it); a match is confirmed only when both answer `matched` with valid probabilities.

**Platform:** Self-hosted Next.js web app and worker with SQLite, run with Docker Compose.

**Product:** [github.com/zhexin233-ui/double11-radar](https://github.com/zhexin233-ui/double11-radar)

**Pricing / access:** Free source build you self-host (Docker Compose on a NAS or server); your own TypeSafe key(s) are billed per Jev call, and the README notes each retry is a new paid call. No license file, so reuse terms are not granted. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full Double11 Radar by Yang (self-hosted Chinese deal-alert matcher that asks Jev whether each new deal fits your shopping needs) guide](double11-radar.md) · [Source](https://github.com/zhexin233-ui/double11-radar)

### Dungeon of Jev

`Open source` · `Free source build` · `BYOK`

Turn-based browser dungeon crawler where Jev picks which champion to send, which form the shapeshifting boss opens with, and every enemy move, as single Choice questions.

**Jev's role:** Jev chooses champions, boss forms and every enemy move.

**Platform:** Web (author's hosted demo or self-hosted)

**Product:** [doj.blocbrain.xyz](https://doj.blocbrain.xyz)

**Pricing / access:** Free to play on the author's demo; free source build with your own TypeSafe key. Checked 2026-10-15. Source inspected; live app not run on the review host.

[Full Dungeon of Jev guide](dungeon-of-jev.md) · [Source](https://github.com/ericosg/doj)

### DurableMMO (cozy multiplayer farming game on Cloudflare where villagers can make decisions with Jev)

`Open source` · `Free source build` · `BYOK`

Multiplayer farming game in the valley of Mossbrook: farm, mine, fight light monsters and chat with ten villagers. Villager decisions come from rules, optionally TypeSafe Jev, while Workers AI writes their lines. Runs on Cloudflare Workers and Durable Objects with a PixiJS client.

**Jev's role:** Typed NPC decisions such as how to respond to a player.

**Platform:** Self-hosted web game (browser client).

**Product:** [github.com/elsodev/durable-objects-mmorpg](https://github.com/elsodev/durable-objects-mmorpg)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full DurableMMO (cozy multiplayer farming game on Cloudflare where villagers can make decisions with Jev) guide](durablemmo.md) · [Source](https://github.com/elsodev/durable-objects-mmorpg)

### Elmo (open-source AI visibility tracker where Jev judges brand mentions and sentiment)

`Open source` · `Freemium` · `Commercial` · `BYOK`

Open-source answer-engine-optimization platform: runs your tracked prompts against ChatGPT, Google AI Mode, Gemini, Perplexity, Copilot and model APIs, then reports visibility, share of voice, citations and sentiment. Jev judges whether each passage really mentions your brand or a competitor and how it is framed, keeping the passage each judgment rests on.

**Jev's role:** Judges brand and competitor mentions and their sentiment in each answer-engine passage.

**Platform:** Self-hosted web app, or Elmo Cloud in the browser.

**Product:** [www.elmohq.com/](https://www.elmohq.com/)

**Pricing / access:** Self-host free (MIT, bring your own provider and TypeSafe keys); Elmo Cloud from $29/mo Starter, higher tiers on the [pricing page](https://www.elmohq.com/pricing). Checked 2026-10-31. Source inspected; live app not run on the review host.

[Full Elmo (open-source AI visibility tracker where Jev judges brand mentions and sentiment) guide](elmo.md) · [Source](https://github.com/elmohq/elmo)

### Elo Jev 4 Investment Ideas

`Open source` · `Free source build` · `BYOK`

Local tournament app that ranks investment ideas for further research: TypeSafe Jev judges pairwise matchups per weighted criterion and an Elo leaderboard emerges.

**Jev's role:** Jev compares two ideas at a time on each criterion prompt; the app turns outcomes into Elo ratings.

**Platform:** Web (local Node server)

**Product:** [github.com/DidierRLopes/elo-jev-4-investment-ideas#readme](https://github.com/DidierRLopes/elo-jev-4-investment-ideas#readme)

**Pricing / access:** Free MIT source; judging calls billed to your TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Elo Jev 4 Investment Ideas guide](elo-jev-investment-ideas.md) · [Source](https://github.com/DidierRLopes/elo-jev-4-investment-ideas)

### Email triage (toddward)

`Source available` · `Free source build` · `BYOK`

Self-hosted TypeScript service that checks one Gmail account every 5 minutes, classifies each new message with Jev, and shows promoted and unsure messages on a shared dashboard page.

**Jev's role:** Jev classifies each new message and gives a verdict such as proceed or review; messages Jev is unsure about are marked for review on the dashboard.

**Platform:** Self-hosted with Podman (container); local web page and dashboard on port 8000.

**Pricing / access:** Free source build, but there is no LICENSE file, so reuse terms are unverified. Needs your own TypeSafe key and Google OAuth client credentials. Checked 2026-12-26. License: No license file.

[Full Email triage (toddward) guide](jev-email-triage.md) · [Source](https://github.com/toddward/jev-triage-agent-ts)

### enigma-jev

`Open source` · `Free` · `BYOK`

Software Enigma/Bombe pipeline: TypeSafe Jev ranks cribs and judges whether a trial decryption is German.

**Access:** try [enigma-jev.vercel.app](https://enigma-jev.vercel.app) (TypeSafe key to unlock the machine) or clone the [MIT source](https://github.com/agodoy21/enigma-jev) (Bun ≥ 1.3). No app purchase fee; TypeSafe usage is separate. Source inspected; live break not run on the review host.

[Try enigma-jev](https://enigma-jev.vercel.app) · [Full enigma-jev guide](enigma-jev.md) · [Source](https://github.com/agodoy21/enigma-jev)

### Eregion (local job-search agent that scores resume fit, with optional Jev fit scoring for speed)

`Open source` · `Free source build` · `BYOK`

Job-search agent that runs on your computer: it searches company job boards and LinkedIn, reads each posting, ranks jobs by fit to your resume with gaps listed, tailors the resume and cover letter with each claim checked against the resume, and fills application forms up to the review page without submitting. When Jev is switched on, fit scoring uses Jev while your main model keeps handling conversation and writing. The README reports 0.39 s per posting across 150 postings in 13 searches.

**Jev's role:** Optional fast yes/no scorer for how well each posting fits the resume.

**Platform:** Local web app on macOS, Linux or Windows (source build); no hosted version verified.

**Product:** [github.com/ethany14/Eregion-Job-Finding-Agent](https://github.com/ethany14/Eregion-Job-Finding-Agent)

**Pricing / access:** Free source build under MIT; you supply your own model and TypeSafe keys and pay their usage. No hosted plan was found. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Eregion (local job-search agent that scores resume fit, with optional Jev fit scoring for speed) guide](eregion-job-finding-agent.md) · [Source](https://github.com/ethany14/Eregion-Job-Finding-Agent)

### Evidence Review Agent by zser99 (Korean HR tool checking tuition and medical-expense receipts; Jev rules on each policy condition)

`Source available` · `Free source build` · `BYOK`

Korean web app for employee tuition and medical-expense support: it extracts fields from uploaded receipts and certificates, compares them with the application, and has Jev decide each policy condition one by one, sorting cases into approve, reject or check-by-staff. Every decision keeps the policy clause, the evidence value and a confidence for audits and appeals; admins can upload policies and run regression tests before they take effect. Vue frontend, Spring Boot backend, FastAPI AI server; UI and docs in Korean.

**Jev's role:** Jev decides each policy condition with a confidence; code sorts the case; staff confirm uncertain ones.

**Platform:** Self-hosted web app (Docker Compose; Helm and AWS scripts included).

**Product:** [github.com/zser99/evidence-review-agent](https://github.com/zser99/evidence-review-agent)

**Pricing / access:** Free source build (Docker); demo runs without keys using a stand-in model, Jev needs a TypeSafe or AIML API key. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Evidence Review Agent by zser99 (Korean HR tool checking tuition and medical-expense receipts; Jev rules on each policy condition) guide](evidence-review-agent.md) · [Source](https://github.com/zser99/evidence-review-agent)

### Eyedot · 点睛

`Open source` · `Freemium` · `Commercial` · `BYOK`

Turns your own study material (PDF, Word, text) into exams that grade themselves point by point: grading is decomposed into atomic checkable questions whose probabilities are combined in code, with TypeSafe Jev as the decision engine when `TYPESAFE_API_KEY` is set (general-LLM judge and a labelled lexical demo engine as fallbacks), plus cited follow-up answers and spaced-repetition review.

**Access:** use the [hosted site](https://exam.simon-zj.top) (free sign-up credits, then paid credits or your own key) or self-host the MIT [source](https://github.com/Simon-zj1/eyedot). Source inspected; hosted engine not verified.

[Full Eyedot · 点睛 guide](eyedot.md) · [Source](https://github.com/Simon-zj1/eyedot)

### Family Feud Live (multiplayer party game whose optional AI host uses Jev to judge answers)

`Open source` · `Free`

Jackbox-style multiplayer Family Feud fan game: the board runs on a TV, players join from phones by QR code, and an optional AI host writes surveys on any topic, speaks in character and judges fuzzy answers, with a local matcher first and Jev as the decision model for the guesses it cannot decide.

**Jev's role:** Optional answer judge: with the AI host on, guesses the local matcher cannot settle go to Jev, which picks the matching board answer or none.

**Platform:** Web (TV or laptop screen plus phones); self-deploy on Vercel.

**Product:** [family-feud-self.vercel.app](https://family-feud-self.vercel.app)

**Pricing / access:** Open source (MIT). The live demo is free to play; a self-deployed copy runs free with AI off. The AI host uses your own Vercel AI Gateway key and prepaid credits (BYOK for that mode); whether the public demo has the AI host on was not verified. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Family Feud Live (multiplayer party game whose optional AI host uses Jev to judge answers) guide](family-feud-live.md) · [Source](https://github.com/gocougs2020/family-feud)

### FamilyWell (self-hostable family organizer whose optional TypeSafe key lets Jev sort shopping items and expenses filed under Other)

`Source available` · `Free source build` · `BYOK`

Family organizer with shared shopping lists, tasks, calendar, spending, projects and recipes, built as a small core plus modules you switch on per family. With a TypeSafe key, items added to a shop's catch-all Other aisle are sorted into the best-fit aisle and expenses saved as Other get a category, with a one-tap backlog sort. The source is PolyForm Noncommercial: free for personal use, not for commercial use or resale.

**Jev's role:** Optionally sorts shopping items and expenses filed under Other into the best-fit aisle or category.

**Platform:** Self-hosted web app (installable PWA); a hosted version exists at familywell.co.

**Product:** [familywell.co](https://familywell.co)

**Pricing / access:** Self-hosting is free for personal, noncommercial use under PolyForm Noncommercial 1.0.0; commercial use is not allowed. The hosted version's pricing was not verified. TypeSafe calls use your own key. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full FamilyWell (self-hostable family organizer whose optional TypeSafe key lets Jev sort shopping items and expenses filed under Other) guide](familywell.md) · [Source](https://github.com/bvdr/familywell)

### Fer Agent by Fernando Villar Peláez (open-source agent company in your browser where a built-in JEV agent decides whether each costly step is worth it)

`Open source` · `Free` · `BYOK`

An English/Spanish web and desktop app where your AI agents live in a building: floors are teams, a boss shares out the work, and agents have their own model, heartbeat and spending caps. A built-in JEV agent checks costly steps (a web search, a retry, a new agent) and decides go ahead, reuse, stop or ask the boss.

**Jev's role:** The JEV agent uses `~typesafe/jev-latest` through OpenRouter's decisions API to answer a Choice before spending steps and to pick the best of several answers; other agents use whatever text models you choose.

**Platform:** Browser (hosted site or local), plus Mac and Windows desktop builds from GitHub Releases.

**Product:** [feragent.netlify.app](https://feragent.netlify.app)

**Pricing / access:** Free MIT app (browser, Mac and Windows builds). Agents run on your own OpenRouter key or provider subscription; JEV calls go through OpenRouter's decisions API and are billed to that key. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full Fer Agent by Fernando Villar Peláez (open-source agent company in your browser where a built-in JEV agent decides whether each costly step is worth it) guide](fer-agent.md) · [Source](https://github.com/Ferjovipe/fer-agent)

### FilmHunch

`Open source` · `Free source build` · `BYOK`

Self-hostable movie finder: describe a film any way you like and TypeSafe Jev scores film cards and full profiles against your exact sentence.

**Jev's role:** Jev scores short cards for the 5,000 most-rated films plus ~300 retrieved candidates, then re-scores the top 40 on full profiles; code merges and streams results.

**Platform:** Web (self-hosted Node API + web app)

**Product:** [github.com/eduardoalba00/film-hunch#readme](https://github.com/eduardoalba00/film-hunch#readme)

**Pricing / access:** Free MIT source; upstream reports ~US$0.05 per search in TypeSafe/embedding costs on your keys (not verified here).

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full FilmHunch guide](film-hunch.md) · [Source](https://github.com/eduardoalba00/film-hunch)

### fin (agent-first double-entry finance ledger where Jev proposes matches and categories)

`Open source` · `Free source build` · `BYOK`

Gives your AI agent a trustworthy place to manage your money: a double-entry ledger with an agent-first CLI and a web view a human can check at a glance. Code classifies what it can first (learned UPI IDs, transfers, card patterns, who owes whom); Jev handles the remaining closed-set judgments such as 'same payment?' and categories, and only proposes; it never writes.

**Jev's role:** Proposes payment matches and categories for lines code rules could not classify.

**Platform:** Self-hosted web app (Cloudflare Workers) plus CLI; no hosted instance verified.

**Product:** [github.com/tanushmahalka/fin](https://github.com/tanushmahalka/fin)

**Pricing / access:** Free source build (MIT); you pay any Cloudflare and TypeSafe usage. Checked 2026-10-31. Source inspected; live app not run on the review host.

[Full fin (agent-first double-entry finance ledger where Jev proposes matches and categories) guide](fin-ledger.md) · [Source](https://github.com/tanushmahalka/fin)

### Find the Right API (Orthogonal × Jev)

`Closed source` · `Freemium` · `Commercial`

Hosted natural-language API discovery: product copy states Jev searches about 1,000 Orthogonal endpoints and returns priced matches with Orthogonal `curl` snippets.

**Jev's role:** vendor/product claim—ranks Orthogonal catalog endpoints for a described goal (implementation not inspected).

**Access:** public web UI at [findtherightapi.com](https://www.findtherightapi.com/) (search needed no signup during review). Executing matches uses Orthogonal pay-per-call ([pricing](https://docs.orthogonal.com/concepts/pricing); new accounts get $5 free credits). Closed source. Checked 2026-09-24. Launch: [X post](https://x.com/chrisspickett/status/2102855582969725198).

[Try Find the Right API](https://www.findtherightapi.com/) · [Full Find the Right API guide](find-the-right-api.md) · [Source](https://www.findtherightapi.com/)

### FinDoc (loan-file copilot that checks a mortgage packet against its documents, with Jev classifying and splitting pages)

`Open source` · `Free source build` · `BYOK`

Web app for mortgage loan officers: upload a borrower's PDFs, get an automatic review of the application against pay slips, statements and title documents, record a decision on every flag and ask follow-ups with page citations. Jev labels each page's document type and detects document boundaries during ingestion; the app never approves or rejects loans.

**Jev's role:** Classifies each page's document type and detects document boundaries during ingestion.

**Platform:** Self-hosted web app (browser); no hosted instance verified.

**Product:** [github.com/VIVPM/document-retrieval-system](https://github.com/VIVPM/document-retrieval-system)

**Pricing / access:** Free source build (MIT); you pay for AWS, Pinecone, Neon, Gemini/Cloudflare and TypeSafe usage. Checked 2026-10-31. Source inspected; live app not run on the review host.

[Full FinDoc (loan-file copilot that checks a mortgage packet against its documents, with Jev classifying and splitting pages) guide](findoc.md) · [Source](https://github.com/VIVPM/document-retrieval-system)

### Finney (finance agent for hackathon directors, with Jev reviewing agent traces)

`Open source` · `Free source build` · `BYOK`

Event finance workspace for hackathon directors that keeps source evidence, budget commitments, decisions and reports together in Supabase with a Next.js front end; OpenCode and Hermes do scoped agent work, Jev asks four yes/no questions about each finished trace (unsupported completions, missing payer evidence, needless clarifications, stale links), and payments run only on Base Sepolia test funds with exact-action approvals.

**Jev's role:** Trace reviewer: completed agent traces get four Noul questions, and flagged ones queue a bounded diagnosis.

**Platform:** Web; hosted beta at finney-beta.vercel.app (sign-in required) or self-host.

**Product:** [finney-beta.vercel.app](https://finney-beta.vercel.app)

**Pricing / access:** Open source (MIT); free source build. Jev calls are billed to your Vercel AI Gateway key; Supabase and hosting are yours. Access terms for the hosted beta were not verified. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Finney (finance agent for hackathon directors, with Jev reviewing agent traces) guide](finney.md) · [Source](https://github.com/pauravhp/finney)

### FinSight by Meesam Raza (financial research and investment-learning platform where LLM agents reason, Jev checks claims and code computes)

`Source available` · `Free source build` · `BYOK`

Self-hosted research and investment-education platform: LangGraph agents gather and synthesise research, Jev answers predefined typed questions that validate claims, flag cognitive biases, score confidence and enforce regulatory boundaries, and deterministic code does the portfolio maths and simulations, all in a Next.js interface with live updates. It has no broker connection, holds no assets and says it is not investment advice.

**Jev's role:** Jev evaluates research claims and guardrails with calibrated probabilities; LLMs write, code computes.

**Platform:** Self-hosted web app (Next.js + FastAPI + Celery, Docker Compose).

**Product:** [github.com/RavonHart/FinSight](https://github.com/RavonHart/FinSight)

**Pricing / access:** Free source build with Docker Compose; you supply OpenAI and TypeSafe keys. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full FinSight by Meesam Raza (financial research and investment-learning platform where LLM agents reason, Jev checks claims and code computes) guide](finsight-research-platform.md) · [Source](https://github.com/RavonHart/FinSight)

### FirstScreen by royharden (landing-page review of what is visible above the fold; Jev scores a persona panel, code does the math)

`Source available` · `Free source build` · `BYOK`

Paste a URL and a panel of personas (investor, first-time user, designer) grades only the first screen at desktop and mobile sizes on clarity, trust and call to action. Jev answers every persona × rubric score, gap and continue question in one 33-question request; code weights the answers, estimates bounce risk, ranks fixes and draws two heatmaps; an LLM writes only the summary and rewrite ideas from the parsed first screen and Jev's numbers.

**Jev's role:** Jev scores each persona and rubric; code aggregates; the LLM writes the summary.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/firstscreen](https://github.com/royharden/firstscreen)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full FirstScreen by royharden (landing-page review of what is visible above the fold; Jev scores a persona panel, code does the math) guide](firstscreen-landing-page.md) · [Source](https://github.com/royharden/firstscreen)

### Float receipt matching by Float Financial (Canadian spend-management platform; Jev finds receipts in Gmail and picks the right card transaction)

`Closed source` · `Freemium` · `Commercial`

Float is a Canadian corporate card, business account and expense-management platform. Its co-founder reports that Jev now powers receipt chasing for every customer: Float finds receipts in a connected Gmail inbox and attaches them to the right card transaction, and when a receipt is hard to place Jev picks the matching one. Float reports automatic matching went from 85% to 88% in testing with zero wrong matches.

**Access:** sign up at [floatcard.com](https://floatcard.com) (Canada). [Pricing](https://floatcard.com/pricing): Essentials $0 CAD per user per month includes automated receipt collection and matching; paid Professional and Enterprise plans (checked 2026-12-09). Closed source — implementation not inspected; Jev use is reported by the vendor on X. Not an endorsement.

[Full Float receipt matching guide](float-receipt-matching.md) · [Product homepage](https://floatcard.com)

### Fly x Jev

`Open source` · `Free source build` · `BYOK`

Browser demo: MaleCNS fruit-fly connectome robot where TypeSafe Jev picks which descending neuron fires next.

**Access:** Clone the [MIT source](https://github.com/pasangimhana/fly-x-jev) and follow upstream setup. No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live install/inference not tested on the review host.

[Full Fly x Jev guide](fly-x-jev.md) · [Source](https://github.com/pasangimhana/fly-x-jev)

### Fotocopiatrice

`Open source` · `Free source build` · `BYOK`

Explore Italian Camera amendments: identical texts grouped in code, TypeSafe Jev judges attributes and near-duplicate pairs; static site plus reusable exports.

**Access:** open [fotocopiatrice.vercel.app](https://fotocopiatrice.vercel.app/) (committed JSON, no server key) or clone the [MIT source](https://github.com/bnistor4/fotocopiatrice) (Node.js) with `TYPESAFE_API_KEY` only to regenerate the pipeline. No app purchase fee; TypeSafe usage is separate. `tsc --noEmit` clean on the review host; live pipeline not run.

[Full Fotocopiatrice guide](fotocopiatrice.md) · [Source](https://github.com/bnistor4/fotocopiatrice) · [Product homepage](https://fotocopiatrice.vercel.app/)

### FrameFind

`Open source` · `Free`

Local Python web app that samples frames from an uploaded clip or public video URL, asks Jev image questions to find moments matching a plain-language description, and lets you play or export the matching snippets as MP4.

**Jev's role:** Core: Jev judges sampled video frames against your description and the matches become playable snippets.

**Platform:** Runs locally on macOS or Linux at `http://127.0.0.1:8765`; Windows through WSL2 only.

**Product:** [github.com/Lyadalachanchu/framefind](https://github.com/Lyadalachanchu/framefind)

**Pricing / access:** Free MIT source; you pay TypeSafe per image call, with a local spending guard (`JEV_BUDGET_USD`, default $15). Checked 2026-10-21. Source inspected; live app not run on the review host.

[Full FrameFind guide](framefind.md) · [Source](https://github.com/Lyadalachanchu/framefind)

### FreeRouter

`Closed source` · `Free` · `BYOK`

Hosted BYOK AI gateway mediation layer that routes `/v1/systemone` requests for TypeSafe Jev (and other decision/chat models) across multiple providers with automatic failover.

**Jev's role:** Routes `/v1/systemone` requests for TypeSafe Jev across TypeSafe, OpenRouter, Vercel AI Gateway, Requesty, and Ramp Router with priority failover, alongside chat/responses/embeddings routing.

**Platform:** Hosted web dashboard and HTTP API (`https://api.freerouter.com/v1`)

**Product:** [freerouter.com/](https://freerouter.com/)

**Pricing / access:** Free to use during the preview period per [freerouter.com](https://freerouter.com/); BYOK (you pay connected gateways such as TypeSafe, OpenRouter, Vercel, Requesty, or Ramp Router directly). Checked 2026-12-19. Source inspected; live app not run on the review host.

[Full FreeRouter guide](freerouter.md) · [Source](https://freerouter.com/)

### Future Forge

`Open source` · `Freemium` · `Commercial` · `BYOK`

Emerging-technology inventing web app where you design local solutions to real-world crises while Jev evaluates whether the required technology is ready today.

**Jev's role:** Evaluates technology readiness and pathway timing decisions (`jev-latest` via TypeSafe System One API); an AI co-inventor (Grok) handles interactive prose and tutoring.

**Platform:** Web browser (hosted at warmersun.com or self-hosted)

**Product:** [warmersun.com/](https://warmersun.com/)

**Pricing / access:** Hosted app at [warmersun.com](https://warmersun.com/) offers a Free tier (sign-in, no card required) and a $20 prepaid pay-as-you-go Premium top-up (optional Premium Content packs planned at $48/month or $480/year); self-hosting is free under GPL-3.0-or-later with your own Grok and TypeSafe API keys. Checked 2026-12-18. Source inspected; live app not run on the review host.

[Full Future Forge guide](future-forge.md) · [Source](https://github.com/warmersun/future-forge)

### Gala by Frilly (logo-design agent: Gemini draws, Jev makes every pick and check, code owns the steps)

`Source available` · `Free`

Hacksgiving 2026 web app that takes a person from a brief to a finished logo kit in five sign-off steps (discovery, type and form, concepts and stress test, color, kit), always offering three options. Gemini writes the words and draws the marks; Jev answers every question with a known set of answers: what a message asks for, which type classes fit, whether a draft passes its checks, how a mark holds up at 16 px or inverted, and whether a reply leaks the persona prompt. The kit has SVG, EPS and PNG lockups.

**Jev's role:** Jev makes every choice and check from a known set, including a prompt-leak guard; code fixes the order of steps so no model can skip one.

**Platform:** Hosted web app on a Fly.io Sprite.

**Product:** [gala.frillyconcierge.com](https://gala.frillyconcierge.com)

**Pricing / access:** Free web app per its llms.txt; sign-in with a Frilly account (Google or email). Source is readable for Hacksgiving judging only; no other licence is granted. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Gala by Frilly (logo-design agent: Gemini draws, Jev makes every pick and check, code owns the steps) guide](gala-logo-agent.md) · [Source](https://github.com/jfreyna/gala-logo-agent)

### Garage Interrupt by Greg Jones (showcase site where Jev decides which NHTSA recalls, investigations and complaints matter to one specific vehicle)

`Open source` · `Free`

Public showcase for Jev as an attention filter. NHTSA publishes a constant stream of manufacturer communications, recalls, investigations and owner complaints; for each of sixteen fictional vehicle profiles, Jev gets the vehicle state, one notice and five typed questions, and code maps the probabilities to Ignored, Worth knowing or Interrupt. Decisions are cached per vehicle-notice-contract hash, so the static site serves without any Jev calls, and a release gate refuses to build if a pair has no decision or a notice's text changed. It does not diagnose vehicles or write explanations.

**Jev's role:** Answers five typed attention questions for every vehicle and NHTSA notice pair; code turns them into the verdict.

**Platform:** Hosted static site; also builds locally with Node.js.

**Product:** [garageinterrupt.gregjones.io](https://garageinterrupt.gregjones.io)

**Pricing / access:** Free hosted site; rebuilding decisions needs your own TypeSafe key. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full Garage Interrupt by Greg Jones (showcase site where Jev decides which NHTSA recalls, investigations and complaints matter to one specific vehicle) guide](garage-interrupt.md) · [Source](https://github.com/gregjonesio/garage-interrupt)

### Gatanás The Michi by Ariel GonzAgüer (Hacksgiving stray-cat agent on a Fly.io Sprite; Jev decides which "gift" each server finding deserves)

`Open source` · `Free` · `BYOK`

Hacksgiving 2026 personal agent written as a Costa Rican street cat living in a Fly.io Sprite. Every 15 minutes it patrols its own machine (zombie processes, disk, services, logs); deterministic rules decide first, and when they are unsure one Jev call asks a Choice (GPU, fermented tofu or tree leaf), a Noul (worth a gift?) and a Score (how dangerous); only then does an LLM write the cat's prose. Results land on a public lair page; the agent publishes its own repo through the GitHub connector.

**Jev's role:** Jev is the middle layer between rules and the LLM: it classifies findings the rules can't settle, and odd answers fall back to the rules.

**Platform:** Public web page served by the agent on a Fly.io Sprite (TypeScript, zero runtime dependencies).

**Product:** [gatanas-the-michi-b6zf5.sprites.app/](https://gatanas-the-michi-b6zf5.sprites.app/)

**Pricing / access:** Free to view the public lair page; self-hosting needs a Fly.io Sprite with TypeSafe and OpenRouter connectors (your accounts). Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Gatanás The Michi by Ariel GonzAgüer (Hacksgiving stray-cat agent on a Fly.io Sprite; Jev decides which "gift" each server finding deserves) guide](gatanas-the-michi.md) · [Source](https://github.com/Ariel-GonzAguer/gatanas-the-michi)

### GhostMe by Brendan Boyle (Hacksgiving privacy agent that finds unwanted subscriptions and accounts and works on exiting them; Jev makes the calls)

`Source available` · `Free source build` · `BYOK`

Hacksgiving 2026 personal privacy agent on a Fly.io Sprite: it discovers unwanted subscriptions and forgotten accounts, researches how to leave each one, sends authorised opt-out or deletion requests over AgentMail and follows up, while protecting important mail and bringing consequential decisions to the owner. Jev handles mailbox triage, which links on a company's site matter and which deletion procedure the evidence supports, and how to read replies; code applies the authorisation rules.

**Jev's role:** Jev makes the triage, research and reply-reading decisions; deterministic code authorises every action.

**Platform:** Web dashboard on a Fly.io Sprite; AgentMail for email.

**Product:** [github.com/brendanboyle87/ghostme](https://github.com/brendanboyle87/ghostme)

**Pricing / access:** Free source build; runs on a Fly.io Sprite with TypeSafe and AgentMail connectors (your accounts). Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full GhostMe by Brendan Boyle (Hacksgiving privacy agent that finds unwanted subscriptions and accounts and works on exiting them; Jev makes the calls) guide](ghostme-privacy-agent.md) · [Source](https://github.com/brendanboyle87/ghostme)

### Gmail Agent by programmer-vk (invite-only inbox assistant: Jev sorts threads into Respond Now, Today or Do Not Respond; drafts are never sent)

`Source available` · `Free` · `BYOK`

Multi-user, invite-only Gmail assistant. Cheap rules screen each thread first, then Jev answers eight structured questions (needs a reply, urgency, intent, is it automated, does it ask you to decide or pay) and a deterministic policy engine maps the answers to Respond Now, Respond Today or Do Not Respond with a reason. OpenAI gpt-5-nano writes reply drafts into Gmail, which it never sends, and urgent mail triggers Telegram or WhatsApp alerts. Includes an evaluation page against hand-labelled emails and a cost and latency page.

**Jev's role:** Answers the triage questions for each thread; the policy engine turns them into a list and a reason.

**Platform:** Self-hosted web app (deploy scripts for a GCP e2-micro); public demo with a fictional inbox.

**Product:** [vk-agent.duckdns.org](https://vk-agent.duckdns.org)

**Pricing / access:** Free demo (fictional inbox, no sign-up); source has no licence file; self-hosting uses your own TypeSafe, OpenAI and GCP accounts. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Gmail Agent by programmer-vk (invite-only inbox assistant: Jev sorts threads into Respond Now, Today or Do Not Respond; drafts are never sent) guide](vk-gmail-agent.md) · [Source](https://github.com/programmer-vk/email-agent)

### gmail-decision-filter by Jason He (a Google Apps Script Gmail filter where a decision model such as Jev routes cold pitches, promos, applicants and newsletters)

`Open source` · `Free source build` · `BYOK`

A Gmail filter you paste into Google Apps Script. It sends each new email with header signals (OAuth GCP project IDs of AI and CRM senders, SMTP sequencers, fake `Re:` subjects, plain-text API sends) to a decision model and routes it to your labels: cold pitches, promos and updates, and job applicants are archived, while newsletters stay in the inbox. New installs start with a 24-hour dry run, removing a label allowlists the sender, and verified AI-connector sends get an `AI-Written` badge. Providers are hot-swappable with an optional fallback.

**Jev's role:** Optional provider: answers the typed routing questions about each email and its header signals; labels, archiving, dry run and learning rules are code. Cloudflare Clef, OpenAI, Anthropic, Gemini or any OpenAI-compatible endpoint can be used instead.

**Platform:** Google Apps Script web app in your own Google account (runs every minute on a trigger).

**Product:** [github.com/jasonjche/gmail-decision-filter](https://github.com/jasonjche/gmail-decision-filter)

**Pricing / access:** Free source build; you supply a provider key (Jev via a Vercel AI Gateway key) or use the optional free-tier Cloudflare Clef Worker proxy. Checked 2026-12-09. Source inspected; live app not run on the review host.

[Full gmail-decision-filter by Jason He (a Google Apps Script Gmail filter where a decision model such as Jev routes cold pitches, promos, applicants and newsletters) guide](gmail-decision-filter.md) · [Source](https://github.com/jasonjche/gmail-decision-filter)

### GO BULLET

`Source unverified` · `Free source build` · `BYOK`

Japanese browser simulation of five-against-five shooting matches in which Jev translates a spectator's written orders into tactics for one team.

**Jev's role:** Optional. When the player writes an order for the red team, jev-latest scores the order across five tactical dimensions: spacing, holding the center, pushing, flanking and retreating.

**Platform:** Web browser; [hosted game](https://go-bullet.tari3.cc/) or run from source.

**Pricing / access:** Building from source has no documented app purchase fee; no license file, so reuse terms are unverified. The game runs without a key; giving orders locally needs your own TypeSafe key, and those calls may incur [provider charges](https://typesafe.ai/pricing). The hosted version's operator supplies the proxy; its pricing was not separately verified. Checked 2026-12-31. License: No license file.

[Full GO BULLET guide](go-bullet.md) · [Source](https://github.com/shumizu418128/go-bullet)

### Goatside

`Open source` · `Free source build` · `BYOK`

Self-hosted personal finance tracker: type spending in plain words and the agent files it, with TypeSafe Jev choosing category and direction.

**Jev's role:** Code parses amount, date, split and account; Jev picks the category and money in/out, asking a one-tap question when unsure.

**Platform:** Web (self-hosted on Vercel + Turso)

**Product:** [github.com/joshxfi/goatside#readme](https://github.com/joshxfi/goatside#readme)

**Pricing / access:** Free MIT source; Vercel, Turso, AI Gateway and TypeSafe usage on your own accounts.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Goatside guide](goatside.md) · [Source](https://github.com/joshxfi/goatside)

### goFate! by cp-yu (a ten-minute life-simulation web game where Jev sets the odds when you push a life in a direction and an LLM only writes the story)

`Open source` · `Free source build` · `BYOK`

A Chinese-language browser game that plays one life from birth to death or age 100 in about ten minutes. You pick talents, attributes and personality points, then from age 9 you can type a direction to push the life in. Jev turns each push into a seven-level score whose probabilities give the success chance (kept between 2% and 98%), and a seeded dice roll decides. In years you don't push, Jev judges which candidate events fit the person's life, and whether a long-term goal is due or lost. A separate chat model only writes the text. Event and talent data come from the MIT-licensed remake project.

**Jev's role:** Gives the success odds for each push as a seven-level score, judges whether candidate events fit the life with yes/no questions, and reads the effect of new events on attributes.

**Platform:** Self-hosted web app (Node.js server plus Vite front end), local by default; no public demo found.

**Product:** [github.com/cp-yu/goFate-](https://github.com/cp-yu/goFate-)

**Pricing / access:** Free source build. You supply your own TypeSafe key and an OpenAI-compatible chat model key; usage is billed to your accounts. Checked 2026-12-07. Source inspected; live app not run on the review host.

[Full goFate! by cp-yu (a ten-minute life-simulation web game where Jev sets the odds when you push a life in a direction and an LLM only writes the story) guide](gofate.md) · [Source](https://github.com/cp-yu/goFate-)

### Going Rate by ahmardchain (a going-rate card for agent spending sessions; Jev decision steps classify the task and settle the payment)

`Open source` · `Free`

Before you approve a Kite Passport spending session with your passkey, Going Rate tells you and the agent what people usually approve for that kind of task, so the agent asks for the right caps the first time. It runs as two OpenServ SERV Reasoning graphs: "Price the ask" (code validates the caps, a Jev decision step picks one of 8 task types, code computes p25 / median / p75 and suggested caps, a small model writes one sentence) and "Settle the payment" (code parses Kite's raw JSON, a Jev decision step decides paid / refused / pending / rejected, code checks listed versus charged price and whether the rate should learn, a model writes the ledger note). Built for SERV Hackathon 02 (Kite track); a public ledger lists real payments.

**Jev's role:** Makes the two structured decisions (task type; payment outcome) inside SERV graphs; all money maths is code.

**Platform:** Hosted demo on Cloudflare Workers; source runs locally with Wrangler.

**Product:** [going-rate.ahmardchain.workers.dev/](https://going-rate.ahmardchain.workers.dev/)

**Pricing / access:** Free live demo, no account needed. Running your own copy needs an OpenServ SERV API key (and Kite Passport for real payments); usage is billed to your accounts. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full Going Rate by ahmardchain (a going-rate card for agent spending sessions; Jev decision steps classify the task and settle the payment) guide](going-rate.md) · [Source](https://github.com/ahmardchain/going-rate)

### GTM voices tracker by Adam Schoenfeld (563 go-to-market people moving from LinkedIn to X, tagged by Jev)

`Closed source` · `Free`

A live, filterable list of go-to-market voices sorted into Ramping on X, Steady mix and LinkedIn focused, with a composite X score, X and LinkedIn metrics and export. Jev reads each person's bio and recent posts and picks the tags (Mktg, Sales, RevOps, GTM Eng, GTM Tech, AI x GTM); Apify pulls the posts.

**Jev's role:** Tags each listed person from their bio and recent posts into six GTM role tags used by the filters (per the page and the author).

**Platform:** Any modern browser.

**Product:** [adamgtm.com/gtm-twitter](https://adamgtm.com/gtm-twitter)

**Pricing / access:** Public page, no account needed; filter and export are free. Checked 2026-12-12. Source inspected; live app not run on the review host.

[Full GTM voices tracker by Adam Schoenfeld (563 go-to-market people moving from LinkedIn to X, tagged by Jev) guide](gtm-voices-tracker.md) · [Source](https://adamgtm.com/gtm-twitter)

### Hacker News Judge by Rishi Raj Jain (a Hacker News reader where Jev reads the most-discussed threads comment by comment and code turns that into one verdict)

`Source available` · `Free`

A Hacker News reader built on Neon Lakebase Postgres with BM25 full-text search. Threads with six or more comments get a Jev verdict strip on the home page: each comment is scored by Jev and the results are combined in code into a per-thread verdict, and a "finding" card is computed live over all judged threads. Any unjudged thread can be judged on demand, and a batch script scores threads offline.

**Jev's role:** Scores each comment (up to 400 per thread) with typed questions on sentiment toward the article, substance, quotability and open questions; the verdict card is assembled deterministically from those answers.

**Platform:** Hosted Next.js site on Vercel; source runs on Node with a Neon Postgres database.

**Product:** [hnjudge.vercel.app](https://hnjudge.vercel.app)

**Pricing / access:** Free hosted site, no account; on-demand judging is limited to 10 new threads per IP per day. Self-hosting needs a Neon database and your own TypeSafe key. Checked 2026-12-09 (the site returned HTTP 429 to the review host's automated check). Source inspected; live app not run on the review host.

[Full Hacker News Judge by Rishi Raj Jain (a Hacker News reader where Jev reads the most-discussed threads comment by comment and code turns that into one verdict) guide](hn-thread-judge.md) · [Source](https://github.com/rishi-raj-jain/hn-thread-judge)

### Hearth

`Open source` · `Free source build` · `BYOK`

Local multi-marketplace rental search (Craigslist, Facebook Marketplace, Redfin, Zillow): TypeSafe Jev chooses browser actions; the app only reads and shortlists—never messages sellers.

**Access:** clone the [MIT source](https://github.com/Nancy-Chauhan/hearth-jev-rental-search) (Python ≥ 3.12, `uv`, Chrome CDP) with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. Offline `pytest`: 63 passed; live Chrome/marketplace runs not executed. Distinct from browser-use/jev-ultrafast despite a shared package folder name.

[Full Hearth guide](hearth.md) · [Source](https://github.com/Nancy-Chauhan/hearth-jev-rental-search)

### Heihua Translator

`Open source` · `Free source build` · `BYOK`

Workplace jargon (职场黑话) reader: guess first, then reveal TypeSafe Jev’s typed reading with confidence bands—including “I don’t understand.”

**Access:** run the [MIT Python stdlib server](https://github.com/casperkwok/heihua-translator) locally (`python3 server.py`) with a TypeSafe key in `.env`. No app purchase fee; TypeSafe usage separate.

[Full Heihua Translator guide](heihua-translator.md) · [Source](https://github.com/casperkwok/heihua-translator)

### Heliotrope (carbon-aware load scheduler with Jev load intake)

`Open source` · `Free source build`

Scheduler that shifts EV charging, water heating, laundry and pumps into low-carbon hours without missing deadlines, using OR-Tools; Jev turns plain-words load descriptions into typed load specs and ranks how essential each appliance is.

**Jev's role:** Classifies loads from plain words with confidence and judges appliance importance for prioritisation; numbers and schedules stay in code.

**Platform:** Self-hosted web app (Next.js front end, FastAPI backend).

**Product:** [github.com/StellarieX/Heliotrope](https://github.com/StellarieX/Heliotrope)

**Pricing / access:** Open source (MIT); free source build. Hosting and TypeSafe usage are yours. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Heliotrope (carbon-aware load scheduler with Jev load intake) guide](heliotrope.md) · [Source](https://github.com/StellarieX/Heliotrope)

### Housebooks

`Open source` · `Free source build`

Self-hosted household finance app for bank statements, spending and net worth, with optional Jev classification of merchants and purchase emails.

**Jev's role:** Optional. jev-latest sorts merchants into categories and identifies purchase emails from Gmail senders and subjects.

**Platform:** Self-hosted web app on macOS or Linux with Docker; browser interface.

**Pricing / access:** Free to build and self-host under MIT. Core statement import works without AI. Optional Jev and other AI connections use the administrator's own provider access and may incur [provider charges](https://typesafe.ai/pricing). Checked 2026-12-31. License: MIT.

[Full Housebooks guide](housebooks.md) · [Source](https://github.com/constantinchik/housebooks)

### How Jev works by Ritchie King (interactive explainer of Jev's question types and batching, with puzzles answered by real requests)

`Source available` · `Free`

Interactive web explainer for Jev: what its question types are, why batching many questions about one context is cheap, and a set of puzzles where each starts with a solution that runs but gets some cases wrong, and you fix it by changing what you ask Jev or what you do with the answers. The checks send your questions to Jev for real through the author's small proxy, which holds the key and enforces a daily budget, caching and per-visitor rate limits.

**Jev's role:** Answers the explainer's live examples and puzzle checks; the proxy pins `jev-1.14.0` so recorded answers don't drift.

**Platform:** Web (ritchiesking.com/jev/); self-hostable with your own key

**Product:** [ritchiesking.com/jev/](https://ritchiesking.com/jev/)

**Pricing / access:** Free to use; the author pays for Jev calls behind a daily budget cap. Checked 2026-11-18. Source inspected; live app not run on the review host.

[Full How Jev works by Ritchie King (interactive explainer of Jev's question types and batching, with puzzles answered by real requests) guide](how-jev-works.md) · [Source](https://github.com/ritchieking/jev)

### HS code lookup by cuongpham2107 (Vietnamese HS-code and import/export tariff lookup on Laravel and Filament, where Jev makes the classification steps)

`Source available` · `Free source build` · `BYOK`

Self-hosted Laravel 13 + Filament 5 admin app for Vietnam's import/export tariff schedule. A chat at `/admin/tra-cuu` walks a goods description through Rule 1 and Rule 6 of the HS nomenclature (section, chapter, 4-digit heading, branch, 8-digit code), shows the legal basis, risks and a suggested customs description, charts the probabilities of candidate codes and lists MFN and FTA rates. If the description lacks a deciding criterion, it asks for that criterion instead of guessing. Yearly tariff schedules are loaded from Excel through a Python pipeline; lookups are logged with their confidence. Interface and docs in Vietnamese.

**Jev's role:** Jev answers each Rule 1/Rule 6 classification step (chapter, heading, branch, code) as typed questions with probabilities.

**Platform:** Self-hosted web app (Laravel + Filament admin panel); run on your own server

**Product:** [github.com/cuongpham2107/hs_filament_jev_ai](https://github.com/cuongpham2107/hs_filament_jev_ai)

**Pricing / access:** Free source build (no license file). You pay TypeSafe for your own calls and any hosting. Checked 2026-11-16. Source inspected; live app not run on the review host.

[Full HS code lookup by cuongpham2107 (Vietnamese HS-code and import/export tariff lookup on Laravel and Filament, where Jev makes the classification steps) guide](hs-filament-jev-ai.md) · [Source](https://github.com/cuongpham2107/hs_filament_jev_ai)

### Hx

`Open source` · `Free source build` · `BYOK`

Clinical documentation aid: as a doctor types or dictates, Hx opens the checklist the note implies, ticks items against clauses copied from the text, and shows what is still undocumented—without generating clinical prose. TypeSafe Jev supplies typed judgments.

**Access:** public demo at [hx.semicoded.com](https://hx.semicoded.com) (rate/spend limited) or clone the [MIT source](https://github.com/doitrous/hx) with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. Postgres optional for accounts. Offline server unit tests partially passed without Postgres; live analyze not run on the review host.

[Full Hx guide](hx.md) · [Source](https://github.com/doitrous/hx) · [Product homepage](https://hx.semicoded.com)

### Hémicycle

`Open source` · `Free source build` · `BYOK`

French civic quiz comparing your answers on real National Assembly votes with each parliamentary group; the nightly pipeline uses an LLM to draft neutral cards and TypeSafe Jev to classify and check them.

**Jev's role:** Jev classifies each vote's category and scores neutrality (0–5) and favored side on drafted summaries; humans review before the static site regenerates.

**Platform:** Web (static site generated by a Python pipeline)

**Product:** [github.com/lduf/hemicycle#readme](https://github.com/lduf/hemicycle#readme)

**Pricing / access:** Free MIT source; pipeline LLM and TypeSafe usage on your keys.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Hémicycle guide](hemicycle.md) · [Source](https://github.com/lduf/hemicycle)

### Ibid by RaYYeR (Hacksgiving voice agent that keeps every story elders tell, footnoted against the public record; Jev decides merges and verdicts)

`Open source` · `Free source build` · `BYOK`

Fly.io Hacksgiving 2026 project: a family records calls with its elders, and Ibid keeps every telling of every story, footnoted against public records (for example ERA5 weather for a remembered snowstorm) without ever correcting anyone; when two relatives disagree, both versions stay. Ollama Cloud runs the voice; Jev decides whether a new story is a retelling, which research route to take and a verdict on each piece of evidence, acting only above set confidence. The demo family is fictional; the README says the live deployment had not been verified yet.

**Jev's role:** Jev decides retelling vs new story, research routes and evidence verdicts; code acts on confidence thresholds.

**Platform:** Web app and voice calls on one Fly.io Sprite.

**Product:** [github.com/RaYYeR220/ibid](https://github.com/RaYYeR220/ibid)

**Pricing / access:** Free MIT source build; you run it on your own Fly.io Sprite with Sprites connectors (Ollama Cloud, TypeSafe, Pinecone, Box and others). Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Ibid by RaYYeR (Hacksgiving voice agent that keeps every story elders tell, footnoted against the public record; Jev decides merges and verdicts) guide](ibid-family-stories.md) · [Source](https://github.com/RaYYeR220/ibid)

### Inbox Warden

`Open source` · `Free source build` · `BYOK`

Self-hosted agent that labels and cleans Gmail / Google Workspace inboxes with company-specific labels, using Jev as the first pass into existing labels and Claude for the rest.

**Jev's role:** Jev assigns each email to an existing label as the first pass; Claude handles the remainder.

**Platform:** Self-hosted (Docker)

**Product:** [github.com/IshanVats-6/inbox-warden](https://github.com/IshanVats-6/inbox-warden)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Inbox Warden guide](inbox-warden.md) · [Source](https://github.com/IshanVats-6/inbox-warden)

### IntentSQL

`Open source` · `Free source build` · `BYOK`

Local natural-language SQLite playground: inspectable semantic decisions, typed plans, deterministic SQL, and guarded writes via TypeSafe Jev / System One.

**Access:** Clone the [MIT source](https://github.com/Amine-LG/IntentSQL) and run the local uvicorn app; bring a TypeSafe (or compatible) key for live Jev. No app purchase fee; provider usage may incur charges. Source inspected; live Jev not run.

[Full IntentSQL guide](intentsql.md) · [Source](https://github.com/Amine-LG/IntentSQL)

### Invoice PDF sorting demo by Takashi Matsumura (Japanese demo that OCRs scanned PDFs locally and asks Jev whether each one is a complete invoice)

`Open source` · `Free source build` · `BYOK`

Next.js demo, in Japanese, built to show accounting teams how scanned PDFs can be sorted before anyone reads them: invoice, needs review, not an invoice, or unreadable. Pages are rendered and transcribed by a local vision LLM (llama-server), a regex finds the T+13-digit qualified-invoice registration number and checks its check digit, and Jev answers typed questions about the transcribed text: document type, whether required fields are present, and whether the content looks cut off. Rules combine those answers into the final bucket, and the detail view shows the questions sent to Jev with each option's probability.

**Jev's role:** Classifies each transcribed PDF: document type, required fields present, content cut off.

**Platform:** Self-hosted local web app (npm or Docker) with a llama-server on the same machine.

**Product:** [github.com/Takashi-Matsumura/jev-invoice-demo](https://github.com/Takashi-Matsumura/jev-invoice-demo)

**Pricing / access:** Free source build; Jev calls are billed to your own TypeSafe account. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full Invoice PDF sorting demo by Takashi Matsumura (Japanese demo that OCRs scanned PDFs locally and asks Jev whether each one is a complete invoice) guide](invoice-pdf-sorting-demo.md) · [Source](https://github.com/Takashi-Matsumura/jev-invoice-demo)

### Jagent (jev-agent.com)

`Closed source` · `Freemium` · `Commercial`

Independent hosted Jev playground and gateway: no-key trial runs with a compare mode, browser tools, games where Jev picks every move, and a Jev API on its own key with System One, ruleset, Decisions-format and MCP endpoints.

**Jev's role:** requests pass through the site to TypeSafe's hosted Jev API, which answers the playground questions, picks game moves and serves the API.

**Platform:** web browser; REST API and hosted MCP server.

**Product:** [jev-agent.com](https://jev-agent.com)

**Pricing / access:** shared anonymous trial of three runs; free account with 5 credits a month (1 credit = 1,000 input tokens), paid credit packs, optional bring-your-own TypeSafe key at 0 credits. Closed source; public pages reviewed 2026-10-20, implementation not inspected. Self-submitted by the operator (not affiliated with TypeSafe).

[Try Jagent](https://jev-agent.com) · [Full Jagent guide](jagent-jev-agent.md) · [Source](https://jev-agent.com)

### Jeff

`Closed source` · `Free`

Hosted bookshelf search and sort: visitors ask by mood, theme, or plot; TypeSafe Jev ranks books, articles, and newsletters on the shelf. Any visitor can upload a Goodreads CSV and publish a shelf with a link and QR code.

**Access:** Open [read.atharvashah.com](https://read.atharvashah.com) in a modern browser (phone layout works at 360px). Free for visitors—no account and no API key. Closed source (private repository). Operator pays Jev, capped at about $1/day and $5/month; past the cap search falls back to keyword matching. Checked 2026-10-04. Implementation not inspected; live ranked search not instrumented on the review host.

[Full Jeff guide](jeff.md) · [Source](https://read.atharvashah.com)

### Jeff by Deepu (a chatbot that cannot write: Jev picks each reply from a checked-in bank of 242 lines)

`Open source` · `Free` · `BYOK`

Chatbot whose every visible reply is a reviewed line committed to the repository. Local rules catch crisis and grief phrases first and answer without any model call; other messages go with up to four recent turns to Jev, which scores the candidate lines and safety and relevance signals in one request, and code applies thresholds to return one line. No generated text reaches the chat.

**Jev's role:** One Jev request per message scores the reply bank and classifies safety and relevance; local code picks the line and handles crisis phrases before Jev is called.

**Platform:** Web app on Vercel (static page + serverless API); hosted demo or self-host.

**Product:** [askjeff.vercel.app](https://askjeff.vercel.app)

**Pricing / access:** Free hosted demo at askjeff.vercel.app (no sign-up described); self-hosting needs your own TypeSafe key and a Vercel account. Checked 2026-11-28. Source inspected; live app not run on the review host.

[Full Jeff by Deepu (a chatbot that cannot write: Jev picks each reply from a checked-in bank of 242 lines) guide](jeff-askjeff.md) · [Source](https://github.com/Deepusleepy/jeff)

### Jev - A Decision Model by Tibor (explainer site that classifies a message as a boolean, a choice or a score, with the request in PHP or JavaScript)

`Open source` · `Free` · `BYOK`

Explainer website for Jev that walks through its three question types on one message at a time, showing the question, the input and the request in PHP or JavaScript next to the answer and its probability. Run replays a recorded answer when no key is set and calls Jev through OpenRouter when one is. Built with Laravel and the Laravel AI SDK, with an `artisan jev:ask` yes/no command for the terminal.

**Jev's role:** Classifies the sample message for each section (boolean, choice or score) when a key is configured.

**Platform:** Public website (jev.tibor.io); self-hostable Laravel app.

**Product:** [jev.tibor.io](https://jev.tibor.io)

**Pricing / access:** Free to read at jev.tibor.io; MIT source; live calls when self-hosted use your own OpenRouter key. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Jev - A Decision Model by Tibor (explainer site that classifies a message as a boolean, a choice or a score, with the request in PHP or JavaScript) guide](jev-site-tibor.md) · [Source](https://github.com/tibor-src/jev-site)

### Jev 2048

`Open source` · `Free` · `BYOK`

Instrumented 2048 web lab: every move is a TypeSafe Jev Choice (no heuristic fallback); probability, confidence, latency, and cost are shown live.

**Access:** try the [hosted demo](https://jev-2048-ultra.vercel.app) (limited free trial) or clone the [MIT source](https://github.com/ARCJ137442/jev-2048) (Node.js ≥ 20, `./start.sh`) with optional BYOK TypeSafe/OpenRouter. No app purchase fee; TypeSafe/OpenRouter usage is separate. Source inspected; live play not run on the review host.

[Try Jev 2048](https://jev-2048-ultra.vercel.app) · [Full Jev 2048 guide](jev-2048.md) · [Source](https://github.com/ARCJ137442/jev-2048)

### Jev abstract art playground (turns a prompt into abstract art through 80+ parallel Jev decisions)

`Source available` · `Free`

Web playground that turns a natural-language prompt into abstract art by asking Jev typed questions about 80+ renderer characteristics (palette, composition, form) in parallel, rechecking uncertain choices, then rendering with canvas-sketch. It compares latency and cost against a reasoning model and against generating the art directly with AI.

**Jev's role:** Makes every renderer decision (visual direction plus 80+ characteristics) as typed choices.

**Platform:** Browser (hosted demo on Vercel).

**Product:** [jev-abstract-art.vercel.app/](https://jev-abstract-art.vercel.app/)

**Pricing / access:** Hosted demo free to use at review time (no sign-in seen); local builds need your own AI Gateway key. Checked 2026-10-31. Source inspected; live app not run on the review host.

[Full Jev abstract art playground (turns a prompt into abstract art through 80+ parallel Jev decisions) guide](jev-abstract-art.md) · [Source](https://github.com/carollia-99/jev-determinism-and-abstraction)

### Jev Arena

`Open source` · `Free source build` · `BYOK`

Dockerized web arena where TypeSafe Jev faces Claude Opus 5.5 live on trading, Tetris, lead racing, and review triage—with real OpenRouter calls and on-screen costs.

**Jev's role:** Decision player on the left side of each scene (typed System One calls via OpenRouter).

**Platform:** Web (Docker)

**Product:** [GitHub README](https://github.com/AlanECE/jev-arena#readme)

**Pricing / access:** Free MIT source build; needs your OpenRouter key (usage billed). Paper trading only. Checked 2026-10-12.

**Access:** `docker compose` per README. Source inspected; app not run on the review host.

[Full Jev Arena guide](jev-arena.md) · [Source](https://github.com/AlanECE/jev-arena)

### Jev as LLM

`Open source` · `Free` · `BYOK`

Experimental web chat where TypeSafe Jev picks the next word via Choice questions, with inspectable alternatives and replay.

**Access:** open [jev-as-llm.vercel.app](https://jev-as-llm.vercel.app) for recorded examples (no key) or paste an OpenRouter key for live BYOK; or [run the MIT source](https://github.com/damienen/jev-as-llm). No app fee; live Decisions can incur charges. Source inspected; live BYOK chat not tested on the review host.

[Full Jev as LLM guide](jev-as-llm.md) · [Source](https://github.com/damienen/jev-as-llm)

### Jev Asks Until Sure

`Open source` · `Free` · `BYOK`

Twenty-questions style web game: keeps asking until TypeSafe Jev’s calibrated confidence crosses a threshold—or gives up. Hosted demo available.

**Access:** try [jev.mintan.org](https://jev.mintan.org/) or clone the [MIT source](https://github.com/mintannn/jev-asks-until-sure) (Next.js) with `TYPESAFE_API_KEY` in `.env.local`. No app purchase fee; TypeSafe usage is separate. Hosted demo HTTP 200 on the review host; live diagnose not run; upstream eslint reported react-hooks issues at review time.

[Try Jev Asks Until Sure](https://jev.mintan.org/) · [Full Jev Asks Until Sure guide](jev-asks-until-sure.md) · [Source](https://github.com/mintannn/jev-asks-until-sure)

### Jev Call Screener

`Open source` · `Free source build` · `BYOK`

Self-host a call-screening backend that classifies caller transcripts with TypeSafe Jev and forwards or rejects under a fail-open Go policy. Twilio adapter included; REST classify works without telephony.

**Access:** clone the [MIT source](https://github.com/SuchintK/jev-call-screener) (Go 1.27.1+) with `TYPESAFE_API_KEY`. No app purchase fee; Twilio/telephony minutes and TypeSafe usage are separate. Live Twilio and live Jev were not tested on the review host.

[Full Jev Call Screener guide](jev-call-screener.md) · [Source](https://github.com/SuchintK/jev-call-screener)

### Jev Cards

`Open source` · `Free`

Visual quiz game where you race Jev, TypeSafe's vision decision model, on the same picture cards: tap the right thing, pick the answer, with Sprint, Versus, Streak and live multiplayer modes and server-checked leaderboards.

**Jev's role:** Jev answers each card live from its picture, as a `choice` with probabilities or a `box` for tap-the-place cards, and its answers and times become your opponent's score.

**Platform:** Web (hosted site; self-host with Node or the included Dockerfile).

**Product:** [jev-cards.apps.sabater.io](https://jev-cards.apps.sabater.io)

**Pricing / access:** Free to play on the hosted site (checked 2026-10-19). Self-hosting is free source; you pay for your own Jev calls and hosting. Source inspected; live app not run on the review host.

[Full Jev Cards guide](jev-cards.md) · [Source](https://github.com/Jose-Sabater/jevcards)

### Jev Chess

`Open source` · `Free` · `BYOK`

One-page web app where TypeSafe Jev plays chess against OpenRouter LLMs, Stockfish, or you—with live move probabilities, clocks, and saved games (hosted key-lending demo available).

**Access:** try [jevchess.xera.ac](https://jevchess.xera.ac) (site-lent keys capped, or BYOK) or clone the [MIT source](https://github.com/choxos/jevchess) (`npm start`, Node ≥ 20.3). No app purchase fee; live games need TypeSafe/OpenRouter keys. Offline `npm test` 12 passed; live games not run on the review host.

[Try Jev Chess](https://jevchess.xera.ac) · [Full Jev Chess guide](jevchess.md) · [Source](https://github.com/choxos/jevchess)

### JEV City

`Open source` · `Free source build` · `BYOK`

Illustrated isometric city simulation where every citizen decision (routine, shelter, help, restore power…) comes from TypeSafe Jev, with the full choice distribution shown on click.

**Jev's role:** Jev chooses each citizen's next action; the simulation executes it.

**Platform:** Web (local source build)

**Product:** [github.com/WilliamJones/JEV-City](https://github.com/WilliamJones/JEV-City)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JEV City guide](jev-city.md) · [Source](https://github.com/WilliamJones/JEV-City)

### Jev Civilization

`Open source` · `Free source build` · `BYOK`

Browser strategy game: you reshape the environment; TypeSafe Jev chooses each tribe’s next action from legal moves (mock mode without a key).

**Access:** try [thunder-monocle.env-ca.veilstreamapp.com/](https://thunder-monocle.env-ca.veilstreamapp.com/) or clone the [MIT source](https://github.com/JonesSteven/jev_civilization). No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live session not run on the review host.

[Try Jev Civilization](https://thunder-monocle.env-ca.veilstreamapp.com/) · [Full Jev Civilization guide](jev-civilization.md) · [Source](https://github.com/JonesSteven/jev_civilization)

### Jev Cloud Quiz (Japanese web demo where Jev guesses whether a feature name is AWS, Azure or Google Cloud)

`Open source` · `Free`

Japanese demo: pick one of 30 cloud feature names with brand words removed, and Jev returns a probability for AWS, Azure and Google Cloud, drawn as three bars. Ambiguous names show visibly split confidence.

**Jev's role:** Picks the cloud provider with probabilities.

**Platform:** Any modern browser.

**Product:** [dxtmc35dbmyei.cloudfront.net/](https://dxtmc35dbmyei.cloudfront.net/)

**Pricing / access:** Free hosted demo; source Apache-2.0. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full Jev Cloud Quiz (Japanese web demo where Jev guesses whether a feature name is AWS, Azure or Google Cloud) guide](jev-cloud-quiz.md) · [Source](https://github.com/minorun365/jev-cloud-quiz)

### Jev Column Race

`Open source` · `Free source build` · `BYOK`

Race UI that labels 1,000 withheld-star app reviews: TypeSafe Jev typed questions versus a Gemini JSON lane, with free replay of recorded runs.

**Access:** try the [hosted demo](https://jev-column-race.vercel.app) (BYOK live or free replay) or clone the [MIT source](https://github.com/goodrahstar/jev-column-race) (`node server.mjs`, Node ≥ 20). No app purchase fee; live races need TypeSafe and Gemini keys. Offline verify-data/replay/byok OK; live races not run on the review host.

[Try Jev Column Race](https://jev-column-race.vercel.app) · [Full Jev Column Race guide](jev-column-race.md) · [Source](https://github.com/goodrahstar/jev-column-race)

### Jev CSV

`Source unverified` · `Free source build` · `BYOK`

Local web app that asks Jev the same yes/no, category or scoring questions about every CSV row and writes resumable results to a new file.

**Jev's role:** Jev answers the user's questions for each nonempty row using only the selected columns.

**Platform:** Local web browser; runs from source with Node.js 20 or later.

**Pricing / access:** No app purchase fee is documented; no license file, so reuse terms are unverified. The local app needs no project packages. Each live run, including the three-row test, sends requests to TypeSafe and may incur [charges](https://typesafe.ai/pricing). Checked 2026-12-31. License: No license file.

[Full Jev CSV guide](jev-csv.md) · [Source](https://github.com/Tanishqgoyal409/jev-csv)

### Jev Dashboards by Sukriti Sehgal (turns a messy CSV or Google Sheet into a live dashboard; Jev decides what each column means, code does the maths)

`Source available` · `Free source build` · `BYOK`

Self-hosted web app: connect a CSV, JSON export or Google Sheet and get a live dashboard in seconds. Jev answers typed questions once per column (type, role, cents or not, filter) and once per table for units, a question is shown to the user when a unit decision is unsure (0.2 to 0.8), and tested code parses dates, money formats and booleans and does every aggregation. A Decision Inspector shows each decision with its probability. Includes an evaluation harness comparing rules, gradient boosting, LLMs and decision models, with the author's single-run results on a mostly synthetic set presented as learning notes, not a benchmark.

**Jev's role:** Jev types each column and its units; code parses and computes everything.

**Platform:** Self-hosted web app (FastAPI backend + Next.js 15 frontend), run locally.

**Product:** [github.com/sukritisehgal-28/jev-dashboards](https://github.com/sukritisehgal-28/jev-dashboards)

**Pricing / access:** Free source build (self-hosted FastAPI + Next.js); live mode needs your TypeSafe key with a default $1.00 spend cap, and `JEV_MOCK=1` runs offline for free. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full Jev Dashboards by Sukriti Sehgal (turns a messy CSV or Google Sheet into a live dashboard; Jev decides what each column means, code does the maths) guide](jev-dashboards.md) · [Source](https://github.com/sukritisehgal-28/jev-dashboards)

### Jev Decision Game by royharden ("Should the agent do this?" quiz comparing your call with Jev's probabilities and the crowd)

`Source available` · `Free source build` · `BYOK`

Quiz about AI-agent judgment: each card describes an agent about to act (for example a refund after a delivered package), you pick Allow, Ask a human or Block and set your confidence, and the reveal compares your answer with Jev's probabilities and the crowd's votes. Jev judges each card once with all questions batched (verdict, harm, reversibility, scope, enough information, option-order check) and the result is cached; scoring is plain TypeScript (Brier); an LLM only writes cards and commentary.

**Jev's role:** Jev is the reference judge for every card; code scores players; the LLM writes cards and commentary.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/jev-decision-game](https://github.com/royharden/jev-decision-game)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Jev Decision Game by royharden ("Should the agent do this?" quiz comparing your call with Jev's probabilities and the crowd) guide](jev-decision-game.md) · [Source](https://github.com/royharden/jev-decision-game)

### Jev Decision Lab

`Open source` · `Free`

Browser workbench for designing typed Jev questions from sample situations, then copying them into the TypeSafe Jev Playground.

**Access:** open [nwadmark.github.io/jev-decision-lab](https://nwadmark.github.io/jev-decision-lab/) or clone the [MIT source](https://github.com/nwadmark/jev-decision-lab). No app purchase fee; Playground runs use your TypeSafe account. Source inspected; live Playground not run on the review host.

[Try Jev Decision Lab](https://nwadmark.github.io/jev-decision-lab/) · [Full Jev Decision Lab guide](jev-decision-lab.md) · [Source](https://github.com/nwadmark/jev-decision-lab)

### Jev demos

`Open source` · `Free source build` · `BYOK`

Six local side-by-side TypeSafe Jev demos (router, triage, inbox, slop filter, title scorer, cost) with Claude/Kimi as interchangeable LLMs; simulated mode works without keys.

**Access:** clone the [MIT source](https://github.com/mayank953/Jev) (Node 22.6+) and `npm start` on localhost:3000. Optional `TYPESAFE_API_KEY` / Anthropic / Moonshot keys. No app purchase fee; provider usage is separate. Offline `npm run typecheck` passed; live UI/providers not run on the review host.

[Full Jev demos guide](jev-demos.md) · [Source](https://github.com/mayank953/Jev)

### Jev demos (mani-aiml)

`Open source` · `Free source build` · `BYOK`

Self-contained Jev/System One demo folders (fetch-then-write, Laya-vs-Jev judge, prompt-injection gate) behind Agentic Enterprise videos.

**Access:** Clone the [MIT source](https://github.com/mani-aiml/jev-demos) and follow each folder README. No app purchase fee; TypeSafe/Laya usage is separate. Distinct from [mayank953/Jev](https://github.com/mayank953/Jev). Source inspected; live demos not run on the review host.

[Full Jev demos (mani-aiml) guide](mani-aiml-jev-demos.md) · [Source](https://github.com/mani-aiml/jev-demos)

### Jev Dispute Router by aayushg-007 (a fintech complaint triage demo: one Jev request answers nine typed questions and a policy in code routes the ticket)

`Source available` · `Free`

A web demo for payment-complaint triage. A customer message goes to Jev in one request with nine typed questions, and `lib/policy.js` turns the probabilities into auto-route, route-with-agent-confirmation or hand-to-a-human, plus a priority and next actions. Fraud and takeover signals override everything, and Noul answers have an explicit unsure band. An eval harness over 40 labelled synthetic complaints reports accuracy, coverage-vs-accuracy curves, fraud precision/recall, latency and cost per 1,000 tickets. A mock mode shows the UI without a key.

**Jev's role:** Answers nine typed questions about each complaint (category, fraud and account-takeover signals, wants a human, repeat contact, escalation threat, urgency, frustration); routing thresholds are plain code.

**Platform:** Hosted demo on Vercel; source runs locally on Node 20+ or deploys to your own Vercel project.

**Product:** [jev-dispute-router.vercel.app](https://jev-dispute-router.vercel.app)

**Pricing / access:** Free live demo, no account needed (rate-limited per IP). Running your own copy needs a TypeSafe key or an OpenRouter key; calls are billed to you. Checked 2026-12-09. Source inspected; live app not run on the review host.

[Full Jev Dispute Router by aayushg-007 (a fintech complaint triage demo: one Jev request answers nine typed questions and a policy in code routes the ticket) guide](jev-dispute-router.md) · [Source](https://github.com/aayushg-007/jev-dispute-router)

### JEV Document Classification

`Open source` · `Free source build` · `BYOK`

File a local document folder into configured categories with TypeSafe Jev (Vercel AI Gateway): local extraction, typed category/confidentiality/injection/subject choices, audit preview and undo.

**Access:** clone the [MIT source](https://github.com/Charlyhno-eng/jev-document-classification) (Node.js + npm) with a Vercel AI Gateway key for classification. No app purchase fee; provider usage is separate. Live classification was not tested on the review host.

[Full JEV Document Classification guide](jev-document-classification.md) · [Source](https://github.com/Charlyhno-eng/jev-document-classification)

### jev drone cam by Todd Dailey (browser demo where a simulated drone sweeps a room photo and Jev finds the object you showed it)

`Open source` · `Free source build` · `BYOK`

Browser demo: pick or upload a photo of an object and a simulated top-down drone camera sweeps a room photo frame by frame. Every frame is one Jev call with a Box question (where is it) and a yes/no question (is it in view at all); plain code flies to the box when the yes/no answer passes a threshold you set with a slider.

**Jev's role:** Each frame goes to Jev with the destination photo and two questions in one request, `where` (Box) and `seen` (noul); the drone moves only when `seen` is above the threshold, because a Box answer always returns a box even when the object is absent.

**Platform:** Web app: a public demo on sprites.dev run by the author, or a single Python server you run yourself on 127.0.0.1:9470.

**Product:** [jev-dronecam-bq3fs.sprites.app](https://jev-dronecam-bq3fs.sprites.app)

**Pricing / access:** Free MIT source. The public demo is free to try and runs on the author's key (calls capped at 90 a minute); self-hosting needs your own TypeSafe key and pays TypeSafe's image-input usage. Checked 2026-11-26. Source inspected; live app not run on the review host.

[Full jev drone cam by Todd Dailey (browser demo where a simulated drone sweeps a room photo and Jev finds the object you showed it) guide](jev-dronecam.md) · [Source](https://github.com/twidtwid/jev-dronecam)

### Jev Evaluation Lab by march (research workspace that classifies AI-system descriptions with Jev and compares results with human reviews)

`Source available` · `Free source build` · `BYOK`

An independent research workspace: analyze AI-system descriptions with five governance questions (Choice, Noul and Score), read exact passages on human oversight in a synthetic document corpus, compare text and graph search, and compare predictions with reviewer labels. An assessments workspace runs documentary checks for a Claude Code adoption or an internal assistant against eight regulatory excerpts and exports an evidence-linked report. English and German UI; it makes no legal compliance decisions.

**Jev's role:** Jev answers the governance questions about a description and, only on an explicit action, judges whether a single synthetic passage is relevant evidence. Search, rules and assessments are deterministic code.

**Platform:** Local web app (Next.js); browser storage for history and reviews.

**Product:** [github.com/marchexe/jev-evaluation-lab](https://github.com/marchexe/jev-evaluation-lab)

**Pricing / access:** Free source build; live Jev runs use your own TypeSafe key and are off by default. A hosted deployment is linked from the repository ([jev-evaluation-lab-lovat.vercel.app](https://jev-evaluation-lab-lovat.vercel.app)) but was not checked. No license file (package.json says UNLICENSED), so reuse terms are not granted. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full Jev Evaluation Lab by march (research workspace that classifies AI-system descriptions with Jev and compares results with human reviews) guide](jev-evaluation-lab.md) · [Source](https://github.com/marchexe/jev-evaluation-lab)

### JEV explainer + Moodify 2.0 by Shrish (a Jev explainer blog and a BERT-vs-Jev sentiment comparison app)

`Source available` · `Free source build` · `BYOK`

Two Next.js projects in one repo: a static explainer blog about Jev with simulated demos, and Moodify 2.0, which runs the same text through the original Moodify BERT sentiment model and through Jev and shows the results side by side, with a three-tries-per-visitor daily quota.

**Jev's role:** Classifies sentiment on the compare page so it can be set against the BERT model's answer.

**Platform:** Two Next.js web apps (Vercel-ready) plus an optional FastAPI BERT service; build from source.

**Product:** [github.com/Shrishkd/JEV-MODEL](https://github.com/Shrishkd/JEV-MODEL)

**Pricing / access:** Free source build (no licence file); Jev calls use your own TypeSafe or Vercel AI Gateway key. Checked 2026-12-05. Source inspected; live app not run on the review host.

[Full JEV explainer + Moodify 2.0 by Shrish (a Jev explainer blog and a BERT-vs-Jev sentiment comparison app) guide](moodify-jev.md) · [Source](https://github.com/Shrishkd/JEV-MODEL)

### Jev Fighter

`Open source` · `Free` · `BYOK`

Stick-figure fighting game where AI decision models such as Jev 1.13 and chat LLMs fight each other, doubling as a benchmark with deterministic replays, decision logs and an Elo leaderboard.

**Jev's role:** Jev (via Opper) picks each fighter move from the game state; every decision is logged for replay and stats.

**Platform:** Web (browser); self-host with Node.js

**Product:** [jev-fighter.apps.sabater.io](https://jev-fighter.apps.sabater.io)

**Pricing / access:** Hosted demo at jev-fighter.apps.sabater.io; model matches use your Opper key (author estimate $0.001–$0.02 per classifier match); baseline matches need no key. Checked 2026-10-13.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Try Jev Fighter](https://jev-fighter.apps.sabater.io) · [Full Jev Fighter guide](jev-fighter.md) · [Source](https://github.com/Jose-Sabater/jev-fighter)

### JEV Flash by Mervebeyazal (exit-intent coupon demo for a Trendyol-style shop; Jev picks the one product to offer, or none)

`Open source` · `Free` · `BYOK`

Turkish-language educational prototype, independent of Trendyol: an SDK scores how a shopper browses, builds a small pool of candidate products and, when the shopper is about to leave, asks Jev which single product deserves a short-lived one-time coupon, or `NO_OFFER`. Ships a 36-product demo store with a `/api/decide` endpoint and a Chrome extension that embeds the same SDK. Falls back to a local rule engine when there is no key or Jev fails.

**Jev's role:** Chooses one product from the candidate pool for the coupon, or no offer, with a confidence check.

**Platform:** Live demo store on Vercel; self-hostable Node app and an unpacked Chrome extension.

**Product:** [jev-flash-trendyol-demo.vercel.app/](https://jev-flash-trendyol-demo.vercel.app/)

**Pricing / access:** Free live demo and MIT source; live Jev calls when self-hosted use your own TypeSafe key. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full JEV Flash by Mervebeyazal (exit-intent coupon demo for a Trendyol-style shop; Jev picks the one product to offer, or none) guide](jev-flash-trendyol.md) · [Source](https://github.com/Mervebeyazal/jev-flash)

### Jev Fraud Shield

`Open source` · `Free source build` · `BYOK`

Explainable card-fraud triage demo/library: per-factor TypeSafe Jev judgments with a self-hosted dashboard (honest about prior failed iterations).

**Access:** Clone the MIT source; run locally with `TYPESAFE_API_KEY`. Open `dashboard.html` for the sample run UI. No app purchase fee; TypeSafe usage separate. Source inspected; live fraud API paths not run on the review host.

[Full Jev Fraud Shield guide](jonny5isalive5-jev-fraud-shield.md) · [Source](https://github.com/jonny5isalive5/jev-fraud-shield)

### Jev FSD

`Open source` · `Free source build` · `BYOK`

Browser driving simulator on real OpenStreetMap streets where TypeSafe Jev makes every maneuver choice, with a decision inspector and benchmark.

**Access:** run the [MIT source](https://github.com/BrendanH18/jev_fsd) with `uv` + a WebGL desktop browser. Rules driver works offline; Jev autopilot needs `TYPESAFE_API_KEY`. Research/demo only — not a real vehicle controller.

[Full Jev FSD guide](jev-fsd.md) · [Source](https://github.com/BrendanH18/jev_fsd)

### Jev Grand Prix

`Open source` · `Free source build` · `BYOK`

Local F1 race where TypeSafe Jev picks racing line and pedals; code steers, brake-by-wires, and plans the next lap from corner history.

**Access:** clone the [MIT source](https://github.com/enoyola/jev-grand-prix) (`uv run server.py`) with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. Offline `server.py` AST parse OK; live race not run on the review host.

[Full Jev Grand Prix guide](jev-grand-prix.md) · [Source](https://github.com/enoyola/jev-grand-prix)

### Jev Guess Who

`Open source` · `Free source build` · `BYOK`

Server-authoritative Guess Who (human vs TypeSafe Jev) with 24 original SVG portraits, local practice without credentials, and analytics hooks.

**Access:** Clone the [MIT source](https://github.com/jevplays-games/jev-guess-who) (`npm start`, Node ≥22.13). Local practice works without credentials; live Jev needs your configured accounts. No app purchase fee; provider usage may incur charges. Source inspected; live Jev not run.

[Full Jev Guess Who guide](jev-guess-who.md) · [Source](https://github.com/jevplays-games/jev-guess-who)

### Jev Inbox Queue

`Open source` · `Free source build` · `BYOK`

Local inbox action queue: TypeSafe Jev answers seven typed questions per email thread; plain Python policy decides To do / Check these / Filtered out.

**Access:** clone the [MIT source](https://github.com/tusharck/jev-inbox-queue) (Python 3.10+, uv) with `TYPESAFE_API_KEY`; optional Gmail IMAP app password. No app purchase fee; TypeSafe usage is separate. Source inspected; live demo/IMAP/Jev not run on the review host. Distinct from Jevmail.

[Full Jev Inbox Queue guide](jev-inbox-queue.md) · [Source](https://github.com/tusharck/jev-inbox-queue)

### Jev Judge

`Open source` · `Free source build` · `BYOK`

Japanese prototype web app that uses Jev to grade written answers against rubric points and award partial credit.

**Jev's role:** Jev helps build rubric points from sample answers and judges how fully each written answer covers each point; code calculates the score.

**Platform:** Web; local source build (React and FastAPI), with optional Vercel deployment.

**Pricing / access:** Free to build from source; live grading uses your TypeSafe API key and may incur inference charges, plus hosting costs on Vercel. Checked 2027-01-01. License: MIT.

[Full Jev Judge guide](juna-jev-judge.md) · [Source](https://github.com/Juna1013/jev-judge)

### Jev Kitchen

`Closed source` · `Free`

Name a dish or cocktail and watch ingredient stickers rise; maker states TypeSafe Jev judges membership.

**Jev's role:** judges which stickers belong (implementation not inspected).

**Access:** free public demo, no signup — [recipe](https://jev-kitchen.vercel.app/recipe) / [cocktail](https://jev-kitchen.vercel.app/cocktail). Closed source. Checked 2026-09-23.

[Try Jev Kitchen](https://jev-kitchen.vercel.app/recipe) · [Full Jev Kitchen guide](jev-kitchen.md) · [Source](https://jev-kitchen.vercel.app)

### Jev Lab (BrendanH18)

`Open source` · `Free source build` · `BYOK`

Local interactive workbench with small demos showing TypeSafe Jev System One capabilities (playground + Workbench).

**Access:** Clone the [MIT source](https://github.com/BrendanH18/jev-lab), `uv sync --locked`, and `uv run --locked server.py` on localhost:8321. No app purchase fee; TypeSafe usage is separate. Distinct from [jammaru/jev-lab](https://github.com/jammaru/jev-lab). Source inspected; live UI not run on the review host.

[Full Jev Lab (BrendanH18) guide](brendanh18-jev-lab.md) · [Source](https://github.com/BrendanH18/jev-lab)

### Jev Learning Quest (Japanese study app where Jev picks today's quest and judges whether you need a review)

`Source available` · `Free source build` · `BYOK`

Choose how much time you have and your mood, and Jev picks one study quest; after you answer and self-assess, Jev judges your understanding and whether the item needs review. Content covers the Japanese Network Specialist and Registered Information Security Specialist exams plus AWS and GCP certification flashcards. UI and most docs are in Japanese, with an English README.

**Jev's role:** Picks one quest from your time and mood, then judges understanding and the need for review after each answer.

**Platform:** Web: local Node server on 127.0.0.1, or self-hosted on Vercel + Supabase.

**Product:** [github.com/moruku36/jev-learning-quest](https://github.com/moruku36/jev-learning-quest)

**Pricing / access:** Free source build: run locally with `npm start` or self-deploy to Vercel and Supabase with your own Jev key. The author's live deployment needs a GitHub login on an allowlist, so it is not open to the public. No license file, so reuse terms are not granted. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Jev Learning Quest (Japanese study app where Jev picks today's quest and judges whether you need a review) guide](jev-learning-quest.md) · [Source](https://github.com/moruku36/jev-learning-quest)

### Jev Mail by drichar (local dashboard that scores Gmail threads for urgency with Jev)

`Source available` · `Free source build` · `BYOK`

Local Next.js dashboard that syncs your Gmail and asks Jev a fixed set of typed questions about each thread (who sent it, whether it asks something of you, deadlines and more). Every answer option carries a signed weight, the weighted sum is the thread's score, and threads above a bar (0.45 by default) are worth your attention; click a thread to see how its score was built. It can archive or mark read threads you mark Done, and never sends, drafts or deletes mail.

**Jev's role:** Answers the per-thread questions whose weighted probabilities make up the urgency score.

**Platform:** Local web app on 127.0.0.1 (Next.js, SQLite cache); build from source.

**Product:** [github.com/drichar/jev-email-classifier](https://github.com/drichar/jev-email-classifier)

**Pricing / access:** Free source build (no licence file); Jev calls use your own TypeSafe key. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full Jev Mail by drichar (local dashboard that scores Gmail threads for urgency with Jev) guide](jev-mail.md) · [Source](https://github.com/drichar/jev-email-classifier)

### Jev News (じぇぶニュース) by dezigozi (hourly Japanese headline portal where Jev sorts news into 16 genres)

`Source available` · `Free`

Personal news portal that collects headlines from a wide range of sources every hour, has Jev sort each into one of 16 genres and shows headlines only, with Japanese translations of English headlines from Groq. Built and published to GitHub Pages by a scheduled GitHub Actions job.

**Jev's role:** Classifier. Each new headline gets one Jev request: a `choice` over 16 genres that decides its section, plus two `noul` questions scoring whether it broadens knowledge and whether it is a widely discussed story.

**Platform:** Web (GitHub Pages); Japanese interface.

**Product:** [dezigozi.github.io/jev_news/](https://dezigozi.github.io/jev_news/)

**Pricing / access:** Free to read; source is public without a licence. Self-hosting needs your own TypeSafe and Groq keys. Checked 2026-11-27. Source inspected; live app not run on the review host.

[Full Jev News (じぇぶニュース) by dezigozi (hourly Japanese headline portal where Jev sorts news into 16 genres) guide](jev-news.md) · [Source](https://github.com/dezigozi/jev_news)

### Jev Play Games by Ege Bulut (watch Jev play 2048, Snake, a platformer and more live, with the odds of every move on screen)

`Source available` · `Free`

Live site where Jev plays browser games (2048, Snake, a block-drop puzzle, Hill Climb, Super Jev Bros, a Freedoom raycaster) and shows the probability of each legal move as bars next to the game. Every move is one Jev choice question; the server owns the seeded game state, the viewer who presses Play live drives the session for everyone watching, and nothing is called when no one is watching. Every decision is recorded for exact replays.

**Jev's role:** Picks one move per turn from the legal moves with a choice question; the page shows the returned probabilities.

**Platform:** Web (hosted at jev-play-games.vercel.app)

**Product:** [jev-play-games.vercel.app](https://jev-play-games.vercel.app)

**Pricing / access:** Free to watch; the maintainer pays for Jev calls with a daily budget (live play pauses when it is spent; replays keep playing). Checked 2026-11-18. Source inspected; live app not run on the review host.

[Full Jev Play Games by Ege Bulut (watch Jev play 2048, Snake, a platformer and more live, with the odds of every move on screen) guide](jev-play-games.md) · [Source](https://github.com/Ege-BULUT/jev-play-games)

### Jev Playground by Laaaaksh (hosted bring-your-own-key playground for TypeSafe Jev)

`Open source` · `Free` · `BYOK`

Unofficial static web playground for trying Jev with your own TypeSafe key: paste a state (text or JSON), define questions, and see Jev's answers. A small relay function forwards your key to TypeSafe without logging it; you can also run your own copy.

**Jev's role:** The model being explored: answers the questions you define.

**Platform:** Any modern browser; self-hostable.

**Product:** [jev-playground-beta.vercel.app](https://jev-playground-beta.vercel.app)

**Pricing / access:** Free hosted page and source (MIT); calls are billed to your own TypeSafe key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full Jev Playground by Laaaaksh (hosted bring-your-own-key playground for TypeSafe Jev) guide](jev-playground-laaaaksh.md) · [Source](https://github.com/Laaaaksh/jev-playground)

### Jev plays chess

`Open source` · `Free` · `BYOK`

Public chess ladder where TypeSafe Jev picks each move as a Choice over legal moves annotated with local facts (no lookahead); Maia-3 is the opponent; Stockfish eval bar is display-only.

**Access:** Watch at [jev-plays-chess.view.fast](https://jev-plays-chess.view.fast/) or clone the [GPL-2.0 source](https://github.com/dmallory42/jev-plays-chess) (`npm start` with TYPESAFE_API_KEY). Hosted watch path is free for visitors; self-host needs a TypeSafe key. Source inspected; live TypeSafe games not run on the review host.

[Full Jev plays chess guide](jev-plays-chess.md) · [Source](https://github.com/dmallory42/jev-plays-chess)

### Jev Plays Chess by hs094 (play chess and Connect Four against Jev in the browser while Jev runs a Dino game)

`Source available` · `Free` · `BYOK`

A browser game lab: you play White at chess or a Connect Four game against Jev, which picks from the legal moves the browser gives it, while Jev also plays a Chrome-Dino-style runner by choosing `jump` or `wait`. Games are saved locally in SQLite persisted through IndexedDB. Not related to the dmallory42 Jev plays chess ladder.

**Jev's role:** Picks each move as a choice among legal moves (the browser enforces the rules), and jump-or-wait for the runner.

**Platform:** Web (live Cloudflare Worker site, or run locally with Vite).

**Product:** [jev-plays-chess.iamhardikat11.workers.dev](https://jev-plays-chess.iamhardikat11.workers.dev)

**Pricing / access:** The live site is free to open; Jev moves need your own OpenCode API key with access to `jev-1.13-free`, or you can pick the keyless classifier.dev provider. Source has no license file, so reuse terms are not granted. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Jev Plays Chess by hs094 (play chess and Connect Four against Jev in the browser while Jev runs a Dino game) guide](hs094-jev-plays-chess.md) · [Source](https://github.com/hs094/Jev-Plays-Chess)

### Jev Polls by gm2211 (local workspace for synthetic-persona studies where Jev answers every question for every profile)

`Source available` · `Free source build` · `BYOK`

A local visual workspace for virtual research cohorts: generate and edit synthetic personas, build multi-phase studies where each phase asks one question to a cohort, connect outputs to later phases, and review weighted probability distributions, segment breakdowns and run comparisons. A CLI and MCP tools let existing agents prepare and start studies; `run_study` always asks first because it spends TypeSafe usage.

**Jev's role:** Respondent: Jev answers each phase's Choice, Score and Noul questions for every synthetic profile through the official TypeSafe SDK. Drafting uses your installed Codex or Claude CLI (or another provider), never Jev.

**Platform:** Local web workspace (Node 22+) with a CLI and MCP server; the TypeSafe key is saved in the macOS Keychain. Optional password-protected Render demo.

**Product:** [github.com/gm2211/jev-polls](https://github.com/gm2211/jev-polls)

**Pricing / access:** Free source build with no LICENSE file; TypeSafe usage is billed to your key, and each run shows a request budget and estimated cost before it starts. Checked 2026-12-16. Source inspected; live app not run on the review host.

[Full Jev Polls by gm2211 (local workspace for synthetic-persona studies where Jev answers every question for every profile) guide](jev-polls.md) · [Source](https://github.com/gm2211/jev-polls)

### Jev Radar

`Open source` · `Free source build` · `BYOK`

Run local evidence-linked research from a prompt. Jev selects methods, questions, leads, and claim checks; Brave Search discovers sources; an optional text model proposes questions and drafts answers for Jev to verify.

**Access:** clone and run the [MIT source](https://github.com/Eliovp-BV/Jev-Radar) (Python 3.11+, Node 22.12+ or Node 20.19+ within 20) with `TYPESAFE_API_KEY` and usually `BRAVE_SEARCH_API_KEY`. No app purchase fee; search and provider usage can incur charges. Default estimated spend ceilings are $5 Jev / $20 text model per investigation. No login—bind to localhost on untrusted networks. Offline pytest on the review host: 600 passed, 2 failed, 22 skipped; live investigations not run.

[Full Jev Radar guide](jev-radar.md) · [Source](https://github.com/Eliovp-BV/Jev-Radar)

### Jev Sayfa Kurucu by Hakan (a Turkish landing-page builder where Jev picks a ready-made open-source component for each section to fit your content)

`Source available` · `Free source build` · `BYOK`

You fill in a Turkish form with your site's content (brand, hero, features, steps, numbers, chart, pricing, FAQ, call to action, footer). Code measures the content (item counts, text lengths, images, whether chart labels are a time series), drops components that would break, and Jev picks one of 35 hand-picked HyperUI, Meraki UI and Charts.css candidates per section. The chosen components are filled with your text and the home page downloads as a single HTML file. Jev never writes text. Only the home page is built for now.

**Jev's role:** For each section (menu, hero, features, chart, pricing, FAQ, call to action, footer) Jev answers a choice among the hand-picked candidates that survived the code's hard rules; low-confidence or invalid answers fall back to rules, and Gemini answers the same fixed-choice questions if Jev is unavailable.

**Platform:** Self-hosted web app (Node.js 20+, Vercel-style API routes); the README's hosted demo returned 404 on the review date.

**Product:** [github.com/HakanKoco/jev-sayfa-kurucu](https://github.com/HakanKoco/jev-sayfa-kurucu)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jev Sayfa Kurucu by Hakan (a Turkish landing-page builder where Jev picks a ready-made open-source component for each section to fit your content) guide](jev-sayfa-kurucu.md) · [Source](https://github.com/HakanKoco/jev-sayfa-kurucu)

### Jev Search

`Open source` · `Pricing unverified` · `BYOK`

Search across selected sources and explore ranked links with editable filters. Jev selects queries, sources, and time windows, then judges result relevance; Search1API retrieves the links.

**Access:** use the [hosted application](https://jev.s1.dev) or self-host from source with Search1API and a configured Jev provider (TypeSafe by default; newer source also supports Vercel AI Gateway or Cloudflare Workers AI). Self-hosting can incur provider and hosting charges. The hosted homepage was checked; live search and hosted access limits were not tested.

[Try Jev Search](https://jev.s1.dev/) · [Full Jev Search guide](jev-search.md) · [Source](https://github.com/superagents-lab/jev-search)

### Jev Situation Puzzle

`Open source` · `Free` · `BYOK`

Lateral-thinking puzzle game where TypeSafe Jev answers yes / no / irrelevant and judges story reconstructs (English and Chinese).

**Jev's role:** Jev is the live host for yes/no/irrelevant answers and for checking reconstructed truths; no fixed script.

**Platform:** Web (hosted demo or self-host)

**Product:** [puzzle.xiaobaozi.cn](https://puzzle.xiaobaozi.cn/?lang=en)

**Pricing / access:** Free GPL-3.0 source and public demo; live Jev uses the operator's TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Jev Situation Puzzle guide](situation-puzzle.md) · [Source](https://github.com/ZeroTang05/Situation-Puzzle)

### Jev Social

`Open source` · `Free source build` · `BYOK`

Run local Instagram, TikTok, and LinkedIn research from a goal. Jev, through OpenRouter or an explicit loopback System One-compatible provider, chooses each read-only socai CLI operation; Chrome evidence feeds the next decision and cited reports.

**Access:** with Node.js 20+, run `npx github:socai-io/jev-social#v0.1.10 onboard`, then `npx github:socai-io/jev-social#v0.1.10`; cloning the [MIT source](https://github.com/socai-io/jev-social) remains an alternative. The default onboarding path validates a user-provided OpenRouter key and can offer the official socai installer on macOS or Windows. An explicitly configured loopback `/v1/systemone` provider can make the typed decisions without an OpenRouter key; disable optional OpenRouter report synthesis for a fully local decision/report path. The v0.1.10 process boundary launches socai with telemetry off unless the exact value `SOCAI_TELEMETRY=1` opts in. Linux users install socai from source and set `SOCAI_BIN`. A usable Chrome login is required for the selected platform. No app purchase fee; provider and platform access are separate. Live social browsing was not tested on the review host.

[Live site](https://socai-io.github.io/jev-social/) · [Full Jev Social guide](jev-social.md) · [Source](https://github.com/socai-io/jev-social)

### Jev Solves the Cube (rubikjev) by trou (a 3D Rubik's cube playground where Jev rates your scramble and then picks the solve one move at a time)

`Source available` · `Free`

A one-page 3D Rubik's cube game in the browser. You scramble the cube (presets up to 4,900 turns), Jev rates the result with a meme tier, a 1–5 star difficulty score and a roast, then plays the solve one judged move at a time over a server-sent event stream, with an option it can pick to hand the rest to a near-optimal solver. XP, ranks and a double-or-nothing slot round add the game layer.

**Jev's role:** Rates each scramble (tier choice, difficulty score, yes/no on real disorder) and chooses each next move from the legal move set, or picks the solver option.

**Platform:** Web app (Next.js on Vercel) at rubikjev.solo.engineer; source also builds locally with pnpm.

**Product:** [rubikjev.solo.engineer](https://rubikjev.solo.engineer)

**Pricing / access:** Hosted site loads without an account (checked 2026-12-06). Self-hosting needs your own TypeSafe key and Vercel or other hosting. Source inspected; live app not run on the review host.

[Full Jev Solves the Cube (rubikjev) by trou (a 3D Rubik's cube playground where Jev rates your scramble and then picks the solve one move at a time) guide](rubikjev.md) · [Source](https://github.com/0xtrou/rubikjev)

### Jev Songwriter

`Open source` · `Free` · `BYOK`

Composable song lab: code enumerates legal musical options; TypeSafe Jev picks mode, tempo, form, chords, and notes with replayable demos.

**Access:** try [jev-songwriter.chardonn.ai](https://jev-songwriter.chardonn.ai) (static replays) or clone the [MIT source](https://github.com/beingcognitive/jev-songwriter) (Node ≥ 22.15). Live compose needs `TYPESAFE_API_KEY`; mock works offline. No app purchase fee; TypeSafe usage is separate. Offline `npm test` **32 pass** on the review host; live compose not run.

[Try Jev Songwriter](https://jev-songwriter.chardonn.ai) · [Full Jev Songwriter guide](jev-songwriter.md) · [Source](https://github.com/beingcognitive/jev-songwriter)

### Jev Studio (CarlosGuedea)

`Source available` · `Free source build` · `BYOK`

Spanish-language visual editor (React Flow + FastAPI) for building and running AI workflows where a `Jev Decision` node is the decision engine next to LLM, Python, HTTP, Condition and Output nodes; real backend execution with graph validation, decision branches and step logs, webhook / interval / cron triggers and SQLite history. Distinct from the listed *Jev Studio* CLI/MCP kit.

**Access:** clone the [source](https://github.com/CarlosGuedea/JEV-Studio) (no LICENSE file — Source available) and self-host with Docker. No app fee; real Jev nodes need your own TypeSafe API key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full Jev Studio (CarlosGuedea) guide](carlosguedea-jev-studio.md) · [Source](https://github.com/CarlosGuedea/JEV-Studio)

### Jev Talks (chat built one Jev choice at a time)

`Open source` · `Free`

Chat experiment where a decision model writes the reply: on every step Jev picks the next character (English and Turkish letters, digits, punctuation, SPACE or STOP) or the next word from 250 common words, with an optional recheck pass.

**Jev's role:** Jev chooses every character or word of the reply and when to stop.

**Platform:** Web, live at jev-talks.vercel.app.

**Product:** [jev-talks.vercel.app](https://jev-talks.vercel.app)

**Pricing / access:** Open source (MIT); see the live site for how keys are handled. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full Jev Talks (chat built one Jev choice at a time) guide](jev-talks.md) · [Source](https://github.com/bariskisir/JevTalks)

### Jev Town

`Open source` · `Free source build` · `BYOK`

Browser AI-town simulation where TypeSafe Jev makes each agent's structured next-action choices and an LLM handles dialogue and memory.

**Access:** build the [MIT source](https://github.com/NevaMind-AI/JevTown) (Node.js 22 LTS). Needs LLM + `JEV_API_KEY` for the Jev-driven demo; proxy caps runs at 2000 model calls. The playable Jev demo currently lives on `feat/jev-demo-solarium` until merge to main. No app purchase fee; provider usage separate.

[Full Jev Town guide](jevtown.md) · [Source](https://github.com/NevaMind-AI/JevTown)

### Jev Trip

`Open source` · `Free source build` · `BYOK`

Explainable day-trip planner: LLM drafts; TypeSafe Jev screens/compares/reviews; controller owns routes, timing, and validation (offline replay demo).

**Access:** run the [MIT Next.js source](https://github.com/liaoyuhua/jev-trip) locally. Replay needs no keys; live mode needs TypeSafe, LLM, and Amap keys. No app purchase fee; provider/map usage is separate. Offline vitest 35 passed + typecheck on review host; live planning not run.

[Full Jev Trip guide](jev-trip.md) · [Source](https://github.com/liaoyuhua/jev-trip)

### Jev VJ (audio-reactive visuals where three Jev units deliberate every few bars on section, scene, intensity and palette)

`Source available` · `Free`

Browser VJ prototype: in-page audio analysis tracks beats and bars and drives frame-level effects, while every few bars a summary of recent bars goes to Jev, asked by three deliberating units (MAGI-style), to decide the current section, whether a drop is coming, the next scene, intensity, palette and transitions; a pre-armed drop scene cuts in when the audio confirms the drop. three.js/GLSL with ISF and Shadertoy plugins, served from Cloudflare Workers. README is in Japanese.

**Jev's role:** Jev reads summaries of recent bars and decides section, upcoming drop, scene, intensity, palette and transitions; code handles beat-level reactions.

**Platform:** Web (hosted demo on Cloudflare Workers; no login) · local dev build

**Product:** [jevj.sayuno.me](https://jevj.sayuno.me)

**Pricing / access:** Public demo at [jevj.sayuno.me](https://jevj.sayuno.me) opens without an account (checked 2026-11-15; Jev calls run on the maker's key and are rate-limited). Self-hosting needs your own TypeSafe key and Cloudflare costs. Source has no license file. Source inspected; live app not run on the review host.

[Full Jev VJ (audio-reactive visuals where three Jev units deliberate every few bars on section, scene, intensity and palette) guide](jev-vj.md) · [Source](https://github.com/TakuyaAbe/jev-vj)

### Jev Voice Chat (Japanese)

`Open source` · `Free source build` · `BYOK`

Japanese voice conversation in the browser where Jev handles turn-taking (end of utterance, backchannel vs interruption, restatement vs new content) and OpenAI models handle recognition, replies and speech.

**Jev's role:** Jev decides turn-taking: when to answer, wait, continue or stop.

**Platform:** Web UI served locally on Windows

**Product:** [github.com/snowconed/jev_gpt_voice_chat_jp](https://github.com/snowconed/jev_gpt_voice_chat_jp)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jev Voice Chat (Japanese) guide](jev-voice-chat-jp.md) · [Source](https://github.com/snowconed/jev_gpt_voice_chat_jp)

### Jev World Map by Troy Anderson (type a yes/no statement and watch Jev answer it for all 193 UN countries on a live D3 map)

`Open source` · `Free source build` · `BYOK`

Type a statement such as "drives on the left" or "is landlocked" and a Cloudflare Worker asks Jev whether it is true for each of the 193 UN member states, using only that country's record from a committed data snapshot. Answers stream back as NDJSON and colour a D3 map by probability, with a hatched "unsure" band in the middle.

**Jev's role:** One Jev request carries every country's record in the state and one `noul` question per country; the map treats a probability of 0.65 or more as true, 0.35 or less as false, and the rest as unsure.

**Platform:** Web app you run yourself as a Cloudflare Worker (local `npm run dev` or `wrangler deploy`); no public hosted instance was verified.

**Product:** [github.com/TheHazeEffect/jev-world-map](https://github.com/TheHazeEffect/jev-world-map)

**Pricing / access:** Free MIT source. Live answers call Jev through Cloudflare Workers AI, which bills it separately from the free allowance (top up AI Gateway credits or add your own TypeSafe key); a mock mode needs no account. Checked 2026-11-26. Source inspected; live app not run on the review host.

[Full Jev World Map by Troy Anderson (type a yes/no statement and watch Jev answer it for all 193 UN countries on a live D3 map) guide](jev-world-map.md) · [Source](https://github.com/TheHazeEffect/jev-world-map)

### Jev X Sentiment Analysis (jev-v8)

`Open source` · `Free source build` · `BYOK`

Self-hosted crypto decision-support web terminal: it pulls 50–1,000 recent tweets about a coin plus market data, pre-processes them statistically, and asks Jev four typed questions (trade action, sentiment, squeeze risk, catalyst) to produce a decision card. It never trades automatically.

**Access:** build the [MIT source](https://github.com/aikeluargalee-tech/jev-v8) and run locally with your own TypeSafe and TwitterAPI.io keys (both usage-billed). No app fee. Not financial advice. Source inspected; app not run on the review host.

[Full Jev X Sentiment Analysis (jev-v8) guide](jev-x-sentiment.md) · [Source](https://github.com/aikeluargalee-tech/jev-v8)

### Jev · Bridge by Bridgehead (hosted MCP connector that puts Jev's choices, scores and yes/no checks in Claude, ChatGPT and other MCP apps)

`Closed source` · `Pricing unverified` · `BYOK`

Hosted connector you add once to claude.ai, ChatGPT, Claude Code, Codex or another MCP app: sign in, store your own Jev key in Bridgehead's vault, and Jev's choice, score and yes/no questions become tools, plus ranking of up to 50 candidates, questions over files (with Gemini transcribing recordings, videos and scans), a three-way allow/ask/block gate for agents, people search (is this the person you mean?), ready-made triage, screening, writing-review, claim-check and routing recipes, extraction and saved question sets. Every answer is kept with its confidence so you can mark it right or wrong.

**Jev's role:** vendor description: answers the connector's choice, score, yes/no, ranking and gate questions on your own key.

**Platform:** remote MCP connector for claude.ai, ChatGPT, Claude Code, Codex and other MCP apps.

**Product:** [jevbridge.fyi](https://jevbridge.fyi/)

**Pricing / access:** sign-in with your own Jev key; Bridgehead pricing not published on the pages reviewed. Closed source; public pages reviewed 2026-10-29, implementation not inspected. Not made by TypeSafe.

[Try Jev · Bridge](https://jevbridge.fyi/) · [Full Jev · Bridge guide](jev-bridge-bridgehead.md) · [Source](https://jevbridge.fyi/)

### Jev 棋馆 (Jev board games)

`Open source` · `Free source build` · `BYOK`

Browser board-game hall (Gomoku, Go 9x9, Xiangqi, chess, checkers, Chinese checkers) where TypeSafe Jev chooses moves, with a deterministic safety layer and a Cloudflare Worker + D1 record book.

**Jev's role:** Jev chooses each move from candidates; code enforces legality and safety checks.

**Platform:** Web (self-hosted or the author's deployment; source build)

**Product:** [github.com/tripodxu/board-games](https://github.com/tripodxu/board-games)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jev 棋馆 (Jev board games) guide](jev-board-games.md) · [Source](https://github.com/tripodxu/board-games)

### jev-classify-poc

`Open source` · `Free source build` · `BYOK`

Zero-dependency local Node.js web workbench for testing Jev classification on custom context, questions, and Vietnamese or general customer messages with latency and cost readouts.

**Jev's role:** Calls TypeSafe Jev (`jev-latest`, `jev-1.16.0`, `jev-1.14.0`, `jev-1.13.0`) directly or via OpenRouter or Vercel AI Gateway to display decisions, confidence, option probabilities, latency, tokens, and cost.

**Platform:** Web browser via local Node.js server (`http://127.0.0.1:4870`)

**Product:** [github.com/chauvoluuhuong/jev-classify-poc](https://github.com/chauvoluuhuong/jev-classify-poc)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full jev-classify-poc guide](jev-classify-poc.md) · [Source](https://github.com/chauvoluuhuong/jev-classify-poc)

### jev-demofast

`Open source` · `Free source build` · `BYOK`

One sentence in, a narrated product demo video out: TypeSafe Jev drives your real product in a browser, guided by an optional index built from your source code.

**Access:** try replays at [onecentdemo.com](https://onecentdemo.com) or clone the [MIT source](https://github.com/q3learners/jev-demofast) (Python 3.12+, uv, ffmpeg, Chrome) with Cloudflare Workers AI credentials. Optional Deepgram voice is paid separately. No app purchase fee for the source build; provider usage is separate. Live Cloudflare/Deepgram demo path not run on the review host.

[Full jev-demofast guide](jev-demofast.md) · [Source](https://github.com/q3learners/jev-demofast) · [Product homepage](https://onecentdemo.com)

### jev-dynamic-ui by Felix Glush (chat box that opens the right banking form and pre-fills it, with Jev picking the form)

`Source available` · `Free source build` · `BYOK`

A research demo: type "Send $50 to Sam for dinner" and the matching one of fourteen prebuilt banking forms opens with recipient and amount filled in, anything unstated left blank and highlighted. Jev picks the action and its choice fields in one request; a fine-tuned 350M model in Ollama extracts the free-text fields. An experimental voice mode fills the form while you talk.

**Jev's role:** One Jev request per message picks the action (or none) and speculatively answers every choice parameter of every action; code keeps only the chosen action's answers.

**Platform:** Local Next.js web app (Node 22+), Ollama for the extractor; optional local speech servers for voice.

**Product:** [github.com/felixglush/jev-dynamic-ui](https://github.com/felixglush/jev-dynamic-ui)

**Pricing / access:** Free source build run locally with your own TypeSafe key and Ollama; no license file, so reuse terms are not granted. No hosted app (the write-up site is static). Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full jev-dynamic-ui by Felix Glush (chat box that opens the right banking form and pre-fills it, with Jev picking the form) guide](jev-dynamic-ui.md) · [Source](https://github.com/felixglush/jev-dynamic-ui)

### jev-ercot

`Open source` · `Free source build` · `BYOK`

Texas retail electric plan shopper over the Power to Choose corpus: TypeSafe Jev classifies Electricity Facts Label spans; Next.js ranks plans by projected 12-month cost.

**Access:** Clone the MIT source under `web/`, `npm install`, run the committed static dataset. Live `/classify` needs `TYPESAFE_API_KEY` on the server. No app purchase fee; TypeSafe usage separate. Early development. Source inspected; live classify not run on the review host.

[Full jev-ercot guide](jev-ercot.md) · [Source](https://github.com/cdubiel08/jev-ercot)

### jev-face (Imjungjuna)

`Open source` · `Free source build` · `BYOK`

Browser WebGL face that reacts while you type: TypeSafe Jev judges which emotion a recipient would feel and drives 52 ARKit blendshapes. Distinct from the Java `jevface` SDK listing.

**Jev's role:** Typed emotion/intensity decisions from the draft text.

**Platform:** Web (Three.js)

**Product:** [GitHub README](https://github.com/Imjungjuna/jev-face#readme)

**Pricing / access:** Free MIT source; needs TypeSafe key (usage billed). Checked 2026-10-12.

**Access:** Static/dev server per README. Source inspected; app not run on the review host.

[Full jev-face (Imjungjuna) guide](imjungjuna-jev-face.md) · [Source](https://github.com/Imjungjuna/jev-face)

### jev-fill-pdf

`Open source` · `Free source build` · `BYOK`

Browser tool for filling Japanese PDF forms, using Jev to match field labels to profile items while keeping the user's values in the browser.

**Jev's role:** Jev chooses, for each PDF field, which profile item its nearby label refers to or answers none; the browser fills fields according to probability thresholds.

**Platform:** Web browser; runs from source with a relay, and the author also offers a hosted page.

**Pricing / access:** Free to build from source; a self-hosted relay needs Vercel AI Gateway access and may incur inference and hosting charges. Checked 2027-01-01. License: MIT.

[Full jev-fill-pdf guide](jev-fill-pdf.md) · [Source](https://github.com/takumi-golf/jev-fill-pdf)

### jev-gmail-filter

`Open source` · `Free source build` · `BYOK`

Self-hosted local web UI that filters Gmail with plain-English topics using [jevfilter](https://github.com/damiensmith1/jevfilter) and TypeSafe Jev—labels, tracked items, and quiet-item flags. Distinct from Jev for Gmail / Gmail Classifier extensions.

**Access:** clone the [MIT source](https://github.com/damiensmith1/jev-gmail-filter), `uv sync`, run `uv run jev-gmail-filter ui` with your own Google OAuth client and TypeSafe key. No app purchase fee; TypeSafe usage separate. Early development. Source inspected; live Gmail/Jev not run on the review host.

[Full jev-gmail-filter guide](jev-gmail-filter.md) · [Source](https://github.com/damiensmith1/jev-gmail-filter)

### jev-insight-app (Japanese web app for exhibition booths that judges each spoken remark with Jev to keep only the visitor's real problems)

`Open source` · `Free source build` · `BYOK`

Phone-based web app for trade-show booth staff: record a conversation, transcribe it, and have Jev score every utterance for relevance, problem severity (1–5) and concreteness so only problem statements are kept as cards. Jev also picks the next question to ask (scale, budget, timing, decision-maker), and a local LLM writes the visitor's summary. UI and README are in Japanese.

**Jev's role:** Judges each transcribed remark for relevance, severity and concreteness and picks the next question to ask.

**Platform:** Web app you host yourself (source build); used from a phone browser

**Product:** [github.com/Takashi-Matsumura/jev-insight-app](https://github.com/Takashi-Matsumura/jev-insight-app)

**Pricing / access:** Free source build (MIT); you supply your own TypeSafe key and run the local speech and LLM servers. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full jev-insight-app (Japanese web app for exhibition booths that judges each spoken remark with Jev to keep only the visitor's real problems) guide](jev-insight-app.md) · [Source](https://github.com/Takashi-Matsumura/jev-insight-app)

### jev-leads

`Open source` · `Free source build` · `BYOK`

Multi-channel inbound lead intake (web/WhatsApp/Telegram/webhooks) buffered in SQLite WAL, qualified by OpenRouter typesafe/jev-1.13 structured decisions, then synced to Airtable with hot-reloadable per-channel configs.

**Access:** Clone the [MIT source](https://github.com/SebassContreras/jev-leads) and follow upstream setup (Node 24 LTS / Hono). Bring OpenRouter and Airtable credentials. No app purchase fee; provider usage is separate. Source inspected; live intake/inference not run on the review host.

[Full jev-leads guide](jev-leads.md) · [Source](https://github.com/SebassContreras/jev-leads)

### jev-mail (vynnlee)

`Open source` · `Free source build` · `BYOK`

Config-driven Gmail zero-inbox triage powered by TypeSafe Jev System One judgments under local policy.

**Access:** [configure and run the MIT source](https://github.com/vynnlee/jev-mail) with Gmail OAuth + TypeSafe key (`jev-mail.example.yaml`). No app purchase fee; provider/Gmail usage separate. Source inspected; live Gmail/Jev not tested. Distinct from Jevmail / Jev for Gmail / Inbox Triage.

[Full jev-mail (vynnlee) guide](vynnlee-jev-mail.md) · [Source](https://github.com/vynnlee/jev-mail)

### jev-minecraft

`Open source` · `Free` · `BYOK`

Runnable demo (Chinese docs) in an open-source Minecraft-compatible world: each step sends the bot's position, inventory, nearby blocks, task progress and available options to TypeSafe Jev, Jev picks the next action, Mineflayer executes it and the real world is checked; tasks range from collecting logs and building a pillar to a 90-block camp, and you can join the same world from a browser player page.

**Access:** build the free [MIT source](https://github.com/BHD110/jev-minecraft) and enter your own TypeSafe key. Source inspected; app not run on the review host.

[Full jev-minecraft guide](jev-minecraft.md) · [Source](https://github.com/BHD110/jev-minecraft)

### Jev-Street by Aum Ghag (swarm of 12 analyst agents answering typed questions with Jev to forecast a stock one quarter ahead)

`Open source` · `Free source build` · `BYOK`

Research web app that forecasts where a stock's price will be one quarter ahead and shows its work: 12 analyst agents each read a different slice of a point-in-time company dossier and answer typed, checkable questions with Jev (for example "will EPS beat by more than 5%?"); code pools the answers and runs a valuation Monte Carlo into a price distribution, and every forecast goes into a hashed ledger that is scored against reality. Demo mode uses 12 synthetic companies and an offline simulator. It does not trade and its report avoids buy or sell advice; not financial advice.

**Jev's role:** Jev answers each agent's typed questions; code pools them into a price distribution.

**Platform:** Local web app (FastAPI backend + Vite frontend).

**Product:** [github.com/agcodester/JEV-Street](https://github.com/agcodester/JEV-Street)

**Pricing / access:** Free MIT source build; demo mode runs offline with no keys, live mode needs a TypeSafe key. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Jev-Street by Aum Ghag (swarm of 12 analyst agents answering typed questions with Jev to forecast a stock one quarter ahead) guide](jev-street.md) · [Source](https://github.com/agcodester/JEV-Street)

### jev-tldraw-voice (voice-controlled tldraw canvas; Jev reads intent, code edits the canvas)

`Open source` · `Free source build` · `BYOK`

Chinese-first web app where speech is interpreted by TypeSafe Jev (`jev-latest` at api.typesafe.ai/v1/systemone) into typed canvas commands; local code applies them on a tldraw canvas (move/add/edit/connect) without inventing geometry in the model.

**Jev's role:** Interprets utterances into typed live commands via `server/live/interpret.mjs` POSTing to TypeSafe System One; the canvas executor applies validated commands.

**Platform:** Self-hosted web app (browser + local Node server).

**Product:** [github.com/voidning/jev-tldraw-voice](https://github.com/voidning/jev-tldraw-voice)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full jev-tldraw-voice (voice-controlled tldraw canvas; Jev reads intent, code edits the canvas) guide](jev-tldraw-voice.md) · [Source](https://github.com/voidning/jev-tldraw-voice)

### Jev/ui (jev-genui)

`Source available` · `Free source build` · `BYOK`

**Jev's role:** answers parallel Choice questions that fill a page→section→tile grammar; code maps onto shadcn/ui (no JSX from Jev).

**Access:** clone the [public source](https://github.com/claudfuen/jev-genui) with Bun and `AI_GATEWAY_API_KEY`. No app purchase fee; Gateway/TypeSafe usage is separate. **No LICENSE** at reviewed commit—not open source. Source inspected; live compose not run.

[Full Jev/ui guide](jev-genui.md) · [Source](https://github.com/claudfuen/jev-genui)

### Jevassic Park

`Open source` · `Free`

A shared, live isometric theme park where about 100 individually simulated guests pick rides, snacks and spectacles through Jev while code handles movement, queues and rides; anyone can watch at the hosted site.

**Jev's role:** Jev picks each simulated guest's next activity from the legal options.

**Platform:** Web (hosted on Vercel); self-host with Node.js

**Product:** [jevassic-park.vercel.app/](https://jevassic-park.vercel.app/)

**Pricing / access:** Free to watch; MIT source. Self-hosting uses your own Vercel AI Gateway billing. Checked 2026-10-17. Source inspected; live app not run on the review host.

[Full Jevassic Park guide](jevassic-park.md) · [Source](https://github.com/orshemtov/jevassic-park)

### Jevatar

`Open source` · `Free source build` · `BYOK`

Local companion that replies only with facial expressions: TypeSafe Jev picks one of 16 moods; blobatar morphs the face (no text replies).

**Access:** clone the [MIT source](https://github.com/AppChainAI/Jevatar) (Bun + Vite) with `TYPESAFE_API_KEY` on the server. No app purchase fee; TypeSafe usage is separate. Offline `bun test` **1 pass** on the review host; live companion session not run.

[Full Jevatar guide](jevatar.md) · [Source](https://github.com/AppChainAI/Jevatar)

### jevbar

`Open source` · `Free source build` · `BYOK`

Plain-language query box that uses TypeSafe Jev to compose screens (forms, confirmations, rankings, dashboards) from declared parts.

**Access:** use the [MIT TypeScript source](https://github.com/marshallsfolly/jevbar). Without a TypeSafe key, exact wording still applies; live intent/screen choice needs a key. No app purchase fee; provider usage separate.

[Full jevbar guide](jevbar.md) · [Source](https://github.com/marshallsfolly/jevbar)

### JevChess

`Open source` · `Free source build` · `BYOK`

Mobile-friendly 3D browser chess where TypeSafe Jev chooses among legal moves instead of writing move text.

**Jev's role:** Jev picks the next legal move from a closed option list.

**Platform:** Web browser

**Product:** [github.com/Odinachi/jevchess](https://github.com/Odinachi/jevchess)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JevChess guide](odinachi-jevchess.md) · [Source](https://github.com/Odinachi/jevchess)

### Jevdex by robpob10 (experiment that ranks S&P 500 stocks by daily pairwise Jev comparisons and tracks the top 100)

`Open source` · `Free` · `BYOK`

Public experiment asking whether Jev can tell which of two stocks is the better value. Each trading day it shows Jev about 950 pairs of S&P 500 companies (figures plus recent headlines), updates chess-style ratings and rebalances a tracked portfolio of the 100 highest rated; the site publishes the daily record.

**Jev's role:** Jev answers a Choice between company A and company B with a probability; the ratings move by more when Jev is more confident.

**Platform:** Web (tracking site on Vercel); the daily tool is a Rust CLI you can run yourself.

**Product:** [www.jevdex.app](https://www.jevdex.app)

**Pricing / access:** The [jevdex.app](https://www.jevdex.app) tracking site is free to read with no account. Running the MIT Rust tool yourself needs your own TypeSafe, Finnhub and Trading 212 keys. Checked 2026-11-25. Source inspected; live app not run on the review host.

[Full Jevdex by robpob10 (experiment that ranks S&P 500 stocks by daily pairwise Jev comparisons and tracks the top 100) guide](jevdex.md) · [Source](https://github.com/robpob10/jevdex)

### JevEye

`Open source` · `Free source build` · `BYOK`

Browser vision probes report calibrated facts (or abstain); TypeSafe Jev plans what to look for and judges the text fact sheet—never pixels.

**Access:** clone the [MIT source](https://github.com/Adityakhalkar/JevEye) (Node.js 20+) with `TYPESAFE_API_KEY` on the server, or deploy to Vercel with that env var. No app purchase fee; TypeSafe usage is separate. Offline `npm test`: 12 passed; live image judgment not run on the review host.

[Full JevEye guide](jeveye.md) · [Source](https://github.com/Adityakhalkar/JevEye)

### JevFace by Wang bowen (a browser experiment where Jev turns each edit of your text into 52 facial actions and head movement on a live 3D face)

`Source available` · `Free source build` · `BYOK`

A Next.js experiment in model-driven facial feedback. As you type, each text revision is scored by Jev against 52 ARKit-compatible facial actions plus three head axes, and the answers drive a 3D avatar directly, with no emotion labels in between. Modes switch between reacting to the text and mirroring it, per-keystroke or latest-only requests, and spring-damped or raw motion; an instrument panel shows every channel value and request ordering. A mock mode tests rendering without Jev calls. Different project from the already listed jev-face by imjungjuna.

**Jev's role:** Scores every facial action and head axis for each text revision; an uncertainty gate drops low-confidence channels.

**Platform:** Self-hosted web app (Next.js, runs locally in the browser).

**Product:** [github.com/yongzhouwangbowen/jev-face](https://github.com/yongzhouwangbowen/jev-face)

**Pricing / access:** Free source build. You supply your own TypeSafe key; usage is billed to your account. Checked 2026-12-07. Source inspected; live app not run on the review host.

[Full JevFace by Wang bowen (a browser experiment where Jev turns each edit of your text into 52 facial actions and head movement on a live 3D face) guide](yongzhouwangbowen-jev-face.md) · [Source](https://github.com/yongzhouwangbowen/jev-face)

### Jevflix

`Open source` · `Free source build` · `BYOK`

Hybrid movie recommender: FAISS + BM25 shortlist ~4,800 films, then TypeSafe Jev parses constraints and picks one title with a confidence gate.

**Access:** clone the [MIT source](https://github.com/ArielBubis/Jevflix) and run Streamlit (`app.py`) with `TYPESAFE_API_KEY` (optional Anthropic/template generator). No app purchase fee; TypeSafe usage is separate. Offline lightweight pytest: 12 passed / 26 skipped; live recommend not run on the review host.

[Full Jevflix guide](jevflix.md) · [Source](https://github.com/ArielBubis/Jevflix)

### Jevlab by Manuel J. Sánchez-Franco (Spanish-language teaching lab for text classification with Jev and entity extraction with GLiNER2)

`Source available` · `Free source build` · `BYOK`

Local browser app for students and researchers to practise classifying texts, compare results and understand confidence calculations. Classification runs on Jev with your own TypeSafe key (or a clearly labelled simulation), entity extraction on a local GLiNER2 install (or a lexical simulation), and a formula lab explains the maths. A small local Python server proxies requests so the key never reaches the browser, and the app ships an academic-integrity notice about human verification and data protection. Interface and docs are in Spanish.

**Jev's role:** Classifies the texts you define against your categories, with probabilities shown for teaching.

**Platform:** Local web app in the browser (Windows, macOS or Linux launcher scripts).

**Product:** [github.com/majesus/Jevlab](https://github.com/majesus/Jevlab)

**Pricing / access:** Free source build (no licence file); BYOK TypeSafe costs for real classification; the simulation mode needs no key. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Jevlab by Manuel J. Sánchez-Franco (Spanish-language teaching lab for text classification with Jev and entity extraction with GLiNER2) guide](jevlab-majesus.md) · [Source](https://github.com/majesus/Jevlab)

### Jevline

`Source available` · `Free` · `BYOK`

Incident-timeline proof of concept for security analysts: start from one confirmed-malicious process and Jev scores, process by process, which other activity belongs to the same incident, producing a reviewable timeline (web portal, local portal or CLI).

**Access:** open the [hosted portal](https://jev-incident-timeline.vercel.app/) or clone the [source](https://github.com/tsale/jevline) (no LICENSE file — source available, not Open source) and run `python3 web_app.py`. Your own telemetry needs your own TypeSafe key (usage billed by TypeSafe). Source inspected; live site not exercised on the review host.

[Full Jevline guide](jevline.md) · [Source](https://github.com/tsale/jevline)

### Jevmail

`Open source` · `Free source build` · `BYOK`

Local read-only Gmail triage into Needs reply / Updates / Promos / Sales / Spam using TypeSafe Jev via the Vercel AI Gateway, with urgency and personal-mail scores plus retained corrections.

**Access:** clone and run the [MIT source](https://github.com/fazlerocks/jevmail) with pnpm, Google OAuth (Gmail API), `AI_GATEWAY_API_KEY`, and `AUTH_SECRET`. No app purchase fee; Gateway free-tier limits and Gmail quotas apply. Offline `pnpm test` skips without a Gateway key; live Gmail classification not run.

[Full Jevmail guide](jevmail.md) · [Source](https://github.com/fazlerocks/jevmail)

### Jevmail (hwong103)

`Open source` · `Free source build` · `BYOK`

Self-hostable read-only Gmail triage where TypeSafe Jev sorts mail into trays you can correct (Cloudflare Worker + D1 + React PWA).

**Jev's role:** Jev classifies messages into triage trays.

**Platform:** Self-hosted web (Cloudflare Worker + React PWA)

**Product:** [github.com/hwong103/jevmail](https://github.com/hwong103/jevmail)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jevmail (hwong103) guide](hwong103-jevmail.md) · [Source](https://github.com/hwong103/jevmail)

### jevman (Pac-Man driven by TypeSafe Jev and other System One models)

`Open source` · `Free source build` · `BYOK`

Browser Pac-Man where ghosts and Pac-Man choose moves with System One decision models; TypeSafe Jev is the default path (typesafe/jev-1.13.0 via api.typesafe.ai) and Opper-served models are also supported, with a live demo and recorded replays.

**Jev's role:** Core: each actor move is a System One Choice; TypeSafe Jev is the default provider path.

**Platform:** Web (hosted demo at jevman.chadda.se; or self-host).

**Product:** [jevman.chadda.se](https://jevman.chadda.se)

**Pricing / access:** Free source build / free hosted demo; you supply TypeSafe or Opper keys for live decisions. Checked 2026-11-07. Source inspected; live app not run on the review host.

[Full jevman (Pac-Man driven by TypeSafe Jev and other System One models) guide](jevman.md) · [Source](https://github.com/joch/jevman)

### jevmdb

`Open source` · `Free source build` · `BYOK`

Find similar movies with TypeSafe Jev over IMDb/TMDB/Wikidata metadata and where-to-watch links.

- Full guide: [jevmdb.md](jevmdb.md)
- Source: [ClaudioEden/jevmdb](https://github.com/ClaudioEden/jevmdb)
- Access: free source build; BYOK TypeSafe/provider keys when live

### jevmoji (web app that suggests emoji reactions for a chat message by scoring 200 emojis with Jev)

`Open source` · `Free source build` · `BYOK`

Small Go web app: type a line of group-chat banter and the server scores all 200 catalog emojis in one Jev call, one yes/no question per emoji, and shows the best four (50% or higher) plus a fifth above 75% as Slack-style reactions. HTMX front end embedded in a single static binary; Docker and Cloud Run deploy steps included. Built as an example integration of the Jev API.

**Jev's role:** Scores how well each of 200 emojis fits the message so the app can show the top reactions.

**Platform:** Self-hosted web app (local binary, Docker or Cloud Run); no public instance verified.

**Product:** [github.com/amscotti/jevmoji](https://github.com/amscotti/jevmoji)

**Pricing / access:** Free source build; bring your own TypeSafe key and any hosting costs. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full jevmoji (web app that suggests emoji reactions for a chat message by scoring 200 emojis with Jev) guide](jevmoji.md) · [Source](https://github.com/amscotti/jevmoji)

### Jevocado by arjunatharvagupta-sys (paste a conversation and your candidate replies; Jev picks the one that fits your intended tone)

`Source available` · `Free source build` · `BYOK`

Static Next.js web app for the "how do I say this" moment: paste the message you are replying to, describe the tone you want (warm but not eager, firm without being rude, short) and write two or more candidate replies. One Jev call scores every candidate against your intent, flags any that misread the tone and commits to a winner, with why it won and what the others got wrong. Jev never writes the message, so the words stay yours.

**Jev's role:** Picks the best-fitting reply, scores each candidate against your stated intent and flags tone misreads.

**Platform:** Static web app you build and host yourself (the README targets here.now, whose proxy adds the key server-side).

**Product:** [github.com/arjunatharvagupta-sys/jevocado](https://github.com/arjunatharvagupta-sys/jevocado)

**Pricing / access:** Free source build (no licence file); BYOK TypeSafe costs and your own hosting. No hosted public instance found. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Jevocado by arjunatharvagupta-sys (paste a conversation and your candidate replies; Jev picks the one that fits your intended tone) guide](jevocado.md) · [Source](https://github.com/arjunatharvagupta-sys/jevocado)

### Jevon by Murad Abdulkadyrov (message-classification dashboard: Jev labels spreadsheet messages, with optional side-by-side comparison against a Dify app)

`Source available` · `Free source build` · `BYOK`

React dashboard built with the AI SDK. Upload an Excel workbook of messages and labels, pick a sample size, and Jev classifies each message into one of the spreadsheet's categories, streaming results with confidence, latency and estimated input-token cost; charts show category distributions and confidence. Compare mode runs the same messages through a Dify chat app for agreement and cost side by side.

**Jev's role:** Jev (`jev-1.13.0`, via the AI SDK TypeSafe provider) picks one category per message and reports confidence; the dashboard aggregates the results.

**Platform:** Local web app (Vite dev/preview server with a server API); no production deployment configured.

**Product:** [github.com/murabcd/jevon](https://github.com/murabcd/jevon)

**Pricing / access:** Free source build; you supply a TypeSafe key (and optional Dify credentials). No hosted version. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Jevon by Murad Abdulkadyrov (message-classification dashboard: Jev labels spreadsheet messages, with optional side-by-side comparison against a Dify app) guide](jevon.md) · [Source](https://github.com/murabcd/jevon)

### Jevoodle by Eventum (drawing game where Jev guesses your sketch while you draw)

`Open source` · `Free`

Draw a word and watch Jev's guesses change as you draw. Modes include six-word classic rounds, a shared daily set with a leaderboard, Beat Jev (race Jev's recorded recognition time on Quick, Draw! sketches), Teach Jev a word from three examples, and challenges you send to a friend.

**Jev's role:** Recognizer: the server renders your strokes as an image and asks Jev a Choice question over the deck's words up to four times a second; for taught words it compares against your example drawings.

**Platform:** Browser (hosted at jevoodle.com); self-hostable with Node.js 20.9+ and Python 3.12.

**Product:** [www.jevoodle.com](https://www.jevoodle.com)

**Pricing / access:** Free to play at [jevoodle.com](https://www.jevoodle.com) (no sign-in seen on 2026-12-17). Self-hosting is a free MIT source build; real play then makes paid Jev calls on your own TypeSafe key. Source inspected; live app not run on the review host.

[Full Jevoodle by Eventum (drawing game where Jev guesses your sketch while you draw) guide](jevoodle.md) · [Source](https://github.com/EventumAI/jevoodle)

### JevPDF

`Open source` · `Free` · `BYOK`

Ask a PDF in your own words: pdf.js extracts lines in the browser, TypeSafe Jev answers one yes/no question per line, and matching lines highlight on the page ranked by probability.

**Access:** try the [hosted app](https://jevpdf.fly.dev) (no account; on 2026-09-23 it held no server key, so meaning search needs your own TypeSafe key, while exact-text search needs none) or self-host the [MIT source](https://github.com/kylemclaren/jevpdf) with Bun and `TYPESAFE_API_KEY`. No app fee; TypeSafe usage is billed to the key's owner. Offline `bun install && bun run build` passed on the review host; live searches not run.

[Try JevPDF](https://jevpdf.fly.dev) · [Full JevPDF guide](jevpdf.md) · [Source](https://github.com/kylemclaren/jevpdf)

### Jevry

`Open source` · `Free source build` · `BYOK`

Desktop browser agent for website tasks, research, and supported games: the page offers real controls; TypeSafe Jev chooses; a separate text/vision model plans and writes.

**Access:** clone the [MIT Electron source](https://github.com/michaelswissa/jevry) (Node.js 22.12+; `npm ci && npm run dev`). Needs TypeSafe plus a planning/vision provider. No app purchase fee; provider usage is separate. Live desktop runs not executed on the review host.

[Full Jevry guide](jevry.md) · [Source](https://github.com/michaelswissa/jevry)

### JevSense (self-hosted site personalization where Jev judges a visitor's browsing against your Yes/No questions to show the right offer; Japanese)

`Open source` · `Free source build` · `BYOK`

Self-hosted app for marketers: describe what you want to say and who it is for, build a node-based audience rule from URL, Jev, AND and OR conditions, and the site SDK asks Jev, once per page at most, whether the visitor's browsing so far fits before showing a registered offer (modal, banner, notice bar or custom script). It includes drafts and previews, passkey sign-in, per-site roles, encrypted site keys and a call log. The interface and guides are in Japanese.

**Jev's role:** Judges a visitor's browsing against your Yes/No audience questions to choose an offer.

**Platform:** Self-hosted on Cloudflare Workers (browser admin UI; site SDK).

**Product:** [manji6.github.io/jev-personalization/](https://manji6.github.io/jev-personalization/)

**Pricing / access:** Free source build under MIT; you pay TypeSafe per site key and any Cloudflare charges. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full JevSense (self-hosted site personalization where Jev judges a visitor's browsing against your Yes/No questions to show the right offer; Japanese) guide](jevsense.md) · [Source](https://github.com/manji6/jev-personalization)

### JevSlop

`Open source` · `Free source build` · `BYOK`

Score note articles for AI-slop writing patterns with TypeSafe Jev (multi-axis Score plus overall Choice). Bring your own TypeSafe key on the hosted Pages app or a source build.

**Access:** open [jevslop.pages.dev](https://jevslop.pages.dev/) or build from the [MIT source](https://github.com/TKY-27/JevSlop). No app purchase fee; TypeSafe inference is separate. Live TypeSafe evaluation was not tested on the review host.

[Try JevSlop](https://jevslop.pages.dev/) · [Full JevSlop guide](jevslop.md) · [Source](https://github.com/TKY-27/JevSlop)

### jevsume (Pro-sume, ATS-friendly resume review with Jev)

`Source unverified` · `Free`

Hosted resume reviewer that extracts resume text in the browser, asks TypeSafe Jev typed questions in a Cloudflare Worker, and composes a JevScore with findings, either for a general review or against a job description.

**Jev's role:** Jev answers typed questions about wording, structure, ATS parseability and job fit; Worker code composes the JevScore.

**Platform:** Web app on Cloudflare Workers, plus hosted and local MCP servers.

**Product:** [resume.ikr.one](https://resume.ikr.one/)

**Pricing / access:** Hosted studio and MCP need no account or key (10 requests/minute per IP); no pricing page found, checked 2026-12-24. No LICENSE file in the public repository.

[Try jevsume](https://resume.ikr.one/) · [Full jevsume guide](jevsume.md) · [Source](https://github.com/unownone/jevsume)

### Jevtore by Moes (voice-ordering kiosk demos for a burger bar, a café and a cantina, with Jev reading each order)

`Source available` · `Free source build` · `BYOK`

Three voice-ordering kiosk demos in one React app: a burger bar with multilingual ordering and live photo swaps, a café with a two-way buyer and barista dialogue and a tip prompt, and a cantina with an allergy and ingredient spotlight, dietary filters and multi-guest tables. Gemini Live handles speech and voice replies, while Jev decides what each utterance asks for (add or remove an item, which burger, which topping) and the kiosk updates the order.

**Jev's role:** Interprets each customer utterance with typed Choice and Noul questions (order action, item, toppings) that drive the order state.

**Platform:** Local web app (React 19 + Vite, Node backend on :3001); build from source.

**Product:** [github.com/moeghashim/interactive-menu](https://github.com/moeghashim/interactive-menu)

**Pricing / access:** Free source build (no licence file); Jev and Gemini calls use your own keys. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full Jevtore by Moes (voice-ordering kiosk demos for a burger bar, a café and a cantina, with Jev reading each order) guide](jevtore.md) · [Source](https://github.com/moeghashim/interactive-menu)

### JevTRPG

`Open source` · `Free` · `BYOK`

Paste a résumé or backstory and get a 1920s TRPG investigator sheet judged by TypeSafe Jev (free live site; nothing stored).

**Access:** Hosted path free for visitors; optional source build with TypeSafe key. Checked 2026-10-04. Source inspected; live paths not run on the review host.

[Try JevTRPG](https://jevtrpg.chroniclecore.com) · [Full JevTRPG guide](jevtrpg.md) · [Source](https://github.com/Zaious/JevTRPG)

### Jevvy by arjunatharvagupta-sys (plain-English yes/no, pick-one and how-much questions about any text, answered by Jev with a confidence)

`Source available` · `Free source build` · `BYOK`

A friendly front end for Jev with no developer vocabulary on the page: paste an email, review or support ticket, ask a question in plain English and get a straight answer with a confidence number. It handles three kinds of question (yes/no, which of your options, and where something lands on a scale such as low to critical) and shows how every option scored, with specific messages for a wrong key, no credits, text too long or rate limits. One HTML page and a standard-library Python helper; nothing is stored.

**Jev's role:** Answers the user's yes/no, choice or scale question about the pasted text, with probabilities.

**Platform:** Local web app (Python helper on port 8710) or any small host you run; a static here.now variant is described.

**Product:** [github.com/arjunatharvagupta-sys/jevvy](https://github.com/arjunatharvagupta-sys/jevvy)

**Pricing / access:** Free source build (no licence file; the README calls it a personal project); BYOK TypeSafe costs. No hosted public instance found. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Jevvy by arjunatharvagupta-sys (plain-English yes/no, pick-one and how-much questions about any text, answered by Jev with a confidence) guide](jevvy-decision-helper.md) · [Source](https://github.com/arjunatharvagupta-sys/jevvy)

### JevZero

`Open source` · `Free source build` · `BYOK`

Local Gmail inbox helper: TypeSafe Jev classifies category/priority/signals; you review exact proposed labels, then apply with verified receipts and undo. Demo mode works without keys.

**Access:** clone and run the [MIT source](https://github.com/jayozer/jevzero) with `uv run jevzero` (Python ≥ 3.12, Node.js 22+). Needs your TypeSafe key and Google OAuth loopback client for live mail; TypeSafe/Google billed separately. Offline `uv run pytest`: 62 passed on this review; live Gmail/TypeSafe not run.

[Full JevZero guide](jevzero.md) · [Source](https://github.com/jayozer/jevzero)

### Jev会計 (jev-kaikei-free)

`Open source` · `Free source build` · `BYOK`

Local Japanese bookkeeping tool (playful "demon ledger" UI) that shows receipts to Jev, which picks the account, consumption-tax class and whether it is a private expense; confident results become journal entries and the rest drop into a human review queue, exportable as CSV.

**Access:** run the [MIT source](https://github.com/USHIKUNDESUYO/jev-kaikei-free) with Python 3.10+ (`python -m jev_kaikei --mock` needs no key). Live mode needs your own TypeSafe key (usage billed by TypeSafe). Source inspected; app not run on the review host.

[Full Jev会計 (jev-kaikei-free) guide](jev-kaikei.md) · [Source](https://github.com/USHIKUNDESUYO/jev-kaikei-free)

### jizhang (self-hosted subscription and renewal tracker with optional Jev categories)

`Open source` · `Free source build` · `BYOK`

Self-hosted command center for recurring expenses: subscriptions, renewals, reminders and the decisions around them; optional per-user Jev classification picks a category when a subscription is added.

**Jev's role:** Optional: off by default; when enabled, Jev suggests a category for each new subscription and only a confident suggestion is applied.

**Platform:** Self-hosted; Docker image on GHCR.

**Product:** [github.com/torr9522/jizhang](https://github.com/torr9522/jizhang)

**Pricing / access:** Open source (GPL-3.0-or-later); free to self-host. Jev calls use each user's own TypeSafe key. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full jizhang (self-hosted subscription and renewal tracker with optional Jev categories) guide](jizhang.md) · [Source](https://github.com/torr9522/jizhang)

### jjmap

`Open source` · `Free source build` · `BYOK`

Local web app, terminal UI and CLI that sorts a JMAP mailbox such as Fastmail into your categories with TypeSafe Jev and flags messages that need action.

**Jev's role:** Core feature. One Jev request per email chooses a category and asks whether the message needs action and whether it is urgent. Synthetic demo mail does not use Jev.

**Platform:** Local web app bound to 127.0.0.1, plus a terminal UI and CLI; run from source with Bun.

**Pricing / access:** [Free to run from source](https://github.com/wyattjoh/jjmap#requirements) (MIT). The synthetic demo needs no account. Live classification, including dry runs, is a paid TypeSafe call with your own key; a JMAP mailbox account is also required. Checked 2026-12-29. License: MIT.

[Full jjmap guide](jjmap.md) · [Source](https://github.com/wyattjoh/jjmap)

### Job Radar by Valerii Zhyla (self-hosted job-search workspace where Jev screens out unsuitable postings before a larger model reviews the rest)

`Open source` · `Free source build` · `BYOK`

Self-hosted job-search workspace. It collects vacancies through the freehire API, generates the search once from your CV and preferences, and screens every posting against your criteria: Jev does the preliminary screening, a larger model (Luna by default) verifies the promising ones with cited evidence and a short brief, and local ranking sorts them into AI match, needs human review and AI mismatch. Matches land in a private inbox and application tracker with email and Telegram notifications. Runs as three unprivileged Docker containers on SQLite, with a networkless CV-parser sandbox; a hosted instance is also available.

**Jev's role:** Preliminary screening of each job posting against your CV and criteria, so only promising postings reach the larger model.

**Platform:** Self-hosted web app (Docker Compose); hosted instance at jobs.valeriizhyla.com (sign-up).

**Product:** [jobs.valeriizhyla.com/](https://jobs.valeriizhyla.com/)

**Pricing / access:** Free source build (MIT); BYOK OpenRouter costs, about $0.001–$0.002 per posting per the README, capped by per-run and monthly USD limits. Hosted instance terms not verified. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full Job Radar by Valerii Zhyla (self-hosted job-search workspace where Jev screens out unsuitable postings before a larger model reviews the rest) guide](job-radar.md) · [Source](https://github.com/ValeriiZhyla/job-radar)

### job-drill

`Open source` · `Free source build` · `BYOK`

Local workplace response drill: write timed replies to scenario prompts and get Jev scoring reports.

**Jev's role:** Jev scores each written reply against the scenario and shop rules.

**Platform:** Local web (source build)

**Product:** [github.com/ceokobec-hue/job-drill](https://github.com/ceokobec-hue/job-drill)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full job-drill guide](job-drill.md) · [Source](https://github.com/ceokobec-hue/job-drill)

### Jobbuffet

`Open source` · `Free source build`

Self-hosted job-search portal that ranks roles, tailors resumes and tracks applications; optional TypeSafe Jev makes yes/no and score decisions such as a fit pre-screen over live roles, a typed read of recruiter messages and a second opinion on scam signals.

**Jev's role:** With a TypeSafe key, Jev pre-screens live roles for fit so the generative read (Codex or Claude) skips sure misses, reads recruiter messages into typed fields, and gives a second opinion on scam signals. AI features are optional.

**Platform:** Self-hosted web app via Docker Compose; install scripts for macOS/Linux and Windows.

**Pricing / access:** Free and self-hosted (Apache-2.0). AI features are optional and need your own Codex/Claude access or TypeSafe key. Checked 2026-12-27. License: Apache-2.0.

[Full Jobbuffet guide](jobbuffet.md) · [Source](https://github.com/nitinnat/jobbuffet)

### Kickbase KI-Cockpit (self-hosted German fantasy-Bundesliga co-pilot where Jev reads news into lineup odds and code decides)

`Open source` · `Free source build` · `BYOK`

Self-hosted web cockpit and optional autopilot for Kickbase (German-language). Jev reads match reports, press conferences and forecasts and returns calibrated start, bench, absent and comeback probabilities that feed a 0-100 player score; code, including a lineup optimizer, makes every purchase and sale. A single guarded executor, dry-run by default, supports three autonomy levels, and it falls back to non-AI sources when no key is set.

**Jev's role:** Reads news into calibrated player role and availability probabilities that gate purchases; code does the optimizing and trading.

**Platform:** Self-hosted web app (Docker Compose); no hosted instance.

**Product:** [github.com/milopraetzel/kickbase-copilot](https://github.com/milopraetzel/kickbase-copilot)

**Pricing / access:** Free source build under MIT; you host it and supply any TypeSafe key with its charges. No hosted plan was found. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Kickbase KI-Cockpit (self-hosted German fantasy-Bundesliga co-pilot where Jev reads news into lineup odds and code decides) guide](kickbase-copilot.md) · [Source](https://github.com/milopraetzel/kickbase-copilot)

### Kiteva (local AI motion-graphics studio where Jev ranks style directions and picks visual and audio capabilities for each film)

`Open source` · `Free source build` · `BYOK`

Local creative room where an idea becomes a short motion-graphics film, built on Claude or GPT main models with narration and audio generated locally. Jev is configured separately with its own key and is used for generated style directions and for visual and audio capability selection; choosing a Motion Graphic by hand skips style ranking. It also exposes an MCP endpoint so external agents can search ideas, save a draft and start a build, and has English and Chinese interfaces.

**Jev's role:** Ranks generated style directions and chooses visual and audio capabilities for a project.

**Platform:** Self-hosted local web app (macOS-focused install notes; a Windows CI workflow is present).

**Product:** [github.com/delexw/motion-graphics-agent](https://github.com/delexw/motion-graphics-agent)

**Pricing / access:** Free source build under MIT; you supply Claude or Codex access, a TypeSafe key and local compute. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Kiteva (local AI motion-graphics studio where Jev ranks style directions and picks visual and audio capabilities for each film) guide](kiteva.md) · [Source](https://github.com/delexw/motion-graphics-agent)

### LadingLens (shipping inbox control that checks Shipping Instructions against draft Bills of Lading, with Jev classifying)

`Open source` · `Free`

Hackathon-built shipping-operations inbox that accounts for every received email, reconciles expected shipments against what arrived, and compares each Shipping Instruction with its draft Bill of Lading over seven fields, leaving every consequential decision to a named person. Jev decides email categories, document roles and textual field equivalence; Gemini reads the documents.

**Jev's role:** Classifies emails and document roles and judges whether SI and BL field values match.

**Platform:** Web (live demo); self-host from source.

**Product:** [averis-222536409832.asia-southeast1.run.app](https://averis-222536409832.asia-southeast1.run.app)

**Pricing / access:** Free guest live demo (hackathon deployment, no account needed); free source build under MIT with your own TypeSafe and Gemini keys. Checked 2026-11-02. Source inspected; live app not run on the review host.

[Full LadingLens (shipping inbox control that checks Shipping Instructions against draft Bills of Lading, with Jev classifying) guide](ladinglens.md) · [Source](https://github.com/M1KUAPP/LadingLens)

### Lakewood Creek HOA Q&A (cited answers from one HOA's documents, with Jev gating, retrieving and checking support)

`Open source` · `Free`

Unofficial one-box Q&A for an Illinois homeowners' association: answers come only from the HOA's published documents and two Illinois statutes, every claim must be backed by a verbatim quote, and off-topic or unanswerable questions are refused.

**Jev's role:** Gate (is this about the HOA?), sweep (scores every corpus chunk and keeps the top 8) and support check (does each quote support the claim?), plus matching against a curated answer cache.

**Platform:** Web (Vercel); Python CLI for local use.

**Product:** [lwc-hoa-qa.vercel.app](https://lwc-hoa-qa.vercel.app)

**Pricing / access:** Free public page with a monthly spending budget and per-IP rate limits; the MIT source can be deployed with your own TypeSafe, LLM, Vercel and Upstash accounts. Checked 2026-11-20. Source inspected; live app not run on the review host.

[Full Lakewood Creek HOA Q&A (cited answers from one HOA's documents, with Jev gating, retrieving and checking support) guide](lakewood-creek-hoa-qa.md) · [Source](https://github.com/lostcol0ny/lwc-hoa-qa)

### LEO (hackathon app that reads vendor contracts, emails and invoices, uses Jev to filter and validate, and flags billing leaks against card charges)

`Source available` · `Free source build` · `BYOK`

Berkeley Business Society x Ramp hackathon project for small businesses: LEO reads vendor contracts, emails (read-only Gmail sync) and invoices, records each agreed term with its source quote, and checks card charges against them to flag renewals, price increases, cap breaches and seat overages with the dollars at stake. Jev labels each document first so noise never reaches the LLM, and later checks the extracted terms; Claude Haiku extracts and drafts cancellation or negotiation emails, which are never sent without approval. Ships with a fictional coffee-shop demo dataset.

**Jev's role:** Jev classifies every incoming document and checks extracted terms, so only relevant documents reach Claude.

**Platform:** Web (self-hosted FastAPI + React dashboard on localhost)

**Product:** [github.com/lewisyang3/LEO](https://github.com/lewisyang3/LEO)

**Pricing / access:** Free source build; no hosted version. You pay TypeSafe and Anthropic for your own calls. No license file. Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full LEO (hackathon app that reads vendor contracts, emails and invoices, uses Jev to filter and validate, and flags billing leaks against card charges) guide](leo-vendor-billing.md) · [Source](https://github.com/lewisyang3/LEO)

### LifePot

`Open source` · `Free source build` · `BYOK`

Replayable artificial-life game where Jev proposes species roles, relationships and bounded rule changes from your three answers, and validated rules (not code) drive a deterministic ecosystem.

**Jev's role:** Jev proposes ecosystem rules; code validates and executes them.

**Platform:** Web (hosted at lifepot.modepot.io or self-hosted)

**Product:** [lifepot.modepot.io](https://lifepot.modepot.io)

**Pricing / access:** Free to play on the hosted site; free source build with your own TypeSafe key. Checked 2026-10-15. Source inspected; live app not run on the review host.

[Full LifePot guide](lifepot.md) · [Source](https://github.com/tugrulguner/lifepot)

### Liminal Drift

`Open source` · `Free source build` · `BYOK`

First-person Backrooms horror prototype with TypeSafe Jev realtime scene decisions.

**Jev's role:** Jev drives realtime scene/decision generation during exploration.

**Platform:** Web (client/server)

**Product:** [github.com/susyimes/liminal-drift](https://github.com/susyimes/liminal-drift)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Liminal Drift guide](liminal-drift.md) · [Source](https://github.com/susyimes/liminal-drift)

### Liuyao

`Source available` · `Free source build` · `BYOK`

Chinese-style I Ching (六爻) site with programmatic casting plus TypeSafe Jev semantic judgment (sixyao.app; non-commercial source).

**Access:** Clone the [source](https://github.com/masonweb3/liuyao) (non-commercial terms per upstream) with a TypeSafe API key for live judgment. No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live install/inference not tested on the review host.

[Full Liuyao guide](liuyao.md) · [Source](https://github.com/masonweb3/liuyao)

### loadline by d-station-grid (Apple Watch training dashboard where Jev checks each line a 3D avatar says in your weekly review)

`Open source` · `Pricing unverified`

A web app that imports Apple Watch workouts (through the Health Auto Export iOS app) and shows fitness, fatigue and VO2max on one dashboard. Once a week a 3D VRM avatar speaks a short review of the week and offers two or three options for the next one. Code judges fatigue and load against your own past nine weeks, Gemini writes the line and the options, and Jev checks the line before the avatar is allowed to say it.

**Jev's role:** Jev returns Noul probabilities that the avatar's drafted line pushes you too hard, gives medical advice or recommends more training, picks a matching facial expression (Choice), and separately checks whether your weekly notes mention pain or illness. Code reads the probabilities; at 0.35 or higher, or if Gemini or Jev fails, a prepared fallback line is used.

**Platform:** Web (React frontend, FastAPI backend on Cloud Run); hosted beta and source build. Workout import needs an iPhone with Apple Watch data.

**Product:** [api-qbvpsx77dq-an.a.run.app](https://api-qbvpsx77dq-an.a.run.app)

**Pricing / access:** Hosted beta with a no-sign-up guest demo ([app](https://api-qbvpsx77dq-an.a.run.app)); no pricing page or plan terms were found, so hosted access terms are unverified. The AGPL-3.0 source build has no purchase fee; self-hosting needs your own Gemini (Vertex AI), TypeSafe, Firebase and database setup. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full loadline by d-station-grid (Apple Watch training dashboard where Jev checks each line a 3D avatar says in your weekly review) guide](loadline.md) · [Source](https://github.com/d-station-grid/loadline)

### Lurka by Cargo (paste an X post and Jev sorts everyone who engaged to tell you how many could buy from you)

`Open source` · `Freemium` · `Commercial`

Web app: paste a link to a post on X and Lurka reads everyone who replied, reposted or quoted it, has Jev sort each person by role and how likely they are to buy what the author sells, sets aside creators, bots and paid promoters, and answers with how many engaged and how many could buy, in about a minute. The free public answer needs no sign-up and never names anyone; signing in with Cargo shows the people, their companies and contact routes in your Cargo workspace. Also has a weekly leaderboard, an `@lurka_ai` reply bot and an `npx lurka-ai check` command for coding agents.

**Jev's role:** Judges each engaged person's role and likelihood to buy; people scoring at least 0.7 who are not set aside count as possible buyers.

**Platform:** Hosted web app at lurka.ai; self-hostable Next.js app on Vercel; npm CLI `lurka-ai`.

**Product:** [lurka.ai/](https://lurka.ai/)

**Pricing / access:** Public checks are free with no sign-up (the README's default cap is five new checks per visitor per day). Named results, the CLI and self-hosting run on Cargo workspace credits ([Cargo pricing](https://www.getcargo.ai/pricing)). MIT source. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full Lurka by Cargo (paste an X post and Jev sorts everyone who engaged to tell you how many could buy from you) guide](lurka.md) · [Source](https://github.com/getcargohq/lurka)

### Magic Jev Ball

`Open source` · `Free`

Magic 8 Ball in the browser that doesn't pick at random: hold it, shake it, let go, and Jev picks which of the 20 classic answers fits your question, with a probability for every answer shown under the ball.

**Jev's role:** Jev chooses the answer among the 20 classic options and returns their probabilities.

**Platform:** Web, live at magic-jev.mikecann.app.

**Product:** [magic-jev.mikecann.app](https://magic-jev.mikecann.app)

**Pricing / access:** Free to use on the live site; self-hosting needs a paid Convex plan for the AI Gateway. Checked 2026-10-22. Source inspected; live app not run on the review host.

[Full Magic Jev Ball guide](magic-jev-ball.md) · [Source](https://github.com/mikecann/magic-jev-ball)

### Magpie by Ian Poley (local archive of your X bookmarks and likes, sorted into topics with Jev and searchable by coding agents)

`Source available` · `Free source build` · `BYOK`

Syncs your X bookmarks and likes to your machine every few hours, has Claude propose topic areas and Jev score each post against each topic, and serves a local web app for filtering, browsing linked repos and pages, and asking questions answered from your saved posts. A Claude skill lets coding agents search the archive.

**Jev's role:** Jev scores each saved post against each topic for tagging and helps select posts for Ask; Claude (optional) proposes the categories and writes Ask answers.

**Platform:** Local web app on 127.0.0.1 with background services (LaunchAgents or systemd user units) on macOS or Linux.

**Product:** [github.com/ianpoley/magpie](https://github.com/ianpoley/magpie)

**Pricing / access:** Free source build run on your own macOS or Linux machine; a TypeSafe API key is required and Jev calls are billed to it; optional Claude Code calls count against your Claude plan. No license file, so reuse terms are not granted. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full Magpie by Ian Poley (local archive of your X bookmarks and likes, sorted into topics with Jev and searchable by coding agents) guide](magpie-x-bookmarks.md) · [Source](https://github.com/ianpoley/magpie)

### mail (keyboard-first unified inbox with Jev important-vs-promotions sorting)

`Source available` · `Free source build` · `BYOK`

Keyboard-first email client with one inbox for all your accounts and a remote MCP server for agents; its optional AI sorting asks Jev whether each conversation is a promotion.

**Jev's role:** Jev decides whether each conversation is a promotion or important mail for inbox sorting.

**Platform:** Web (self-hosted; hosted demo available)

**Product:** [mail.demo.samayo.me](https://mail.demo.samayo.me)

**Pricing / access:** Free source build; no license file on the reviewed commit. Hosted-service pricing not published. You pay hosting and TypeSafe usage. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full mail (keyboard-first unified inbox with Jev important-vs-promotions sorting) guide](sam-ayo-mail-jev-sorting.md) · [Source](https://github.com/sam-ayo/mail)

### mail-watcher

`Open source` · `Free source build` · `BYOK`

Self-hosted Cloudflare Email Worker that redacts incoming mail, lets Jev pick a per-watch category, and forwards, drops, or notifies accordingly.

**Jev's role:** Jev picks the category for each redacted email; code executes the mapped action and fallbacks.

**Platform:** Self-hosted Cloudflare Worker (source build)

**Product:** [github.com/farhaduneci/mail-watcher](https://github.com/farhaduneci/mail-watcher)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full mail-watcher guide](mail-watcher.md) · [Source](https://github.com/farhaduneci/mail-watcher)

### MailCraft++

`Open source` · `Free source build` · `BYOK`

Self-hosted web mail client for one Gmail account that uses TypeSafe Jev to file messages into categories described in plain language.

**Jev's role:** Optional. With TYPESAFE_API_KEY set, Jev scores each message against every user-defined category and can assign a junk score; GPT-6 Luna separately handles summaries, writing help and an optional second look at borderline junk.

**Platform:** Web browser on a Linux host running Docker; optional separately built Android companion. Early-stage, based on a fork of MailCraft.

**Pricing / access:** Free to self-host (MIT; upstream code is dual-licensed MIT or Apache-2.0). Needs a Gmail account for real mail. AI features are optional and use your own provider keys, which may incur charges; hosting is separate. Checked 2026-12-29. License: MIT.

[Full MailCraft++ guide](mailcraft-plus-plus.md) · [Source](https://github.com/monstercameron/mailcraft-plus-plus)

### Mailroom

`Open source` · `Free source build` · `BYOK`

Gmail sorter with readable rules plus TypeSafe Jev typed judgments, receipts, and undo.

**Access:** Clone the [MIT source](https://github.com/Kevin-Liu-01/mailroom) and follow upstream setup with a TypeSafe/provider key when live. No app purchase fee for the source build; provider usage is separate. Source inspected; live install/inference not tested on the review host.

[Full Mailroom guide](mailroom.md) · [Source](https://github.com/Kevin-Liu-01/mailroom)

### Mailroom by origna8 (self-hosted email for people and AI agents on Cloudflare, where Jev applies your auto-labels)

`Open source` · `Free source build`

Self-hosted email system on your own Cloudflare account: people use a Gmail-style web UI, agents read and send through MCP with scoped OAuth, and every agent-drafted reply waits for one-click approval. Your natural-language label rules are checked against new mail by Jev. Separate from the listed Kevin-Liu-01 Mailroom.

**Jev's role:** Checks each new email against your natural-language label rules.

**Platform:** Self-hosted on Cloudflare.

**Product:** [github.com/origna8/mailroom](https://github.com/origna8/mailroom)

**Pricing / access:** Free source build under Apache-2.0; needs Cloudflare Workers Paid for outbound mail plus Workers AI usage. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full Mailroom by origna8 (self-hosted email for people and AI agents on Cloudflare, where Jev applies your auto-labels) guide](origna8-mailroom.md) · [Source](https://github.com/origna8/mailroom)

### Masroufi

`Source available` · `Free source build` · `BYOK`

**Jev's role:** typed classification of redacted bank-statement notes (category / merchant / reducibility) with confidence; human review for unsure rows.

**Access:** clone the [public source](https://github.com/wafaa-alhayek/masroufi) (Python/FastAPI); mock classifier without keys, or `CLASSIFIER_BACKEND=jev` with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. **No LICENSE** at reviewed commit—not open source. Source inspected; live classify not run.

[Full Masroufi guide](masroufi.md) · [Source](https://github.com/wafaa-alhayek/masroufi)

### MCP Playground Online

`Closed source` · `Freemium` · `Commercial`

Commercial browser MCP workspace and eval grader that integrates Jev 1.16 (alongside Nemotron, Gemini Decision 2, and Clef 2) to score MCP agent eval suites.

**Jev's role:** Integrates Jev 1.16 (alongside Nemotron 3.5 Decision, Gemini Decision 2, and Clef 2) as an MCP eval grader returning probability verdicts, paired with an LLM judge to re-grade failures with explanations.

**Platform:** Web app (plus paid macOS/Windows desktop app with 7-day trial for local/stdio MCP servers)

**Product:** [mcpplaygroundonline.com/](https://mcpplaygroundonline.com/)

**Pricing / access:** Commercial freemium SaaS per [pricing](https://mcpplaygroundonline.com/pricing): remote MCP testing is free with no account; AI Agent Studio and MCP evals require an account and spend credits (starter credits included; paid monthly plans and top-ups listed in-app after sign-in). Checked 2026-12-19. Source inspected; live app not run on the review host.

[Full MCP Playground Online guide](mcp-playground-online.md) · [Source](https://mcpplaygroundonline.com/)

### Medical Bill Checker

`Source unverified` · `Free source build` · `BYOK`

Educational web app that flags possible duplicate charges and discrepancies in medical bills, with optional TypeSafe Jev judgments alongside deterministic arithmetic checks.

**Jev's role:** Opt-in. When the user enables AI and acknowledges data sharing, Jev answers separate questions about duplicates, bundled services, quantities, description and code mismatches, and severity. OpenAI can extract fields; without AI, the app uses labeled local heuristics.

**Platform:** Web app; run locally or in Docker, or configure the included Vercel deployment. Curated experimental snapshot.

**Pricing / access:** Free to build from source; no license file, so reuse terms are unverified. Basic checks need no key. Optional AI needs your own TypeSafe or OpenAI key and may incur charges. Checked 2026-12-29. License: No license file.

[Full Medical Bill Checker guide](medical-bill-check.md) · [Source](https://github.com/buddhacoder/medical-bill-check)

### Metis Suite (self-hosted mail and calendar client with an optional Jev decision model)

`Open source` · `Free source build` · `BYOK`

Self-hosted mail, calendar and drive client with an AI agent and workflows for Gmail, Outlook, Zoho or any IMAP/SMTP and CalDAV server; an optional decision model (TypeSafe's Jev by default for the `systemone` driver) labels inbox mail, gates thread summaries and powers workflow Ask and Branch steps.

**Jev's role:** Optional: each decision-model feature (inbox labels, summary gate, workflow Ask and Branch) has its own switch, all off by default; the LLM still writes text.

**Platform:** Self-hosted web app; local SQLite or Turso database.

**Product:** [github.com/trymetis/metis](https://github.com/trymetis/metis)

**Pricing / access:** Open source (AGPL-3.0); free to self-host. Decision calls use your own TypeSafe key, OpenAI key or a local server. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Metis Suite (self-hosted mail and calendar client with an optional Jev decision model) guide](metis-suite.md) · [Source](https://github.com/trymetis/metis)

### Mimir (self-hosted news reader that ranks RSS feeds against your interests and groups stories with Jev)

`Open source` · `Free source build` · `BYOK`

Self-hosted news reader: collect any number of RSS and Atom feeds, describe your interests in plain words, and Mimir scores every article against them and groups articles about the same event into one story with a timeline. Jev does the scoring and story matching; on-demand sourced briefs are written by a MiniMax model.

**Jev's role:** Scores articles against your profile and matches articles into stories.

**Platform:** Self-hosted web app in the browser; no hosted instance verified.

**Product:** [github.com/sp1r1t/mimir](https://github.com/sp1r1t/mimir)

**Pricing / access:** Free source build (MIT); you supply TypeSafe and optional MiniMax keys. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full Mimir (self-hosted news reader that ranks RSS feeds against your interests and groups stories with Jev) guide](mimir.md) · [Source](https://github.com/sp1r1t/mimir)

### Mintie by tommyyzhao (open-source talking slime-blob companion in Three.js where a System One model such as Jev decides how it reacts)

`Open source` · `Free source build`

Browser companion built as a showcase for System One. A jelly blob lives in a Three.js (WebGL2) scene, reacts to touch (poke, pat, lift, throw), hears you through a realtime speech model, and answers in its own voice. Each turn a small typed-decision model answers several questions with probabilities (what to do, which of 64 gestures, how to feel), which an `?debug` overlay shows. It runs with no keys using a deterministic rules decider; any `/v1/systemone`-compatible model (hosted Jev, self-hosted OpenJev or another) can be swapped in with two environment variables. There is a hosted demo.

**Jev's role:** Answers typed questions each turn (which action, which emote, mood) from the touch or speech event, with the probabilities shown in a debug overlay; a rules decider is the no-key fallback.

**Platform:** Web (hosted demo at mintie.sloprefinery.ai); self-hostable with Node.js 24+

**Product:** [mintie.sloprefinery.ai](https://mintie.sloprefinery.ai)

**Pricing / access:** Free to open the hosted demo and to build from source; voice and decisions need your own OpenRouter and TypeSafe keys, billed by those providers. Checked 2026-11-18. Source inspected; live app not run on the review host.

[Full Mintie by tommyyzhao (open-source talking slime-blob companion in Three.js where a System One model such as Jev decides how it reacts) guide](mintie-mascot.md) · [Source](https://github.com/tommyyzhao/mintie-mascot)

### MinusPod (self-hosted podcast ad remover with native System One support)

`Open source` · `Free source build`

Self-hosted server that transcribes podcast episodes, detects and cuts ad segments, and learns sponsor patterns from your corrections; it has a native System One adapter so Jev can run ad detection and verification.

**Jev's role:** Optional: with TypeSafe selected as the System One provider, Jev handles ad detection, verification and ad categories.

**Platform:** Self-hosted via Docker (CPU multi-arch or NVIDIA GPU image).

**Product:** [github.com/ttlequals0/MinusPod](https://github.com/ttlequals0/MinusPod)

**Pricing / access:** Open source (MIT); free to self-host. Inference uses your own provider keys. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full MinusPod (self-hosted podcast ad remover with native System One support) guide](minuspod.md) · [Source](https://github.com/ttlequals0/MinusPod)

### Model vs Market

`Open source` · `Free` · `BYOK`

Web app where three decision models — OpenAI Decisions, TypeSafe Jev and Cloudflare Clef — read recent news (never the odds), put a probability on Polymarket and Kalshi questions, and are compared with live market prices, with a replay of how each model changed its mind article by article.

**Access:** browse the free [live demo](https://model-vs-market.vercel.app) or self-host the [MIT source](https://github.com/yorkeccak/model-vs-market) with your own provider keys. Source inspected; app not run on the review host.

[Full Model vs Market guide](model-vs-market.md) · [Source](https://github.com/yorkeccak/model-vs-market)

### ModSquad by royharden (live-chat moderation copilot demo; Jev answers six questions per message, your policy in code acts)

`Source available` · `Free source build` · `BYOK`

Moderation copilot for streamers, built as a self-contained simulation: it plays a simulated Twitch/YouTube-style chat or a pasted log, and Jev checks each message in one request (toxicity score, spoiler, real question, spam, topic, bot-instruction attempt). Plain code applies your mod policy (hide, blur as spoiler, highlight, flag, suggest a timeout); an LLM only writes the end-of-stream recap and suggested answers. It never connects to real chat accounts or issues real bans.

**Jev's role:** Jev labels every message; code applies the moderation policy; the LLM writes the recap.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/modsquad-chat-mod-bot](https://github.com/royharden/modsquad-chat-mod-bot)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full ModSquad by royharden (live-chat moderation copilot demo; Jev answers six questions per message, your policy in code acts) guide](modsquad-chat-mod.md) · [Source](https://github.com/royharden/modsquad-chat-mod-bot)

### Monid Social API for agents (pay-per-call social media data for agents, with Jev-powered viral UGC discovery)

`Closed source` · `Freemium` · `Commercial`

Pay-per-call tool registry for agents whose Social API covers TikTok, Instagram, Reddit, YouTube, LinkedIn and ad data; Monid says its viral UGC discovery is Jev-powered.

**Jev's role:** Vendor claim: Jev powers the viral UGC discovery workflow (for example judging which posts are outliers for their creator).

**Platform:** Web service reached through an agent skill, remote MCP server or CLI.

**Product:** [monid.ai](https://monid.ai)

**Pricing / access:** Freemium: a [Free Social API](https://monid.ai/lp/free-social-api) tier for Reddit, TikTok and YouTube (50 calls/hour, 200/day), otherwise pay as you go per call with $1 free starting credit ([pricing and sample calls](https://monid.ai/lp/social-media-api)); checked 2026-12-08. Closed source; implementation not inspected, Jev use is the vendor's claim.

[Full Monid Social API for agents (pay-per-call social media data for agents, with Jev-powered viral UGC discovery) guide](monid-social-api.md) · [Source](https://monid.ai)

### Mood Pixels by mahshid (mood tracker where Jev reads a few words about your day and suggests a mood, energy and self-care nudge)

`Open source` · `Free source build`

Small self-hosted mood tracker (Next.js, PostgreSQL, Drizzle, Better Auth with Google sign-in). Write a few words about your day and Jev classifies the mood (Sparkly, Cozy, Tired, Sad or Frustrated), suggests an energy level and an optional nudge; you review and edit before saving. Monthly calendar and a Year in Pixels view. Guests get a limited number of AI trials; saved entries keep the date, mood, energy and nudge, not your original text.

**Jev's role:** Classifies the check-in text into one of five moods and suggests energy and a self-care nudge with typed questions; the user confirms before saving.

**Platform:** Self-hosted web app (localhost or Docker); no hosted instance verified

**Product:** [github.com/mahshid/mood-pixels](https://github.com/mahshid/mood-pixels)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Mood Pixels by mahshid (mood tracker where Jev reads a few words about your day and suggests a mood, energy and self-care nudge) guide](mood-pixels.md) · [Source](https://github.com/mahshid/mood-pixels)

### Morning Brief by royharden (daily research agent driven by markdown skills; Jev scores every fetched item before the LLM summarises)

`Source available` · `Free source build` · `BYOK`

Daily research digest built from markdown "skills" (topic, sources, what counts as relevant, output format). A scheduled Supabase job fetches fresh items for each skill, dedupes them, has Jev score relevance, novelty and quality in batches of ten, ranks them in plain TypeScript, and lets an LLM summarise only the keepers into a published digest page. Ships three example skills and an offline replay of one recorded run per skill.

**Jev's role:** Jev scores each fetched item; code picks the keepers; the LLM only writes the digest.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/daily-research-agent](https://github.com/royharden/daily-research-agent)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Morning Brief by royharden (daily research agent driven by markdown skills; Jev scores every fetched item before the LLM summarises) guide](morning-brief-research-agent.md) · [Source](https://github.com/royharden/daily-research-agent)

### Morning Numbers by itashiki124 (Hacksgiving numbers-only market brief with no LLM; Jev only decides when to stay silent)

`Source available` · `Free`

Hacksgiving 2026 agent on a Fly.io Sprite that writes a numbers-only morning brief (VIX, BTC, S&P 500, US 10Y with day-over-day changes) and commits it to its own repository through the GitHub connector. There is no LLM in the code: you can ask it questions and it answers with stored numbers, declining "why", "will" and "should" on the record. A word list decides first; Jev, as a second judge, decides whether a question asks for an opinion and the agent should stay silent.

**Jev's role:** Optional second judge: Jev decides whether a question asks for an opinion so the agent declines; the brief itself never uses it.

**Platform:** Web page served from a Fly.io Sprite.

**Product:** [morning-numbers-b6tmd.sprites.app](https://morning-numbers-b6tmd.sprites.app)

**Pricing / access:** Free public page; self-hosting needs your own Fly.io Sprite and connectors. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Morning Numbers by itashiki124 (Hacksgiving numbers-only market brief with no LLM; Jev only decides when to stay silent) guide](morning-numbers.md) · [Source](https://github.com/itashiki124/morning-numbers)

### Multi-Agent Support Desk by royharden (Jev triages each ticket, code routes it to a specialist LLM agent or a human queue)

`Source available` · `Free source build` · `BYOK`

Customer-support demo where Jev triages every incoming message first, in one request: department, frustration, urgency and whether a human is needed. Routing code then sends the ticket to one of three specialist LLM agents (billing, technical, account) that draft cited replies from a small knowledge base, or to a human escalation queue; replies that fail a confidence and citation check also go to a human. Customers are simulated and nothing is sent.

**Jev's role:** Jev is the triage step; thresholds in code route the ticket; LLM agents only draft replies.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/multi-agent-support-desk](https://github.com/royharden/multi-agent-support-desk)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Multi-Agent Support Desk by royharden (Jev triages each ticket, code routes it to a specialist LLM agent or a human queue) guide](multi-agent-support-desk.md) · [Source](https://github.com/royharden/multi-agent-support-desk)

### nameworthy (World of Warcraft: Forever name auditor that grades a name with one Jev call)

`Open source` · `Free source build` · `BYOK`

Single-binary Go web app for fun: enter a WoW: Forever first name and surname, optionally pick race and class, and get a grade from S to F, a naming style, a six-stat sheet and probability signals such as 'likely to be reported', all from one System One call with the full distribution shown.

**Jev's role:** Grades a name, picks a style and rates six stats in one call.

**Platform:** Self-hosted web app in the browser; no hosted instance verified.

**Product:** [github.com/amscotti/nameworthy](https://github.com/amscotti/nameworthy)

**Pricing / access:** Free source build (MIT); you supply a TypeSafe key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full nameworthy (World of Warcraft: Forever name auditor that grades a name with one Jev call) guide](nameworthy.md) · [Source](https://github.com/amscotti/nameworthy)

### Nature Lens

`Open source` · `Free source build` · `BYOK`

Upload a nature photo and Jev ranks which landscape categories are visible, picks the main subject and draws a box around any person (Jev 1.14 Box), all in one request.

**Jev's role:** Jev classifies each photo (visible categories, main subject, person + box).

**Platform:** Web (local source build or Docker)

**Product:** [github.com/JonesSteven/jevnatureimage](https://github.com/JonesSteven/jevnatureimage)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Nature Lens guide](nature-lens.md) · [Source](https://github.com/JonesSteven/jevnatureimage)

### Nebula Nodes (local AI creation canvas with Jev Decide, Pick Best and Box nodes that gate or choose between generated images, video and text)

`Open source` · `Free source build` · `BYOK`

Local node-graph studio for image, video, audio, text, 3D and world generation with your own provider keys. Jev decision nodes put a typed judge between generators: Jev Decide asks one yes/no, pick-one or score question about text or images and works as a pass/fail gate that skips the other branch, Jev Pick Best chooses among up to 10 candidate images, Jev Box (experimental) returns a box, crop and mask, and the video QC nodes have a Jev mode.

**Jev's role:** Typed judge nodes that gate branches, pick the best candidate image and locate objects in images.

**Platform:** Web UI served locally (Python 3.12 + Node.js 24 source build)

**Product:** [github.com/JustinPerea/nebula-nodes](https://github.com/JustinPerea/nebula-nodes)

**Pricing / access:** Free source build (AGPL-3.0); you supply provider and TypeSafe keys and pay for generation and judging. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Nebula Nodes (local AI creation canvas with Jev Decide, Pick Best and Box nodes that gate or choose between generated images, video and text) guide](nebula-nodes.md) · [Source](https://github.com/JustinPerea/nebula-nodes)

### Nee nee, kiite yo! Unazuki-san by manji6 (LINE-style chat where Jev decides how a listener nods along)

`Source available` · `Free`

A Japanese joke prototype styled like a LINE chat: you talk to a listener character, Unazuki-san, who only replies with back-channel phrases ("I see", "really?"). Jev decides the kind and strength of the reply, rule checks in code gate the answer, and the reply comes from the character's phrase dictionary. A "How it works" page explains the flow, the gatekeeper rules and the checks.

**Jev's role:** Answers four typed questions per message (which kind of back-channel reply, whether you have finished talking, whether agreement is needed, and how strong) so the app can pick one listening reply from a fixed phrase list; Jev never writes text.

**Platform:** Web (Cloudflare Workers); hosted prototype or self-host. Japanese UI.

**Product:** [unazuki-san.amanohashi.date/](https://unazuki-san.amanohashi.date/)

**Pricing / access:** The hosted prototype loaded without sign-in on 2026-12-12; no pricing is shown. Self-hosting on Cloudflare Workers needs your own TypeSafe key. Source inspected; live app not run on the review host.

[Full Nee nee, kiite yo! Unazuki-san by manji6 (LINE-style chat where Jev decides how a listener nods along) guide](unazuki-san.md) · [Source](https://github.com/manji6/unazuki-san)

### Neon Chase

`Open source` · `Free source build` · `BYOK`

Neon-style endless runner where TypeSafe Jev can drive realtime gameplay decisions.

**Jev's role:** Jev supplies realtime gameplay decisions to the runner.

**Platform:** Web (client/server)

**Product:** [github.com/susyimes/neon-chase](https://github.com/susyimes/neon-chase)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Neon Chase guide](neon-chase.md) · [Source](https://github.com/susyimes/neon-chase)

### Netizen (simulate how Indonesian netizens react to a post before it goes live, judged by Jev)

`Open source` · `Free` · `BYOK`

Simulator by Moddest Lab: retrieve similar past cases and their real comment mix, let Jev judge which personas (Bekasi mothers, ojol drivers, students, buzzers, news accounts and more) see the post, then run two rounds of reactions across niche, busy and viral reach scenarios. Text and image posts; a hosted demo where you bring your own key.

**Jev's role:** Judges each persona's reaction and stance.

**Platform:** Web demo; Python CLI and local web UI.

**Product:** [moddestlab.com/netizen/](https://moddestlab.com/netizen/)

**Pricing / access:** Free hosted demo with your own TypeSafe key; free source build under MIT. Checked 2026-11-02. Source inspected; live app not run on the review host.

[Full Netizen (simulate how Indonesian netizens react to a post before it goes live, judged by Jev) guide](netizen.md) · [Source](https://github.com/Seheta/netizen)

### News Digest

`Source unverified` · `Pricing unverified`

Personalized mobile-first news reader whose Appwrite pipeline classifies stories with Jev before summarizing them with Gemini.

**Jev's role:** Jev 1.16, called through OpenRouter's Decisions API, classifies each story into the site's topic taxonomy; low-confidence or invalid choices fall back to the source's default subtopic.

**Platform:** Web browser on mobile or desktop; hosted site or self-hosted build from source. Early-stage.

**Pricing / access:** No app purchase fee is documented; no license file, so reuse terms are unverified. The [hosted site](https://newsdigest-6b336856.appwrite.network) uses accounts for personalized feeds; its hosted pricing was not verified. Self-hosting requires Appwrite and an OpenRouter key, which may incur hosting and [inference charges](https://openrouter.ai/pricing). Checked 2026-12-30. License: No license file.

[Full News Digest guide](newsdigest-subhamayd2.md) · [Source](https://github.com/subhamayd2/newsdigest)

### Nimble Rubric Evaluator (local web app that scores written responses against your rubric, with a TypeSafe Jev cloud option)

`Source available` · `Free source build` · `BYOK`

A local web app for teachers and assessors: build a rubric as a grid of criteria and levels, paste or import learners' responses, and get a level per criterion from a System One decision model. It runs nimble in Ollama by default (nothing leaves the machine), can switch to TypeSafe Jev or other cloud models, and ships a batch evaluator and benchmark against public essay datasets.

**Jev's role:** Optional cloud backend: scores each response against each rubric criterion through the `/v1/systemone` API (`jev-latest`), instead of the local nimble model.

**Platform:** Local web app in the browser, served by `serve.py` (Python 3); Ollama 0.35+ for the default local model.

**Product:** [github.com/wheelie-bugsy/RLCD-Rubric-Evaluation-interface](https://github.com/wheelie-bugsy/RLCD-Rubric-Evaluation-interface)

**Pricing / access:** Free source build that runs locally; the default nimble model runs in Ollama at no API cost, and the optional TypeSafe Jev cloud backend uses your own key. No license file, so reuse terms are not granted. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Nimble Rubric Evaluator (local web app that scores written responses against your rubric, with a TypeSafe Jev cloud option) guide](nimble-rubric-evaluator.md) · [Source](https://github.com/wheelie-bugsy/RLCD-Rubric-Evaluation-interface)

### Notra

`Open source` · `Commercial` · `Paid`

Track how AI answers describe and position your brand. Jev judges brand sentiment and list position within a wider analytics application; other models handle scans, general judging, and drafting.

**Access:** the [hosted product](https://www.usenotra.com) requires an account and offers [paid plans](https://www.usenotra.com/pricing), checked 2026-09-19. Trial eligibility and checkout were not tested. Self-hosting requires database, authentication, and provider setup; the guide records database initialization caveats. This commercial listing is not an endorsement.

[Full Notra guide](notra.md) · [Source](https://github.com/usenotra/notra)

### OnBrief (check text against your own nested rules with Jev)

`Source available` · `Free source build` · `BYOK`

Next.js web app where you paste text, pick a rule set you wrote, and Jev judges each rule and sub-rule with a tick or cross; users bring their own TypeSafe key.

**Jev's role:** Jev judges whether the text meets each user-written rule and sub-rule.

**Platform:** Web (self-hosted Next.js + Supabase; source build)

**Product:** [github.com/samaksh-bajaj/on-brief](https://github.com/samaksh-bajaj/on-brief)

**Pricing / access:** Free source; no license file on the reviewed commit. Users supply their own TypeSafe key; Supabase and hosting costs are yours. Checked 2026-11-10. Source inspected; live app not run on the review host.

[Full OnBrief (check text against your own nested rules with Jev) guide](onbrief-rule-checker.md) · [Source](https://github.com/samaksh-bajaj/on-brief)

### One search bar, 210 agents by Gabriel Rojas (demo bank where Jev routes each search to one of 210 banking agents in a single call, with a measured eval)

`Open source` · `Free`

Next.js demo of a fictional bank, San Sebastian, with one search bar in front of 210 banking agents. As you type, Jev picks an agent and returns a probability for each option; below a 60% cutoff the page offers the top choices instead of guessing. Agent cards and their sample replies are examples, and all payments and account changes are fake. The README reports 97.3% routing accuracy on 300 test queries written without seeing the agent descriptions (1,500 live calls), a median of 204 ms, and a side-by-side against Claude Haiku 5.5 with all options as tools, including the bars it missed.

**Jev's role:** Chooses the agent for each query from 210 options and supplies the confidence used for the clarify-or-route cutoff.

**Platform:** Hosted web demo on Vercel; also runs locally with Node.js.

**Product:** [banking-intent-router.vercel.app/](https://banking-intent-router.vercel.app/)

**Pricing / access:** Free hosted demo with sample data; self-hosting live routing needs a Vercel AI Gateway credential with credit. Checked 2026-12-01. Source inspected; live app not run on the review host.

[Full One search bar, 210 agents by Gabriel Rojas (demo bank where Jev routes each search to one of 210 banking agents in a single call, with a measured eval) guide](banking-intent-router.md) · [Source](https://github.com/gabrielrojasnyc/banking-intent-router)

### open-annie

`Open source` · `Free source build` · `BYOK`

Voice-driven 3D character in the browser: GPT-Live-1 talks with you over WebRTC while TypeSafe Jev reads the live transcript and picks every face, gesture and dance (51 decisions at p50 118 ms and $0.0026 of Jev in the recorded session); lip-sync and rendering run in the browser behind a thin broker on fal serverless.

**Access:** clone the [Apache-2.0 source](https://github.com/rehan-remade/open-annie); serve the stage locally to view the preview or replay, or run the broker with your OpenAI and TypeSafe keys for live talk. Source inspected; not run on the review host.

[Full open-annie guide](open-annie.md) · [Source](https://github.com/rehan-remade/open-annie)

### Openmind (self-hosted commonplace book with Jev-assisted organisation)

`Open source` · `Free source build` · `BYOK`

Self-hosted place to save links, quotes, images and notes and find them again by a fragment; optional AI-assisted organisation uses Jev for capture tags, Lens re-ranking and daily Drift scoring.

**Jev's role:** Jev suggests capture tags, re-ranks Lens results and scores daily Drift items.

**Platform:** Web (self-hosted)

**Product:** [github.com/Rohithgilla12/open-mind](https://github.com/Rohithgilla12/open-mind)

**Pricing / access:** Free source build (AGPL-3.0); you host it and pay any TypeSafe usage. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full Openmind (self-hosted commonplace book with Jev-assisted organisation) guide](openmind-jev.md) · [Source](https://github.com/Rohithgilla12/open-mind)

### Orbs

`Open source` · `Free source build` · `BYOK`

Self-hosted multi-bot chat: rooms hold people and bots, `@mentions` wake a bot, and with no mention TypeSafe Jev scores which bot should answer; a daemon on your machine runs each bot turn through your own Pi agent.

**Access:** clone the [MIT source](https://github.com/nikuscs/orbs) and run locally with Bun or deploy to your Cloudflare account. No app fee; bring your own model access through Pi and an optional TypeSafe key (usage billed by each provider). Source inspected; not run on the review host.

[Full Orbs guide](orbs.md) · [Source](https://github.com/nikuscs/orbs)

### Orphaned Films

`Open source` · `Free`

Free movie browser and player for public-domain films on archive.org (orphanedfilms.com) where Jev decided offline which TMDB film each upload really is and which films lead each collection shelf.

**Access:** use the free site at [orphanedfilms.com](https://www.orphanedfilms.com) (no account), or clone the [MIT source](https://github.com/amponce/archive-movie-browser). Visitors trigger no Jev calls; rebuilding the index uses your own OpenRouter key. Source inspected; the site is behind a Cloudflare bot check and was not loaded by the review host.

[Full Orphaned Films guide](orphaned-films.md) · [Source](https://github.com/amponce/archive-movie-browser)

### outreach-desk by Owen Alderson (a self-hosted cold-email desk where Claude writes drafts, Jev checks each draft, rates lead fit and labels replies, and you approve every send)

`Open source` · `Free` · `BYOK`

A self-hosted outreach app installed with pipx: contacts, networking or sales campaigns with follow-up sequences, a review queue, sending through your own mailbox, IMAP reply sync, a pipeline board and analytics, plus an n8n node. Claude writes first emails and follow-ups only from facts you gave about each contact. Jev checks each draft for clichés, invented facts, unclear asks and tone, scores how well a lead fits the campaign, and labels replies (interested, meeting request, unsubscribe, bounce and so on). Nothing is sent until you approve that exact draft, any reply stops the sequence, and low-confidence decisions go to you.

**Jev's role:** Checks drafts with yes/no and score questions, rates lead fit and seniority, and labels each reply with a choice question; low-confidence answers are routed to you.

**Platform:** Self-hosted web app on your own machine or server (FastAPI + HTMX), installed from PyPI; Docker files included.

**Product:** [pypi.org/project/outreach-desk/](https://pypi.org/project/outreach-desk/)

**Pricing / access:** Free to self-host. You supply an Anthropic key (required) and optionally a TypeSafe key; without it, the same questions are answered by Claude Haiku through TypeSafe's system-one-adapter. PyPI 2.0.2, checked 2026-12-07. Source inspected; live app not run on the review host.

[Full outreach-desk by Owen Alderson (a self-hosted cold-email desk where Claude writes drafts, Jev checks each draft, rates lead fit and labels replies, and you approve every send) guide](outreach-desk.md) · [Source](https://github.com/owen-alderson/outreach-desk)

### Paper Radar

`Open source` · `Free source build` · `BYOK`

Daily arXiv paper radar: TypeSafe Jev judges every new paper against plain-English interests; publish GitHub Pages + RSS (optional chat/email digests). Offline `paper-radar demo` needs no key.

**Access:** fork the [MIT source](https://github.com/Eliot5566/paper-radar) and enable Actions/Pages with `TYPESAFE_API_KEY` or OpenRouter, or `pip install` the CLI. No app purchase fee; provider usage is separate. Source inspected; live arXiv/Jev and author cost claims not verified on the review host. Distinct from Jev Radar (research workspace).

[Full Paper Radar guide](paper-radar.md) · [Source](https://github.com/Eliot5566/paper-radar)

### PaperFocus

`Source unverified` · `Free source build` · `BYOK`

Local PDF reader that uses Jev to score passages against a question and highlights the strongest evidence on the original research paper.

**Jev's role:** Jev screens paragraphs for relevance to the question and then scores individual sentences, figures via captions, and other evidence; local code ranks and renders the highlights.

**Platform:** Browser interface served locally at 127.0.0.1:8765; Windows launcher included.

**Pricing / access:** Readable source with no license file; live analysis requires your own TypeSafe API key and may incur inference charges. Checked 2027-01-01. License: No license file.

[Full PaperFocus guide](paperfocus.md) · [Source](https://github.com/YiLight0/paperfocus)

### PaperRadar

`Open source` · `Free source build` · `BYOK`

Local web app to browse conference papers (ICML, ICLR, CVPR, NeurIPS and more), filter by research tags and export to Zotero; new tagging runs use TypeSafe Jev.

**Jev's role:** Jev applies your chosen research tags to scraped papers (with a cost estimate first); 25k saved tagging results ship with the app.

**Platform:** Web (local, `uv run research-tagger-web`)

**Product:** [github.com/eyad-al-shami/PaperRadar#readme](https://github.com/eyad-al-shami/PaperRadar#readme)

**Pricing / access:** Free MIT source; browsing bundled data needs no key; new tagging is billed to your TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full PaperRadar guide](paperradar.md) · [Source](https://github.com/eyad-al-shami/PaperRadar)

### PaperWing (open-web reader organised by topic, with Jev grading how heated a discussion is)

`Open source` · `Free`

Ad-free reader that pulls Hacker News, Lobsters, Bluesky, RSS, arXiv and engineering blogs into topics rather than sources, merges duplicate links and ranks across sources with a recipe that runs on your device. Jev powers an optional spice rating: a score question and four yes/no questions grade how heated a thread's discussion is.

**Jev's role:** Grades how heated a thread's discussion is.

**Platform:** Web; self-host from source.

**Product:** [tech-reader-nine.vercel.app](https://tech-reader-nine.vercel.app)

**Pricing / access:** Free hosted app with no accounts or ads (reader donations via Ko-fi); free source build under Apache-2.0. Checked 2026-11-02. Source inspected; live app not run on the review host.

[Full PaperWing (open-web reader organised by topic, with Jev grading how heated a discussion is) guide](paperwing.md) · [Source](https://github.com/jordan-simonovski/paperwing)

### Pastewise

`Source unverified` · `Free` · `BYOK`

One paste box that recognizes JSON, JWTs, cron, stack traces, colors, and more, then morphs into the matching tool. TypeSafe Jev classifies ambiguous pastes; deterministic helpers format and decode.

**Access:** try [pastewise.vercel.app](https://pastewise.vercel.app) (HTTP 200 on review; limits unchecked) or clone the [public source](https://github.com/Nuu-maan/pastewise) with Bun; optional `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. **No LICENSE** at reviewed commit—not open source. Source inspected; live demo/Jev not run. Distinct from JevPaste and Shapeshift.

[Try Pastewise](https://pastewise.vercel.app) · [Full Pastewise guide](pastewise.md) · [Source](https://github.com/Nuu-maan/pastewise)

### Patchwork Constellation (local web tool that maps which files and modules a set of pull requests or commits touches, with optional Jev regrouping of files into islands)

`Open source` · `Free source build` · `BYOK`

Local-first web tool for seeing which parts of a repository a collection of pull requests or commits touches: files are connected circles, and labeled islands reveal modules, folders and components. It has an interactive sample that needs no credentials, public GitHub analysis and optional read-only GitHub App sign-in. An optional AI step lets Jev decide, for each file, which existing island fits best (with an `uncertain` option that keeps the original group) while a generative model proposes island names.

**Jev's role:** Optional grouping step that assigns each changed file to the island that best contains it, or leaves it where it was when evidence is weak.

**Platform:** Self-hosted web app (loopback by default); hosted deployment needs your own configuration.

**Product:** [github.com/oudaykhaled/patchwork-constellation](https://github.com/oudaykhaled/patchwork-constellation)

**Pricing / access:** Free source build under Apache-2.0; you supply any TypeSafe, OpenAI and GitHub keys and hosting. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Patchwork Constellation (local web tool that maps which files and modules a set of pull requests or commits touches, with optional Jev regrouping of files into islands) guide](patchwork-constellation.md) · [Source](https://github.com/oudaykhaled/patchwork-constellation)

### patrol-jev

`Open source` · `Free source build` · `BYOK`

Upload patrol photos and get Korean patrol-log text (or HWPX). OpenAI reads the photo; TypeSafe Jev classifies the write-up into one of four branches; code owns bundling and formatting. Manual mode works without keys.

**Access:** Clone the [MIT source](https://github.com/patrol-jev/patrol-jev) and run `npm install && npm run dev`, or try the limited [patrol.ai.kr](https://patrol.ai.kr) demo. No app purchase fee; OpenAI and TypeSafe usage are separate (BYOK). Photos stay local in manual mode. Source inspected; live UI not run on the review host.

[Full patrol-jev guide](patrol-jev.md) · [Source](https://github.com/patrol-jev/patrol-jev)

### Penny (grocery receipt review for Grocy, with Jev suggesting storage and groups)

`Open source` · `Free source build`

Self-hosted receipt review for Grocy: upload a grocery receipt PDF, OpenAI extracts the lines, Jev suggests a storage location and product group for each product (low-confidence ones stay unassigned), and confirmed purchases are imported into Grocy stock.

**Jev's role:** Suggests storage locations and product groups; extraction uses OpenAI.

**Platform:** Self-hosted web app run from source.

**Product:** [github.com/YuryFilipovich/Penny](https://github.com/YuryFilipovich/Penny)

**Pricing / access:** Open source (Apache-2.0); free source build. Uses your own OpenAI and TypeSafe keys. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Penny (grocery receipt review for Grocy, with Jev suggesting storage and groups) guide](penny-grocy.md) · [Source](https://github.com/YuryFilipovich/Penny)

### Phoebe Ball by Skanda (tiny Hacksgiving game: an LLM asks weird questions, Jev rates your answer 0–10)

`Source available` · `Free source build`

Small Hacksgiving 2026 game server: a MiMo model asks one whimsical question at a time and Jev rates the player's answer from 0 to 10 "in Phoebe's taste" through the Sprites TypeSafe connector. One FastAPI file plus a static page; the repository has no README text.

**Jev's role:** Jev scores each answer; the LLM only writes the questions.

**Platform:** Web page served by a FastAPI app on a Fly.io Sprite.

**Product:** [github.com/saiskandadotin/phoebe_ball_hacksgiving](https://github.com/saiskandadotin/phoebe_ball_hacksgiving)

**Pricing / access:** Free source build on a Fly.io Sprite with Xiaomi MiMo and TypeSafe connectors. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Phoebe Ball by Skanda (tiny Hacksgiving game: an LLM asks weird questions, Jev rates your answer 0–10) guide](phoebe-ball.md) · [Source](https://github.com/saiskandadotin/phoebe_ball_hacksgiving)

### Phone menu (voice IVR where Jev picks the stored reply line)

`Source available` · `Free source build` · `BYOK`

Next.js builder for phone menus run as a Vapi assistant: Deepgram listens, Jev picks the stored line for the current menu, and the agent speaks it instead of inventing a reply.

**Jev's role:** Jev chooses which stored menu line or submenu matches what the caller said.

**Platform:** Web (self-hosted Next.js; Vapi phone calls)

**Product:** [github.com/nayeemrahman13/voice-ivr](https://github.com/nayeemrahman13/voice-ivr)

**Pricing / access:** Free source build; no license file on the reviewed commit. You pay TypeSafe, Deepgram and Vapi usage. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full Phone menu (voice IVR where Jev picks the stored reply line) guide](voice-ivr-jev.md) · [Source](https://github.com/nayeemrahman13/voice-ivr)

### Photo Ferret

`Open source` · `Free`

Self-hosted photo gallery where Jev's image questions rate every photo on dozens of scales (how much sky, water or snow, sky drama, wildness, close-up or vista, quality), so visitors filter a static Cloudflare site with sliders, chips, a colour picker and an experimental 3D map.

**Jev's role:** Jev looks at each photo and answers the tagging questions; the gallery filters on those stored answers.

**Platform:** Self-hosted: local Node.js tool; published gallery runs in any browser.

**Product:** [stevenjonesphotography.ca](https://stevenjonesphotography.ca)

**Pricing / access:** Free MIT source; you pay for your own Jev image calls and Cloudflare hosting (free plan fits about 10,000 photos, per the README). Checked 2026-10-20. Source inspected; live app not run on the review host.

[Full Photo Ferret guide](photo-ferret.md) · [Source](https://github.com/JonesSteven/photo-ferret)

### Pic Lyric by Veda Javalagi (upload a photo and get songs from your own Spotify playlists whose lyrics mention what is in it)

`Source available` · `Free source build` · `BYOK`

Small local web app: it syncs the songs in the Spotify playlists you created, fetches their lyrics from LRCLIB, then asks Jev, in one image request, whether each thing your lyrics mention appears in the photo. Code shortlists songs that mention a detected thing (probability above 0.7), and a second Jev pass per song checks whether the lyrics refer to something in the photo; the top 3 win.

**Jev's role:** Detects which lyric objects appear in the photo, then re-ranks shortlisted songs; code does the matching and thresholds.

**Platform:** Local FastAPI web app in the browser (runs on your machine at 127.0.0.1:8000); no hosted demo.

**Product:** [github.com/vjavalagi/piclyric](https://github.com/vjavalagi/piclyric)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Pic Lyric by Veda Javalagi (upload a photo and get songs from your own Spotify playlists whose lyrics mention what is in it) guide](piclyric.md) · [Source](https://github.com/vjavalagi/piclyric)

### Pipette by ferced (free daily edition of new research papers, labelled and ranked by Jev with the authors' own words first)

`Open source` · `Free`

Free daily science feed at pipette.day. Each morning it reads every new paper from arXiv, bioRxiv, medRxiv and 58 journals, quotes the abstract sentence that states the main result exactly as written, and publishes a short, field-balanced edition. Jev answers ten typed questions per paper (topic, kind of contribution, evidence, which sentence states the result or admits a limitation, appeal, size of the step, reading level, hype), and a public formula ranks them; papers that overclaim are left out. Edition papers also get English and Spanish summaries from an open model that Jev checks sentence by sentence against the abstract. A For you page ranks the day's papers against a sentence you write. No ads, tracking or accounts; labels are open CC0 JSON.

**Jev's role:** Jev labels and helps rank every paper with ten typed questions, checks each summary sentence against the abstract, and ranks papers for a reader's own interest sentence.

**Platform:** Web (pipette.day, English and Spanish); RSS feeds and a public JSON API

**Product:** [pipette.day](https://pipette.day)

**Pricing / access:** Free to read, with no account, ads or tracking. Self-hosting the MIT code means paying for your own AWS, Vercel and model usage (the README estimates about US$0.17 of model usage per weekday). Checked 2026-11-17. Source inspected; live app not run on the review host.

[Full Pipette by ferced (free daily edition of new research papers, labelled and ranked by Jev with the authors' own words first) guide](pipette.md) · [Source](https://github.com/ferced/pipette)

### Planet.buzz (Reddit-style discovery feed from many web sources, with Jev classifying topics, motivations and content warnings)

`Closed source` · `Pricing unverified`

Early-stage web feed that brings posts, stories, videos and conversations from several web sources into an old-Reddit-style interface with topics, comments and votes. Per the maker, Jev classifies public post metadata into topics, reader motivations (learning, staying informed, entertainment, feel-good) and content warnings; application code validates and caches those answers and ranks posts from your topic preferences, content limits and feedback. Jev does not write posts or set the feed order directly.

**Jev's role:** maker claim: classifies public post metadata into topics, motivations and content warnings; ranking stays in application code.

**Platform:** web browser.

**Product:** [planet.buzz](https://planet.buzz/)

**Pricing / access:** guest feed open without an account; account limits and pricing not verified. Closed source; implementation not inspected; self-submitted by the maker (issue #2272).

[Try Planet.buzz](https://planet.buzz/) · [Full Planet.buzz guide](planet-buzz.md) · [Source](https://planet.buzz/)

### Plasis

`Open source` · `Free source build` · `BYOK`

One text box that turns what you type into the right UI card (event, reminder, issue, checklist, bill split and more): one TypeSafe Jev call answers 15 typed intent questions in parallel while a deterministic parser reads dates and amounts; a free offline keyword classifier is the default, with measured agreement against Jev.

**Access:** clone the [MIT source](https://github.com/shreyaspangal/plasis) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Plasis guide](plasis.md) · [Source](https://github.com/shreyaspangal/plasis)

### PlexTags

`Open source` · `Free source build`

Local web app for editing genres and collections in a Plex library, with optional Jev classification that proposes genres for review.

**Jev's role:** Optional. Classify genres asks jev-latest one yes/no question per genre for each title; code keeps up to three genres and queues them for review.

**Platform:** Web browser on macOS or Linux, run from source alongside a Plex Media Server.

**Pricing / access:** Free to build from source. Manual editing needs no AI key. Optional classification uses your own TypeSafe key, and Jev is a paid classifier; see [TypeSafe](https://typesafe.ai/pricing). Checked 2026-12-30. License: MIT.

[Full PlexTags guide](plextags.md) · [Source](https://github.com/jaimerodas/plextags)

### Plus One by Maheswar Sahoo (Hacksgiving scheduling agent you Cc on emails; Jev reads the reply, code books the slot)

`Source available` · `Free source build` · `BYOK`

Fly.io Hacksgiving 2026 project: Cc Plus One on a "when are you free?" email and it replies in the thread with three times, then books the one the other person picks as a Google Calendar invite with a Meet link. The part that reads strangers' emails runs on its own Sprite that can call only a free/busy tool through Fly's gateway, and is reset to a clean checkpoint after every email. Jev answers narrow intent and slot questions with probabilities; code thresholds decide what may be booked, and anything outside your rules goes to your phone.

**Jev's role:** Jev labels each email's intent and picked slot; code rules decide what is booked; an Ollama model is the fallback without a Jev connector.

**Platform:** Web board + email agent on Fly.io Sprites.

**Product:** [plusone-desk-b63c6.sprites.app](https://plusone-desk-b63c6.sprites.app)

**Pricing / access:** Free public live board; self-hosting is a free source build on your own Fly.io Sprites with Composio, Google Calendar and (optionally) a TypeSafe connector. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Plus One by Maheswar Sahoo (Hacksgiving scheduling agent you Cc on emails; Jev reads the reply, code books the slot) guide](plus-one-scheduling-agent.md) · [Source](https://github.com/Maheswar-Sah00/plus-one)

### Ponlai

`Source available` · `Free source build` · `BYOK`

Physically based browser render pipeline and game world on three.js and WebGPU, whose NPC minds use TypeSafe Jev as the decision model: Jev answers choice and yes/no questions about what an NPC perceives.

**Jev's role:** game/npc/brain/Jev.ts is a small client that sends an NPC's decision request to `https://api.typesafe.ai/v1/systemone` with model jev-1.16.0 pinned, and Brain.ts uses the returned choices and noul probabilities to drive the NPC.

**Platform:** Browser with WebGPU; Node.js for development; NPC brains run where the keys are, in Node, never in the page.

**Pricing / access:** Free source build. The technology is MIT; the game content in game/, including the NPC minds, is under PolyForm Noncommercial 1.0.0. Needs a TypeSafe key for live NPC decisions. Checked 2026-12-27. License: MIT + PolyForm Noncommercial 1.0.0.

[Full Ponlai guide](ponlai.md) · [Source](https://github.com/HuberyLL/ponlai)

### Portuñol Sin Vergüenza (Tucumán Spanish ⇄ Brazilian Portuguese chat translator whose web app has Jev check each candidate translation and slang sense)

`Source available` · `Free source build` · `BYOK`

Translator for real WhatsApp-style chat between Argentine (Tucumán) Spanish with voseo and Brazilian Portuguese, with slang, no accents and *jajaja*/*kkkk*. The self-hosted web app (also a PWA) runs a cascade: your own corrections, ready phrases, real subtitle phrases and DeepL's free tier first; Jev checks whether each candidate keeps meaning and tone and picks the sense of each ambiguous slang word in context; a paid GLM model is called only when nothing passes. The Android app works offline without Jev. README is in Portuguese.

**Jev's role:** Jev checks each candidate translation for meaning and tone and picks the sense of ambiguous slang, so the paid translator runs only when nothing passes.

**Platform:** Self-hosted web app / PWA (Jev path) and an Android APK built by the repo's GitHub Actions (offline, no Jev)

**Product:** [github.com/straviosbr/portunol-sin-verguenza](https://github.com/straviosbr/portunol-sin-verguenza)

**Pricing / access:** Public source with no license file (all rights reserved by default); no purchase fee; DeepL API Free plus TypeSafe and optional OpenRouter usage on your keys, and your own server. Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full Portuñol Sin Vergüenza (Tucumán Spanish ⇄ Brazilian Portuguese chat translator whose web app has Jev check each candidate translation and slang sense) guide](portunol-sin-verguenza.md) · [Source](https://github.com/straviosbr/portunol-sin-verguenza)

### Pre-arrival house rules quiz

`Source unverified` · `Free source build` · `BYOK`

Proof-of-concept web app that quizzes lodging guests on house rules before arrival, using Jev to check generated questions against the rules.

**Jev's role:** Jev (typesafe-ai/jev-1.16.0, via Vercel AI Gateway) checks the questions and answers that Claude writes against the house-rules text.

**Platform:** Web browser; hosted guest demo or local Node.js build from source. Proof of concept with made-up guests.

**Pricing / access:** No app purchase fee is documented for building from source; no license file, so reuse terms are unverified. The [hosted demo](https://pre-arrival-quiz.vercel.app) lets visitors try the guest flow; staff access to the hosted demo is restricted, and the author says the demo's AI access lasts until 28 January 2027. Hosted pricing is not otherwise stated. Local live generation needs Claude and AI Gateway credentials, which may incur charges. Checked 2026-12-30. License: No license file.

[Full Pre-arrival house rules quiz guide](pre-arrival-quiz.md) · [Source](https://github.com/Kayhusk/pre-arrival-quiz)

### Preguntale a Jev

`Source unverified` · `Free` · `BYOK`

No-login Spanish yes/no chat: TypeSafe Jev Choice probabilities (Sí / No / No aplica) via Vercel AI Gateway or direct TypeSafe key. Hosted demo on Vercel.

**Access:** try [jev-chat-ten.vercel.app](https://jev-chat-ten.vercel.app) or run the [source](https://github.com/dariozfold6-wez2/JEV-CHAT) on Vercel/local. Gateway auth on Vercel; optional `TYPESAFE_API_KEY`. **No LICENSE at tip**—not Open source. Source inspected; live chat not exercised as a measured eval.

[Full Preguntale a Jev guide](preguntale-a-jev.md) · [Source](https://github.com/dariozfold6-wez2/JEV-CHAT) · [Try app](https://jev-chat-ten.vercel.app)

### Press O'Clock (agentic RAG assistant for journalists that screens incoming press-release emails with Jev)

`Open source` · `Free source build` · `BYOK`

Full-stack assistant that collects press releases sent by email and lets journalists query them in natural language with source links back to each email; before a mail is stored or indexed, Jev screens it as a triage step, while answers, extraction and embeddings use OpenAI and pgvector.

**Jev's role:** Jev screens each incoming press-release email before it is stored and indexed.

**Platform:** Self-hosted web app (Docker Compose); no hosted instance verified

**Product:** [github.com/alvillalta/press-oclock](https://github.com/alvillalta/press-oclock)

**Pricing / access:** Free source build (MIT, based on the Full Stack FastAPI Template); OpenAI and TypeSafe usage on your keys plus hosting. Checked 2026-11-14. Source inspected; live app not run on the review host.

[Full Press O'Clock (agentic RAG assistant for journalists that screens incoming press-release emails with Jev) guide](press-oclock.md) · [Source](https://github.com/alvillalta/press-oclock)

### Probate by Harsh Bhanushali (Hacksgiving email agents that die every night; a court with a Jev judge decides what the next generation inherits)

`Open source` · `Free source build` · `BYOK`

Hacksgiving 2026 project: a family of email agents on Fly.io Sprites where each generation works an AgentMail inbox, writes a will and is deleted with its Sprite; a two-layer court then tries every memory in the will (plain code checks, then a typed yes/no judge) and convicted tricks become "instincts" the next generation is born with. Jev is the designed layer-2 judge, but the author states the published runs used a labelled Claude Haiku fallback because Jev credits were not available, so nothing in the results measures Jev.

**Jev's role:** Jev is the layer-2 judge when connected (fail-closed); the published runs used a labelled LLM fallback instead.

**Platform:** Web courthouse and docs site; agents run on Fly.io Sprites.

**Product:** [probate-courthouse-bonez.sprites.app](https://probate-courthouse-bonez.sprites.app)

**Pricing / access:** Free read-only public demo; self-hosting is free source (MIT) on your own Fly.io Sprites with AgentMail and TypeSafe connectors. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Probate by Harsh Bhanushali (Hacksgiving email agents that die every night; a court with a Jev judge decides what the next generation inherits) guide](probate-email-agents.md) · [Source](https://github.com/harshbhx/probate)

### Project-FlyGate by Team FlyGate (drug-safety agent from binding prediction to adverse-event surveillance, with Jev judging the literature)

`Open source` · `Free source build` · `BYOK`

Hackathon project (NVIDIA Korea Agentic AI Hackathon 2026) that follows a molecule from pre-market binding prediction to post-market adverse-event surveillance on an FAERS warehouse, built on NVIDIA NIM, Agent Skills and NemoClaw/OpenShell sandboxes. NVIDIA Nemotron writes the text; Jev handles the probability-only judgments, for example reading the top PubMed abstracts for a drug–reaction pair and judging each article's study design and whether it supports the association. Reviewed by a practising pharmacist; interface and docs are in Korean.

**Jev's role:** Judges each retrieved PubMed article for a drug–reaction pair (study design, support for the association) as typed answers.

**Platform:** Web dashboard (live demo on Vercel) plus a self-hosted API and agent CLI.

**Product:** [project-flygate.vercel.app](https://project-flygate.vercel.app)

**Pricing / access:** Live demo free to view; Free source build (Apache-2.0); BYOK TypeSafe and NVIDIA costs. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Project-FlyGate by Team FlyGate (drug-safety agent from binding prediction to adverse-event surveillance, with Jev judging the literature) guide](project-flygate.md) · [Source](https://github.com/dr-jun/Project-FlyGate)

### QuantDinger

`Open source` · `Free source build` · `BYOK`

Self-host an AI trading research and execution stack. Optional TypeSafe Jev pre-trade Choice checks gate live *entry* orders with an auditable timeline; exits bypass AI. Hosted product also available.

**Access:** clone the [Apache-2.0 source](https://github.com/OpenByteInc/QuantDinger) and run via Docker Compose; configure `JEV_API_KEY` for the decision filter. No app purchase fee for self-host; hosted SaaS at [ai.quantdinger.com](https://ai.quantdinger.com) may bill separately (not verified here). Exchange and TypeSafe usage are separate. Live trading and live Jev calls were not run on the review host.

[Live app](https://ai.quantdinger.com) · [Website](https://www.quantdinger.com) · [Full QuantDinger guide](quantdinger.md) · [Source](https://github.com/OpenByteInc/QuantDinger)

### Railroad Route

`Open source` · `Free source build` · `BYOK`

Mine-cart track puzzle: lay and turn track pieces, then write the cart a one-sentence note; TypeSafe Jev-operated switches read the sentence and decide which way to send it, and each level forbids the obvious words, so you must describe the goal indirectly (English or Portuguese).

**Access:** clone the [MIT source](https://github.com/vinicius-francozo/railroad-route) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Railroad Route guide](railroad-route.md) · [Source](https://github.com/vinicius-francozo/railroad-route)

### Rajzolj Mircinek (drawing game judged by TypeSafe Jev on Cloudflare Workers AI)

`Open source` · `Free` · `BYOK`

Browser/PWA drawing game where Mirci the cat keeps guessing what you draw; judgments come from TypeSafe's Jev model on Cloudflare Workers AI (`typesafe/jev`).

**Jev's role:** Judges live drawings with typed questions to Workers AI `typesafe/jev` (TypeSafe Jev on Cloudflare).

**Platform:** Browser / installable PWA (Cloudflare Workers).

**Product:** [deszepmacskavagymirci.kornel-dc5.workers.dev](https://deszepmacskavagymirci.kornel-dc5.workers.dev)

**Pricing / access:** Hosted demo is free to play; self-host needs Cloudflare Workers AI. Checked 2026-11-07. Source inspected; live app not run on the review host.

[Full Rajzolj Mircinek (drawing game judged by TypeSafe Jev on Cloudflare Workers AI) guide](rajzolj-mircinek.md) · [Source](https://github.com/Slityak/rajzolj-mircinek)

### Recruiter Search by royharden (retrieve-then-rerank candidate search; Jev judges each shortlisted candidate, you set the weights)

`Source available` · `Free source build` · `BYOK`

Full-stack demo of candidate search over 40 fictional profiles: a retriever (BM25, pgvector or hybrid) builds a shortlist, then Jev reranks it with explainable sub-scores for skills, seniority, location and domain (one yes/no question per skill). Code combines the sub-scores with weights you move as sliders, re-sorting with no new API calls; an LLM only parses the query and writes short explanations.

**Jev's role:** Jev judges each candidate against the role; code combines the sub-scores.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/recruiter-jev-reranker](https://github.com/royharden/recruiter-jev-reranker)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Recruiter Search by royharden (retrieve-then-rerank candidate search; Jev judges each shortlisted candidate, you set the weights) guide](recruiter-jev-reranker.md) · [Source](https://github.com/royharden/recruiter-jev-reranker)

### RefGarden

`Open source` · `Free source build` · `BYOK`

Explore a local 3D gallery of image and short-video references from a prompt. Jev chooses search phrases and highlights catalog items from titles/descriptions; Met, NASA, Cosmos, and Internet Archive supply media.

**Access:** clone and run the [MIT source](https://github.com/AlbionaHoti/refgarden#run-locally) (Node.js 22+) with a TypeSafe key for local Explore. No app purchase fee; provider usage can incur charges. Hosted preview is keyword-only (no Jev). Offline bun tests: 74 passed on the review host; live Explore not run.

[Full RefGarden guide](refgarden.md) · [Source](https://github.com/AlbionaHoti/refgarden)

### Refix

`Closed source` · `Paid` · `Commercial`

Hosted growth teammate that investigates product, search, content, and ad signals against a goal, then proposes and runs growth work with a person approving each change.

**Access:** sign up and work a goal at [refix.ai](https://www.refix.ai); review [pricing](https://www.refix.ai/pricing/) (Free launch-week plan, Pro $150/month, Enterprise). An account is required, there is no bring-your-own-key path, and paid plans apply. Closed source — implementation not inspected. Checked 2026-09-23.

[Full Refix guide](refix.md) · [Source](https://www.refix.ai) · [Product homepage](https://www.refix.ai)

### Relay by Kevin Liu (a Slack-like playground for computer-use agents where Jev can pick each action from a menu of the page's real controls)

`Open source` · `Free` · `BYOK`

A mock Slack-like workspace for testing computer-use agents on real interactions in isolated workspaces, with live browser replay, graders and an audit trail of every request. Generative models act on pixels, accessibility text, page JSON or an actor API; the Jev mode instead builds a menu from the visible, enabled controls (clicks, fills from literal task quotes, keys, scroll, wait, finish) and lets Jev choose one. Results, full costs and replays from the maintainer's 306 model trials are published on the site.

**Jev's role:** Optional action policy: with your TypeSafe key, each step sends the task, the page's visible text and a deterministic menu of enabled controls to Jev as one Choice question; Relay executes only the offered action it picks and shows the returned probabilities.

**Platform:** Hosted web app (relay.kevinliu.studio) or local Node 24 + Playwright build; Docker Compose included.

**Product:** [relay.kevinliu.studio](https://relay.kevinliu.studio)

**Pricing / access:** Hosted demo is free with no account: free runs use operator-paid cheap generative routes ($0.05 per run, three attempts per network per UTC day, $5/day shared cap). Jev runs require your own TypeSafe key and are billed to your account. Checked 2026-12-10. Source inspected; live app not run on the review host.

[Full Relay by Kevin Liu (a Slack-like playground for computer-use agents where Jev can pick each action from a menu of the page's real controls) guide](relay-computer-use-playground.md) · [Source](https://github.com/Kevin-Liu-01/Relay)

### Relay Support

`Source unverified` · `Free source build` · `BYOK`

Multilingual customer-support agent and React playground pairing TypeSafe Jev triage with LangGraph, RAG retrieval, Gemini reply drafting, and human escalation.

**Jev's role:** TypeSafe Jev (`Choice`/`Score`/`Noul`) triages multilingual support messages and escalation criteria; Gemini generates draft replies over RAG-retrieved history.

**Platform:** Self-hosted web app (FastAPI backend + React frontend)

**Product:** [github.com/its-bismay/relay-support](https://github.com/its-bismay/relay-support)

**Pricing / access:** No license file in repository (do not treat as OSI open source); self-hosted source build requires your own TypeSafe and Gemini API keys. Checked 2026-12-19. Source inspected; live app not run on the review host.

[Full Relay Support guide](relay-support.md) · [Source](https://github.com/its-bismay/relay-support)

### Releval (self-hosted search relevance evaluation with AI judges that grade results with Jev)

`Closed source` · `Freemium` · `Commercial` · `BYOK`

Self-hosted tool for search engineers to evaluate and track search relevance (NDCG, MRR) against Elasticsearch, OpenSearch, Vespa or any search API. Since 1.2.0 its AI judges can grade each result with Jev, recording a probability for every grade so you can see where the judge hesitated and which judgments to sample; 1.3.0 adds OpenAI's Decisions API under a common decision-model type.

**Jev's role:** A decision judge sends Jev the query, the result's title and mapped fields, and one description per grade on the evaluation's scale; Jev returns a probability per grade and Releval records the grade from them.

**Platform:** Self-hosted server with a web UI (downloadable from releval.co).

**Product:** [releval.co](https://releval.co)

**Pricing / access:** [Pricing](https://releval.co/pricing): free Individual tier (1 user, 1 search endpoint, 1 App Client, unlimited evaluations); Team and Enterprise tiers are paid via a license file (prices not listed publicly). Self-hosted. Jev and other AI judges use your own provider keys, billed separately. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full Releval (self-hosted search relevance evaluation with AI judges that grade results with Jev) guide](releval.md) · [Source](https://releval.co)

### Resurface

`Open source` · `Free source build` · `BYOK`

Resume screening: LLM writes questions; TypeSafe Jev System One classifies answers.

**Access:** Clone the [MIT source](https://github.com/dolevhayut/resurface) and follow upstream setup. No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live install/inference not tested on the review host.

[Full Resurface guide](resurface.md) · [Source](https://github.com/dolevhayut/resurface)

### Retro RPG Character Creator by royharden (describe a hero; Jev picks class, alignment and stats from fixed lists, the LLM writes the lore)

`Source available` · `Free source build` · `BYOK`

8-bit style app: describe a hero in free text or pick a vibe card and get a full character sheet (class, alignment, six stats, HP, a procedurally drawn pixel sprite, lore and name ideas). Jev picks class, alignment and stat levels from fixed lists in one batched request; code turns the probabilities into the sheet (expected values, point-buy normalisation, optional dice flavour); an LLM only writes the backstory, names and portrait description.

**Jev's role:** Jev makes every choice on the sheet; code does the math; the LLM writes flavour text.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/retro-rpg-character-creator](https://github.com/royharden/retro-rpg-character-creator)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Retro RPG Character Creator by royharden (describe a hero; Jev picks class, alignment and stats from fixed lists, the LLM writes the lore) guide](retro-rpg-character-creator.md) · [Source](https://github.com/royharden/retro-rpg-character-creator)

### RFQ Desk by 1Beyond1 (self-hosted B2B quoting workbench where Jev triages the inquiry inbox before human-approved quotes)

`Open source` · `Free source build` · `BYOK`

Self-hosted workbench that turns incoming request-for-quotation emails (body text, spreadsheets and text PDFs) into traceable quotes. Jev sorts each inbox message into new RFQ, revision, other or suspicious; an agent extracts line items with source citations and checks stock and history, while acceptance, pricing, approval and export stay with a human.

**Jev's role:** Jev (`jev-latest`) answers a four-way Choice for each inbox email; low confidence (below 0.8), a narrow top-two margin or a suspicious label forces human review. Without Jev it falls back to a reranker, then to local rules.

**Platform:** Self-hosted Python web app (local SQLite by default, optional MatrixOne). Chinese and English READMEs.

**Product:** [github.com/1Beyond1/rfq-desk](https://github.com/1Beyond1/rfq-desk)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full RFQ Desk by 1Beyond1 (self-hosted B2B quoting workbench where Jev triages the inquiry inbox before human-approved quotes) guide](rfq-desk.md) · [Source](https://github.com/1Beyond1/rfq-desk)

### River Oaks

`Source available` · `Free source build` · `BYOK`

Interactive NPCs of River Oaks, Houston, with TypeSafe Jev powering NPC decisions.

**Jev's role:** Jev powers NPC decision-making in the district simulation.

**Platform:** Web

**Product:** [github.com/bunsdev/river-oaks](https://github.com/bunsdev/river-oaks)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full River Oaks guide](river-oaks.md) · [Source](https://github.com/bunsdev/river-oaks)

### Rondyr by Basaltbytes (self-hosted form backend on Cloudflare that screens messages for spam and sales pitches with Jev)

`Open source` · `Free source build`

Point your website's form at Rondyr and every message is saved in your own Cloudflare account, checked by rate limits, honeypot, Turnstile and repeat detection, then classified for spam, unsolicited sales outreach and business relevance. Accepted messages go to email, signed webhooks, Discord, Slack or Airtable; the rest wait in a To review folder for your team.

**Jev's role:** Jev (by default) answers Noul and Choice questions about each message for spam, solicitation and, when you give business context, relevance; thresholds in code route it to Accepted or To review. OpenAI Decisions is an alternative, with optional second-model escalation for uncertain messages.

**Platform:** Web app on Cloudflare Workers (one-click Deploy to Cloudflare); pre-alpha.

**Product:** [rondyr.com](https://rondyr.com)

**Pricing / access:** Free AGPL-3.0 source; you deploy it to your own Cloudflare account, which needs Workers Paid ($5/month per account, per the project's costs guide) plus any Workers AI, email and usage charges. No hosted Rondyr service was found. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full Rondyr by Basaltbytes (self-hosted form backend on Cloudflare that screens messages for spam and sales pitches with Jev) guide](rondyr.md) · [Source](https://github.com/basaltbytes/rondyr)

### Rubberstamp by Sargun Vohra (a GitHub App that labels new issues and pull requests from your label descriptions, with Jev judging which labels fit)

`Open source` · `Free`

A hosted GitHub App that labels new issues and pull requests using the label descriptions your repository already has. You group labels in `.config/rubberstamp.yml` with minimum and maximum counts; Rubberstamp asks Jev whether each label fits, or asks one choice question for single-label groups, and applies those above the threshold. Rules can apply or skip labels first based on item type, changed files or an extra yes/no question to Jev. It can also judge which CI units a pull request's changes need. A dashboard shows what it labeled and previews how a config would label your recent items.

**Jev's role:** Answers one yes/no question per label (or one choice per single-label group) on whether it fits the issue or pull request, plus optional rule questions and CI-unit questions.

**Platform:** Hosted GitHub App with a web dashboard (Cloudflare Workers); the source can be self-hosted.

**Product:** [rubberstamp.sargunv.dev](https://rubberstamp.sargunv.dev)

**Pricing / access:** Free for public repositories; private repositories by invitation, per the README. Dashboard and app page load (HTTP 200, checked 2026-12-07). Source inspected; live app not run on the review host.

[Full Rubberstamp by Sargun Vohra (a GitHub App that labels new issues and pull requests from your label descriptions, with Jev judging which labels fit) guide](rubberstamp.md) · [Source](https://github.com/sargunv/rubberstamp)

### Rusuban by Blockchain Oracle (personal agent on its own Fly.io Sprite; Jev sorts what needs you and checks every action against your own words)

`Open source` · `Free` · `BYOK`

Hacksgiving 2026 personal agent (留守番, "house-sitter") that reads Gmail, Calendar, Drive, Slack and Box through Sprites connectors, so no provider key sits on its machine. Jev decides whether each item needs you, how urgent it is, whether money is owed and whether a watched page matches; models only draft. Every outward action (reply, claim, phone call, pull request) becomes an approval card, and Jev also judges whether your own words asked for the action before a rule may skip a card. Web, iPhone, Android and Mac clients.

**Jev's role:** Jev makes every judgement call in triage, watchers and the trust check behind approval rules; LLMs draft and code enforces the approval flow.

**Platform:** Web app plus iPhone, Android and Mac clients; the agent runs on a Fly.io Sprite.

**Product:** [rusuban.xyz](https://rusuban.xyz)

**Pricing / access:** Rusuban Cloud gives a free 24-hour agent with no sign-up (per rusuban.xyz); self-hosting is free source (MIT) on your own Fly.io Sprite with your connector accounts (TypeSafe, Google, Slack, Box, Pinecone, model providers, optional Twilio). Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Rusuban by Blockchain Oracle (personal agent on its own Fly.io Sprite; Jev sorts what needs you and checks every action against your own words) guide](rusuban.md) · [Source](https://github.com/Blockchain-Oracle/rusuban)

### Saanjh Clothing support demo by Swastik Methi (store support bot where Jev checks every drafted reply before it is sent)

`Source available` · `Free source build` · `BYOK`

A support bot for a fictional fashion store: customers can track an order, check a refund, cancel, return or report an undelivered package. Rules draft routine replies from order records, Jev scores every draft before it is sent, a fallback LLM gets one attempt when there is no draft or Jev rejects it, and anything that cannot be verified becomes a ticket. Cancellations and returns run only after the customer confirms.

**Jev's role:** The send gate: Jev scores each draft for whether it is supported, complete and needs a human; cutoffs, the pinned model and question wording live in `data/gate.json`. A Jev timeout or malformed answer opens a ticket instead of sending.

**Platform:** Web app (FastAPI) run locally on port 7860; Docker/Hugging Face Space-style config included.

**Product:** [github.com/SwastikMethi/JEV-LLM](https://github.com/SwastikMethi/JEV-LLM)

**Pricing / access:** Free source build that you run locally with your own TypeSafe key and a local Ollama model. No license file, so reuse terms are not granted. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full Saanjh Clothing support demo by Swastik Methi (store support bot where Jev checks every drafted reply before it is sent) guide](saanjh-support-demo.md) · [Source](https://github.com/SwastikMethi/JEV-LLM)

### SafeSweep by jevplay.games (two-board minesweeper race against Jev from the same opening square, where every reveal is a bet that the square is safe)

`Open source` · `Free` · `BYOK`

Server-authoritative minesweeper race: you and Jev open the same coordinate on independently generated boards, and the first to reveal every safe cell wins. Jev only chooses among candidate cells the solver supplies from the public view, never hidden state, and its answer is validated against them. Beginner, intermediate and expert boards; difficulty changes deduction budgets rather than adding random mistakes. Every match produces a deterministic, hash-linked replay and verified leaderboard entries. Without a key the opponent is a labelled local heuristic.

**Jev's role:** Picks the next cell to reveal from the solver's candidates; code owns the boards, rules and scoring.

**Platform:** Hosted web game (pre-rename address minesweeper.jevplay.games; safesweep.jevplay.games not live yet when checked); also self-hosted on Node or Cloudflare Workers + D1.

**Product:** [minesweeper.jevplay.games](https://minesweeper.jevplay.games)

**Pricing / access:** Free hosted game at the pre-rename address minesweeper.jevplay.games (resolved on 2026-12-02); self-hosting live Jev needs your own TypeSafe key. Source inspected; live app not run on the review host.

[Full SafeSweep by jevplay.games (two-board minesweeper race against Jev from the same opening square, where every reveal is a bet that the square is safe) guide](safesweep.md) · [Source](https://github.com/jevplay-games/jev-minesweeper)

### Samantha AI by Ricky Macharm (voice-first language-learning companion; Jev triages uploaded material before Gemini builds lessons)

`Source available` · `Free source build` · `BYOK`

Her-inspired language tutor built on the Gemini Live API with a Three.js interface. Upload a textbook PDF, YouTube video, transcript or article; Jev (optional) triages the source type, drops sponsor segments and noise, ranks segments for your CEFR level and weak spots, and fast-paths clean passages, after which Gemini Flash builds concepts and oral drills. Teaching, shadowing, grammar drills and Anki-style flashcards run in one split workspace.

**Jev's role:** Optional System-1 layer: Jev scores and selects material segments in about 190 ms before the Gemini System-2 step; without a key the app skips it.

**Platform:** Local web app (FastAPI + SQLite backend, React 19 frontend).

**Product:** [www.sisengai.com/samantha_ai/](https://www.sisengai.com/samantha_ai/)

**Pricing / access:** Free source build (local FastAPI + React); you supply a Gemini key, and optionally a TypeSafe or OpenRouter key for Jev. The homepage is an interactive UI guide, not a hosted app. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Samantha AI by Ricky Macharm (voice-first language-learning companion; Jev triages uploaded material before Gemini builds lessons) guide](samantha-ai.md) · [Source](https://github.com/theAfricanQuant/samantha_ai)

### Say What?

`Source available` · `Free source build` · `BYOK`

Voice game for English learners where your sentence comes true exactly as you said it; Jev picks from fixed answer lists about the sentence, and code turns the answers into a picture and a line.

**Jev's role:** Jev answers a few multiple-choice questions about the learner's sentence. Before a sentence is called wrong, it is asked again with the choices reversed, and code picks a pre-written picture, banner and line.

**Platform:** Local web app (browser) run from source; speech recognition uses a local faster-whisper server, or type instead.

**Pricing / access:** Free source build, but there is no LICENSE file, so reuse terms are unverified. Needs your own TypeSafe key for grading. Checked 2026-12-26. License: No license file.

[Full Say What? guide](say-what.md) · [Source](https://github.com/VaarunSinha/say-what)

### say-hi

`Open source` · `Free source build` · `BYOK`

Educational demo where TypeSafe Jev (jev-1.13.0) types every reply one key at a time by choosing among keyboard options, with cost/keystroke caps and a live request inspector.

**Access:** Clone the [AGPL-3.0 source](https://github.com/huemorgan2/say-hi), `npm install`, set `TYPESAFE_API_KEY`, `npm start` ([localhost:4317](http://localhost:4317)). No app purchase fee; TypeSafe usage billed separately. Source inspected; live chat not run on the review host.

[Full say-hi guide](say-hi.md) · [Source](https://github.com/huemorgan2/say-hi)

### ScamCheck

`Open source` · `Free source build` · `BYOK`

Paste a suspicious message and get a scam verdict and risk score: one TypeSafe Jev call answers about eleven typed questions, and code can only raise the risk.

**Access:** clone the [MIT source](https://github.com/AkashNaickar/scamcheck) and run locally with Node.js 20+. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full ScamCheck guide](scamcheck.md) · [Source](https://github.com/AkashNaickar/scamcheck)

### Scapegoat by Dflame (Hacksgiving email agent that answers the emails you avoid, each on its own sealed Sprite; Jev reads the replies)

`Source available` · `Free`

Hacksgiving 2026 email agent: forward an email you dread and Scapegoat drafts and sends the reply from a Fly.io Sprite created for that one email, whose network is locked to a single gate; nothing goes out until you reply AMEN. Jev reads what kind of email it is and each reply from the other side, deciding whether to push back, ask or absolve, with open models as a labelled fallback. The README documents a full live run including a refused hijack attempt and disk rollback.

**Jev's role:** Jev classifies the email and reads each reply to choose the next step; your AMEN approves sending.

**Platform:** Web app and email (AgentMail) on Fly.io Sprites.

**Product:** [sin-confessor-b6wbw.sprites.app](https://sin-confessor-b6wbw.sprites.app)

**Pricing / access:** Free to try by forwarding an email (per the README); self-hosting needs your own Fly.io Sprites and connectors. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Scapegoat by Dflame (Hacksgiving email agent that answers the emails you avoid, each on its own sealed Sprite; Jev reads the replies) guide](scapegoat-email-agent.md) · [Source](https://github.com/iamdflame/scapegoat)

### Scrapbook/01 by Franco Roura and Alexis Augoustis (share reels and links to yourself; Jev files them into your categories)

`Open source` · `Free source build` · `BYOK`

Save reels, TikToks, videos and links from any app's share sheet with one line about what they are; Scrapbook/01 sorts each save into a category, links related saves into a graph and exposes your library to your own AI through an MCP server.

**Jev's role:** Choice question that matches each new save to one of your existing categories; without a TypeSafe key, saves are not matched to existing categories.

**Platform:** Expo / React Native app with share extension, web app, Go API on AWS Lambda (hosted waitlist or self-host).

**Product:** [d2gh6vwoycfx90.cloudfront.net](https://d2gh6vwoycfx90.cloudfront.net)

**Pricing / access:** Self-hosting is free source (MIT or Apache-2.0) on your own AWS account with your own TypeSafe, embeddings and Claude keys. The hosted app is waitlist-only and uses prepaid credits (new accounts start with some free); credit-pack payments are not connected yet. Checked 2026-11-20. Source inspected; live app not run on the review host.

[Full Scrapbook/01 by Franco Roura and Alexis Augoustis (share reels and links to yourself; Jev files them into your categories) guide](scrapbook-01.md) · [Source](https://github.com/franco-roura/scrapbook-01)

### Seagulled: Todd on Sprites by FLUJO (Hacksgiving manager agent that hires fresh Fly.io Sprites as workers; Jev rules on their work)

`Open source` · `Free source build` · `BYOK`

Hacksgiving 2026 personal agent with a blunt manager's personality: give Todd a goal and he asks an HR Sprite for workers, each a brand-new Linux Sprite that actually writes and runs the files. Todd reads what they did, Jev gives a typed verdict on the work, the result is filed in Box, Todd remembers it in Pinecone, and every worker Sprite is deleted at the end. All services go through Fly connectors so no API key lives on any Sprite.

**Jev's role:** Jev gives the typed verdict on each worker's output; Gemini or Ollama does the planning.

**Platform:** Web UI on a private Fly.io Sprite; optional Slack.

**Product:** [github.com/flujo-app/seagulled-sprites](https://github.com/flujo-app/seagulled-sprites)

**Pricing / access:** Free source (MIT); runs on your own Fly.io Sprites (Free plan works) with Gemini or Ollama, TypeSafe, Pinecone and Box connectors. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Seagulled: Todd on Sprites by FLUJO (Hacksgiving manager agent that hires fresh Fly.io Sprites as workers; Jev rules on their work) guide](seagulled-todd.md) · [Source](https://github.com/flujo-app/seagulled-sprites)

### SeeFood (food recognizer with EmbeddingGemma and Jev)

`Source available` · `Free`

Web app inspired by the hot dog app from Silicon Valley that recognizes many dishes: EmbeddingGemma 2 retrieves candidate foods from mean-centered visual prototypes, and Jev image picks among them.

**Jev's role:** Jev looks at the photo and chooses the dish among the candidates retrieved by EmbeddingGemma.

**Platform:** Web, at seefood.verygoodproduct.company.

**Product:** [seefood.verygoodproduct.company/](https://seefood.verygoodproduct.company/)

**Pricing / access:** Free live demo; no license file in the repository, so the source is viewable but not open source. Checked 2026-10-22. Source inspected; live app not run on the review host.

[Full SeeFood (food recognizer with EmbeddingGemma and Jev) guide](seefood.md) · [Source](https://github.com/krjadhav/seefood)

### seo-jev-analyzer

`Open source` · `Free source build` · `BYOK`

Measures how closely each page matches the search intent you set, using TypeSafe Jev with a calibrated noise band.

**Jev's role:** Jev judges page-to-intent relevance; the app surfaces scores for SEO review.

**Platform:** Web (self-hosted Next.js)

**Product:** [github.com/matthelam/seo-jev-analyzer#readme](https://github.com/matthelam/seo-jev-analyzer#readme)

**Pricing / access:** Free MIT source; tagging/scoring billed to your TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full seo-jev-analyzer guide](seo-jev-analyzer.md) · [Source](https://github.com/matthelam/seo-jev-analyzer)

### Separ8 (AETHER's early-access web app that sorts every row of a CSV with Jev, then measures how far its confidence can be trusted)

`Closed source` · `Pricing unverified`

Upload a CSV of up to 500 rows, describe a decision in plain English (route a ticket, flag a refund request, score a lead), and Separ8 drafts typed questions that run on every row in parallel on Jev. You mark 20 to 50 rows by hand and it measures how often the model agreed with you at each confidence level, then proposes the line above which rows can be handled automatically and below which a person looks. A free demo with sample data is on the site; self-serve and done-for-you setups are in early access.

**Jev's role:** vendor claim: Jev answers the plain-English questions about each row; code measures agreement with your labels and sets the automation threshold.

**Platform:** web browser (CSV upload).

**Product:** [separ8.8ther.io](https://separ8.8ther.io/)

**Pricing / access:** free demo with sample data; self-serve and done-for-you pricing is unpublished (waitlist first). Closed source; public pages reviewed 2026-11-05, implementation not inspected. Not affiliated with the maker.

[Try Separ8](https://separ8.8ther.io/) · [Full Separ8 guide](separ8.md) · [Source](https://separ8.8ther.io/)

### Shapes of Stories (story arcs of books and scripts scored with Jev)

`Open source` · `Free source build`

Charts the shape of a novel, screenplay or transcript: Jev scores every passage of about 800 words on ten qualities such as fortune and tension plus events, and the fortune curve is matched to named arcs like Rags to Riches or Man in a Hole.

**Jev's role:** Core: twenty typed questions per passage (ten 0-4 scales, nine yes/no events, one choice) produce the curves.

**Platform:** Self-hosted via Docker Compose.

**Product:** [github.com/Ferrum-Citadel/shapes-of-stories](https://github.com/Ferrum-Citadel/shapes-of-stories)

**Pricing / access:** Open source (MIT); free source build. The bundled gallery of fifty public-domain works needs no key; your own texts use your TypeSafe key. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Shapes of Stories (story arcs of books and scripts scored with Jev) guide](shapes-of-stories.md) · [Source](https://github.com/Ferrum-Citadel/shapes-of-stories)

### Shapeshift

`Open source` · `Free` · `BYOK`

One text box that morphs into the right UI (event, checklist, timer, split, …) as you type: TypeSafe Jev classifies intent; deterministic parsers fill values. Offline by default; optional live Jev.

**Access:** try [shapeshiftui.vercel.app](https://shapeshiftui.vercel.app) (appears free; limits unchecked) or clone the [MIT source](https://github.com/anishfn/shapeshift) with Bun; optional `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. Source inspected; live demo/Jev not run on the review host.

[Try Shapeshift](https://shapeshiftui.vercel.app) · [Full Shapeshift guide](shapeshift.md) · [Source](https://github.com/anishfn/shapeshift)

### Should I Jev?

`Open source` · `Free` · `BYOK`

Describe a feature; get a verdict—plain code, TypeSafe Jev, LLM, Jev+LLM, classical ML, or not enough—via nineteen parallel Jev questions.

**Access:** try [shouldijev.vercel.app](https://shouldijev.vercel.app) or run the [MIT source](https://github.com/yakubmurcek/should-i-jev) with `TYPESAFE_API_KEY`. No app purchase fee; provider usage separate. Source inspected; live hosted verdicts not measured.

[Full Should I Jev? guide](should-i-jev.md) · [Source](https://github.com/yakubmurcek/should-i-jev) · [Try app](https://shouldijev.vercel.app)

### Sift by DarshGupta16

`Open source` · `Free source build` · `BYOK`

Self-hosted reader that scores X posts against a personal taste profile with Jev and publishes a curated daily brief.

**Jev's role:** Jev scores post relevance, substance, threads, breaking news and watchlist rules; a separate OpenAI-compatible language model writes daily briefs.

**Platform:** Docker Compose; experimental single-user web application, self-hosted from source.

**Pricing / access:** [Source repository](https://github.com/DarshGupta16/sift); self-hosting requires your own TypeSafe and language-model API access, plus an X account. Checked 2027-01-02. License: AGPL-3.0.

[Full Sift by DarshGupta16 guide](sift.md) · [Source](https://github.com/DarshGupta16/sift)

### Sift by Nihir Dhamecha (blind resume shortlisting with Jev; names stay in the recruiter's browser)

`Source available` · `Free source build` · `BYOK`

Upload resumes against a job description; Sift parses each PDF, redacts the candidate's name before Jev sees it, and returns a match score with a Shortlisted / Not this time suggestion and requirement chips. Results show IDs only until you click Reveal names; nothing is stored server-side.

**Jev's role:** Scores each redacted resume against the job's requirements and gives the shortlist suggestion.

**Platform:** Web (Vercel: React front end + Python function) and a local Python CLI.

**Product:** [github.com/nihirdhamecha/sift](https://github.com/nihirdhamecha/sift)

**Pricing / access:** Self-deploy the source to Vercel or run it locally with your own TypeSafe key; no license file, so reuse terms are not granted. No public hosted instance verified. Checked 2026-11-21. Source inspected; live app not run on the review host.

[Full Sift by Nihir Dhamecha (blind resume shortlisting with Jev; names stay in the recruiter's browser) guide](sift-resume-shortlisting.md) · [Source](https://github.com/nihirdhamecha/sift)

### SiteClarity

`Open source` · `Free` · `BYOK`

Evidence-backed AI answer-readiness page audit: TypeSafe Jev meaning judgments plus deterministic structure/language checks; every finding includes a verbatim page quote.

**Access:** use the [hosted demo](https://siteclarity.sanjay-shankar.workers.dev) (appears free; limits unchecked) or self-host the [MIT source](https://github.com/sanjuacodez/siteclarity) with your own System One / Workers AI keys. Source inspected; live audit not run on the review host.

[Try SiteClarity](https://siteclarity.sanjay-shankar.workers.dev) · [Full SiteClarity guide](siteclarity.md) · [Source](https://github.com/sanjuacodez/siteclarity)

### Slator Localization Request Readiness Inbox

`Open source` · `Free` · `BYOK`

Local inbox dashboard for enterprise translation intake: it reads unread Gmail or Outlook messages (read-only OAuth), uses Jev to identify translation requests, analyses supported source attachments, infers target languages and deadlines, and shows brief completeness, capacity and clarification points beside each email.

**Access:** run the free [Apache-2.0 source](https://github.com/alexslator/Localization-Email-Analysis) with your own TypeSafe key and mail OAuth app. Source inspected; app not run on the review host.

[Full Slator Localization Request Readiness Inbox guide](slator-localization-inbox.md) · [Source](https://github.com/alexslator/Localization-Email-Analysis)

### Slide Score by jevplay.games (two-board 2048 duel against Jev with the same hidden spawns and every decision on the record)

`Open source` · `Free source build` · `BYOK`

Browser duel on 2048 rules: you and Jev each play your own 4×4 board and both get the same hidden tile spawns. The server owns the rules and randomness, asks Jev typed Score questions about each candidate slide, and records every decision with the candidates and probabilities for replay and analytics. Without a TypeSafe key the opponent is a clearly labelled local heuristic for practice. Discord sign-in and leaderboards need your own deployment.

**Jev's role:** Scores each legal slide on the server; code applies the best-scored move and the rules.

**Platform:** Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02.

**Product:** [github.com/jevplay-games/jev-2048-arcade](https://github.com/jevplay-games/jev-2048-arcade)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Slide Score by jevplay.games (two-board 2048 duel against Jev with the same hidden spawns and every decision on the record) guide](slide-score.md) · [Source](https://github.com/jevplay-games/jev-2048-arcade)

### SmartDoc Vision (self-hosted archive and drawing review platform with Jev classifiers)

`Open source` · `Free source build` · `BYOK`

Chinese-language self-hosted review platform for archives, drawings, scans and text: a Go and Gin backend with MySQL and Redis and a Vue 3 admin console run configurable, traceable review pipelines on general LLMs and on Jev Choice and Noul classifiers, with model failover, circuit breaking and token accounting.

**Jev's role:** Optional: Jev is one of two provider kinds; review configurations can use Jev Choice and Noul questions for classification, beside general LLMs.

**Platform:** Self-hosted with Docker Compose or a single Go binary that serves the admin console.

**Product:** [github.com/ImYoyoData/smart-doc-vision](https://github.com/ImYoyoData/smart-doc-vision)

**Pricing / access:** Open source (MIT); free source build. You host MySQL and Redis and supply provider keys. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full SmartDoc Vision (self-hosted archive and drawing review platform with Jev classifiers) guide](smartdoc-vision.md) · [Source](https://github.com/ImYoyoData/smart-doc-vision)

### Snake × Jev

`Source available` · `Free source build` · `BYOK`

Browser Snake played by TypeSafe Jev with a live panel of every call — the state sent, the one choice question asked and Jev's probabilities; code only describes what the snake sees and where the food is, shuffles option order each turn and never overrides Jev's move. Distinct from the listed *jev plays snake*.

**Access:** clone the [source](https://github.com/michaelmld/snake-jev) (no LICENSE file — Source available) and run locally. No app fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full Snake × Jev guide](snake-jev.md) · [Source](https://github.com/michaelmld/snake-jev)

### Social Monitor (self-hosted feed that collects X, Reddit, Hacker News, RSS and GitHub posts, with Jev scoring each post's reader value)

`Open source` · `Free source build` · `BYOK`

Self-hosted monitor that collects posts and articles across X, Reddit, Hacker News, RSS/Atom, GitHub and Telegram previews for the topics you follow, ranks what matters and turns it into readable AI summaries with source links, daily and four-hour digests and personal interest profiles. Jev (through OpenRouter, with OpenAI Decisions as an alternative) scores each collected post on several reader-value criteria, the database stores the result and code sorts it.

**Jev's role:** Scores each collected post on reader-value criteria before ranking and summaries.

**Platform:** Self-hosted Docker stack (browser UI); a product site exists.

**Product:** [social-monitor.app](https://social-monitor.app)

**Pricing / access:** Free source build under Apache-2.0; you pay OpenRouter or OpenAI through your own key and any hosting. The hosted product's pricing was not verified. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full Social Monitor (self-hosted feed that collects X, Reddit, Hacker News, RSS and GitHub posts, with Jev scoring each post's reader value) guide](social-monitor.md) · [Source](https://github.com/777genius/social-monitor)

### Somewhat Magical Jev Ball (a Magic 8 Ball whose answer comes from twelve Jev judgments about your question)

`Source available` · `Free`

Type a yes/no question and shake the 3D ball: twelve independent Jev yes/no judgments (tone, whether it is about a fact, whether the answer is true, which way it leans, how certain) are combined in code into one of the twenty classic answers, and safe questions are relayed live to other visitors.

**Jev's role:** One Jev request with twelve parallel `noul` questions per ask; code maps the probabilities to an answer and hides questions that look personal.

**Platform:** Web (live site); Cloudflare Worker back end.

**Product:** [somewhatmagicaljevball.com](https://somewhatmagicaljevball.com)

**Pricing / access:** Free to use at somewhatmagicaljevball.com (rate limited to 20 requests per minute per IP); source has no license file, so reuse terms are not granted. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Somewhat Magical Jev Ball (a Magic 8 Ball whose answer comes from twelve Jev judgments about your question) guide](somewhat-magical-jev-ball.md) · [Source](https://github.com/raunaqgupta/somewhat-magical-jev-ball)

### Sortroom by mhoenes (self-hosted IMAP mail sorter where a decision model such as Jev files new mail into your own folders)

`Open source` · `Free source build` · `BYOK`

One Docker container with a web admin UI that sorts any IMAP inbox (Gmail, Outlook/Microsoft 365, others). A classification model reads each new mail and picks one of your categories, so it can never invent a folder: twelve built-in English or German categories you can edit, uncertain mail left in the inbox under To review, stars for bills, appointments and security alerts, expiry tracking for time-limited offers, free sender rules, an unsubscribe helper and several mailboxes with their own schedules. The model is any service that speaks the TypeSafe API; the default is Jev through OpenRouter's decisions API.

**Jev's role:** Jev (the default model, via OpenRouter) picks one of your categories for each new mail; low-confidence mail waits for review.

**Platform:** Self-hosted web app in one Docker container (amd64/arm64: home server, NAS, Raspberry Pi)

**Product:** [github.com/mhoenes/sortroom](https://github.com/mhoenes/sortroom)

**Pricing / access:** Free AGPL-3.0 source build and container. You pay your model provider (the README estimates about $0.00002 per mail on OpenRouter's default) and run your own host. Checked 2026-11-17. Source inspected; live app not run on the review host.

[Full Sortroom by mhoenes (self-hosted IMAP mail sorter where a decision model such as Jev files new mail into your own folders) guide](sortroom.md) · [Source](https://github.com/mhoenes/sortroom)

### Squad Six by ventsislavnikolov (picks fair 6-a-side office football teams: code builds even splits, Jev judges fairness, players vote)

`Source available` · `Free source build` · `BYOK`

A small web app for a weekly office game: pick the twelve who turned up and get three team proposals to vote on. Code tries all 462 ways to split twelve players and keeps about ten near-even ones; Jev scores each from one-sided to dead even, flags splits that look stacked and picks the best game; code ranks the answers. Every step is shown on the match page. The interface is in Bulgarian.

**Jev's role:** Judges the fairness of candidate team splits and picks the best one; code does all counting and ranking.

**Platform:** Self-hosted web app (deployed on Vercel by the author); Bulgarian interface.

**Product:** [github.com/ventsislavnikolov/squadsix](https://github.com/ventsislavnikolov/squadsix)

**Pricing / access:** No fee; self-host. Needs a Neon Postgres database, Vercel or another Node host, and your own OpenRouter key for Jev (billed by OpenRouter). Without the key the app falls back to arithmetic only and says so. The README links the author's own live deployment; it was not used for this review. Checked 2026-12-15. Source inspected; live app not run on the review host.

[Full Squad Six by ventsislavnikolov (picks fair 6-a-side office football teams: code builds even splits, Jev judges fairness, players vote) guide](squad-six.md) · [Source](https://github.com/ventsislavnikolov/squadsix)

### Stack4That

`Open source` · `Free source build` · `BYOK`

Describe what you are building in plain language; TypeSafe Jev assembles a coherent technology stack architecture.

**Jev's role:** Jev decides among stack options to produce an architecture you can review.

**Platform:** Web (self-hosted)

**Product:** [github.com/MoRohn/stack4that#readme](https://github.com/MoRohn/stack4that#readme)

**Pricing / access:** Free MIT source; decisions billed to your TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Stack4That guide](stack4that.md) · [Source](https://github.com/MoRohn/stack4that)

### Station of One by Tarik Moody (hourly synthetic-voice newscast where Jev decides which stories air)

`Source available` · `Free`

ONE 1.0 FM, a fictional radio station with one listener, run by an agent on a Fly.io Sprite for Hacksgiving 2026. Every hour from 7 am to 7 pm Central it scrapes about 1,300 public posts from Hacker News, Reddit, RSS, Bluesky and Google News, merges duplicates, has Jev answer five typed questions per post (will it matter in a week? new or reaction? which part of the show? primary source? could it harm a private person?), and publishes a five-minute newscast with story pages, a control room showing every Jev decision, a daily debate show and music stations.

**Jev's role:** Jev answers five questions per post plus a "same story?" merge question; code reads only the probabilities to build the rundown, and every answer is logged and shown in the control room.

**Platform:** Public website and podcast feed; the agent runs on a Fly.io Sprite (Python).

**Product:** [patient-mountain-3400.fly.storage.tigris.dev/index.html](https://patient-mountain-3400.fly.storage.tigris.dev/index.html)

**Pricing / access:** Free to listen on the public site and podcast feed; self-hosting needs a Fly.io Sprite and paid connectors (Apify, TypeSafe, Pinecone, voices, Box). Checked 2026-11-28. Source inspected; live app not run on the review host.

[Full Station of One by Tarik Moody (hourly synthetic-voice newscast where Jev decides which stories air) guide](station-of-one.md) · [Source](https://github.com/tmoody1973/station-of-one)

### Stop-Hunt Desk by CryptoCT01 (a paper-trading crypto dashboard on CoinMarketCap data where Jev picks whether and how to trade each stop-hunt zone)

`Open source` · `Free source build` · `BYOK`

A self-hosted dashboard built for the Build with CMC hackathon. It turns CoinMarketCap derivatives data (open interest, funding, liquidations) and OHLCV into ranked stop-hunt zones on the top crypto perpetuals. After each 4h close Jev decides for each top zone whether to take it, where in the zone to place the limit, how far beyond it to put the stop and which level to target, choosing only among options computed from the data; rule guardrails then check the plan. Two $1,000 paper books (Jev plans and a sweep-and-reclaim rule) are scored on live CMC prices. Paper only: there is no exchange order code.

**Jev's role:** Answers four typed questions per zone (take or skip, entry, stop buffer in ATR, target level) from options computed in code; guardrails and the paper engine do the rest.

**Platform:** Self-hosted web dashboard (Bun server, browser UI).

**Product:** [github.com/CryptoCT01/stop-hunt-desk](https://github.com/CryptoCT01/stop-hunt-desk)

**Pricing / access:** Free source build. You need your own CoinMarketCap API key and an OpenRouter key for Jev plans (optional); usage is billed to your accounts. Checked 2026-12-07. Source inspected; live app not run on the review host.

[Full Stop-Hunt Desk by CryptoCT01 (a paper-trading crypto dashboard on CoinMarketCap data where Jev picks whether and how to trade each stop-hunt zone) guide](stop-hunt-desk.md) · [Source](https://github.com/CryptoCT01/stop-hunt-desk)

### Storm Test

`Open source` · `Free source build` · `BYOK`

Local legal brief review app that uses Jev to find case facts a brief leaves out and to check replies to opposing arguments.

**Jev's role:** Jev (jev-latest) compares passages of the case record with the brief, links gaps to weakened arguments and checks whether a reply gives a reason or conflicts with the record.

**Platform:** Web browser, run locally from source; includes a replay using saved answers. Hackathon project.

**Pricing / access:** Free to build from [source](https://github.com/Sudarsh3301/storm-test). The replay needs no key. Live use requires a TypeSafe key and Claude Code or another configured model, which may incur separate charges. Checked 2026-12-30. License: MIT.

[Full Storm Test guide](storm-test.md) · [Source](https://github.com/Sudarsh3301/storm-test)

### StrangerLinks

`Closed source` · `Free`

Free, no-account web app for swapping curated websites with strangers, using Jev (via OpenRouter) to screen submissions for phishing and dangerous downloads alongside GPT moderation.

**Jev's role:** Screens submitted URLs, page excerpts, and screenshots (via OpenRouter) with Jev for phishing and dangerous downloads, while GPT checks age suitability and sharing rules.

**Platform:** Web app (desktop and mobile browsers, installable as home-screen shortcut)

**Product:** [strangerlinks.online/](https://strangerlinks.online/)

**Pricing / access:** Free web app with no account required per [strangerlinks.online](https://strangerlinks.online/). Checked 2026-12-19. Source inspected; live app not run on the review host.

[Full StrangerLinks guide](strangerlinks.md) · [Source](https://strangerlinks.online/)

### stream95 (Windows 95-style live-stream overlay whose chat is moderated by rules and Jev before it shows)

`Open source` · `Free source build`

Live-stream overlay for old-school programming channels built with React95: eight ready OBS scenes, chat that passes local rules and then Jev before it appears on screen, an LLM fallback when Jev is unsure, a Clippy that answers chat questions and optional text-to-speech. Portuguese-language docs.

**Jev's role:** Chat moderation: Jev decides whether each message is shown, held for a human, or flagged.

**Platform:** Runs locally; scenes load in OBS as browser sources.

**Product:** [github.com/frederico-kluser/stream95](https://github.com/frederico-kluser/stream95)

**Pricing / access:** Open source (MIT); free source build. Jev and LLM calls are billed to your own OpenRouter key. Checked 2026-10-28. Source inspected; live app not run on the review host.

[Full stream95 (Windows 95-style live-stream overlay whose chat is moderated by rules and Jev before it shows) guide](stream95.md) · [Source](https://github.com/frederico-kluser/stream95)

### Supper Call by N DIVIJ (evening phone call for an older adult living alone; label rules and Jev decide when to phone the family)

`Open source` · `Free source build` · `BYOK`

One Fly.io Sprite that phones an older adult every evening, asks what she ate and took, checks her answers word for word against the food warnings on her own medicine labels, and phones her family only when it matters. Code applies the label rules and Jev answers typed questions about the transcript (ordinary day, worry, label warning, emergency); Pinecone keeps a week of diet checkpoints and Ollama reads each call. The author's 36 scored evenings (in EVAL.md) include one missed emergency, which is written up. Not a medical device. Built for Fly.io Hacksgiving.

**Jev's role:** Jev classifies each call's transcript against the label findings; code decides who is phoned.

**Platform:** Web app and phone agent on a Fly.io Sprite; any phone, no app needed.

**Product:** [supper-call-app-b62uc.sprites.app/demo](https://supper-call-app-b62uc.sprites.app/demo)

**Pricing / access:** Free MIT source and a no-login web demo; running it needs your own Fly.io Sprite and provider connectors (TypeSafe, Pinecone, Apify, Ollama, ElevenLabs, Pushover) and phone calling. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full Supper Call by N DIVIJ (evening phone call for an older adult living alone; label rules and Jev decide when to phone the family) guide](supper-call.md) · [Source](https://github.com/N-45div/SupperCall)

### Surge Desk

`Source available` · `Free` · `BYOK`

Hackathon demo for 911 surges: each call transcript (multilingual, with location) gets six typed TypeSafe Jev questions in one request — same emergency as an open incident?, what the call adds, severity, life threat — so code can merge duplicates, keep new life-safety facts, split hidden emergencies and rank P1–P4, asking the supervisor when Jev is under 70% sure; nothing is dispatched without human approval.

**Access:** open the [live demo](https://rapid-response-command.vercel.app/911) or clone the [source](https://github.com/valensangui8/surge-desk) (no LICENSE file — Source available). Free demo; self-hosting with Jev needs your own TypeSafe key. Source inspected; not run on the review host.

[Full Surge Desk guide](surge-desk.md) · [Source](https://github.com/valensangui8/surge-desk)

### Switchback (Expo mobile app with a browser demo that gives career switchers one technical lesson a day, with Jev choosing and grading each step)

`Open source` · `Free source build` · `BYOK`

Mobile app (Expo and Supabase) for people moving from business roles into go-to-market engineering, forward deployed and applied AI roles. All lesson content is written in advance, so every AI job in it is a Jev decision: which lesson comes next, which encouragement note fits the day, how well an answer scores against a three-level rubric, how well each synced job fits you, and which expert posts are worth reading. Confidence is shown in the app, and low-confidence grades ask you to compare with a sample answer. Without a key it falls back to simple rules.

**Jev's role:** Chooses the next lesson and note, scores answers against a rubric and ranks jobs and expert posts.

**Platform:** Mobile app built with Expo, plus a browser demo; self-hosting needs your own Supabase project.

**Product:** [switchback.valerievu.com](https://switchback.valerievu.com)

**Pricing / access:** The browser demo is described as needing no sign-up; the source is MIT and a self-hosted build needs your own Supabase project and TypeSafe key. No app-store or paid plan was verified. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Switchback (Expo mobile app with a browser demo that gives career switchers one technical lesson a day, with Jev choosing and grading each step) guide](switchback.md) · [Source](https://github.com/valerievanvu-dev/switchback)

### Switchboard by Gaurav Lahoti (IT service desk agent where Jev screens each ticket and Gemini reasons only when needed)

`Source available` · `Free source build` · `BYOK`

A self-service IT triage agent built with Google ADK 2.0: Jev runs the fast checks (is this a real IT request, an injection or abuse attempt, in scope, which of eight intents, does this action need approval), code applies the rules, and Gemini at one of three tiers handles only the steps that need reasoning. Risky actions wait for a human, and every step goes to a masked, append-only audit log.

**Jev's role:** System 1: an input guardrail (two attack checks and a scope check in one call), intent understanding (eight questions in one call) and approval decisions; code routes on the probabilities.

**Platform:** Local web UI (FastAPI + SSE) on 127.0.0.1:5180; Dockerfile for Cloud Run.

**Product:** [github.com/gauravlahoti/Switchboard](https://github.com/gauravlahoti/Switchboard)

**Pricing / access:** Free source build run locally with your own TypeSafe key and Google Cloud (Vertex AI) account. The README says MIT but the repository has no license file, so reuse terms are not formally granted. Synthetic data only. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Switchboard by Gaurav Lahoti (IT service desk agent where Jev screens each ticket and Gemini reasons only when needed) guide](gauravlahoti-switchboard.md) · [Source](https://github.com/gauravlahoti/Switchboard)

### Talk-to-Your-Money by royharden (chat-first expense tracker; Jev categorises transactions and routes questions, code does all the maths)

`Source available` · `Free source build` · `BYOK`

Personal finance agent where you log expenses by text, voice or receipt photo and import CSV or PDF statements. Jev categorises transactions ten at a time with calibrated confidence, low-confidence ones go to a review queue with Jev's top three options, and questions like "where did my money go in September?" are routed by Jev to fixed code-computed queries, so every total and budget number comes from SQL/TypeScript rather than a model.

**Jev's role:** Jev categorises and routes questions; code computes every number; the LLM only talks.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/talk-to-your-money](https://github.com/royharden/talk-to-your-money)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Talk-to-Your-Money by royharden (chat-first expense tracker; Jev categorises transactions and routes questions, code does all the maths) guide](talk-to-your-money.md) · [Source](https://github.com/royharden/talk-to-your-money)

### talktojev (Jev Prime)

`Open source` · `Free` · `BYOK`

Research/demo web chatbot with no LLM in the loop: TypeSafe Jev picks every word via OpenRouter Decisions (Choice), with confidence-driven lookahead. Free hosted communal budget or BYOK.

**Access:** open [talktojev.com](https://talktojev.com) (free communal limits) or run the [MIT source](https://github.com/xucian/talktojev) with an OpenRouter key. No app purchase fee; OpenRouter/Jev usage is separate. Source inspected; live hosted chat not measured on the review host. Community submission #533.

[Try talktojev](https://talktojev.com) · [Full talktojev guide](talktojev.md) · [Source](https://github.com/xucian/talktojev)

### Tavli

`Open source` · `Free source build` · `BYOK`

Play Tavli (Greek backgammon / Portes) against TypeSafe Jev via OpenRouter; includes a tutorial on building with typed decision models.

**Access:** Try [tavli.dimi.diy](https://tavli.dimi.diy) or clone the [MIT source](https://github.com/DimisCodes/tavli). Live games need OpenRouter/TypeSafe access. No app purchase fee; provider usage may incur charges. Source inspected; live play not run on the review host.

[Full Tavli guide](tavli.md) · [Source](https://github.com/DimisCodes/tavli)

### Tessmora (MMA-RAG)

`Source available` · `Free source build` · `BYOK`

Tessmora (Chinese docs): self-hosted omni-modal agentic retrieval platform for documents, images, audio and video, with opt-in TypeSafe Jev semantic judgment for a simple-question intent fast path, choice reranking and citation-support diagnostics.

**Access:** clone the [source](https://github.com/Champ-X/MMA-RAG) (no LICENSE file — source available, not Open source) and self-host with Docker Compose. No app fee; bring your own model keys and an optional TypeSafe key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full Tessmora (MMA-RAG) guide](tessmora.md) · [Source](https://github.com/Champ-X/MMA-RAG)

### tg-crush

`Open source` · `Free source build` · `BYOK`

Local real-time Telegram coach: TypeSafe Jev judges partner messages and your drafts (quality + timing) before send on localhost.

**Access:** clone the [MIT source](https://github.com/BrickerP/tg-crush) (Node.js ≥ 22.12) with `TYPESAFE_API_KEY` and Telegram API id/hash. No app purchase fee; TypeSafe usage is separate. Offline `npm run check` clean; live smoke/Telegram not run on the review host.

[Full tg-crush guide](tg-crush.md) · [Source](https://github.com/BrickerP/tg-crush)

### The Living Handbook (living article for beginner vibe coders where Jev screens reader edits before a person publishes)

`Open source` · `Free`

Russian and English article for beginner vibe coders, with an MCP server their agents can read. Readers select text and suggest edits; Jev judges each suggestion, an optional writer model rewrites it, a second Jev check reviews the result, and the author publishes by hand.

**Jev's role:** Judges each reader suggestion and re-checks the rewritten candidate.

**Platform:** Web (live demo); self-host as a Worker.

**Product:** [the-living-handbook.fit-hake-0747.chatgpt.site/](https://the-living-handbook.fit-hake-0747.chatgpt.site/)

**Pricing / access:** Free live demo (sign-in needed to suggest edits); free source build under MIT with your own OpenRouter key. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full The Living Handbook (living article for beginner vibe coders where Jev screens reader edits before a person publishes) guide](the-living-handbook.md) · [Source](https://github.com/Bb-soil/the-living-handbook)

### The Pragmatic Engineer newsletter search

`Closed source` · `Free`

Free search over The Pragmatic Engineer newsletter archive, built on turbopuffer full-text search with Jev categorizing and reranking results.

**Access:** use [pragmaticengineer.com/search](https://www.pragmaticengineer.com/search); no account needed (checked 2026-11-13), paid articles need a subscription to read. Closed source — implementation not inspected; Jev evidence is the page credits and the author's [X post](https://x.com/GergelyOrosz/status/2121053731114643785). Not an endorsement.

[Full The Pragmatic Engineer newsletter search guide](pragmatic-engineer-newsletter-search.md) · [Source](https://www.pragmaticengineer.com/search)

### The Supreme Court of Thanks-Justice by mconatser (Hacksgiving family court: an LLM lawyer agent argues a kid's cases before a court where Jev decides every branch)

`Source available` · `Free source build` · `BYOK`

Built by a dad and his 11-year-old for Hacksgiving 2026 on two Fly.io Sprites. The lawyer is an Ollama tool-calling agent that interviews the child, reads the family code he wrote, searches precedent, rehearses in mock trials and files cases. The courthouse is deliberately not an agent: a deterministic pipeline where Jev scores contempt, classifies the case, checks sufficiency and precedent relevance, and polls a three-justice panel; an LLM writes the opinion only after the outcome is decided.

**Jev's role:** Every courthouse branch is a calibrated Jev probability with fixed thresholds; answers are stored so a resumed hearing doesn't re-ask and change the verdict.

**Platform:** Web app on two Fly.io Sprites (lawyer and court pages), TypeScript.

**Product:** [github.com/mconatser/supreme-court-of-thanks-justice](https://github.com/mconatser/supreme-court-of-thanks-justice)

**Pricing / access:** Free source build; self-hosting needs two Fly.io Sprites with TypeSafe, Ollama, Box and AgentMail connectors. A stub mode runs without accounts. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full The Supreme Court of Thanks-Justice by mconatser (Hacksgiving family court: an LLM lawyer agent argues a kid's cases before a court where Jev decides every branch) guide](supreme-court-of-thanks-justice.md) · [Source](https://github.com/mconatser/supreme-court-of-thanks-justice)

### THE SWARM

`Open source` · `Free source build` · `BYOK`

WebGL swarm of 1,000 light particles whose strategy (flee, attack, protect, split, regroup) is chosen live by TypeSafe Jev every 1.5 seconds or on events, while local rules move each particle.

**Jev's role:** Jev picks the swarm's strategy in real time.

**Platform:** Web (local source build)

**Product:** [github.com/machine1986/the-swarm](https://github.com/machine1986/the-swarm)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full THE SWARM guide](the-swarm.md) · [Source](https://github.com/machine1986/the-swarm)

### Tic-Tac-Typed by jevplay.games (tic-tac-toe against Jev, where every Jev move answers a typed question and every move is on the record)

`Open source` · `Free source build` · `BYOK`

Classic three-in-a-row in one page against Jev, built around a real TypeSafe adapter, an authoritative backend, Discord sign-in and verified leaderboards. Every Jev move comes from typed Choice questions about the legal squares, including what outcome each candidate leads to under best play, and is recorded with its probabilities. Without credentials the game plays a clearly labelled perfect-play fallback. The bundled exhaustive audit measures the rules space; the README says it is not a live Jev strength benchmark.

**Jev's role:** Chooses Jev's square from the legal moves; code owns the board, legality and results.

**Platform:** Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02.

**Product:** [github.com/jevplay-games/jev-tic-tac-toe](https://github.com/jevplay-games/jev-tic-tac-toe)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Tic-Tac-Typed by jevplay.games (tic-tac-toe against Jev, where every Jev move answers a typed question and every move is on the record) guide](tic-tac-typed.md) · [Source](https://github.com/jevplay-games/jev-tic-tac-toe)

### Todoist Comms by Doist (team chat built into Todoist, with a Jev-powered inbox)

`Closed source` · `Pricing unverified` · `Commercial`

Doist's threads-first team chat that turns conversations into linked Todoist tasks; Doist says its inbox is Jev-powered.

**Jev's role:** Vendor claim: Jev classifies inbox activity to decide what to surface first. Which other features (such as suggested tasks) use Jev or other models was not stated.

**Platform:** Web, macOS, Windows, iOS and Android (public beta).

**Product:** [comms.todoist.com](https://comms.todoist.com)

**Pricing / access:** Public beta; anyone with a Todoist account can start, and it is included with Todoist Business (per Doist's CEO, checked 2026-11-19). No separate Comms price page found; see [Todoist pricing](https://www.todoist.com/pricing). Closed source — implementation not inspected; Jev evidence is the vendor's public [X post](https://x.com/amix3k/status/2123070438322397663). Not an endorsement.

[Full Todoist Comms by Doist (team chat built into Todoist, with a Jev-powered inbox) guide](todoist-comms.md) · [Source](https://comms.todoist.com) · [Product homepage](https://comms.todoist.com)

### Toru (recording infrastructure for coding agents, with optional Jev browser navigation)

`Open source` · `Commercial` · `Freemium` · `BYOK`

MCP recorder that lets Claude Code, Cursor, Codex and other agents record product demos, changelog GIFs and bug repros in your signed-in Chrome or on your Mac, renders them with your brand and checks each take; optional server-side Jev navigation picks browser operations and targets for a goal.

**Jev's role:** Optional: with a TypeSafe key, Jev answers the operation and target questions for server-side navigation; manual MCP browser controls work without it, and Toru adds no model of its own otherwise.

**Platform:** Hosted at toru.tools (limited public beta) with Toru for Chrome and Toru for Mac; source on GitHub.

**Product:** [toru.tools](https://toru.tools)

**Pricing / access:** Hosted: Free (10 credits a month), Creator $19/month and Studio $49/month per [toru.tools/pricing](https://toru.tools/pricing); checkout after beta admission. Self-host under MIT. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Toru (recording infrastructure for coding agents, with optional Jev browser navigation) guide](toru.md) · [Source](https://github.com/alifoo/toru)

### ToS Watch

`Open source` · `Free source build` · `BYOK`

Email alerts when a company's data practices change: Open Terms Archive history, TypeSafe Jev classification, static site, and Cloudflare Worker.

**Access:** public site [tos.watch](https://tos.watch); self-host the [Apache-2.0 source](https://github.com/watthem/tos-watch). Classification needs a TypeSafe key; Worker path needs Cloudflare credentials. No app purchase fee for the source; provider usage separate.

[Full ToS Watch guide](tos-watch.md) · [Source](https://github.com/watthem/tos-watch) · [Product homepage](https://tos.watch)

### Trace Forensics by royharden (upload an AI-agent run trace; Jev screens every step for risk, code builds the incident timeline)

`Source available` · `Free source build` · `BYOK`

Forensic timeline for AI-agent run traces (native JSON, OpenAI chat messages or generic JSONL). Jev screens every tool call and agent message in batches of eight for risky, out-of-scope, destructive, track-covering, self-modifying or injected-instruction behaviour; code turns the answers into severity levels, incidents and a run risk score with Paranoid/Balanced/Relaxed presets; an LLM writes the incident report only on demand.

**Jev's role:** Jev screens each trace step; code assigns severity; the LLM writes the report on request.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/trace-forensics](https://github.com/royharden/trace-forensics)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Trace Forensics by royharden (upload an AI-agent run trace; Jev screens every step for risk, code builds the incident timeline) guide](trace-forensics.md) · [Source](https://github.com/royharden/trace-forensics)

### Tradai by Nuno Gomes (local advisory-only dashboard for a solo investor; Claude and Jev make daily recommendations)

`Open source` · `Free source build` · `BYOK`

Self-hosted dashboard for monitoring a portfolio and a watch list of EU- and US-listed stocks and ETFs. Once a day after the US close, a worker pulls prices, news and technicals and runs the analysis with the Claude Agent CLI and Jev: typed decisions per holding over 6, 12 and 24 months, and per tracked name over 1, 3 and 6 months, from several lenses such as fundamentals, technicals and news. It writes recommendations and alerts locally and never places trades.

**Jev's role:** Answers the typed Choice and Noul decisions per holding and horizon that the recommendations are built from.

**Platform:** Self-hosted web app (Docker Compose) on 127.0.0.1:3000.

**Product:** [github.com/gonun13/tradai](https://github.com/gonun13/tradai)

**Pricing / access:** Free source build (MIT); Jev calls use your own TypeSafe key and Claude runs on your subscription. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full Tradai by Nuno Gomes (local advisory-only dashboard for a solo investor; Claude and Jev make daily recommendations) guide](tradai.md) · [Source](https://github.com/gonun13/tradai)

### trading-jev by mario (momentum screen for Indonesian IDX small caps where Jev decides ENTER or SKIP and a journal scores whether it was right; places no orders)

`Source available` · `Free source build` · `BYOK`

Standard-library Python screen for the IDX "gorengan" price band: Python fetches IDX and Yahoo Finance data and computes 23 categories, Jev scores the shortlist and decides ENTER or SKIP, and every decision is journalled in SQLite so you can check later whether the model earned its place. A local web UI shows the scan, the journal and calibration. No orders are placed; a human presses buy. Not financial advice; the design record (`MASTER_PLAN.md`) lists the author's measurements.

**Jev's role:** Jev makes the ENTER/SKIP call on each shortlisted stock; code computes the indicators and keeps the journal.

**Platform:** Local Python app with a browser UI on 127.0.0.1.

**Product:** [github.com/mariobgsp/trading-jev](https://github.com/mariobgsp/trading-jev)

**Pricing / access:** Free source build run on your own machine; you supply the decision-model key (the author used `jev-1.13-free`). Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full trading-jev by mario (momentum screen for Indonesian IDX small caps where Jev decides ENTER or SKIP and a journal scores whether it was right; places no orders) guide](trading-jev-idx.md) · [Source](https://github.com/mariobgsp/trading-jev)

### Transcript Lens

`Open source` · `Free source build` · `BYOK`

Explore YouTube transcripts by meaning with a Turkish UI: TypeSafe Jev classifies caption blocks for kind, value, and signals without rewriting the text.

**Access:** clone the [MIT source](https://github.com/sensahin/transcript-lens) (Node.js 22+) with a Vercel AI Gateway or TypeSafe key for analysis. No app purchase fee; provider usage is separate. Keyless mode still opens/pastes/exports sample text. Live analysis was not tested on the review host.

[Full Transcript Lens guide](transcript-lens.md) · [Source](https://github.com/sensahin/transcript-lens)

### traxy

`Closed source` · `Paid` · `Commercial`

Hosted LinkedIn lead-finding and outreach service; the founder says its lead qualification is powered by Jev.

**Jev's role:** Vendor claim: Jev decides which people from LinkedIn engagement fit your ICP and buying intent.

**Platform:** Hosted web app.

**Product:** [traxy.ai](https://traxy.ai)

**Pricing / access:** [Paid plans](https://traxy.ai/pricing) from $149/month with a 7-day free trial (checked 2026-11-14). Closed source — implementation not inspected; Jev evidence is the founder's [X post](https://x.com/benbuaron_/status/2121283448258314533). Not an endorsement.

[Full traxy guide](traxy.md) · [Source](https://traxy.ai) · [Product homepage](https://traxy.ai)

### Treg ("OpenRouter for agent tools": pay-per-call tool catalog whose tool search is judged by Jev)

`Source available` · `Paid` · `Commercial`

Hosted tool registry from Superdesign: agents use one base URL and token to call thousands of priced endpoints (SEO, social, people and company enrichment, ads, scraping, media generation) without provider accounts, plus team keys and skills; tool search sends the query and candidates to Jev in one judge request, and Jev is also offered as a catalog endpoint.

**Jev's role:** Search judge: `/catalog/find` sends the job description and recalled tools to Jev, which keeps or drops each candidate; Jev is also resold as the `typesafe.jev` endpoint.

**Platform:** Web service at treg.to with a CLI and agent skills; self-hosting for your own organisation is permitted.

**Product:** [treg.to](https://treg.to)

**Pricing / access:** Pay per call, with prices shown per endpoint on [treg.to](https://treg.to) (from about one cent per the README); new verified accounts get $1.00 of free credit. Licence: Apache-2.0 with Additional Terms that forbid offering it as a hosted service to third parties without permission — source available, not OSI open source, despite the launch post's "fully open source" wording. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Treg ("OpenRouter for agent tools": pay-per-call tool catalog whose tool search is judged by Jev) guide](treg.md) · [Source](https://github.com/superdesigndev/treg)

### TrialProof by opaielsheikh (audits subscription-trial paywalls: Jev finds the disclosures and pixel maths measures them)

`Open source` · `Free source build` · `BYOK`

A Next.js app that audits a subscription trial funnel from the ad copy, a paywall screenshot and the billing JSON. Jev answers `noul`, `choice`, `score` and `box` questions, such as whether the paywall matches the ad, what trial length was advertised and where the renewal terms sit; when a disclosure looks tiny or uncertain, code crops the region for a second look, then measures ink height and WCAG contrast and checks billing values exactly. It catches micro-print or missing renewal terms, hidden annual totals and bait-and-switch offers, and shows a trace of which inputs and rules produced each verdict. The maintainer's recorded run: 14/14 controlled cases matched with `jev-1.14.0` versus 13/14 for a GPT-6 Sol VLM baseline, and 17/21 matches with 4 escalations on real App Store screens.

**Jev's role:** Reads the screenshot and copy into typed answers and boxes; code makes the pass, block or escalate decision.

**Platform:** Local Next.js web app (Node 22.9+); the Benchmark Explorer works without keys.

**Product:** [github.com/opaielsheikh/trialproof](https://github.com/opaielsheikh/trialproof)

**Pricing / access:** Free source build. Live audits need your own TypeSafe API key (OpenRouter only to rerun the VLM baseline); usage is billed to your accounts. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full TrialProof by opaielsheikh (audits subscription-trial paywalls: Jev finds the disclosures and pixel maths measures them) guide](trialproof.md) · [Source](https://github.com/opaielsheikh/trialproof)

### TripMap

`Open source` · `Free source build` · `BYOK`

Self-hosted collaborative travel planner for mainland China that optionally uses Jev to classify expenses, disambiguate places and flag schedule risks.

**Jev's role:** Optional Jev features enable billing classification, duplicate matching, place disambiguation and schedule-risk checks; a separate language model powers the travel assistant.

**Platform:** Web; self-hosted, invite-only multi-user application.

**Pricing / access:** [Source repository](https://github.com/chaofanx/TripMap); self-hosting requires a server and PostgreSQL, and optional AI and travel data providers may charge separately. Checked 2027-01-02. License: AGPL-3.0.

[Full TripMap guide](tripmap.md) · [Source](https://github.com/chaofanx/TripMap)

### Typecheckers by jevplay.games (American checkers against Jev, where every Jev move is a typed choice you can inspect, replay and verify)

`Open source` · `Free source build` · `BYOK`

Single-page American checkers game. The server generates the legal moves and Jev picks one as a typed choice, so its moves can be inspected, replayed and checked; leaderboards are verified and match analytics can be exported. The default opponent is a local search engine that is labelled as practice and never enters an official leaderboard.

**Jev's role:** Picks Jev's move from the server's list of legal moves; code enforces the rules and multi-jump captures.

**Platform:** Self-hosted web app: local Node dev server on 127.0.0.1:8787 or a Cloudflare Worker deployment; the README's hosted address did not resolve when checked on 2026-12-01.

**Product:** [github.com/jevplay-games/jev-checkers-analytics](https://github.com/jevplay-games/jev-checkers-analytics)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Typecheckers by jevplay.games (American checkers against Jev, where every Jev move is a typed choice you can inspect, replay and verify) guide](typecheckers.md) · [Source](https://github.com/jevplay-games/jev-checkers-analytics)

### Typecrack by jevplay.games (two-leg Mastermind-style code-breaking duel against Jev, with a server-authoritative backend and replay verification)

`Open source` · `Free source build` · `BYOK`

Browser game: four positions, six symbols, ten guesses. You break a code the server generated, then Jev breaks yours, and the lower codebreaking cost wins. On Jev's turns code first minimax-filters the candidate guesses and Jev picks one from that shortlist. The server holds secrets and feedback, commits to codes with salted hashes and can replay matches to verify them. Without a TypeSafe key the opponent is a local solver that is always labelled "not Jev" and never ranked.

**Jev's role:** Chooses each guess while breaking your code; code computes feedback, legality and scoring.

**Platform:** Self-hosted web app: local Node dev server on 127.0.0.1:8787 or a Cloudflare Worker deployment; the README's hosted address did not resolve when checked on 2026-12-01.

**Product:** [github.com/jevplay-games/jev-mastermind](https://github.com/jevplay-games/jev-mastermind)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Typecrack by jevplay.games (two-leg Mastermind-style code-breaking duel against Jev, with a server-authoritative backend and replay verification) guide](typecrack.md) · [Source](https://github.com/jevplay-games/jev-mastermind)

### Typedoku by jevplay.games (Sudoku race against Jev on separate boards, where every digit Jev places is a typed choice with validated evidence)

`Open source` · `Free source build` · `BYOK`

You and Jev get the same Sudoku on separate boards under a server-owned clock, and the first correct completion wins. On each move the server lists candidate actions with their deduction technique and features, and Jev picks one with a Choice question; every placed digit comes with the evidence that justified it, and an analytics workbench lets you inspect the race. Without a TypeSafe key the opponent is prominently labelled Local heuristic and every game is practice.

**Jev's role:** Chooses the next placement or deduction from the server's certified candidates; code checks every move.

**Platform:** Self-hosted web app (local Node dev server or a Cloudflare Worker + D1 deployment); the README's hosted subdomain did not resolve when checked on 2026-12-02.

**Product:** [github.com/jevplay-games/jev-sudoku-analytics](https://github.com/jevplay-games/jev-sudoku-analytics)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Typedoku by jevplay.games (Sudoku race against Jev on separate boards, where every digit Jev places is a typed choice with validated evidence) guide](typedoku.md) · [Source](https://github.com/jevplay-games/jev-sudoku-analytics)

### TypeSafe Classifier Dashboard by lecharles (local Next.js app that classifies support e-mails, video titles or any text with Jev and charts the answers)

`Source available` · `Free source build` · `BYOK`

Local-first Next.js app with three dashboards, a playground, e-mail triage (category, urgency, priority) and a YouTube analyzer (topic, clickbait, sentiment), that sends typed Choice, Score and Noul questions to Jev and charts the answers with donuts, histograms and gauges.

**Jev's role:** Jev answers all of a dashboard's typed questions in one `/v1/systemone` request per item; the app charts the probabilities.

**Platform:** Web app run locally (Next.js, React, Recharts).

**Product:** [github.com/lecharles/typesafe-classifier-dashboard](https://github.com/lecharles/typesafe-classifier-dashboard)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full TypeSafe Classifier Dashboard by lecharles (local Next.js app that classifies support e-mails, video titles or any text with Jev and charts the answers) guide](typesafe-classifier-dashboard.md) · [Source](https://github.com/lecharles/typesafe-classifier-dashboard)

### TypeSafe Use Case Lab by chaitanya-y (local app with 32 small runnable Jev workflows adapted from TypeSafe's use case map)

`Source available` · `Free source build` · `BYOK`

A local web app with 32 compact adaptations of TypeSafe's use case map, from invoice inboxes and support triage to OCR field checks, vaccination records and bird frames. Each example has editable inputs, a JSON view, the workflow code, its source link and a scope statement; you can preview with clearly labelled illustrative answers for free, or run it live on Jev and download the exact run JSON.

**Jev's role:** Each workflow sends typed questions to Jev and applies plain decision rules to the answers; image examples use Box and crop-then-recheck.

**Platform:** Local web app (Node.js server + browser UI); macOS double-click launcher included.

**Product:** [github.com/chaitanya-y/typesafe-jev-workflows](https://github.com/chaitanya-y/typesafe-jev-workflows)

**Pricing / access:** Free source build with no packages to install; live runs use your own TypeSafe key. No license file, so reuse terms are not granted. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full TypeSafe Use Case Lab by chaitanya-y (local app with 32 small runnable Jev workflows adapted from TypeSafe's use case map) guide](typesafe-use-case-lab.md) · [Source](https://github.com/chaitanya-y/typesafe-jev-workflows)

### uCable (your YouTube subscriptions as an early-2000s satellite TV guide, with Jev tagging every video)

`Open source` · `Free source build` · `BYOK`

Web app that takes the last 14 days of videos from your YouTube subscriptions and schedules them into numbered themed channels with a two-screen TV guide; type 1-0-5 to change channel. Jev labels each video with its channel theme, while a plain-code scheduler decides order and remembers where you stopped. Italian UI.

**Jev's role:** Tags every recent subscription video with the themed channel it belongs to.

**Platform:** Self-hosted web app in the browser; no hosted instance verified.

**Product:** [github.com/hiitsmax/ucable](https://github.com/hiitsmax/ucable)

**Pricing / access:** Free source build (MIT); you supply Google Cloud credentials and a TypeSafe key. Checked 2026-10-31. Source inspected; live app not run on the review host.

[Full uCable (your YouTube subscriptions as an early-2000s satellite TV guide, with Jev tagging every video) guide](ucable.md) · [Source](https://github.com/hiitsmax/ucable)

### UGC Hooks by Composio (gallery of 1,000+ short-form video openings across 50 brands, picked by Jev)

`Closed source` · `Free`

A free gallery of the openings (hooks) of user-generated-content videos that did well for brands such as ChatGPT, Claude, Cursor, Lovable and Replit, 1,000+ hooks across 50 brands. The page says Jev picked the hooks; a copyable agent prompt then plans your own video with Composio Instant.

**Jev's role:** Selected the 1,000+ hooks shown in the gallery (vendor-stated); how candidates were scored was not published.

**Platform:** Any modern browser (ugchooks.ai redirects to composio.dev/ugc-hooks).

**Product:** [composio.dev/ugc-hooks](https://composio.dev/ugc-hooks)

**Pricing / access:** Browsing the gallery is free with no account. The "Find hooks for my brand" prompt sets up Composio Instant, Composio's own product, which needs an account and may be paid. Checked 2026-12-12. Source inspected; live app not run on the review host.

[Full UGC Hooks by Composio (gallery of 1,000+ short-form video openings across 50 brands, picked by Jev) guide](composio-ugc-hooks.md) · [Source](https://composio.dev/ugc-hooks)

### Uncle Gerd's Graveyard of Dead Side Projects by Jens Martsch (pixel-art graveyard of your stale GitHub repos where Jev judges revival odds)

`Source available` · `Free` · `BYOK`

A personal agent on a Fly.io Sprite that finds your GitHub repos with no push in a year and turns them into tombstones in a walkable pixel-art graveyard or museum. Jev judges revival odds, whether it's worth it, and Uncle Gerd's mood; an LLM writes his lines; Claude Code can try to revive a project on its own Sprite. Built for Hacksgiving 2026.

**Jev's role:** Jev answers typed questions per repo (revivable and worth-it Nouls, a mood Choice) that drive the plaque tone and which projects get revival attempts.

**Platform:** Hosted web app on Fly.io Sprites; local demo with `npm run dev`.

**Product:** [ugm-museum-3nrx.sprites.app](https://ugm-museum-3nrx.sprites.app)

**Pricing / access:** Free to visit the hosted museum and to run from source; self-hosting uses your own Fly.io Sprites, GitHub, TypeSafe, Ollama Cloud and Anthropic accounts. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full Uncle Gerd's Graveyard of Dead Side Projects by Jens Martsch (pixel-art graveyard of your stale GitHub repos where Jev judges revival odds) guide](uncle-gerds-graveyard.md) · [Source](https://github.com/jmartsch/uncle-gerds-graveyard-of-dead-side-projects)

### undertone

`Source available` · `Free source build` · `BYOK`

A text box that reads how your draft sounds before you send: TypeSafe Jev scores tone, flags, urgency, formality, and boss-safety.

**Access:** open [undertone-app.vercel.app](https://undertone-app.vercel.app) or build the [source](https://github.com/Nuu-maan/undertone) with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage separate. **No LICENSE** at tip—not Open source. Source inspected; live typing not run.

[Full undertone guide](undertone.md) · [Source](https://github.com/Nuu-maan/undertone) · [Try app](https://undertone-app.vercel.app)

### Upscore by Mallank Gogri (Hacksgiving personal agent that coaches your credit score; Jev picks each purchase's spending category)

`Source available` · `Free source build` · `BYOK`

Hacksgiving 2026 personal agent on a Fly.io Sprite: forward card alerts and receipts to it or text your spending, and it tracks utilisation, due dates and subscriptions, then gives a dated plan with reminders so you don't pay late or report a high balance. Every number is computed in code; the LLM only reads and writes through tools. Jev assigns each purchase a spending category from a fixed list, which drives the rewards logic.

**Jev's role:** Jev picks a transaction's spending category; code computes utilisation, payoff amounts and dates.

**Platform:** Web dashboard, Slack/Telegram chat and email, on a Fly.io Sprite.

**Product:** [github.com/MallankG/upscore](https://github.com/MallankG/upscore)

**Pricing / access:** Free source build on a Fly.io Sprite; you supply Meta model, AgentMail, Slack and (optional) TypeSafe connectors. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Upscore by Mallank Gogri (Hacksgiving personal agent that coaches your credit score; Jev picks each purchase's spending category) guide](upscore-credit-coach.md) · [Source](https://github.com/MallankG/upscore)

### UtilityPot

`Open source` · `Free`

Free web utilities for messy data, shared text, diagrams and planning: browser-local CSV/JSON conversion, date cleanup and meeting-time finder, plus three bounded Jev tools for custom entity extraction, text-to-Mermaid flowcharts and finding the exact paragraphs on a webpage that answer a question.

**Jev's role:** Jev answers bounded typed questions; code validates offsets and runs the operation.

**Platform:** Web (hosted; self-hostable)

**Product:** [utilitypot.modepot.io/](https://utilitypot.modepot.io/)

**Pricing / access:** Free hosted app, no signup (per the project README). Self-hosting needs your own TypeSafe key. Checked 2026-10-17. Source inspected; live app not run on the review host.

[Full UtilityPot guide](utilitypot.md) · [Source](https://github.com/tugrulguner/utilitypot)

### Varina

`Source available` · `Free source build` · `BYOK`

Chinese-language multi-seat AI design-exploration workbench (local web UI + CLI) where an optional TypeSafe Jev post-gate decides START or ASK — whether a finished answer merits deeper multi-seat exploration — before any extra model spend; Jev never writes answers.

**Access:** clone the [source](https://github.com/deillusion/Aha-Engine) (Business Source License 1.1 — source available, production use allowed under a revenue cap; read the terms) and run locally. Requires your own model keys; the optional Jev gate uses your own TypeSafe key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Varina guide](varina.md) · [Source](https://github.com/deillusion/Aha-Engine)

### VerdictKit

`Closed source` · `Freemium` · `Commercial`

Independent hosted Jev playground and field guide: build Choice, Score, or Noul questions over your text or JSON and inspect typed responses; demo outputs are clearly labelled.

**Access:** use [verdictkit.com](https://verdictkit.com). [Pricing](https://verdictkit.com/pricing): two free live runs per UTC day without signup, five with Google sign-in, plus paid Run Pack, Pro, and Batch plans (checked 2026-10-11). Closed source — implementation not inspected; self-submitted by the operator. Live runs not executed on the review host. Not an endorsement.

[Full VerdictKit guide](verdictkit.md) · [Product homepage](https://verdictkit.com)

### Vibe-Code Auditor by royharden (security and quality score card for a deployed URL or public repo; Jev triages the findings)

`Source available` · `Free source build` · `BYOK`

Paste a deployed URL or public GitHub repo and get a security and quality score card. Deterministic auditors (secrets, headers, auth and Supabase RLS hints, accessibility, SEO, performance) produce findings with passive, read-only GET requests; Jev triages each by severity, exploitability and false-positive likelihood and picks which get an LLM-written fix; code scores and the result becomes a shareable report.

**Jev's role:** Rules find issues, Jev triages them, code scores, the LLM writes fixes.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/vibe-code-auditor](https://github.com/royharden/vibe-code-auditor)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Vibe-Code Auditor by royharden (security and quality score card for a deployed URL or public repo; Jev triages the findings) guide](vibe-code-auditor.md) · [Source](https://github.com/royharden/vibe-code-auditor)

### Vicaura

`Closed source` · `Pricing unverified`

Hosted product-to-markdown tool: turn a product URL or description into a markdown repo of features, ICP, messaging, and pricing strategy for coding agents. Vendor states the product is powered by Jev.

**Access:** use [vicaura.com](https://vicaura.com). No public pricing page found (checked 2026-09-22); [Terms](https://vicaura.com/terms-privacy) mention guest searches and possible Stripe-billed plans. Closed source — implementation not inspected; Jev evidence is the author's [X post](https://x.com/mmmikhaeel/status/2102105486501822826). Live generate not run. Not an endorsement.

[Full Vicaura guide](vicaura.md) · [Source](https://vicaura.com) · [Product homepage](https://vicaura.com)

### Voice Interview Coach by royharden (mock job interviews; Jev detects when you finished speaking and scores answers on STAR)

`Source available` · `Free source build` · `BYOK`

Browser voice app for mock interviews: it speaks a question, listens, and uses Jev on the live transcript as a semantic end-of-turn detector so it does not cut you off during a pause. After each answer Jev scores it on a STAR rubric, plain code decides whether a follow-up is needed, and an LLM writes the follow-up question and the final feedback.

**Jev's role:** Jev listens for end of turn and scores answers; code decides; the LLM talks.

**Platform:** Web app on Supabase (edge functions + Postgres).

**Product:** [github.com/royharden/voice-interview-coach](https://github.com/royharden/voice-interview-coach)

**Pricing / access:** Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Voice Interview Coach by royharden (mock job interviews; Jev detects when you finished speaking and scores answers on STAR) guide](voice-interview-coach.md) · [Source](https://github.com/royharden/voice-interview-coach)

### Vollna → Jev → Jobs board by pokemon225 (self-hosted board that scores incoming Upwork jobs with Jev)

`Source available` · `Free source build` · `BYOK`

Small Node service that receives new Upwork jobs from a Vollna webhook, stores them in SQLite and asks Jev seven questions about each in one call: is it a software job, which category, complexity, clarity of the brief, client quality, whether the budget fits the scope, and the probability of scam red flags. Jobs below a software threshold are hidden; the rest appear on a small website and JSON API with their scores.

**Jev's role:** Scores each incoming job (software or not, category, complexity, clarity, client quality, budget fit, red flags).

**Platform:** Self-hosted web service (Node.js); you deploy it or expose it with a tunnel.

**Product:** [github.com/pokemon225/vollna-jev-job-radar](https://github.com/pokemon225/vollna-jev-job-radar)

**Pricing / access:** Free source build (no licence file); BYOK TypeSafe costs and your own hosting; Vollna is a separate service. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Vollna → Jev → Jobs board by pokemon225 (self-hosted board that scores incoming Upwork jobs with Jev) guide](vollna-jev-job-radar.md) · [Source](https://github.com/pokemon225/vollna-jev-job-radar)

### Vonage Video API x Jev support demo

`Open source` · `Free source build` · `BYOK`

Vonage Community demo where Jev reads a customer's chat messages for sentiment and frustration and escalates to a live Vonage video call with a human agent.

**Jev's role:** Jev scores frustration per message; code decides when to escalate to video.

**Platform:** Web (self-hosted Node.js demo)

**Product:** [github.com/Vonage-Community/demo-video-javascript-jev-starter](https://github.com/Vonage-Community/demo-video-javascript-jev-starter)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Vonage Video API x Jev support demo guide](vonage-video-jev-starter.md) · [Source](https://github.com/Vonage-Community/demo-video-javascript-jev-starter)

### Vulnder by fullymiddleaged (CVE alerts for your stack ranked by real exploitation; Jev screens the input and judges how well matches fit)

`Open source` · `Free`

A Cloudflare Worker and D1 app that takes a description of your stack, a lockfile, an SBOM or MCP config, or a scanner report (Nessus, Qualys, Tenable, Trivy, Grype) and ranks every matching CVE by evidence of exploitation (CISA KEV, EPSS, SSVC) rather than CVSS alone, explaining why. Jev screens free text before extraction (is it aimed at an AI rather than describing a stack, and what scale and hosting does it describe?) and, after matching, scores how well each close match suits the stack and which team owns each component; fixed logic acts on those answers and Jev never ranks CVEs or hides a match. Both steps fail open. Free to use at vulnder.com with no account, or self-host on your own Worker.

**Jev's role:** Screens the stack description for prompt injection, scale and hosting, and judges close-match fit and team ownership; ranking stays deterministic.

**Platform:** Hosted web app (vulnder.com) or self-hosted Cloudflare Worker + D1 + Workers AI.

**Product:** [vulnder.com/](https://vulnder.com/)

**Pricing / access:** Free hosted site, no account needed. Self-hosting runs on Cloudflare's free plan; Jev calls are billed in your AI Gateway credits. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full Vulnder by fullymiddleaged (CVE alerts for your stack ranked by real exploitation; Jev screens the input and judges how well matches fit) guide](vulnder.md) · [Source](https://github.com/fullymiddleaged/vulnder)

### Wardrobe AI (local-first wardrobe where Jev evaluates potential purchases and ranks outfits from metadata)

`Open source` · `Free source build` · `BYOK`

A local-first wardrobe app: Gemini turns clothing photos into a fixed metadata taxonomy you review, and Jev then evaluates a potential purchase against what you already own (Compatibility, Use, Distinctiveness and Value scored independently, with the closest owned items) and ranks outfits, using metadata only, never the photos. Original images stay on your machine.

**Jev's role:** Scores a potential purchase on Compatibility, Use, Distinctiveness and Value against the closest owned items, judges pairwise similarity and outfit compatibility, and ranks outfits, all from garment metadata only.

**Platform:** Local web app (Vite + Node.js 22+) on your own machine.

**Product:** [github.com/Allison0802/wardrobe-ai](https://github.com/Allison0802/wardrobe-ai)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Wardrobe AI (local-first wardrobe where Jev evaluates potential purchases and ranks outfits from metadata) guide](wardrobe-ai.md) · [Source](https://github.com/Allison0802/wardrobe-ai)

### Waterline by noah-thing (checks a link in a sealed browser before it goes on stream, with Jev confirming or clearing what the rules flag)

`Open source` · `Free` · `BYOK`

Paste a link and Waterline opens it in a sealed headless Chromium, presses Play, mashes keys and fast-forwards timers, then reads every script and image it loads. Six depths of checks look for look-alike or brand-new domains, ClickFix commands, crypto miners, IP loggers, data-stealing webhooks and adult content (an on-device NSFW image model included). Rules find candidates; Jev gives a second opinion on each borderline frame, image and code match, and DeepSeek optionally reads the most suspicious script. Made for streamers who get sent games and links live.

**Jev's role:** Jev is the second opinion on every borderline frame, image and code match the rules flag, keeping false positives down.

**Platform:** Web (hosted at waterline.cc on Vercel); self-hostable Node.js server

**Product:** [waterline.cc](https://waterline.cc)

**Pricing / access:** Hosted site: paste a link and check it, with no sign-up or price shown (rate-limited). Self-hosting is a free MIT build where you pay for your own TypeSafe/DeepSeek calls. Checked 2026-11-17. Source inspected; live app not run on the review host.

[Full Waterline by noah-thing (checks a link in a sealed browser before it goes on stream, with Jev confirming or clearing what the rules flag) guide](waterline.md) · [Source](https://github.com/noah-thing/waterline)

### Watermelon

`Open source` · `Free source build` · `BYOK`

Status-update honesty auditor: TypeSafe Jev judges language while local code parses dates/slippage, then reports whether the health label matches the facts and whether escalation is warranted.

**Access:** public demo at [watermelon.shashwatchavan.com](https://watermelon.shashwatchavan.com) or clone the [MIT source](https://github.com/shashwatc12/watermelon) with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe usage is separate. Offline `npm test`: 22 passed; live TypeSafe calls not run on the review host.

[Full Watermelon guide](watermelon.md) · [Source](https://github.com/shashwatc12/watermelon) · [Product homepage](https://watermelon.shashwatchavan.com)

### What Would Jev Wear? by arjunatharvagupta-sys (type the occasion and 2–5 outfits; Jev picks what to wear)

`Source available` · `Free source build` · `BYOK`

Mobile-first, fashion-editorial web app: describe the occasion (event, dress code, location, weather, vibe) and two to five outfits, and Jev picks the best one. A single call asks every question at once (the winner, 0–5 scores for occasion fit and dress code, 0–4 scores for weather and vibe, a mismatch flag and which item clashes), and the app composes the verdict in code with no generated prose.

**Jev's role:** Chooses the winning outfit and scores each one for fit, dress code, weather and vibe, flagging the clashing item.

**Platform:** Web app (Vite + TypeScript) you build and host yourself behind a same-origin proxy (here.now, Netlify, Vercel or Cloudflare).

**Product:** [github.com/arjunatharvagupta-sys/what-would-jev-wear](https://github.com/arjunatharvagupta-sys/what-would-jev-wear)

**Pricing / access:** Free source build (no licence file); BYOK TypeSafe costs and your own hosting. No hosted public instance found. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full What Would Jev Wear? by arjunatharvagupta-sys (type the occasion and 2–5 outfits; Jev picks what to wear) guide](what-would-jev-wear.md) · [Source](https://github.com/arjunatharvagupta-sys/what-would-jev-wear)

### Wisp (content-aware video player that fades video edges into the page, keeping Jev-tracked people sharp)

`Open source` · `Free source build`

Local web video player that softly fades a video's edges into the page; optional focus tracks built with Jev's image questions mark people, animals and faces ahead of time so the fade opens around them, and a QA tool asks Jev whether subjects stayed visible.

**Jev's role:** Optional: Jev box questions build per-clip focus tracks of people, animals and faces, and judge QA frames; playback works without Jev.

**Platform:** Web (local Node.js server, any modern browser with WebGL); source build only, no hosted product verified

**Product:** [github.com/nomanjack/wisp](https://github.com/nomanjack/wisp)

**Pricing / access:** Free MIT source build; an optional TypeSafe key is billed by TypeSafe when you build focus tracks. Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full Wisp (content-aware video player that fades video edges into the page, keeping Jev-tracked people sharp) guide](wisp-video-player.md) · [Source](https://github.com/nomanjack/wisp)

### Yarvis by Abraham Robison (a local home assistant that screens WhatsApp and Gmail with Jev and turns real requests into a to-do list)

`Open source` · `Free source build` · `BYOK`

A single-user, local Jarvis-style assistant. It reads allowlisted WhatsApp chats and your Gmail inbox (read only), has Jev screen every message for spam, phishing and malicious content and ask whether each clean message holds an action item, rewrites each hit into a one-line to-do with `claude -p`, and stores the list in a Google Sheet shown by a React front end with a quarantine folder and controls.

**Jev's role:** Screens each incoming message (spam, phishing, malicious) and decides whether it contains an action item; quarantined messages never reach the generating model.

**Platform:** Local Node server + React web UI; build from source.

**Product:** [github.com/aberson/yarvis](https://github.com/aberson/yarvis)

**Pricing / access:** Free source build (MIT); TypeSafe and Claude usage on your own accounts. Checked 2026-12-05. Source inspected; live app not run on the review host.

[Full Yarvis by Abraham Robison (a local home assistant that screens WhatsApp and Gmail with Jev and turns real requests into a to-do list) guide](yarvis.md) · [Source](https://github.com/aberson/yarvis)

### Zearch

`Open source` · `Free source build` · `BYOK`

Perplexity-style open-source UI for TypeSafe Jev: search to evidence state to typed decisions.

**Jev's role:** Jev turns search evidence into typed research decisions.

**Platform:** Self-hosted web

**Product:** [github.com/zearchcomputer/zearch](https://github.com/zearchcomputer/zearch)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Zearch guide](zearch.md) · [Source](https://github.com/zearchcomputer/zearch)

### Zero Dash by Frainer Encarnación (an analytics dashboard with an empty canvas that builds a view for each question, with Jev choosing and composing the layout through json-render)

`Open source` · `Free` · `BYOK`

An ERP-style analytics app (Spanish-first, English starter questions work) whose canvas starts empty. You ask by typing, suggestion chips or browser voice input, and the app builds a view: a prepared or planner-written read-only query plan runs only against allowlisted fields on the server, passes fidelity and catalog checks, and renders from an approved React component registry via json-render. Results can be exported as PNG or PDF, and a Developer Mode shows the pipeline. When a question can't be answered faithfully, it shows an explicit unavailable state.

**Jev's role:** Decides whether a request reuses, composes or can't be answered (capability gap), and composes layouts from bounded component candidates through json-render's experimental composer; it does not produce the numbers.

**Platform:** Hosted demo (Next.js); source runs locally or on your own Vercel project.

**Product:** [zerodash.fraineralex.dev](https://zerodash.fraineralex.dev)

**Pricing / access:** Free hosted demo, no account. Self-hosting is free under MIT; live Jev composition needs your own Vercel AI Gateway key (`AI_GATEWAY_API_KEY`), and without one the app uses its deterministic fallback. Checked 2026-12-09. Source inspected; live app not run on the review host.

[Full Zero Dash by Frainer Encarnación (an analytics dashboard with an empty canvas that builds a view for each question, with Jev choosing and composing the layout through json-render) guide](zero-dash.md) · [Source](https://github.com/fraineralex/zero-dashboard)

### Zéro Ping (local inbox for lead developers ranked with Jev)

`Open source` · `Free source build`

Local inbox that replaces GitHub notification emails with a ranked list of reviews, replies, PRs and sprint items; Jev ranks lists and gives each PR KPI cards such as production risk, review effort and merge readiness.

**Jev's role:** Ranks inbox lists and scores PR and issue KPIs; urgency estimated by Jev feeds the priority score.

**Platform:** Runs locally on macOS (browser UI, optional Dock app).

**Product:** [alexandredc.github.io/zero-ping/](https://alexandredc.github.io/zero-ping/)

**Pricing / access:** Open source (MIT); free source build. Jev calls use your own TypeSafe key. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Zéro Ping (local inbox for lead developers ranked with Jev) guide](zero-ping.md) · [Source](https://github.com/Alexandredc/zero-ping)

## Desktop apps

### AI Plays Pokémon (kotlinds)

`Source available` · `Free source build` · `BYOK`

Kotlin desktop app that puts an AI in front of Pokémon HeartGold on a Nintendo DS emulator: the game RAM is described as JSON, and a Jev backend picks each action from a closed list with per-option probabilities, optionally with an LLM planner in hybrid mode.

**Access:** clone the [source](https://github.com/kotlinds/ai-plays-pokemon) (no LICENSE file — source available, not Open source) and run with Gradle, or use a release build. Bring your own ROM and TypeSafe key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full AI Plays Pokémon (kotlinds) guide](ai-plays-pokemon.md) · [Source](https://github.com/kotlinds/ai-plays-pokemon)

### Alethe (multi-agent coding desktop workspace with TypeSafe Jev voice-intent routing)

`Open source` · `Free source build` · `BYOK`

Local-first desktop app that runs Claude Code, Codex, Copilot and shells side by side. Voice intent routing goes through TypeSafe Jev (`src-tauri/src/jev.rs`) so spoken commands map to typed workspace actions.

**Jev's role:** Voice intent router: Jev classifies spoken intents into workspace actions via the native TypeSafe decisions client.

**Platform:** Desktop (Tauri); local-first multi-agent workspace.

**Product:** [github.com/Vnxcarvalho/Alethe-2.0](https://github.com/Vnxcarvalho/Alethe-2.0)

**Pricing / access:** Free source build (AGPL-3.0); TypeSafe key for Jev voice routing. Checked 2026-11-06. Source inspected; live app not run on the review host.

[Full Alethe (multi-agent coding desktop workspace with TypeSafe Jev voice-intent routing) guide](alethe.md) · [Source](https://github.com/Vnxcarvalho/Alethe-2.0)

### AlgorithVideo (open-source desktop video clipper with optional Jev clip review)

`Open source` · `Free` · `BYOK`

Open-source Electron desktop app that turns podcasts, interviews and streams into captioned short clips rendered on your own computer; an opt-in Jev review step, through OpenRouter's Decisions API, scores candidate moments from transcript excerpts.

**Jev's role:** Optional: Jev review is off by default in automatic clipping and always on in the Review & edit workflow; it answers typed questions about each candidate clip.

**Platform:** Windows x64, macOS (Apple silicon and Intel) and Linux x64 packages on GitHub Releases (v0.1.0 at review); unsigned, macOS not notarized.

**Product:** [github.com/algorithco/algorith-video](https://github.com/algorithco/algorith-video)

**Pricing / access:** Open source (MIT); free download. AI features use your own provider keys, stored in the OS secure storage. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full AlgorithVideo (open-source desktop video clipper with optional Jev clip review) guide](algorithvideo.md) · [Source](https://github.com/algorithco/algorith-video)

### Author Tools by Pawel Debik (Sublime Text plugin for fiction writers: Jev rates senses, show vs tell, mood and tension per paragraph)

`Open source` · `Free source build` · `BYOK`

Experimental Sublime Text plugin for novelists writing in Markdown. Jev rates each paragraph for the senses it uses, showing versus telling, "thisness" and tension (0–4), and picks a mood from a list you can replace; the results appear in the status bar and as colour marks drawn over the text, never written into the file. Selecting text sends nothing; scanning sends each paragraph once. The README estimates about $0.20 for a 300-page novel with Jev, and OpenAI's GPT-6 Luna Decisions can be chosen instead.

**Jev's role:** Rates each paragraph (senses, show vs tell, thisness, tension, mood) as typed scores and choices.

**Platform:** Sublime Text plugin (macOS, Windows, Linux).

**Product:** [github.com/pawel-debik/author-tools](https://github.com/pawel-debik/author-tools)

**Pricing / access:** Free source build (0BSD); BYOK OpenRouter costs, about $0.00006 per paragraph with Jev per the README. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Author Tools by Pawel Debik (Sublime Text plugin for fiction writers: Jev rates senses, show vs tell, mood and tension per paragraph) guide](author-tools.md) · [Source](https://github.com/pawel-debik/author-tools)

### Beam (Omarchy launcher with optional Jev intent search)

`Open source` · `Free`

One-box launcher plugin for Omarchy that launches apps, runs Omarchy menu actions, calculates and converts inline, and opens web searches and URLs; with an optional Jev key it also finds actions by meaning, so typing screen warmer finds Nightlight.

**Jev's role:** Optional: when typed text does not match an action by name, Jev picks the Omarchy action you most likely mean.

**Platform:** Linux desktop running Omarchy 4, installed with `omarchy plugin add`.

**Product:** [plugins.omarchy.org/plugin.html?id=dev.reuk.beam](https://plugins.omarchy.org/plugin.html?id=dev.reuk.beam)

**Pricing / access:** Open source (MIT); free to install from the Omarchy plugin directory or GitHub. Jev intent search uses your own TypeSafe key. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full Beam (Omarchy launcher with optional Jev intent search) guide](omarchy-beam.md) · [Source](https://github.com/RohitKaushal7/omarchy-beam)

### CareerSurge (free desktop app that finds job postings and applies for you locally, with Jev only picking among values it already found)

`Open source` · `Free source build` · `BYOK`

Local desktop app that searches Greenhouse, Lever and Ashby listings through your own Apify account, shows a batch to approve, and fills and submits each form in a headless Chromium. It does no captcha solving or made-up answers; Jev, if you add a key, only picks among values the app already found (resume parsing, label mapping, question classification), and anything unresolved waits in 'Needs you'.

**Jev's role:** Optional chooser among already-found values for resume parsing and form answers.

**Platform:** Desktop (macOS, Windows, Linux) via a local server and window.

**Product:** [github.com/Ben19001/applypulse-public](https://github.com/Ben19001/applypulse-public)

**Pricing / access:** Free source build (Apache-2.0); Apify runs bill your own Apify account and Jev uses your own TypeSafe key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full CareerSurge (free desktop app that finds job postings and applies for you locally, with Jev only picking among values it already found) guide](careersurge.md) · [Source](https://github.com/Ben19001/applypulse-public)

### Claude Code Trace (desktop, web and terminal viewer for Claude Code session logs with an optional Jev efficiency analysis)

`Open source` · `Free` · `BYOK`

Viewer for the session logs Claude Code keeps in `~/.claude/projects`: readable conversations with expandable tool calls and diffs, live tailing, session picker, and desktop (Tauri), web and terminal front ends. The optional efficiency analysis sends a redacted session summary to Jev after you confirm the exact payload and shows trace-linked findings such as repeated work, thrashing and recovery.

**Jev's role:** Optional efficiency analysis of a Claude Code session: typed Jev decisions over redacted windows of actions that become trace-linked findings.

**Platform:** macOS (Apple Silicon), Linux and Windows desktop app, plus web app and terminal UI

**Product:** [github.com/delexw/claude-code-trace](https://github.com/delexw/claude-code-trace)

**Pricing / access:** Free and open source (MIT) with no account; only the optional efficiency analysis needs your own Jev API key, billed by TypeSafe. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Claude Code Trace (desktop, web and terminal viewer for Claude Code session logs with an optional Jev efficiency analysis) guide](claude-code-trace.md) · [Source](https://github.com/delexw/claude-code-trace)

### Clef Airy Decisions API Tester by ajdunn2 (Mac and Windows app for building and sending Jev, Ollama and Cloudflare decision requests)

`Open source` · `Free` · `BYOK`

Desktop app for trying System One decision APIs without writing code: build a request from form fields or raw JSON, send it to TypeSafe Jev, a local Ollama decision model such as Clef, or Cloudflare Workers AI, and inspect the typed answers and probabilities. Saves calls and presets so you can rerun and compare them. Built with Laravel and NativePHP; signed installers for Apple Silicon, Intel Macs and Windows are on GitHub Releases (v1.2.1, 2026-12-03).

**Jev's role:** One of the backends the app sends your test requests to; it shows Jev's answers, probabilities and confidence.

**Platform:** macOS (Apple Silicon and Intel) and Windows desktop installers.

**Product:** [github.com/ajdunn2/clef-airy](https://github.com/ajdunn2/clef-airy)

**Pricing / access:** Free MIT app and installers; BYOK provider costs. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Clef Airy Decisions API Tester by ajdunn2 (Mac and Windows app for building and sending Jev, Ollama and Cloudflare decision requests) guide](clef-airy.md) · [Source](https://github.com/ajdunn2/clef-airy)

### Dazzi by NomaDamas (Finder-style desktop file manager that answers questions about your files with citations, powered by AutoRAG and Jev)

`Source available` · `Freemium` · `Commercial`

Desktop file manager for macOS and Windows built on the AutoRAG librarian: browse files, preview with Space, find duplicates and version stacks, and ask questions across documents, chats and mail with every answer citing its source. The librarian's Jev decisions (query routing, citation and evidence checks) run on Dazzi's managed models or on your own provider key.

**Jev's role:** Through the bundled AutoRAG librarian, Jev routes each question and judges whether cited excerpts are relevant and supported before an answer is shown.

**Platform:** macOS (Apple silicon DMG) and Windows (x64 installer).

**Product:** [dazziapp.com/](https://dazziapp.com/)

**Pricing / access:** Freemium: Free ($0, small credit allowance covering chat, embeddings, reranking and Jev), Air $4/mo, Pro $20/mo and Max $200/mo per [dazziapp.com](https://dazziapp.com/); or connect your own provider key and pay the provider. Checked 2026-11-25. Source inspected; live app not run on the review host.

[Full Dazzi by NomaDamas (Finder-style desktop file manager that answers questions about your files with citations, powered by AutoRAG and Jev) guide](dazzi.md) · [Source](https://github.com/NomaDamas/AutoRAG-app)

### Desktop Assistant by Neuronection (system-tray AI launcher whose optional decision layer uses Jev to dispatch short commands straight to tools)

`Open source` · `Free` · `BYOK`

Electron launcher that lives in the system tray: global hotkey, streaming chat with many providers (or local Ollama), voice input, PDF and screen attachments, tool apps and local-only history. Its optional decision layer runs before the chat model: a decision model assigned per capability slot (tool dispatch, yes/no gate, choice, score) sends short commands straight to a tool and also powers voice auto-send, prompt-armed auto-speak, custom rules and live-conversation interruption. The one decision transport that ships is TypeSafe System One, used directly or through OpenRouter's Jev route.

**Jev's role:** Optional decision layer: Jev picks the tool and closed-set arguments for short commands and answers yes/no gates for voice features.

**Platform:** Windows, macOS (Intel and Apple Silicon) and Linux (AppImage, deb); installers on GitHub Releases

**Product:** [neuronection.com](https://neuronection.com)

**Pricing / access:** Free download (Apache-2.0, installers on GitHub Releases). You pay your chat provider and TypeSafe or OpenRouter for your own calls. Checked 2026-11-16. Source inspected; live app not run on the review host.

[Full Desktop Assistant by Neuronection (system-tray AI launcher whose optional decision layer uses Jev to dispatch short commands straight to tools) guide](desktop-assistant-neuronection.md) · [Source](https://github.com/neuronection/desktop-assistant)

### Domios by Andrey Kovalev (desktop workspace that runs Claude Code, Codex and other agents as one team, with Jev ranking shared memory)

`Open source` · `Freemium` · `Commercial` · `BYOK`

A Tauri desktop app for macOS, Windows and Linux that runs Claude Code, Codex, OpenCode, Cursor, Aider and ACP agents side by side with your shells. A Planner scopes tasks, Workers take them and an Orchestrator reviews the evidence before a task closes; local memory keeps facts, decisions and skills across sessions, and a private mesh lets you reach agents on other machines or reply from Telegram.

**Jev's role:** Optional: the Supporter Agent uses Jev to rerank memory and documentation candidates by how much each helps with the current question and to surface context; Domios works without it.

**Platform:** Desktop (Tauri v2 with a Rust host and React UI) on macOS Apple Silicon, Windows x64 and Linux x64.

**Product:** [domios.dev](https://domios.dev)

**Pricing / access:** Free download and AGPL-3.0 source; the app has a Pro subscription (`domios account upgrade pro`) with plan limits on workspaces, Teams and tabs. Pro pricing was not verified ([account and subscription docs](https://github.com/domios-dev/domios/blob/256431d544651fd50a3891fcef58caaa4ba83b39/prod-docs/ACCOUNT.md), [website](https://domios.dev)). Jev is optional and uses your own TypeSafe key. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full Domios by Andrey Kovalev (desktop workspace that runs Claude Code, Codex and other agents as one team, with Jev ranking shared memory) guide](domios.md) · [Source](https://github.com/domios-dev/domios)

### dotpals

`Open source` · `Free` · `BYOK`

Desktop pal and notch that shows what coding agents (Claude Code, Codex and others) actually did: test results read from the output, faked passes caught, and Claude Code sent back to fix what it broke. An opt-in double-check sends unclear test runs to TypeSafe Jev (through `@typesafe-ai/sdk`) or to a local Laya model.

**Access:** install with `npx dotpals@latest setup` ([MIT source](https://github.com/Rikinshah787/dotpals)). No fee; the optional Cloud check needs your own TypeSafe API key (usage billed by TypeSafe). Source inspected; app not run on the review host.

[Full dotpals guide](dotpals.md) · [Source](https://github.com/Rikinshah787/dotpals)

### Elefante (desktop multi-agent workspace with an API hub and browser harness, where Jev can route channel messages)

`Open source` · `Free source build` · `BYOK`

Electron workspace (bilingual English/Portuguese README) for running many AI agents on any engine, from OpenRouter, DeepSeek, Ollama, Groq, OpenAI and Anthropic to CLI harnesses such as Claude Code and Codex, with a native API hub and browser harness. Jev is an optional router that decides which agent takes a message.

**Jev's role:** Optional router that picks which agent takes a message.

**Platform:** Windows, macOS and Linux (built from source).

**Product:** [github.com/vncsrmro/elefante](https://github.com/vncsrmro/elefante)

**Pricing / access:** Free source build (Apache-2.0); you supply your own model and TypeSafe keys. Checked 2026-11-02. Source inspected; live app not run on the review host.

[Full Elefante (desktop multi-agent workspace with an API hub and browser harness, where Jev can route channel messages) guide](elefante.md) · [Source](https://github.com/vncsrmro/elefante)

### extynt (After Effects plugin and MCP server: plain-language motion design with optional Jev checks)

`Open source` · `Free`

Native After Effects plugin for macOS and Windows: describe a motion-design change in plain language, a model proposes a typed plan, and extynt validates, previews, applies it in one undo group and verifies the result; Claude Code and Codex can drive the same project over MCP, and small closed questions can optionally be answered by Jev when it is confident.

**Jev's role:** Optional decision model for small closed questions (which effect was named, is the job finished); deterministic code answers by default.

**Platform:** macOS and Windows; After Effects 25 and 26; signed installers on GitHub Releases (0.1.0, early).

**Product:** [github.com/extynt-plugin/extynt/releases](https://github.com/extynt-plugin/extynt/releases)

**Pricing / access:** Open source (MIT); signed installers are a free download. Model and optional Jev usage is billed by your providers. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full extynt (After Effects plugin and MCP server: plain-language motion design with optional Jev checks) guide](extynt.md) · [Source](https://github.com/extynt-plugin/extynt)

### Facet

`Open source` · `Free source build` · `BYOK`

Photo culling and sorting app for photographers: an AI model checks every photo against built-in and your own labels (blurry, eyes closed, the couple kissing), faces are grouped locally, and you filter and sort into folders with undo. Jev or OpenAI vision can be chosen.

**Jev's role:** Jev scores each photo against your labels and can search for people by reference faces.

**Platform:** macOS and Windows (source launchers)

**Product:** [github.com/ceelnok/facet-photo](https://github.com/ceelnok/facet-photo)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Facet guide](facet-photo.md) · [Source](https://github.com/ceelnok/facet-photo)

### focuslog (study-time tracker for Hyprland and Omarchy that can ask Jev whether a window supports your goal)

`Open source` · `Free source build` · `BYOK`

Local study and time-use tracker for Hyprland: it samples the focused window every few seconds, labels activity as study, waste or neutral with local rules and optionally Jev, and shows totals in a loopback dashboard and an Omarchy bar widget.

**Jev's role:** Classifies unresolved windows as study, waste or neutral against your goal.

**Platform:** Linux, Hyprland / Omarchy.

**Product:** [github.com/piyush97/focuslog](https://github.com/piyush97/focuslog)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full focuslog (study-time tracker for Hyprland and Omarchy that can ask Jev whether a window supports your goal) guide](focuslog.md) · [Source](https://github.com/piyush97/focuslog)

### Frontier (desktop coding-agent harness that routes each turn with a Jev classifier)

`Source available` · `Free source build` · `BYOK`

Desktop workspace where one conversation about a project folder can be answered by Claude Code, Codex, Gemini or OpenCode; Adaptive mode uses TypeSafe as the classifier that picks the cheapest capable agent per message.

**Jev's role:** Jev classifies each message's needs so Adaptive mode can route it to the cheapest capable agent.

**Platform:** Windows and Linux (GitHub release builds: setup.exe, AppImage, .deb; v0.27.78 at review) or source build

**Product:** [github.com/SecondStageTurbine/FrontierHarness](https://github.com/SecondStageTurbine/FrontierHarness)

**Pricing / access:** Free download/source; no license file on the reviewed commit. Agent subscriptions and TypeSafe usage are separate. Checked 2026-11-10. Source inspected; live app not run on the review host.

[Full Frontier (desktop coding-agent harness that routes each turn with a Jev classifier) guide](frontier-harness-adaptive.md) · [Source](https://github.com/SecondStageTurbine/FrontierHarness)

### GenOffice (open-source AI office suite whose file search can be reranked by Jev)

`Open source` · `Free` · `BYOK`

Free, open-source desktop office suite for Word, Excel, PowerPoint, PDF, Markdown and HTML files with a built-in AI panel, plus a `genoffice` CLI and agent skill so Claude Code, Codex and Cursor can edit real .docx/.xlsx/.pptx files locally. Its home-screen file search can switch on Jev reranking, which reads excerpts of the top 20 local hits and moves the document that actually answers the query to the top.

**Jev's role:** Optional reranker for local file search: one calibrated 0-2 relevance score per document excerpt.

**Platform:** macOS 11+, Windows 10+ (x64 and Arm) and Linux x86_64 installers from GitHub Releases.

**Product:** [genoffice.ai/](https://genoffice.ai/)

**Pricing / access:** Open source (Apache-2.0); free download. Bring your own model keys; Jev reranking is billed to your OpenRouter or TypeSafe key. Checked 2026-10-28. Source inspected; live app not run on the review host.

[Full GenOffice (open-source AI office suite whose file search can be reranked by Jev) guide](genoffice.md) · [Source](https://github.com/genspark-ai/genoffice)

### Goutoujunshi Jev Chat

`Open source` · `Free source build` · `BYOK`

WeChat companion (Mac source preview + Windows preview ZIP): OCR the chat, optional TypeSafe Jev strategy judgment, ranked reply drafts—you always send.

**Access:** download [GitHub Releases](https://github.com/shengjidaguai-china/goutoujunshi-jev-chat/releases/latest) or build the [MIT source](https://github.com/shengjidaguai-china/goutoujunshi-jev-chat). DeepSeek (or compatible) for drafts; optional TypeSafe Jev key. No app purchase fee; provider usage separate. Windows device validation still pending upstream. Source inspected; GUI/OCR/live not run on the Linux review host.

[Full Goutoujunshi Jev Chat guide](goutoujunshi-jev-chat.md) · [Source](https://github.com/shengjidaguai-china/goutoujunshi-jev-chat)

### Jev Companion (read-only WeChat conversation companion with typed Jev judgments)

`Open source` · `Free source build` · `BYOK`

Native macOS and Windows companion that reads the text of the current WeChat window (or pasted text) and places Jev judgment cards under each message: communication needs, next actions and conversation tension, plus optional reply drafts from a local OpenAI-compatible model; it never sends messages.

**Jev's role:** Core: Jev Noul, Choice and Score questions produce the judgment cards; an optional separate model writes reply drafts.

**Platform:** macOS (app 0.3.1) and Windows preview (0.4.1); build from source.

**Product:** [github.com/jimmy1340/jev-companion](https://github.com/jimmy1340/jev-companion)

**Pricing / access:** Open source (MIT); free source build. Jev calls use your own TypeSafe key. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Jev Companion (read-only WeChat conversation companion with typed Jev judgments) guide](jev-companion.md) · [Source](https://github.com/jimmy1340/jev-companion)

### Jev Linux (voice desktop controller)

`Open source` · `Free source build` · `BYOK`

Voice controller for Ubuntu: local Moonshine speech recognition, a Gemini planner that splits your command into steps, and Jev choosing the desktop action for each step (open apps and sites, click, type, scroll, create notes).

**Jev's role:** Jev picks the desktop action for each planned step from a bounded set of operations.

**Platform:** Ubuntu Linux (source build)

**Product:** [github.com/musagithub1/Browser_use](https://github.com/musagithub1/Browser_use)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jev Linux (voice desktop controller) guide](jev-linux-voice.md) · [Source](https://github.com/musagithub1/Browser_use)

### Jev Sheets (OpenHarness)

`Open source` · `Free source build` · `BYOK`

OpenHarness desktop sheet pane: TypeSafe Jev answers typed `noul` / `choice` / `score` column headers for every row, with confidence, review gates, and Question Lab wording trials.

**Access:** [download OpenHarness](https://harness.autonomous.ai/desktop) for macOS or Linux (or build the [MIT source](https://github.com/autonomous-ai/openharness)), then open the bundled Jev Sheets harness from the Store. No app purchase fee observed on the download page (checked 2026-09-24); live answers need a TypeSafe, OpenRouter, or Cloudflare key (BYOK). Offline practice works without a key (word-matching only). Source and harness README inspected; desktop install and live Jev not run on the review host. Lists **Jev Sheets only**, not other OpenHarness DSHs.

[Full Jev Sheets guide](jev-sheets.md) · [Source](https://github.com/autonomous-ai/openharness) · [Product homepage](https://harness.autonomous.ai/desktop)

### JevClean

`Open source` · `Free source build` · `BYOK`

Local IMAP mail organizer: write natural-language rules (one action each), Jev judges every message against them, and you review and confirm delete, archive, move, spam or flag actions with undo.

**Jev's role:** Jev judges each email against your natural-language rules; code gates and executes confirmed actions.

**Platform:** Desktop (macOS Apple Silicon package; source build on macOS, Windows, Linux)

**Product:** [github.com/sufferfml/JevClean](https://github.com/sufferfml/JevClean)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JevClean guide](jevclean.md) · [Source](https://github.com/sufferfml/JevClean)

### JevDash

`Open source` · `Free source build` · `BYOK`

100% clean-room 2D platformer for benchmarking TypeSafe Jev in real-time control at 60 FPS. Mock decision engine works without keys; live path can use Vercel AI Gateway.

**Access:** Clone the [MIT source](https://github.com/Sunwood-ai-labs/jevdash) and follow README (Pygame). Mock mode needs no key; live Jev/Gateway is BYOK. No app purchase fee. Docs: [jevdash site](https://sunwood-ai-labs.github.io/jevdash/). Source inspected; live gameplay not run on the Linux review host.

[Full JevDash guide](jevdash.md) · [Source](https://github.com/Sunwood-ai-labs/jevdash)

### JevRadar (local-first Windows desktop radar for market sentiment and context, classified with Jev)

`Open source` · `Free source build` · `BYOK`

Tauri desktop app (Portuguese UI, bilingual setup) that combines public content from RSS, Reddit and optional X with Jev's typed classifications and real market series, to show shifts in attention and measure what happened after past signals. It does not recommend trades or execute orders.

**Jev's role:** Typed classification of each content item (asset, sentiment, relevance, hype).

**Platform:** Windows (alpha); built from source.

**Product:** [github.com/PedroReoli/JevRadar](https://github.com/PedroReoli/JevRadar)

**Pricing / access:** Free source build (Apache-2.0); Jev and data providers use your own keys. Checked 2026-11-02. Source inspected; live app not run on the review host.

[Full JevRadar (local-first Windows desktop radar for market sentiment and context, classified with Jev) guide](jevradar.md) · [Source](https://github.com/PedroReoli/JevRadar)

### JEVsnap

`Open source` · `Free source build` · `BYOK`

Screenshot hotkey that blacks out secrets and personal information (API keys, tokens, emails, phone numbers, names, internal hostnames, QR codes) before the image reaches your clipboard; on-device OCR and local rules first, with optional Jev text and Box checks.

**Jev's role:** Optional Jev text and Box checks find sensitive words and regions that local rules miss.

**Platform:** macOS, Linux and Windows (source builds)

**Product:** [github.com/brainstormity/jevsnap](https://github.com/brainstormity/jevsnap)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JEVsnap guide](jevsnap.md) · [Source](https://github.com/brainstormity/jevsnap)

### Juggler (coding-agent workbench with Jev as its decision model)

`Open source` · `Free` · `BYOK`

Visual workbench for AI coding agents, with tree-shaped sessions and inspectable model calls; you can pick Jev as the decision model that answers yes/no, choice and score questions such as Auto-approve's review of a parked tool call.

**Jev's role:** Optional decision model for yes/no, choice and score checks such as auto-approve reviews of tool calls.

**Platform:** macOS, Windows and Linux desktop app; server mode opens in a browser

**Product:** [juggler.studio](https://juggler.studio)

**Pricing / access:** Free download (AGPL-3.0); bring your own provider subscriptions or keys and a TypeSafe key for Jev. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full Juggler (coding-agent workbench with Jev as its decision model) guide](juggler-jev-decisions.md) · [Source](https://github.com/juggler-ai/juggler)

### Laser (Omarchy focus mode)

`Open source` · `Free` · `BYOK`

AI focus mode for Omarchy / Hyprland on Linux: you declare a task, and Laser judges each screen against it with TypeSafe Jev (about half a second per check), escalating from a red dot to a nudge, a red screen edge and a haze over the distracting window; screenshots are OCR'd on device and only text (per privacy level) is sent.

**Access:** install the free [MIT plugin](https://github.com/iYassr/omarchy-laser) and bring your own TypeSafe key. Source inspected; app not run on the review host.

[Full Laser (Omarchy focus mode) guide](omarchy-laser.md) · [Source](https://github.com/iYassr/omarchy-laser)

### mbc2

`Open source` · `Free source build` · `BYOK`

Self-hosted Rust GUI and CLI video censor and auto-cutter that scores video frames with Jev (`typesafe/jev-1.16` default) and trims flagged shots with FFmpeg.

**Jev's role:** Evaluates plain-English scene rules on sampled video frames (defaults to `typesafe/jev-1.16` via OpenRouter, with direct TypeSafe `jev-latest` and optional Google Gemini Decision 2).

**Platform:** Windows, macOS, and Linux (prebuilt releases or Cargo build)

**Product:** [github.com/Khalil-Alturk/mbc2](https://github.com/Khalil-Alturk/mbc2)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full mbc2 guide](mbc2.md) · [Source](https://github.com/Khalil-Alturk/mbc2)

### Modex

`Open source` · `Free source build` · `BYOK`

Open Codex-App–style desktop coding agent (Electron+React) driving Claude Code/Codex CLIs; optional TypeSafe Jev Auto routing picks model/effort per turn.

**Access:** Build from the [MIT source](https://github.com/TypeSafeAI/modex). No app purchase fee. Optional TypeSafe key for Auto routing (OS keychain); Claude/Codex keep their own logins/costs. Source inspected; desktop/live paths not run on the Linux review host.

[Full Modex guide](modex.md) · [Source](https://github.com/TypeSafeAI/modex)

### Nudge by Mekdim Dereje (voice or text computer control for people with limited dexterity, with Jev choosing each next control)

`Open source` · `Free source build` · `BYOK`

Accessibility assistant for macOS and Windows, built at StormHacks 2026, for people with tremor, repetitive strain injuries, low vision or limited dexterity. You say or type what you want (for example, download your October bank statement); Nudge reads the app's accessibility controls, Jev chooses the next control, and a large on-screen cursor carries the action out. It asks you to pick between uncertain options, asks approval before sensitive actions, drafts text with Gemini for you to edit, and has an optional local vision fallback for controls an app does not expose. An offline demo runs without keys.

**Jev's role:** Chooses the next control to act on from the app's readable controls at each step; drafting is done by Gemini.

**Platform:** macOS and Windows desktop, run from source with uv (prototype).

**Product:** [github.com/mekdimd/nudge](https://github.com/mekdimd/nudge)

**Pricing / access:** Free source build (MIT); you pay TypeSafe and Google for your own API usage. Checked 2026-11-19. Source inspected; live app not run on the review host.

[Full Nudge by Mekdim Dereje (voice or text computer control for people with limited dexterity, with Jev choosing each next control) guide](nudge-mekdimd.md) · [Source](https://github.com/mekdimd/nudge)

### Nudge for Omarchy

`Open source` · `Free source build` · `BYOK`

Omarchy (Hyprland) launcher plugin: describe what you need in plain words and Jev routes it to a reviewed safe desktop operation (night light, brightness, volume, folders, settings panels, reminders, shortcut lookup) or shows a preview and manual guidance for anything else.

**Jev's role:** Jev routes a plain-language request to a command group, a command and bounded arguments.

**Platform:** Linux (Omarchy / Hyprland)

**Product:** [github.com/cozidian/omarchy-jev](https://github.com/cozidian/omarchy-jev)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Nudge for Omarchy guide](nudge-omarchy.md) · [Source](https://github.com/cozidian/omarchy-jev)

### omarchy-mouse-sacrifice

`Open source` · `Free source build` · `BYOK`

Omarchy (Hyprland) plugin: move the pointer into the bottom-right corner and a card offers up to five keyboard shortcuts that fit what is on screen, ranked by TypeSafe Jev from a list built in code (focused app, workspace windows, bar widgets, recent use, your real Hyprland binds and press counts); no screenshots or typed text are sent.

**Access:** install from the [MIT source](https://github.com/ignotas/omarchy-mouse-sacrifice) with `omarchy plugin add`. No app fee; requires your own TypeSafe key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full omarchy-mouse-sacrifice guide](omarchy-mouse-sacrifice.md) · [Source](https://github.com/ignotas/omarchy-mouse-sacrifice)

### OneClip by Jan M. (local AI video clipper where Jev scores candidate clips for hook strength before rendering vertical shorts)

`Open source` · `Free source build` · `BYOK`

Transcribes a long video locally, cuts sentence-aligned candidate clips, asks Jev for six scores, a context check and a hook type per clip, ranks them, has an AI planner (or a template) plan the edit, and renders 1080x1920 MP4s with word-by-word captions via Remotion or FFmpeg.

**Jev's role:** Jev scores each candidate clip (six dimensions, context, hook type); OneClip ranks, penalises and de-duplicates from those answers.

**Platform:** Local web app (Next.js) and media worker; tested on Windows 11, macOS/Linux untested end to end per the README.

**Product:** [github.com/janmm97/oneclip](https://github.com/janmm97/oneclip)

**Pricing / access:** Free MIT source build that runs locally; requires a free One account (withone.ai) plus your own TypeSafe account, billed at about 34k Jev tokens per video by the author's estimate; OpenRouter edit plans optional. Checked 2026-11-24. Source inspected; live app not run on the review host.

[Full OneClip by Jan M. (local AI video clipper where Jev scores candidate clips for hook strength before rendering vertical shorts) guide](oneclip.md) · [Source](https://github.com/janmm97/oneclip)

### OpenMausBot (desktop chat app for a team of AI agent bots, with Jev picking which bot answers)

`Open source` · `Free` · `BYOK`

Electron desktop app for macOS, Windows and Ubuntu where each bot in a chat-style sidebar is a local Claude Code, Codex or Grok CLI agent with its own personality, model, computer and connected apps. With a decision model enabled, rooms set to Auto send each un-mentioned message to Jev, which picks the bot that should answer in a few hundred milliseconds; the room's lead bot answers whenever the decision model is off, slow or unsure.

**Jev's role:** Picks which bot in an Auto room should answer each message that does not mention one.

**Platform:** macOS (Apple silicon and Intel), Windows x64 and Ubuntu desktop installers from GitHub releases (v0.1.134, 2026-10-30).

**Product:** [www.openmausbot.com/](https://www.openmausbot.com/)

**Pricing / access:** Desktop app free (Apache-2.0); you bring your own agent CLI subscriptions and TypeSafe/OpenRouter key. An optional paid Cloud plan and an Enterprise license for `enterprise/` features exist. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full OpenMausBot (desktop chat app for a team of AI agent bots, with Jev picking which bot answers) guide](openmausbot.md) · [Source](https://github.com/milind-soni/OpenMausBot)

### OS1 by Nicholas Vasilescu (Her-inspired voice-first desktop assistant where Jev decides what to show and routes each turn)

`Open source` · `Free source build` · `BYOK`

An experimental voice-first personal assistant: an Electron and Three.js desktop client, a FastAPI orchestrator, a LiveKit voice stack with Fish Audio voices, and a Hermes background agent on a cloud VM. The screen stays quiet while you talk, and Jev decides when a card, inbox or other surface is worth showing (with anti-flicker hysteresis). Risky actions use an undo queue or read-back confirmation.

**Jev's role:** Optional ~100 ms System One judgments: the UI Director picks which surface to show, mood and triage, and the turn router decides how each voice turn is handled; every caller still works when Jev is off or times out.

**Platform:** Desktop (Electron, developed on macOS) plus local Python services; optional cloud VM on Orgo.

**Product:** [github.com/nickvasilescu/os1-her](https://github.com/nickvasilescu/os1-her)

**Pricing / access:** Free source build under MIT; you bring keys for Anthropic, LiveKit Cloud and Fish Audio (required) and optionally TypeSafe, Composio and Orgo, and pay those providers. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full OS1 by Nicholas Vasilescu (Her-inspired voice-first desktop assistant where Jev decides what to show and routes each turn) guide](os1-her.md) · [Source](https://github.com/nickvasilescu/os1-her)

### PandaCode (native desktop workspace for many coding-agent CLIs with an optional, off-by-default Jev add-on for work review, project rules, context search and worker choice)

`Source available` · `Free` · `BYOK`

Tauri desktop workspace that runs Claude Code, Codex, OpenCode, Pi and many other coding CLIs side by side with projects, Git, a terminal and a browser. The optional Jev add-on (off by default) adds advisory work review, project-rule checks on saved diffs, context excerpts and worker suggestions, plus browser testing; everything works without it.

**Jev's role:** Optional advisory checks (work review, project rules, context search, worker choice) from typed Jev decisions over local evidence.

**Platform:** macOS, Windows and Linux desktop app (release installers or source build)

**Product:** [github.com/aicodeking/pandacode](https://github.com/aicodeking/pandacode)

**Pricing / access:** Free per the README (no account, license key or telemetry); the license is MIT plus a requirement that public or commercial forks say they are forks of PandaCode, so it is tagged source available. Jev calls are billed on your key. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full PandaCode (native desktop workspace for many coding-agent CLIs with an optional, off-by-default Jev add-on for work review, project rules, context search and worker choice) guide](pandacode.md) · [Source](https://github.com/aicodeking/pandacode)

### Prompt Check (live overlay that grades the prompt you type into the Claude app and suggests an effort level, using Jev)

`Source available` · `Free source build` · `BYOK`

Mac and Windows overlay that sits above the Claude desktop app's message box and, as you type, has Jev decide whether the message is a task, follow-up, reply or question, grade it, list what is missing and suggest the effort level to run it at; a side window works with any app.

**Jev's role:** Jev classifies each draft (task, follow-up, reply or question), grades clarity and missing parts, and picks a suggested effort level.

**Platform:** macOS and Windows (source launchers); Windows path untested by the author; no packaged release verified

**Product:** [github.com/jjlinucb/prompt-check](https://github.com/jjlinucb/prompt-check)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Prompt Check (live overlay that grades the prompt you type into the Claude app and suggests an effort level, using Jev) guide](prompt-check-claude.md) · [Source](https://github.com/jjlinucb/prompt-check)

### Rook (open-source desktop app where named AI agents work as a team in channels and ask your approval first, with an optional Jev approval reviewer)

`Open source` · `Free` · `BYOK`

Open-source desktop app that gives AI agents a job, tools and a conversation each, lets them hand work to each other in channels and squads, and stops for your yes before sensitive actions. Its optional Auto Review can let a decision model answer approval requests: a `jev` provider calls TypeSafe System One directly, or `typesafe/jev-1.14` can be used through an OpenRouter connection, and below a confidence floor (default 0.5) it asks you instead.

**Jev's role:** Optional Auto Review verifier that can pass or escalate agent approval requests using typed Jev decisions with a confidence floor.

**Platform:** macOS, Windows and Linux desktop app (release installer or source build)

**Product:** [rookup.run](https://rookup.run)

**Pricing / access:** The README describes the local desktop edition as free and open source (Apache-2.0) with no account; model and Jev calls are billed by your own providers. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Rook (open-source desktop app where named AI agents work as a team in channels and ask your approval first, with an optional Jev approval reviewer) guide](rook.md) · [Source](https://github.com/corvo-technology/rook)

### Sayhop

`Open source` · `Free source build` · `BYOK`

Voice-controlled desktop assistant for Linux and macOS where TypeSafe Jev chooses which on-screen element to click or type into.

**Jev's role:** Central feature. Sayhop's default decision model is typesafe/jev-1.16 through OpenRouter; Jev picks an element or a reason not to act and rates risky buttons. Other models transcribe speech, read screenshots and plan when Jev is unsure.

**Platform:** Linux with niri, sway or Hyprland on Wayland, and macOS 15+ on Apple silicon; early-stage software built from source; English and Spanish.

**Pricing / access:** Free to build from source (MIT). Models run at remote providers by default; provide your own OpenRouter key or another supported provider and pay for usage. Checked 2026-12-29. License: MIT.

[Full Sayhop guide](sayhop.md) · [Source](https://github.com/lothesito/sayhop)

### Scene Finder

`Free` · `Source available` · `BYOK`

Desktop app for finding a moment in a movie you can only describe: it samples frames from your MKV or MP4, asks Jev which ones match, lets you play the hits, then trim and save an MP4 clip.

**Jev's role:** Jev judges which sampled frames match your scene description.

**Platform:** macOS (Apple silicon), Windows x64, Linux x64

**Product:** [github.com/EmmyMay/scene-finder/releases](https://github.com/EmmyMay/scene-finder/releases)

**Pricing / access:** Free beta downloads; you pay your own Jev/TypeSafe usage. No open-source license on the reviewed commit. Checked 2026-10-17. Source inspected; live app not run on the review host.

[Full Scene Finder guide](scene-finder.md) · [Source](https://github.com/EmmyMay/scene-finder)

### Sift (Gmail inbox cleaner)

`Open source` · `Free source build` · `BYOK`

Desktop app for clearing a busy Gmail inbox from the keyboard; it groups unread mail by sender and can sort messages into categories with Jev, Claude or local Ollama models.

**Jev's role:** Optional sorting: when Jev is chosen as the engine, it sorts unread messages into categories from your rules. Archiving, labeling and unsubscribing are done by the app after you confirm.

**Platform:** macOS, Windows and Linux (Electron). No release download yet; build from source or use CI builds.

**Pricing / access:** Free source build (MIT). Jev sorting needs your own TypeSafe key and TypeSafe charges per use; Claude and local Ollama engines are alternatives. Checked 2026-12-26. License: MIT.

[Full Sift (Gmail inbox cleaner) guide](sift-gmail.md) · [Source](https://github.com/synmux/sift)

### SmartRSSReader by Dylan Festa (desktop RSS reader that ranks new journal papers against your criteria with Jev)

`Open source` · `Free` · `BYOK`

Local desktop app (Tauri v2) for scientific feeds: pick the RSS feeds of the journals and preprint servers you follow, define any number of positive and negative criteria, and Jev scores each new paper's title and abstract against them for a combined relevance ranking. Papers already scored are remembered, so you never pay twice, and changing a criterion's weight re-ranks the feed offline. Pre-built installers for Windows, macOS and Linux. Alpha.

**Jev's role:** Answers yes/no and rubric questions for each paper against each of your criteria; the app combines the probabilities into a ranking.

**Platform:** Windows, macOS (Apple Silicon and Intel) and Linux; unsigned alpha builds

**Product:** [github.com/dylanfesta/RSS-Sci-Jev-Reader/releases/latest](https://github.com/dylanfesta/RSS-Sci-Jev-Reader/releases/latest)

**Pricing / access:** Free download and CC0 source; Jev calls are billed to your own OpenRouter key. Checked 2026-11-18. Source inspected; live app not run on the review host.

[Full SmartRSSReader by Dylan Festa (desktop RSS reader that ranks new journal papers against your criteria with Jev) guide](smartrssreader.md) · [Source](https://github.com/dylanfesta/RSS-Sci-Jev-Reader)

### Speech Craft

`Open source` · `Free` · `BYOK`

Voxel sandbox game where you change the world by talking or typing to Pip, a lantern-robot helper; Jev is the first decider that turns what you say into building actions.

**Jev's role:** Pip's helper asks Jev (TypeSafe's decision model) first to decide what a spoken or typed request means; a Hugging Face chat model and rules follow when Jev is unavailable or unsure. Code carries out the chosen action in the world.

**Platform:** Windows installer, or run from source; invite-only browser play at jf4.dev/speech-craft for friends of a host.

**Pricing / access:** Free to play (GPL-3.0). Smarter Pip needs your own TypeSafe key and a Hugging Face token; daily limits cap calls (defaults: 3,000 Jev calls and 500 chat-model calls). Checked 2026-12-26. License: GPL-3.0.

[Full Speech Craft guide](speech-craft.md) · [Source](https://github.com/joeflack4/speech-craft)

### Steer

`Open source` · `Free source build` · `BYOK`

Voice-driven computer-use agent for Linux shown as a small pill near the top of the screen; Jev reads the running transcript, flags requests, and turns speech into typed changes to the task list.

**Jev's role:** Jev flags stretches of speech that may be requests and judges whether each is a detail about an existing task, new work, a command to Steer, or talk; it also links speech to tasks. A Claude-driven worker carries out the tasks.

**Platform:** Linux desktop; built from source with Rust (cargo).

**Pricing / access:** Free source build (MIT). Needs your own Modulate and TypeSafe keys, plus a Claude plan for the worker. Checked 2026-12-26. License: MIT.

[Full Steer guide](steer-linux.md) · [Source](https://github.com/motionharvest/steer)

### Stillwatch

`Open source` · `Free source build` · `BYOK`

Notification guardian that saves every notification locally and, in AI mode, uses TypeSafe Jev (via NanoGPT's Decisions API) to decide what needs you now with persistent modals.

**Jev's role:** Typed Jev choices classify each new notification's importance and severity; code handles cooldowns, history and cross-device sync.

**Platform:** Linux desktop (Python, GTK 4/libadwaita) · Android companion (early alpha)

**Product:** [github.com/difflabai/stillwatch#readme](https://github.com/difflabai/stillwatch#readme)

**Pricing / access:** Free MIT source; AI mode bills NanoGPT/TypeSafe usage to your key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Stillwatch guide](stillwatch.md) · [Source](https://github.com/difflabai/stillwatch)

### Synax

`Open source` · `Free` · `BYOK`

Open-source local workspace for coding agents and codebase docs (agent chats, files, diffs, terminal) whose Electron app offers optional Jev-assisted Computer Use: with a TypeSafe key (or OpenRouter), Jev picks bounded semantic actions for the app-hosted Cua Driver instead of the default Direct Cua strategy.

**Access:** download a free desktop build from [GitHub Releases](https://github.com/coldmint9/Synax/releases/latest) or build the [Apache-2.0 source](https://github.com/coldmint9/Synax). Jev-assisted Computer Use is opt-in and uses your own TypeSafe or OpenRouter key. Source inspected; app not run on the review host.

[Full Synax guide](synax.md) · [Source](https://github.com/coldmint9/Synax)

### Text-To-VRMA

`Open source` · `Free` · `BYOK`

Text-to-motion app for VRM avatars: type a line such as "jump for joy" and it generates a `.vrma` animation with facial expressions, previews it on your VRM model, and exports VRMA, GIF or video. Since v1.1.9 an optional Jev pass analyses the text's emotion, gaze, energy and tempo and feeds those typed results into motion generation.

**Access:** free Windows portable zip on [Releases](https://github.com/Kirakun0328/text-to-vrma/releases/latest) or build the [MIT source](https://github.com/Kirakun0328/text-to-vrma) (`npm run dev`). Optional Jev analysis needs your own TypeSafe key (usage billed by TypeSafe); motion via local ARDY or your own LLM key. Source inspected; app not run on the review host.

[Full Text-To-VRMA guide](text-to-vrma.md) · [Source](https://github.com/Kirakun0328/text-to-vrma)

### UE Box (Unreal Editor agent with a Jev judge role)

`Open source` · `Free` · `BYOK`

Open-source AI agent that operates the Unreal Editor (levels, blueprints, materials, C++), with a structured judge provider for TypeSafe Jev that drives goal-mode autoplay steps and visual checks.

**Jev's role:** Jev is the judge model for autoplay goal steps and screenshot visual checks.

**Platform:** Windows desktop app; macOS and Linux from source

**Product:** [uebox.ai/en](https://uebox.ai/en)

**Pricing / access:** Free download (Apache-2.0); bring your own model and TypeSafe keys. Hosted pricing not checked. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full UE Box (Unreal Editor agent with a Jev judge role) guide](uebox-jev-judge.md) · [Source](https://github.com/ueboxai/uebox)

### Verdikt (decision-qa) by chkalofff (a local web app for asking typed questions about documents across Jev and local decision models side by side)

`Source available` · `Free` · `BYOK`

A Russian-language app (Вердикт) for putting structured decision questions (yes/no, choice, score) to documents and batches of files and getting probability distributions back. Several models run at once and their answers are compared: local LLMs via SGLang's `/v1/decisions`, Cloudflare Clef MLX conversions and a small Laya GGUF model on `/v1/systemone`, and cloud Jev from TypeSafe, which also takes image questions through a separate adapter. A model manager handles downloads, a RAM budget and API keys; the `dqa` CLI reuses the server and config packs for repeatable batch runs and downstream automation.

**Jev's role:** One of several decision backends: cloud Jev (`jev-latest`, on by default once a key is saved; `jev-preview` optional) answers yes/no, choice and score questions about your material, alongside local SGLang, Clef (MLX) and Laya models for comparison.

**Platform:** macOS (Apple Silicon) and 64-bit Windows release archives with installers; the app runs a local web UI at 127.0.0.1:8000, plus a `dqa` CLI.

**Product:** [github.com/chkalofff/decision-qa](https://github.com/chkalofff/decision-qa)

**Pricing / access:** Free download from GitHub Releases (no licence file); Jev calls are billed to your own TypeSafe account, and local models run on your hardware. Checked 2026-12-10. Source inspected; live app not run on the review host.

[Full Verdikt (decision-qa) by chkalofff (a local web app for asking typed questions about documents across Jev and local decision models side by side) guide](decision-qa-verdikt.md) · [Source](https://github.com/chkalofff/decision-qa)

### Vibeless by Vibeless LLC (desktop project manager for Claude Code, Codex, Cursor and OpenCode; paid plans add Jev checks that flag scope drift on each finished ticket)

`Closed source` · `Freemium` · `Commercial`

Desktop app that keeps specs, decisions, constraints, phases and tickets outside the agent's memory and serves them to coding agents through a local MCP server and hooks, so every session starts with the project record and agents cannot rewrite the rules. Recorder hooks log the files, commands and prompts of each ticket into a receipt, and a free deterministic drift check flags work that leaves the ticket. On paid plans Jev then reads each new ticket receipt and flags scope drift or a ticket whose text is out of date.

**Jev's role:** Reads each finished ticket receipt (only files written for that ticket) and flags scope drift or an outdated ticket; the deterministic drift check runs first and stays free.

**Platform:** Windows 10+ (64-bit) and macOS 13.3+ on Apple silicon; works with Claude Code, Codex, Cursor, OpenCode and GitHub Copilot (Antigravity and Gemini CLI experimental).

**Product:** [vibeless.pro](https://www.vibeless.pro/)

**Pricing / access:** Free plan (one project, no AI features); Basic $9.99/mo, Pro $29.99/mo, Developer $59.99/mo with monthly AI credits and a 7-day trial; team plans $29.99 and $79.99 per seat per month. Jev checks are on every paid plan and use credits. See the [pricing page](https://www.vibeless.pro/pricing). Checked 2026-12-01. Closed source — implementation not inspected; Jev evidence is the vendor's pricing page, docs and [X post](https://x.com/VibelessLLC/status/2127587124245570032). Not an endorsement.

[Full Vibeless by Vibeless LLC (desktop project manager for Claude Code, Codex, Cursor and OpenCode; paid plans add Jev checks that flag scope drift on each finished ticket) guide](vibeless.md) · [Source](https://www.vibeless.pro/) · [Product homepage](https://www.vibeless.pro/)

### Viva Recall (flashcards you answer in your own words, marked by Jev, with an appeal agent you can argue with)

`Source available` · `Free source build` · `BYOK`

A desktop flashcard app for open-ended recall. You write a question and the answer you expect, an LLM turns that answer into small yes/no checks, and at review time Jev answers every check in one request; plain code turns the probabilities into a verdict and FSRS schedules the next review. If you dispute a mark, an appeal agent can fix the checks, but only if your previously settled answers still pass.

**Jev's role:** Marks each review: one `noul` question per check, sent with only the question and your answer as state; code bands the probabilities (yes / no / unsure) and applies the card's rule.

**Platform:** Electron desktop app (tested on macOS, Apple Silicon); local SQLite.

**Product:** [github.com/jacquescogal/viva-recall](https://github.com/jacquescogal/viva-recall)

**Pricing / access:** Free source build: run it with `npm run dev` using your own TypeSafe key and LLM key. No packaged release and no license file, so reuse terms are not granted. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Viva Recall (flashcards you answer in your own words, marked by Jev, with an appeal agent you can argue with) guide](viva-recall.md) · [Source](https://github.com/jacquescogal/viva-recall)

### Warren Duffer

`Open source` · `Free source build` · `BYOK`

Intraday Nifty-50 trading bot where TypeSafe Jev ranks names and code sizes/stops live broker orders (experimental; real-money risk).

**Access:** Free source build; BYOK TypeSafe/Vercel AI Gateway + broker API. Places real orders—no paper mode. Checked 2026-10-04. Source inspected; live paths not run on the review host.

[Full Warren Duffer guide](warrenduffer.md) · [Source](https://github.com/arimanyus/warrenduffer)

## macOS apps

### AI Model Picker

`Open source` · `Free`

Native macOS assistant: describe a task, review rule-ranked app/model/effort choices, and open or prepare the task in the client you already use; optional TypeSafe Jev classification.

**Jev's role:** Optional Jev classification of the task description feeds the ranking; offline rules work without it.

**Platform:** macOS (alpha, ad hoc signed, not notarized)

**Product:** [github.com/Gavinluo19/ai-model-picker/releases](https://github.com/Gavinluo19/ai-model-picker/releases)

**Pricing / access:** Free MIT download; optional TypeSafe key for Jev classification.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full AI Model Picker guide](ai-model-picker.md) · [Source](https://github.com/Gavinluo19/ai-model-picker)

### Antispam for Apple Mail by pravbeseda (Mail extension that sorts every new message into spam, phishing, promo or legit with Jev)

`Source available` · `Free source build` · `BYOK`

An Apple Mail extension for macOS that classifies every newly received message in every Mail account. Spam and phishing above the confidence threshold (0.9 by default) move to Junk, below it they get a yellow background and gray flag; promotions get a purple flag. On any error the message is left untouched, and a watchdog checks every 30 minutes that filtering still works.

**Jev's role:** One `choice` per new message among spam, phishing, promo and legit, with the confidence compared against your threshold.

**Platform:** macOS 14+ Apple Mail (MailKit extension + SwiftUI host app).

**Product:** [github.com/pravbeseda/antispam](https://github.com/pravbeseda/antispam)

**Pricing / access:** Free source build that you compile and install yourself with Xcode and your own TypeSafe key. No signed release and no license file, so reuse terms are not granted. Checked 2026-11-22. Source inspected; live app not run on the review host.

[Full Antispam for Apple Mail by pravbeseda (Mail extension that sorts every new message into spam, phishing, promo or legit with Jev) guide](antispam-apple-mail.md) · [Source](https://github.com/pravbeseda/antispam)

### ASO Workbench (App Store Optimization on your Mac, with Jev keyword clues)

`Source available` · `Free`

Mac app for App Store Optimization that tracks keyword ranks per country, estimates popularity and difficulty with labelled sources, writes and publishes store listings in every language, and measures what each change did; Jev answers narrow keyword questions that feed its popularity estimate.

**Jev's role:** Optional: through OpenRouter, Jev answers probability questions about each keyword (is it a brand, is it relevant) that the app uses as clues for its popularity estimate.

**Platform:** macOS 15+; free unnotarized DMG from GitHub releases, or build from source with Xcode 26.

**Product:** [github.com/mustafakendiguzel/aso-workbench](https://github.com/mustafakendiguzel/aso-workbench)

**Pricing / access:** Free download (MIT with Commons Clause: free to use, including for your own apps, but not to sell). OpenRouter usage for Jev and the AI writer is pay per use on your key. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full ASO Workbench (App Store Optimization on your Mac, with Jev keyword clues) guide](aso-workbench.md) · [Source](https://github.com/mustafakendiguzel/aso-workbench)

### Baton (notch app)

`Open source` · `Free source build` · `BYOK`

macOS notch app that pings you when a ChatGPT, Codex, Claude or Cursor chat finishes or needs you; TypeSafe Jev decides finished vs needs-you.

**Jev's role:** Jev reads each chat's latest reply and decides whether it is finished or needs your answer; without a Jev key Baton only lists chats.

**Platform:** macOS (DMG, not notarized; Sparkle updates)

**Product:** [github.com/jeanlucandre-afk/baton/releases](https://github.com/jeanlucandre-afk/baton/releases)

**Pricing / access:** Free MIT app; Jev (and optional Gemini) calls use your own keys.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Baton (notch app) guide](baton-notch.md) · [Source](https://github.com/jeanlucandre-afk/baton)

### BrowserHelm (macOS MCP gateway for BrowserOS Neo that compacts browser context and can delegate bounded navigation to Jev)

`Open source` · `Free` · `BYOK`

Native macOS companion for an installed BrowserOS Neo: Claude Desktop, Codex or another MCP client talks to BrowserHelm's stdio MCP server, Neo performs the browser actions, and BrowserHelm controls how much browser context comes back. `browserhelm_navigate` can observe links, ask Jev (or another configured decision provider) to choose, recheck and follow the link and verify a phrase before returning, avoiding planner round trips; `browserhelm_execute` runs one bounded read-only plan. Optional local or OpenRouter vision grounds visual targets, and proven routes can be reused without a model call. The maker publishes its own small benchmarks and says broad savings remain unproven.

**Jev's role:** Optional decision provider: Jev picks which observed link to follow during delegated navigation.

**Platform:** macOS 14+ on Apple Silicon (preview DMG, ad-hoc signed); requires BrowserOS Neo

**Product:** [github.com/RaDeleon/BrowserHelm](https://github.com/RaDeleon/BrowserHelm)

**Pricing / access:** Free download (Apache-2.0, preview DMGs on GitHub Releases). You pay TypeSafe or other providers for your own calls. Checked 2026-11-16. Source inspected; live app not run on the review host.

[Full BrowserHelm (macOS MCP gateway for BrowserOS Neo that compacts browser context and can delegate bounded navigation to Jev) guide](browserhelm.md) · [Source](https://github.com/RaDeleon/BrowserHelm)

### Buckets HQ

`Source unverified` · `Free source build` · `BYOK`

Local-first Mac studio for planning NBA coverage and drafting Instagram posts, using Jev to filter news, check citations and grade drafts before human approval.

**Jev's role:** When an OpenRouter key is configured, Jev 1.16 sorts NBA headlines, assesses speakers and tone, checks citations and grades drafts against editorial rubrics.

**Platform:** macOS 15 or later, built from source; also available as a local browser dashboard.

**Pricing / access:** No app purchase fee is documented; no license file, so reuse terms are unverified. The news wire works without a key. Jev features need OPENROUTER_API_KEY and may incur [provider charges](https://openrouter.ai/pricing); writing drafts uses Claude or Codex. Checked 2026-12-31. License: No license file.

[Full Buckets HQ guide](buckets-hq.md) · [Source](https://github.com/nicolas-found42/buckets-hq)

### Call Coach by Darlison (live interview checklist on macOS, ticked by Jev)

`Open source` · `Free source build`

Live checklist for interviews and discovery calls: whisper.cpp transcribes both sides on your Mac, Jev ticks off each question once it is answered, tracks which listed question you just asked and flags answers worth a follow-up, and an MCP server lets your AI add follow-ups.

**Jev's role:** Core for automatic ticking: yes/no and choice questions on recent transcript lines. Without a key you tick by hand.

**Platform:** macOS on Apple silicon; local page at localhost:4800 after running the installer.

**Product:** [github.com/ByronDarlison/call-coach](https://github.com/ByronDarlison/call-coach)

**Pricing / access:** Open source (MIT); free source build. Jev calls use your own TypeSafe key. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Call Coach by Darlison (live interview checklist on macOS, ticked by Jev) guide](byrondarlison-call-coach.md) · [Source](https://github.com/ByronDarlison/call-coach)

### Calypso by Carlos Antelo (voice assistant that waits until you have really finished speaking; Jev judges completion and picks the command)

`Open source` · `Free source build` · `BYOK`

Voice-controlled assistant built on Moonshine Voice: speech recognition and her voice run on your machine, and Jev judges whether what you've said so far is a finished request (so pauses to think don't trigger half-sentence actions) and which command description fits it. Ships commands for web search, Spotify, screenshots, Reminders and other built-in macOS tools, configured in `calypso.toml`.

**Jev's role:** Jev judges end of request and matches it to a command; local speech models do recognition and voice.

**Platform:** macOS (command-line launch); local speech models.

**Product:** [github.com/anteloc/calypso-ai](https://github.com/anteloc/calypso-ai)

**Pricing / access:** Free source (AGPL-3.0; docs CC BY-SA 4.0); you supply a TypeSafe key. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Calypso by Carlos Antelo (voice assistant that waits until you have really finished speaking; Jev judges completion and picks the command) guide](calypso-voice-assistant.md) · [Source](https://github.com/anteloc/calypso-ai)

### Capture (sgaabdu4)

`Open source` · `Free source build` · `BYOK`

Private Mac voice diary: local Parakeet transcription, TypeSafe Jev sorting into typed buckets, then Notion after you approve.

**Access:** build the [MIT source](https://github.com/sgaabdu4/capture) on macOS. Needs TypeSafe key for sorting and Notion OAuth. Audio stays on-device for transcription. No app purchase fee; provider usage separate.

[Full Capture guide](capture.md) · [Source](https://github.com/sgaabdu4/capture)

### chambr

`Open source` · `Free source build` · `BYOK`

Local Mac app where you ask a question, a decision model picks three minds from a catalog of 391 real people, and three models answer in their voices using your Claude, Codex or Antigravity subscription.

**Jev's role:** Jev gets one yes/no question for each person in the catalog, all in one request; the mode (pragmatic, creative, contrarian, deep, strange) changes the question. Without a Jev key, or if Jev does not answer, a small model reads the whole catalog.

**Platform:** macOS; local web app at `http://localhost:4227` from source, or its own Mac app window via pnpm app.

**Pricing / access:** Free source build (MIT). Uses your existing Claude, Codex or Antigravity subscriptions for answers; a TypeSafe key is optional but needed for Jev picking. Checked 2026-12-27. License: MIT.

[Full chambr guide](chambr.md) · [Source](https://github.com/hiitsmax/chambr-app)

### ChatJump

`Open source` · `Free source build` · `BYOK`

Menu-bar launcher for your AI chats: press Control-Option-Space, type what you remember, and Jev ranks open Claude, ChatGPT, Codex and Chrome chat tabs by meaning, then opens the right one.

**Jev's role:** Jev ranks your open AI chats against a remembered description and flags weak matches.

**Platform:** macOS 14 or later (source build)

**Product:** [github.com/saydus/chatjump](https://github.com/saydus/chatjump)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full ChatJump guide](chatjump.md) · [Source](https://github.com/saydus/chatjump)

### Command Space (macOS Spotlight replacement with an agent, local decisions and optional Jev)

`Open source` · `Free` · `BYOK`

Launcher that replaces ⌘Space: apps, documents, paths, math and settings, plus an AI agent for questions and tasks and push-to-talk voice. Quick typed decisions run on a local model by default, with TypeSafe's Jev as an optional hosted backend.

**Jev's role:** Optional backend for fast typed decisions in the launcher and agent.

**Platform:** macOS.

**Product:** [github.com/otron-io/command-space](https://github.com/otron-io/command-space)

**Pricing / access:** Free download and source (GPL-3.0); the Jev backend uses your own key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full Command Space (macOS Spotlight replacement with an agent, local decisions and optional Jev) guide](command-space.md) · [Source](https://github.com/otron-io/command-space)

### Computer Use (lite) by ajokhai (Mac computer use for any AI, with an optional Jev mode)

`Source available` · `Free` · `BYOK`

Menu bar app and native MCP server that let an AI operate the whole Mac, not just a browser: Claude, ChatGPT, Gemini, OpenRouter or a local model plans the steps, and in its Jev modes TypeSafe Jev picks the next action and element from the app's accessibility tree.

**Jev's role:** Optional: in the Vision + Jev and Jev Only modes, Jev chooses the next action, the target element and the text to type from the accessibility tree; other modes do not use Jev.

**Platform:** macOS; DMG on GitHub Releases (v0.1.15 at review), signed with a local certificate rather than a verified Developer ID.

**Product:** [github.com/ajokhai/computer-use-lite](https://github.com/ajokhai/computer-use-lite)

**Pricing / access:** Free download; public source with no license file (no open-source license granted). Provider calls use your own keys; through MCP the AI app you already use does the thinking. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Computer Use (lite) by ajokhai (Mac computer use for any AI, with an optional Jev mode) guide](computer-use-lite.md) · [Source](https://github.com/ajokhai/computer-use-lite)

### Copper (small WebKit browser for macOS with a Jev-first agent command)

`Open source` · `Free` · `BYOK`

Small, quiet WebKit browser for the Mac built on Search by Office Commun; its `copper` CLI and `/jev <goal>` command let Jev pick each action from a numbered list of what is on the page in the signed-in browser.

**Jev's role:** Jev picks each browser action from a numbered list of page controls for `copper run` and `/jev` goals.

**Platform:** macOS 14 or later (Apple Silicon or Intel)

**Product:** [copper-browser.github.io/Copper/](https://copper-browser.github.io/Copper/)

**Pricing / access:** Free download (MIT); Jev runs use your own TypeSafe key. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full Copper (small WebKit browser for macOS with a Jev-first agent command) guide](copper-browser-jev.md) · [Source](https://github.com/copper-browser/Copper)

### Core (jarvis-core-assistant)

`Open source` · `Free source build` · `BYOK`

Mac voice assistant (Hey Core or right Option) that controls apps, volume, media and system settings; TypeSafe Jev makes every command decision in one call, and Fish Audio voices speak replies.

**Jev's role:** One Jev call asks every question at once (category, whether the request is compound, target, app, action, volume level and so on), and code ignores answers that do not apply.

**Platform:** macOS Sequoia and Tahoe only; controls the Mac through AppleScript and the Keychain.

**Pricing / access:** Free source build (MIT). Needs your own TypeSafe key; conversations can use Fish Audio and your Claude or ChatGPT plan or OpenRouter. Provider calls may cost money. Checked 2026-12-27. License: MIT.

[Full Core (jarvis-core-assistant) guide](core-voice-assistant.md) · [Source](https://github.com/henryklunaris/jarvis-core-assistant)

### Covan (local-first personal agent desktop app with Jev reply decisions)

`Open source` · `Free source build` · `BYOK`

Local-first personal agent desktop app with memory, tools, workspaces and scheduled tasks, where several bots can chat with you or in groups; an optional Jev strategy decides whether each bot should reply in a group or follow up, with low-confidence answers falling back to the LLM strategy.

**Jev's role:** Optional: Jev answers the speak-or-stay-quiet and follow-up decisions; text is written by the bot's chosen model.

**Platform:** macOS mainly; run from source with `./start.command`.

**Product:** [github.com/Lichas/covan](https://github.com/Lichas/covan)

**Pricing / access:** Open source (Apache-2.0); free source build. Model and Jev calls use your own keys or CLIs. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Covan (local-first personal agent desktop app with Jev reply decisions) guide](covan.md) · [Source](https://github.com/Lichas/covan)

### DeskRecall by sreenivasanac (macOS menu bar app that restores window layouts per display setup, with Jev deciding the fuzzy matches)

`Source available` · `Free source build` · `BYOK`

macOS menu bar app that puts every window back on the right display, Mission Control desktop (Space), size and minimized state for whichever monitors are plugged in. You save one profile per display setup and click Arrange. Exact cases are settled locally; the judgement calls go to Jev: which profile fits a new set of monitors, which display stands in for which, and which window is which when titles have changed. Low-confidence answers become one dialog with the best guess preselected. A Profiles window draws each saved layout to scale.

**Jev's role:** Jev decides the fuzzy matches: which profile, which display stands in for which, and which window goes in which saved slot.

**Platform:** macOS (menu bar app, source build)

**Product:** [github.com/sreenivasanac/deskrecall](https://github.com/sreenivasanac/deskrecall)

**Pricing / access:** Free source build with no license file (reuse terms not granted); you pay for your own TypeSafe calls. Checked 2026-11-17. Source inspected; live app not run on the review host.

[Full DeskRecall by sreenivasanac (macOS menu bar app that restores window layouts per display setup, with Jev deciding the fuzzy matches) guide](deskrecall.md) · [Source](https://github.com/sreenivasanac/deskrecall)

### Doppio

`Open source` · `Free source build` · `BYOK`

Full-duplex macOS voice desktop agent that listens while speaking, using Jev (`jev-1.14.0`) to pick visible UI controls and batched visual decisions.

**Jev's role:** Selects visible desktop controls and batched visual choices (`jev-1.14.0` via TypeSafe API, with optional OpenRouter or local GS1 server); separate reasoning, ASR, and TTS models handle conversation and planning.

**Platform:** macOS

**Product:** [github.com/bigai-nlco/Doppio](https://github.com/bigai-nlco/Doppio)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Doppio guide](doppio.md) · [Source](https://github.com/bigai-nlco/Doppio)

### Falcon by Zheng Li (native macOS Jev HTTP and MCP proxy that records and lets you review every decision for seven days)

`Open source` · `Free` · `BYOK`

Native SwiftUI app for developers running local agents against Jev. It serves the System One API (`POST /v1/systemone`, `GET /v1/models`) and an MCP `jev_decide` tool on 127.0.0.1, forwards each call to TypeSafe with a per-source local key, and keeps the state, questions and answers for review, search, flags, notes and CSV/JSON export.

**Jev's role:** Falcon does not make decisions itself; it proxies your agents' Jev calls to TypeSafe (directly or via your own Cloudflare Worker relay) and records them for review.

**Platform:** macOS 15+ on Apple Silicon (arm64). Chinese and English docs.

**Product:** [github.com/nocoo/falcon](https://github.com/nocoo/falcon)

**Pricing / access:** Free MIT app: signed DMG on [GitHub Releases](https://github.com/nocoo/falcon/releases) (v0.2.0, not notarized) or build from source. Jev calls use your own TypeSafe key and are billed to it; the optional relay runs on your own Cloudflare account. Checked 2026-11-25. Source inspected; live app not run on the review host.

[Full Falcon by Zheng Li (native macOS Jev HTTP and MCP proxy that records and lets you review every decision for seven days) guide](falcon.md) · [Source](https://github.com/nocoo/falcon)

### Fax

`Open source` · `Free` · `BYOK`

Keyboard-first native Gmail client for macOS, written in Rust on GPUI, with optional TypeSafe Jev sorting of the 50 newest inbox threads into "Action required" and "Everything else" and plain-language smart filters.

**Jev's role:** With a Jev key, src/jev.rs sends the newest message of each of the 50 newest inbox threads to `https://api.typesafe.ai/v1/systemone` (model jev-latest) with a noul question for "needs my action" and a choice question for the category; threads at or above 0.5 go to "Action required". Smart filters described in plain words are matched by Jev as well.

**Platform:** macOS 13 or later on Apple silicon; signed DMG releases on GitHub (latest 0.12.0, 2026-12-26) or a source build with Rust.

**Pricing / access:** Free download and source build (Apache-2.0). Needs your own Google OAuth client to read mail; Jev sorting is optional and needs your own TypeSafe key. Checked 2026-12-28. License: Apache-2.0.

[Full Fax guide](fax.md) · [Source](https://github.com/dlhck/fax)

### Fenlet (Mac window arranger with a CLI and agent skill that can ask Jev how to lay out panes)

`Open source` · `Free source build` · `BYOK`

Native Mac widget, CLI and agent skill that turns open windows into non-overlapping panes. You confirm before anything moves. The agent skill can ask TypeSafe Jev typed layout questions from the current window set.

**Jev's role:** Optional layout judge for the agent skill: Jev answers typed questions about how to arrange panes; the widget/CLI can arrange without Jev.

**Platform:** macOS (widget, CLI, agent skill).

**Product:** [github.com/2018kguo/fenlet](https://github.com/2018kguo/fenlet)

**Pricing / access:** Free source build; TypeSafe key required for Jev-assisted agent layouts. Checked 2026-11-06. Source inspected; live app not run on the review host.

[Full Fenlet (Mac window arranger with a CLI and agent skill that can ask Jev how to lay out panes) guide](fenlet.md) · [Source](https://github.com/2018kguo/fenlet)

### Fez by Kenneth Ashley (Mac chat room for a team of AI agents where Jev decides who takes each message and whether a reply is needed)

`Open source` · `Free` · `BYOK`

Desktop app where several AI agents, each with its own identity, model and skills, work in shared channels with you. Instead of you picking the agent and checking the result, a judgment model routes each message to an agent (or nobody), decides whether the work is done and whether you need to read it. Messages are signed and stored on a nostr relay you run locally or on a server.

**Jev's role:** Router and judge. The room asks Jev (`jev-1.13.0` by default) which agent should take a message, and a thread governor asks yes/no questions before a fellow agent's mention costs a full agent turn. `judge.ts` calls `https://api.typesafe.ai/v1/systemone` directly when the judge URL is TypeSafe's own API with your key.

**Platform:** macOS desktop app (Apple Silicon, signed DMG); CLI and services from source on macOS or Linux.

**Product:** [fez.chat](https://fez.chat)

**Pricing / access:** Free MIT source and desktop download. You pay your own chat-model provider; Jev runs on the author's hosted router by default or on your own TypeSafe key. Checked 2026-11-27. Source inspected; live app not run on the review host.

[Full Fez by Kenneth Ashley (Mac chat room for a team of AI agents where Jev decides who takes each message and whether a reply is needed) guide](fez.md) · [Source](https://github.com/KennethAshley/fez)

### Gemini AX by vorojar wu (a macOS menu-bar helper that auto-approves the Gemini desktop app's command cards, with Jev screening anything your own rules don't cover)

`Open source` · `Free source build` · `BYOK`

A native Swift menu-bar tool for the Gemini macOS desktop app. It reads Gemini's "run command" cards through the Accessibility API, and can also pick up scripts Gemini marks with `# gemini-ax:run` and run them in your own shell outside Gemini's sandbox. Each command goes through local `rules.json` allow and review lists first; anything not matched is sent to Jev with one yes/no question on whether it is safe to auto-approve, and only a rejection, an unavailable API or Jev turned off brings up a manual review window. README in Chinese and English.

**Jev's role:** Answers one yes/no question per unmatched command (safe to auto-approve or not) against a 0.80 threshold; a no goes to a manual review window.

**Platform:** macOS 13+ menu-bar app built from source with Xcode Command Line Tools; works with the Gemini macOS desktop app.

**Product:** [github.com/vorojar/gemini-ax](https://github.com/vorojar/gemini-ax)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Gemini AX by vorojar wu (a macOS menu-bar helper that auto-approves the Gemini desktop app's command cards, with Jev screening anything your own rules don't cover) guide](gemini-ax.md) · [Source](https://github.com/vorojar/gemini-ax)

### Hermes Focus (Mac app that keeps you on task in 25-minute blocks, judged by Jev on your own keys)

`Open source` · `Free source build` · `BYOK`

Mac focus app: type what you are about to do, start a 25-minute block, and the app reads the front window once a second and asks Jev whether you are on task; a nudge appears only after about twenty seconds of confident drift, with one "I'm on task" button to correct it. Each block ends with a score out of 1,000 weighed against a rubric for your goal. No server or account.

**Jev's role:** Per-second judgment of whether the current screen matches the block's goal and rubric.

**Platform:** macOS 14+ on Apple silicon; build from source with `install.sh` (no notarized release verified).

**Product:** [github.com/philiprmocanu-cell/hermes-focus](https://github.com/philiprmocanu-cell/hermes-focus)

**Pricing / access:** Open source (MIT); free source build. TypeSafe usage is billed to your key; the author estimates one to three dollars per full day of blocks. Checked 2026-10-29. Source inspected; live app not run on the review host.

[Full Hermes Focus (Mac app that keeps you on task in 25-minute blocks, judged by Jev on your own keys) guide](hermes-focus.md) · [Source](https://github.com/philiprmocanu-cell/hermes-focus)

### Hyperclip (macOS video clipper with Jev clip scoring)

`Open source` · `Free source build`

Native SwiftUI app that turns long videos into short captioned clips on your Mac: it downloads with yt-dlp, transcribes on device, finds clips with built-in scoring, a Jev-compatible decision model or an LLM, frames the speaker and burns in word-by-word captions.

**Jev's role:** Optional: after built-in scoring shortlists spans, Jev answers typed questions about each candidate clip (hook strength, whether it stands alone, payoff) to rank them.

**Platform:** macOS 26+ on Apple silicon; built from source by the install script.

**Product:** [github.com/alexisbcz/hyperclip](https://github.com/alexisbcz/hyperclip)

**Pricing / access:** Open source (MIT); free to build. Jev calls use your own TypeSafe key; self-hosted Jev-compatible servers and LLMs are alternatives; optional publishing uses Zernio. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full Hyperclip (macOS video clipper with Jev clip scoring) guide](hyperclip.md) · [Source](https://github.com/alexisbcz/hyperclip)

### iMessage Bridge (Mac menu bar app that gives AI agents approved access to your iMessages, with Jev screening incoming texts)

`Open source` · `Free` · `BYOK`

Menu bar app that lets agents such as Claude Code or Grok Bot read and, if you allow it, send iMessages through the app instead of touching the Messages database. Each agent is approved with a pairing code and gets its own rules, every send can require confirmation, and incoming texts that try to instruct your agent can be screened by a local model and, optionally, Jev.

**Jev's role:** Optional prompt-injection screening of incoming messages before an agent sees them.

**Platform:** macOS 14 or later (menu bar app).

**Product:** [cmer.github.io/imessage-bridge/](https://cmer.github.io/imessage-bridge/)

**Pricing / access:** Free download and source (MIT); Jev screening uses your own TypeSafe or OpenRouter key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full iMessage Bridge (Mac menu bar app that gives AI agents approved access to your iMessages, with Jev screening incoming texts) guide](imessage-bridge.md) · [Source](https://github.com/cmer/imessage-bridge)

### Intern by Nader Dabit (macOS launcher where Jev picks which local file, app or Chrome page you meant from a plain description)

`Source available` · `Free` · `BYOK`

Native macOS app opened with ⌥Space. You describe what you want the way you remember it, such as "the pdf I just downloaded" or "the typesafe pages I read today", and Intern searches your files and Chrome history locally, then Jev judges which candidate you mean on every keystroke (about 100 ms a round trip per the README). When one result clearly fits it is preselected; when several do, Intern offers to open them all and can save that group as a named workspace. Local search works without a key.

**Jev's role:** Ranks the local candidates and decides which one you meant.

**Platform:** macOS (DMG from GitHub Releases, v0.2.2).

**Product:** [github.com/dabit3/intern](https://github.com/dabit3/intern)

**Pricing / access:** Free download from GitHub Releases; Jev calls are billed to your own TypeSafe account. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full Intern by Nader Dabit (macOS launcher where Jev picks which local file, app or Chrome page you meant from a plain description) guide](intern-mac.md) · [Source](https://github.com/dabit3/intern)

### Invoice Assistant (local invoice review app for property managers that extracts invoice details, lets Jev pick the supplier property, and emails the PDF to your accountant after approval)

`Open source` · `Free source build` · `BYOK`

Local, attended Java app for property managers: upload invoice PDFs, extract details with a local Ollama model or OpenRouter, let a bounded decision model choose which of your configured properties the invoice belongs to (with a no-supported-property choice that forces review), then review and send the PDF through a personal Outlook.com account. Automatic approval is off by default and low-confidence decisions always need review. In OpenRouter mode the decision step uses `typesafe/jev-1.13`; the default Ollama mode uses the experimental local `tev1` model instead.

**Jev's role:** Optional bounded decision step that picks the supplier property for an invoice from your configured choices, with a no-match choice and confidence rules that route doubtful invoices to a person.

**Platform:** macOS (first release; built from source with Java 25), local web UI on 127.0.0.1

**Product:** [github.com/MokapotLabs/invoice-assistant](https://github.com/MokapotLabs/invoice-assistant)

**Pricing / access:** Free source build (Apache-2.0); no account or product price. The Jev path needs your own OpenRouter key and is billed by OpenRouter, and all-local mode needs hardware for three Ollama models. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Invoice Assistant (local invoice review app for property managers that extracts invoice details, lets Jev pick the supplier property, and emails the PDF to your accountant after approval) guide](invoice-assistant.md) · [Source](https://github.com/MokapotLabs/invoice-assistant)

### Jaste

`Source unverified` · `Pricing unverified` · `BYOK`

Smart copy/paste beta with clipboard history and an optional Direct Jev mode that selects a saved text value for the focused field.

**Access:** [download the Mac beta](https://jaste.app/) for Apple silicon and macOS 14+. The inspected bundle offers a Direct Jev key setting; that mode requires a TypeSafe key and may incur inference charges. App pricing and hosted access limits are unverified. No public source or license was linked; review covered the homepage and release metadata/strings, without launching the app or testing live matching.

[Full Jaste guide](jaste.md) · [Product and access](https://jaste.app/)

### JEV (marcosdeaza)

`Open source` · `Free source build` · `BYOK`

macOS voice-control exploration: TypeSafe Jev decides intent and target while an Anthropic planner runs continuous sessions.

**Jev's role:** Jev classifies voice intents and targets for desktop actions.

**Platform:** macOS (source build)

**Product:** [github.com/marcosdeaza/JEV](https://github.com/marcosdeaza/JEV)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JEV (marcosdeaza) guide](marcosdeaza-jev.md) · [Source](https://github.com/marcosdeaza/JEV)

### Jev Amazing (macOS WeChat sidebar for witty reply ideas, ranked by Jev)

`Open source` · `Free source build`

Native macOS side window for WeChat: one click reads the visible chat (text, images, stickers), a generative model drafts replies in five tones, and Jev ranks them; you edit and send yourself. A derivative of the Jev Chat assistant for macOS.

**Jev's role:** Ranks candidate replies by comparison; generation and vision use other models.

**Platform:** macOS on Apple Silicon, built from source with setup.command.

**Product:** [github.com/yxjsxy/jevchat-amazing-response-macos](https://github.com/yxjsxy/jevchat-amazing-response-macos)

**Pricing / access:** Open source (MIT); free source build. Model calls use your own OpenRouter/TypeSafe keys. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Jev Amazing (macOS WeChat sidebar for witty reply ideas, ranked by Jev) guide](jev-amazing-wechat.md) · [Source](https://github.com/yxjsxy/jevchat-amazing-response-macos)

### Jev Assistant by jbellsolutions (Mac voice assistant that works in Chrome, on your Mac and in cloud browsers)

`Open source` · `Free`

Voice assistant preview for Apple Silicon Macs: LiveKit with GPT-Live 1 handles conversation, GPT-6 Luna does reasoning and task execution, and Jev makes the fast judgments (routing, next actions and checks) for tasks in your Chrome, on your Mac, in a Browser Use cloud browser or on an optional Orgo computer, with approvals before sends and changes.

**Jev's role:** Fast judge: routes requests and makes yes/no and choice checks during tasks, alongside the reasoning model.

**Platform:** macOS 15+ on Apple Silicon; unsigned preview installer.

**Product:** [github.com/jbellsolutions/jev-assistant/releases/tag/v1.0.0-preview.1](https://github.com/jbellsolutions/jev-assistant/releases/tag/v1.0.0-preview.1)

**Pricing / access:** Open source (MIT); the preview installer is a free download. OpenAI, LiveKit, TypeSafe, Browser Use and optional Orgo/Composio usage is billed by those providers. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full Jev Assistant by jbellsolutions (Mac voice assistant that works in Chrome, on your Mac and in cloud browsers) guide](jev-assistant-jbellsolutions.md) · [Source](https://github.com/jbellsolutions/jev-assistant)

### Jev Voice

`Open source` · `Free source build` · `BYOK`

Talk to your Mac with local whisper.cpp transcription. Jev selects a typed action and arguments in one fan-out; code executes via Accessibility/AppleScript.

**Access:** run the [MIT source](https://github.com/kevinbadi/jev-voice) on Apple Silicon–oriented macOS with Python 3.12+, the setup script, a TypeSafe key, and Microphone / Accessibility / Input Monitoring permissions. No app purchase fee; provider usage can incur charges. Live voice and desktop actions were not tested on the Linux review host.

[Full Jev Voice guide](jev-voice.md) · [Source](https://github.com/kevinbadi/jev-voice)

### Jev Voice (CUA)

`Source available` · `Free source build` · `BYOK`

Native macOS floating bar for continuous voice and text. Jev selects the next live Accessibility action; Swift runs observe–act–verify with no LLM planner. Distinct from kevinbadi/jev-voice and Cua jev-use.

**Access:** build the [public source](https://github.com/ronadin2002/jev-cua) on Apple silicon macOS 14+ with Xcode CLT and an OpenRouter or TypeSafe key (Keychain). No app purchase fee; provider usage can incur charges. **No LICENSE file** in the reviewed tree (not Open source). Live voice/desktop control were not tested on the Linux review host.

[Full Jev Voice (CUA) guide](jev-cua.md) · [Source](https://github.com/ronadin2002/jev-cua)

### Jevcast

`Open source` · `Free source build` · `BYOK`

Native macOS launcher/window manager (Option–Space). Optional TypeSafe Jev matches loose natural-language requests to known actions; core search stays local.

**Access:** build the [MIT source](https://github.com/RyanErkal/jevcast) on macOS 14+ with Xcode 26+. Launcher works without Jev; optional NL matching needs a TypeSafe or OpenRouter key in Keychain. No app purchase fee; provider usage is separate. Source inspected; macOS build/live Jev not run on the Linux review host.

[Full Jevcast guide](jevcast.md) · [Source](https://github.com/RyanErkal/jevcast) · [Product homepage](https://jevcast.vercel.app)

### JevDK and jev-serve (Mac tools to design decision questions and serve a Jev-style API locally)

`Open source` · `Free`

Two free Mac tools: JevDK lets you design and test typed decision questions on a local MLX model and on hosted backends side by side (including TypeSafe Jev through OpenRouter), mark right answers and calibrate; jev-serve answers a hosted-Jev-style HTTP API on your Mac.

**Jev's role:** Optional hosted comparison backend: Jev (typesafe/jev-1.13 via OpenRouter) runs next to local models so you can compare answers before shipping questions.

**Platform:** macOS on Apple silicon; signed and notarized DMG from GitHub Releases (v0.2.2 at review).

**Product:** [github.com/ancientcomputing/jevdk](https://github.com/ancientcomputing/jevdk)

**Pricing / access:** Open source (Apache-2.0); free download. Hosted Jev calls go through your own OpenRouter key; local models are free to run. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full JevDK and jev-serve (Mac tools to design decision questions and serve a Jev-style API locally) guide](jevdk.md) · [Source](https://github.com/ancientcomputing/jevdk)

### JEVision (flowchart UI tests for any Mac app, with Jev checking screens and finding elements)

`Open source` · `Free source build` · `BYOK`

macOS app for visual UI testing of any Mac app, including ones you cannot instrument: a test is a JSON flowchart walked block by block with the real mouse and keyboard, and Jev can check what a screenshot shows with a confidence threshold and find elements described in words such as "the blue Save button".

**Jev's role:** Optional vision provider: Jev answers how sure it is that a screen matches an expectation and locates elements by description; Anthropic, OpenAI, Gemini, Ollama and LM Studio are alternatives.

**Platform:** macOS 26+ source build; the README describes signed DMG and Homebrew installs, but no GitHub release was published at review time.

**Product:** [github.com/dev-pikapik/JEVision](https://github.com/dev-pikapik/JEVision)

**Pricing / access:** Open source (MIT); free source build. Jev calls are billed to your TypeSafe account or Cloudflare AI Gateway credits. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full JEVision (flowchart UI tests for any Mac app, with Jev checking screens and finding elements) guide](jevision.md) · [Source](https://github.com/dev-pikapik/JEVision)

### JevPaste

`Open source` · `Free source build` · `BYOK`

macOS menu bar Smart Paste: TypeSafe Jev picks which exact value from a copied multi-field block fits the focused input.

**Access:** build the [MIT source](https://github.com/taiki510/JevPaste) on macOS 14+ with Swift/Xcode CLT, Accessibility permission, and a TypeSafe key in Keychain. No app purchase fee; provider usage can incur charges. Linux review cited upstream CI; live paste not run here. Distinct from closed-source Jaste.

[Full JevPaste guide](jevpaste.md) · [Source](https://github.com/taiki510/JevPaste)

### Keel

`Open source` · `Free source build` · `BYOK`

Local-first macOS coding workspace with sessions, composer, terminal, and ACP agents. Default selector is local Laya; hosted TypeSafe Jev is opt-in for fresh unpinned tasks.

**Access:** [build the MIT source](https://github.com/codejunkie99/keel) on macOS Apple Silicon (`docs/build.md`) with optional TypeSafe credential for Jev mode. No app purchase fee; Laya is local; coding providers and optional Jev are separate. Source inspected; macOS build/UI not run on the Linux review host.

[Full Keel guide](keel.md) · [Source](https://github.com/codejunkie99/keel)

### LingYi App Watch (local macOS app-update dashboard, with optional Jev upgrade-risk ratings)

`Open source` · `Free`

Local-first macOS update dashboard that gathers pending updates from Homebrew, the Mac App Store, GitHub Releases, Sparkle appcasts and other sources, flags third-party sources and lets you mark apps as do-not-upgrade or to-verify; with a TypeSafe key, each pending update also gets a Jev risk level, confidence and reason. Chinese-language UI and docs.

**Jev's role:** Optional upgrade-risk rating for each pending update, with a confidence and reason.

**Platform:** macOS; run from source (Node.js) at 127.0.0.1:4123.

**Product:** [watch.lingyi.tools](https://watch.lingyi.tools)

**Pricing / access:** Open source (MIT); free. Optional Jev calls are billed to your own TypeSafe key. Checked 2026-10-28. Source inspected; live app not run on the review host.

[Full LingYi App Watch (local macOS app-update dashboard, with optional Jev upgrade-risk ratings) guide](lingyi-app-watch.md) · [Source](https://github.com/Jascenn/lingyi-app-watch)

### Live Jev

`Open source` · `Free source build` · `BYOK`

Control Ableton Live from a ⌘⇧Space bar: TypeSafe Jev chooses typed mixer, transport, clip, note, and device actions from short English or Japanese phrases; a Remote Script applies them on localhost.

**Access:** build the [MIT source](https://github.com/okinaaudio/live-jev) on Apple Silicon macOS 14+ with Python 3.13, Xcode CLT, Ableton Live 12, and a TypeSafe key. Early **0.1x** source distribution (no packaged installer). No app purchase fee; provider usage can incur charges. Live Ableton control was not tested on the Linux review host.

[Full Live Jev guide](live-jev.md) · [Source](https://github.com/okinaaudio/live-jev)

### Llasso (draw a box round anything on your Mac and ask about it or have it changed)

`Open source` · `Free` · `BYOK`

Mac app where you hold ⌘ and drag a box round anything on screen, then type or say what you want: Llasso guesses what the box holds, picks a model for the kind of work from OpenRouter's live lists, and every change waits for your tap; Jev on OpenRouter classifies the request when it can answer within 1.5 seconds.

**Jev's role:** Request router: Jev reads the typed request and names the kind of work (writing, coding, design and so on) so Llasso can pick a model; keyword rules decide when Jev is slow.

**Platform:** macOS 26+ on Apple silicon; install script fetches the GitHub release (v0.1.2 at review time).

**Product:** [github.com/jamiejefferson/llasso](https://github.com/jamiejefferson/llasso)

**Pricing / access:** Open source (MIT); free install. All model calls, including Jev, are billed to your OpenRouter key. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Llasso (draw a box round anything on your Mac and ask about it or have it changed) guide](llasso.md) · [Source](https://github.com/jamiejefferson/llasso)

### Mac Voice Control

`Open source` · `Free source build` · `BYOK`

Hands-free macOS control by voice: Deepgram or local Whisper speech-to-text, typed action routing by Jev (`typesafe/jev` through Command Code's provider API) or an LLM over a closed action set, and AppleScript/Accessibility execution; open apps, drive browser tabs and dictate code into IntelliJ or VS Code.

**Access:** clone the [MIT source](https://github.com/nagesh-bhosle/mac-voice-control) and run with uv on macOS. No app fee; Jev access goes through a Command Code key and STT through Deepgram or local Whisper (usage billed by each provider). Source inspected; not run on the review host.

[Full Mac Voice Control guide](mac-voice-control.md) · [Source](https://github.com/nagesh-bhosle/mac-voice-control)

### macbrow

`Open source` · `Free source build` · `BYOK`

Control macOS apps and perform Chrome tasks through an experimental voice assistant. Jev routes requests, selects tool arguments, and judges follow-ups; Gradium handles speech and a separate LLM supplies generated scripts and text.

**Access:** run the [MIT source](https://github.com/timpratim/macbrow#setup) on macOS with Python 3.12+, `uv`, TypeSafe and Gradium keys, and desktop permissions. The default LLM backend also needs LiveKit credentials; LM Studio is an alternative. No app purchase fee applies to the source build; provider usage can incur charges. Browser tasks require Chrome remote debugging. All 26 upstream tests passed with network access denied; live voice, desktop actions, and browser automation were not tested.

[Full macbrow guide](macbrow.md) · [Source](https://github.com/timpratim/macbrow)

### MacSweep by Mohd Faizan Othman (native macOS Gmail cleaner that finds promo senders, unsubscribes and archives with undo; Jev classifies each sender)

`Open source` · `Free source build` · `BYOK`

Native Rust macOS app with a Liquid Glass interface that cleans a Gmail inbox like CCleaner: a read-only IMAP scan lists every sender with real stats, works out whether and how each can be unsubscribed (RFC 8058 one-click, mailto or a page link), and Clean unsubscribes and archives old mail with a logged Undo; nothing is deleted. Jev answers typed questions for each sender (category, still useful to you, how sales-heavy) and a cheap chat model is asked only when Jev is unsure. Safety rules (DKIM/SPF and HTTPS before clicking, never-touch locks for people, receipts, OTPs and banks) are code, not AI.

**Jev's role:** Jev classifies each sender (category, still useful, sales intensity); deterministic code makes every safety decision.

**Platform:** macOS 13+ app (Apple-silicon release DMG, or build from source); also a CLI.

**Product:** [github.com/skyjuice/MacSweep/releases/latest](https://github.com/skyjuice/MacSweep/releases/latest)

**Pricing / access:** Free MIT app (signed release DMG for Apple silicon, or build from source); Jev runs through your own OpenRouter key, about $0.0001 per sender by the README's estimate. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full MacSweep by Mohd Faizan Othman (native macOS Gmail cleaner that finds promo senders, unsubscribes and archives with undo; Jev classifies each sender) guide](macsweep.md) · [Source](https://github.com/skyjuice/MacSweep)

### MANIAIC

`Open source` · `Free` · `BYOK`

Free AI video editor for Mac that cuts footage from instructions, drawings or the timeline; with your own TypeSafe Jev key it finds remarks to the crew, tangents and repeated takes, searches by meaning, and helps pick shorts and place B-roll.

**Jev's role:** Optional. Sources/ManiaicCore/Jev.swift asks Jev (model jev-1.16.0) small questions about transcript lines and returns probabilities; MANIAIC uses them to clean up the script, search by meaning, pick shorts and place B-roll. Without a key, or when Jev cannot be reached, its own rules do the job.

**Platform:** macOS 26 or later; native Swift app with downloadable releases and 69 MCP tools.

**Pricing / access:** Free download and source build (MIT). Jev features are optional and need your own TypeSafe key; Claude features are optional. Checked 2026-12-28. License: MIT.

[Full MANIAIC guide](maniaic.md) · [Source](https://github.com/thejasrao262003/maniaic)

### Meeting copilot by Dzmitry Harupa (Russian-language Google Meet helper where Jev spots questions aimed at you and picks an answer card or hands off to Claude Code)

`Source available` · `Free source build` · `BYOK`

Self-hosted call helper for Google Meet on a Mac: a Chrome extension streams the call tab and your microphone to a local server, Deepgram transcribes, and a Jev judge decides whether a question is addressed to you, which card from your answer bank fits and how hard it is; harder ones go to a read-only Claude Code session in your project folder. Answers appear in Chrome's side panel. Interface and prompts are in Russian.

**Jev's role:** `server/router.js` sends each finished utterance with your profile and card list to Jev as typed questions (to you or not, which card, difficulty); with no TypeSafe key the judge falls back to Claude Haiku, which the README says is slower (about 3 s).

**Platform:** macOS with Chrome (unpacked extension), Node.js 20+ local server under launchd and a menu-bar tray app.

**Product:** [github.com/d7561985/meeting-copilot](https://github.com/d7561985/meeting-copilot)

**Pricing / access:** Free to build from source; you pay for your own Deepgram and TypeSafe usage and need a Claude Code subscription. No licence file, so no reuse rights are granted. Checked 2026-11-27. Source inspected; live app not run on the review host.

[Full Meeting copilot by Dzmitry Harupa (Russian-language Google Meet helper where Jev spots questions aimed at you and picks an answer card or hands off to Claude Code) guide](meeting-copilot-jev.md) · [Source](https://github.com/d7561985/meeting-copilot)

### Meraline

`Open source` · `Free` · `BYOK`

Mac ⌥Space assistant for any app with a Decision mode: ask yes/no, choice or level questions about selected text and get Jev (direct or via OpenRouter) or local decision-model answers with how sure they are.

**Access:** download the free [MIT-licensed release](https://github.com/Meldiron/meraline/releases/latest) or `brew install --cask meldiron/tap/meraline`. Decision mode with Jev needs your own TypeSafe or OpenRouter key (usage billed separately). Source inspected; the app was not run on the Linux review host.

[Full Meraline guide](meraline.md) · [Source](https://github.com/Meldiron/meraline)

### Mish

`Open source` · `Free source build` · `BYOK`

Local-first AI design workspace: write a brief and a local agent CLI builds the design; in the agency fast lane, TypeSafe Jev routes the brief to a site family and verifies facts before publishing.

**Jev's role:** One Jev request places the brief on the Website Shape Atlas and picks a family package; Jev then checks each fact against the brief and strict mode blocks publishing on invented or missing facts.

**Platform:** macOS (Apple Silicon DMG, not notarized) or build from source

**Product:** [github.com/ZeroSum-Solutions/mish/releases/latest](https://github.com/ZeroSum-Solutions/mish/releases/latest)

**Pricing / access:** Free Apache-2.0 app; uses your agent CLI subscription (Claude Code/Codex) and your own TypeSafe key for routing/verification.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Mish guide](mish.md) · [Source](https://github.com/ZeroSum-Solutions/mish)

### Moji (macOS emoji picker with optional Jev ranking)

`Open source` · `Free source build`

Native macOS emoji picker: type `:` and a few letters in any app. Search runs locally; with a TypeSafe key, Jev reorders the suggestions to the emoji you most likely mean.

**Jev's role:** Optional: one choice question over about 200 local candidates reorders suggestions a moment after local results appear.

**Platform:** macOS 14+, built from source with `scripts/bundle.sh`.

**Product:** [github.com/beckyisj/moji](https://github.com/beckyisj/moji)

**Pricing / access:** Open source (MIT); free source build. Jev ranking uses your own TypeSafe key (the README estimates about $0.0001 per lookup). Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Moji (macOS emoji picker with optional Jev ranking) guide](moji-emoji-picker.md) · [Source](https://github.com/beckyisj/moji)

### Omni Mail by BradWMorris (read-only Gmail inbox that labels mail Action or No Action with Jev or local Liquid AI models)

`Open source` · `Free source build` · `BYOK`

Local Mac app that syncs Gmail threads read-only into SQLite and labels the newest received message in each thread **Action** or **No Action**. You choose Jev (through TypeSafe or OpenRouter) or a local Liquid AI model (d1-2B or Omni 600M); an optional lab tests small weight edits of the local models on your own labelled mail.

**Jev's role:** With a Jev provider selected, Omni Mail sends the sender, subject and up to 12,000 characters of body text to Jev and uses its probability with a 0.50 cutoff to label the message Action or No Action.

**Platform:** macOS (verified by the author on Apple silicon with macOS 26); a local Python server serves the React UI at 127.0.0.1:8765.

**Product:** [github.com/bradwmorris/omni-mail](https://github.com/bradwmorris/omni-mail)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Omni Mail by BradWMorris (read-only Gmail inbox that labels mail Action or No Action with Jev or local Liquid AI models) guide](omni-mail.md) · [Source](https://github.com/bradwmorris/omni-mail)

### Open Skydive by AzizMuminov (voice agent for macOS where a decision model, Jev by default, picks every step)

`Source available` · `Free source build` · `BYOK`

A prototype voice agent for Apple-silicon Macs: you speak, Whisper transcribes on your Mac, and Jev picks each step as a typed answer (yes/no, one option, a level, or a box on the screenshot), with no chat model and no keyword rules. Actions run in front of you with the real mouse and keyboard, and a large gold pointer shows where it is working. The README lists the phrases it handles and reports 48 of 49 unseen test commands done correctly.

**Jev's role:** Decider: Jev (`typesafe/jev-1.14` via OpenRouter's Decisions API, the default) chooses every action from options the code lists. `--local` swaps in an open decision model on the Mac.

**Platform:** macOS on Apple silicon (Whisper on MLX); Python 3.13 with uv.

**Product:** [github.com/AzizMuminov/open-skydive](https://github.com/AzizMuminov/open-skydive)

**Pricing / access:** Free source build with no LICENSE file; Jev runs through OpenRouter on your own key. A `--local` mode runs an open decision model on your Mac instead. Checked 2026-12-17. Source inspected; live app not run on the review host.

[Full Open Skydive by AzizMuminov (voice agent for macOS where a decision model, Jev by default, picks every step) guide](open-skydive.md) · [Source](https://github.com/AzizMuminov/open-skydive)

### Parrot (native macOS meeting recorder with a live AI assistant that can use Jev for instant answers from your own documents)

`Open source` · `Free` · `BYOK`

Native SwiftUI meeting recorder for macOS 14+ that transcribes and detects speakers on-device, suggests answers from your own documents during a call and writes the report afterwards; no bot joins the meeting. With Claude mode and an optional TypeSafe key, Jev ranks up to twelve knowledge-base passages for a fast document answer and judges duplicate coaching cards.

**Jev's role:** Optional fast path that scores which of up to twelve document chunks answers the question being asked, and judges whether two coaching cards flag the same issue.

**Platform:** macOS 14+ (Apple Silicon recommended); releases via GitHub and the website

**Product:** [openparrot.app](https://openparrot.app)

**Pricing / access:** Free per the README (no meeting bot or time limit); the assistant, cloud transcription and Jev path use your own keys or a local model. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Parrot (native macOS meeting recorder with a live AI assistant that can use Jev for instant answers from your own documents) guide](parrot-meeting-assistant.md) · [Source](https://github.com/turantekin/Parrot)

### partway

`Open source` · `Free` · `BYOK`

Voice control app for macOS that asks Jev about partial speech transcripts to open apps, search sites and type text.

**Jev's role:** For each partial transcript, Jev (jev-latest) chooses the action, the app and the spoken text span to use; local code decides when to act.

**Platform:** Apple Silicon Mac, macOS 14 or later; downloadable prebuilt release, not notarized.

**Pricing / access:** Available to download and build from [source](https://github.com/tostechbr/partway) under MIT; requires your own TypeSafe API key, and Jev calls may incur [provider charges](https://typesafe.ai/pricing). Checked 2026-12-30. License: MIT.

[Full partway guide](partway.md) · [Source](https://github.com/tostechbr/partway)

### PetPaw

`Source available` · `Free` · `BYOK`

Desktop pet companion for Apple Silicon Macs (SwiftUI, SceneKit, AVAudioEngine) with imported characters, voice and lip-sync: interaction reactions and poses are chosen by Cloud JEV (`typesafe-ai/jev`) or a Local Open-Jev mode that runs a 2B Open-Jev checkpoint ported to Swift/MLX on device, while Apple Foundation Models write moods and speech bubbles.

**Access:** download the free [DMG](https://github.com/sirily11/pet-companion/releases/latest/download/PetCompanion.dmg) or build the [source](https://github.com/sirily11/pet-companion) (no LICENSE file — Source available). Cloud JEV needs your own key; Local Open-Jev is free. Source inspected; not run on the review host.

[Full PetPaw guide](petpaw.md) · [Source](https://github.com/sirily11/pet-companion)

### photosearch by Mumit Khan (search your Apple Photos library by description on your Mac, with optional Jev smart-search filters)

`Open source` · `Free` · `BYOK`

Local search for your Apple Photos library: describe a picture, find look-alikes, browse a map or a galaxy of the library, and tidy duplicates into albums, all with an open embedding model on your Mac. With a TypeSafe key, Jev reads the smart search box into filters (photo or video, season, dates, no people) and checks the first results from text descriptions; without one, keyword rules do the same job.

**Jev's role:** Optional. `smartbox.py` asks Jev typed `choice` and `noul` questions to turn your words into filters, and `checks.py` asks which of the first 40 results fit, using text descriptions only; photos, names and places are never sent. With no key or no answer, local keyword rules take over.

**Platform:** macOS (Apple Silicon recommended), installed as a Python tool with uv; web UI on localhost and an MCP server for agents.

**Product:** [github.com/mumit/photosearch](https://github.com/mumit/photosearch)

**Pricing / access:** Free MIT source and PyPI package (0.3.0). Jev features are optional and use your own TypeSafe key; search itself runs locally with no key. Checked 2026-11-27. Source inspected; live app not run on the review host.

[Full photosearch by Mumit Khan (search your Apple Photos library by description on your Mac, with optional Jev smart-search filters) guide](photosearch.md) · [Source](https://github.com/mumit/photosearch)

### Pointsman by RomainJeff (macOS link router that picks the right browser with Jev)

`Open source` · `Free source build` · `BYOK`

macOS menu bar app you set as the default browser: describe once how you use each real browser, and each clicked link goes to the right one, chosen by Jev from your descriptions, the app the link came from and the URL without its query string.

**Jev's role:** Core: Jev returns a probability for each browser plus none; below a 60% threshold, on error or after 1.5 s the link goes to your fallback browser.

**Platform:** macOS on Apple silicon; build from source (no signed release yet).

**Product:** [github.com/RomainJeff/pointsman](https://github.com/RomainJeff/pointsman)

**Pricing / access:** Open source (MIT); free source build. Jev calls go through your own OpenRouter key (the README estimates about $0.00002 per link). Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Pointsman by RomainJeff (macOS link router that picks the right browser with Jev) guide](romainjeff-pointsman.md) · [Source](https://github.com/RomainJeff/pointsman)

### PR Review (sunwrobert)

`Open source` · `Free source build` · `BYOK`

Keyboard-first macOS app for reviewing and merging GitHub pull requests through your `gh` login, with optional Jev readiness scores, smart search and grouping of related PRs.

**Jev's role:** Optional: Jev adds readiness scoring, topic search and grouping on top of GitHub facts.

**Platform:** macOS (universal build)

**Product:** [github.com/sunwrobert/pr-review](https://github.com/sunwrobert/pr-review)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full PR Review (sunwrobert) guide](sunwrobert-pr-review.md) · [Source](https://github.com/sunwrobert/pr-review)

### pulp

`Open source` · `Free source build` · `BYOK`

Personal macOS pipeline that turns Safari iCloud tabs into clean EPUBs for an e-ink reader (OPDS catalog, KOReader sync, optional reMarkable push); optional `--smart` triage asks TypeSafe Jev whether each tab the denylist kept is worth reading.

**Access:** clone the [MIT source](https://github.com/danemarguglio/pulp) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full pulp guide](pulp.md) · [Source](https://github.com/danemarguglio/pulp)

### QuickAsk (macOS menu bar assistant for Codex and Claude, with Jev routing and follow-up checks)

`Source available` · `Free source build` · `BYOK`

Native macOS menu bar assistant: press Option–Space, ask a question and send it to Codex or Claude using your existing CLI logins; Jev (or optionally OpenAI Decisions) routes which context to attach and checks whether an answer needs a follow-up.

**Jev's role:** Context router and follow-up checker: Jev answers typed questions about which context to include and whether a reply needs a follow-up.

**Platform:** macOS 14+; build from source or use the `dist/QuickAsk.app` in the repository (no GitHub release at review time).

**Product:** [github.com/cxrobx/quickask](https://github.com/cxrobx/quickask)

**Pricing / access:** Source available under BSL 1.1: free for personal use and internal use by your organisation; selling it needs a commercial licence from CX Ventures LLC. Converts to Apache-2.0 on 2030-09-30. Jev calls billed to your TypeSafe key. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full QuickAsk (macOS menu bar assistant for Codex and Claude, with Jev routing and follow-up checks) guide](quickask.md) · [Source](https://github.com/cxrobx/quickask)

### RedOS

`Open source` · `Free source build` · `BYOK`

macOS menu-bar assistant for voice and text commands where a System One model using the Jev protocol routes request kinds and decides whether to speak or stay quiet.

**Jev's role:** Jev-protocol System One decisions route request kinds and speak/notify/silent choices; optional.

**Platform:** macOS (source build)

**Product:** [github.com/Carassale/redos](https://github.com/Carassale/redos)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full RedOS guide](redos.md) · [Source](https://github.com/Carassale/redos)

### Reflex (monotykamary)

`Open source` · `Free source build` · `BYOK`

Mac menu-bar app to see, answer and talk to every coding agent running in herdr; Jev (via jev-fabric) routes each request to the right session or folder and asks you to confirm when unsure.

**Jev's role:** Jev picks the destination session/folder for each request; code delivers it or asks you to confirm.

**Platform:** macOS 26+ (Apple Silicon), source build

**Product:** [github.com/monotykamary/reflex](https://github.com/monotykamary/reflex)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Reflex (monotykamary) guide](monotykamary-reflex.md) · [Source](https://github.com/monotykamary/reflex)

### Resenha (free push-to-talk dictation for macOS with local Whisper and optional Jev corrections)

`Open source` · `Free` · `BYOK`

Native push-to-talk dictation for Portuguese, English and Spanish: hold a shortcut, speak, and whisper.cpp transcribes on your Mac and types into the active field. Optionally, Jev judges only the transcript and local alternatives to pick contextual corrections; when it is unsure, the original text wins. A public unsigned Windows beta also exists.

**Jev's role:** Optional choice between the original transcript and local correction candidates.

**Platform:** macOS 14+ on Apple Silicon; unsigned Windows beta.

**Product:** [luisroquette-labs.github.io/resenha/](https://luisroquette-labs.github.io/resenha/)

**Pricing / access:** Free download and source (MIT); Jev corrections use your own provider key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full Resenha (free push-to-talk dictation for macOS with local Whisper and optional Jev corrections) guide](resenha.md) · [Source](https://github.com/luisroquette-labs/resenha)

### Shiguang Album (相册拾光)

`Open source` · `Free source build` · `BYOK`

Local Mac web app that organizes an Apple Photos library or image folder: Jev screens each photo for content, purpose and keep value, a vision model reviews in detail, and natural-language search finds photos.

**Jev's role:** Jev does a structured first screening of each photo (content, purpose, keep value); an OpenAI-compatible vision API adds detailed topics and a second review; local EmbeddingGemma 2 handles classification and semantic search.

**Platform:** macOS (Apple Silicon recommended), local web page at `http://127.0.0.1:8766`; Python 3.12.

**Pricing / access:** Free source build (Apache-2.0). Needs your own Jev key and, for detailed review, an OpenAI-compatible vision API key; those calls may cost money. Checked 2026-12-26. License: Apache-2.0.

[Full Shiguang Album (相册拾光) guide](shiguang-album.md) · [Source](https://github.com/clementzhang29/shiguang-album)

### SiftBar by kaboyo (macOS menu bar feed reader for fellowships, scholarships, jobs and grants, with an optional Jev filter)

`Open source` · `Free` · `BYOK`

macOS 13+ menu bar app that watches RSS and Atom feeds across Fellowships, Scholarships, Remote & AI Jobs, Research Grants and custom channels, with keyword filters and native notifications for new matches. An optional per-channel Jev Sieve asks whether each item is a real opportunity, which track it fits and how well it fits your criteria, with Balanced (60%) or Strict (80%) thresholds. Calls go straight to TypeSafe with a key in the Keychain, or through an included proxy (Node or Cloudflare Worker) so the key stays off the Mac. Derived from GrantBar.

**Jev's role:** Decides whether each feed item is an opportunity, which track it belongs to and how well it fits; items under the threshold are hidden.

**Platform:** macOS 13+ menu bar app; DMG on GitHub Releases (v1.1.0, 2026-12-03) or build from source.

**Product:** [github.com/kaboyo/sift-bar/releases/latest](https://github.com/kaboyo/sift-bar/releases/latest)

**Pricing / access:** Free AGPL-3.0 app and DMG; Jev calls use your own TypeSafe key. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full SiftBar by kaboyo (macOS menu bar feed reader for fellowships, scholarships, jobs and grants, with an optional Jev filter) guide](siftbar.md) · [Source](https://github.com/kaboyo/sift-bar)

### Sippy (macOS water-break companion with optional Jev sip confirmation)

`Open source` · `Free source build` · `BYOK`

Small native macOS water reminder with a floating droplet buddy and menu-bar progress; Apple Vision face and hand tracking spots a possible sip on device, and with your own TypeSafe key Jev confirms the candidate frame before a drink is logged.

**Jev's role:** Optional: Jev answers one Noul question about a single candidate JPEG; 0.8 or higher confirms the sip, otherwise the local check decides.

**Platform:** macOS 13+, built from source (`scripts/build-app.sh`, ad-hoc signed); the README describes DMG/ZIP releases, but none were published at review time.

**Product:** [github.com/milanjain2208/sippy](https://github.com/milanjain2208/sippy)

**Pricing / access:** Open source (MIT); free source build with no account. The optional Jev check is billed to your own TypeSafe key, at most 3 photos per reminder. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Sippy (macOS water-break companion with optional Jev sip confirmation) guide](sippy.md) · [Source](https://github.com/milanjain2208/sippy)

### skil.li

`Open source` · `Free` · `BYOK`

Native macOS launcher and assistant (apps, files, clipboard, snippets, windows, Hyper Key) that can also act on requests; its Ask router uses a fast decision model such as TypeSafe Jev to route what you typed before a larger model runs.

**Jev's role:** Optional fast router: Jev decides how an Ask request should be handled before the main model is called.

**Platform:** macOS 26+ (signed, notarised download or Homebrew cask).

**Product:** [skil.li](https://skil.li)

**Pricing / access:** Free download (GPL-3.0); you bring your own AI keys and pay those providers. Checked 2026-10-19. Source inspected; live app not run on the review host.

[Full skil.li guide](skilli.md) · [Source](https://github.com/nomdelasociete/skilli)

### SpeedRead (macOS app that highlights the decisions and actions in AI coding agent outputs, using Jev)

`Open source` · `Free source build` · `BYOK`

macOS app for reading long Claude Code or Codex reports: paste the output and Jev classifies each line, block or sentence as decision, action or info, so you can jump between what needs you and delete the rest.

**Jev's role:** Jev classifies every segment of the pasted text as decision, action or info; the colour intensity follows Jev's probability.

**Platform:** macOS (source build with Tauri; no signed release verified)

**Product:** [github.com/TomySpagnoletti/speed-reading-app](https://github.com/TomySpagnoletti/speed-reading-app)

**Pricing / access:** Free MIT source build; requires your own OpenRouter key, billed per Jev call by OpenRouter (the app logs cost locally). Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full SpeedRead (macOS app that highlights the decisions and actions in AI coding agent outputs, using Jev) guide](speedread-agent-outputs.md) · [Source](https://github.com/TomySpagnoletti/speed-reading-app)

### SplitSeek

`Open source` · `Free`

macOS desktop app that searches a folder of grey, flat LOG video footage by describing a moment in plain words: it samples a frame every 2 seconds, asks Jev a yes/no question about each frame, and ranks matching moments with timestamps, confidence and a preview from the best frame.

**Jev's role:** Jev answers one yes/no question per sampled frame; the app ranks and groups frames by the returned probability.

**Platform:** macOS on Apple Silicon (tested on macOS 15); build from source, no signed release.

**Product:** [github.com/okoryem/split-seek](https://github.com/okoryem/split-seek)

**Pricing / access:** Free MIT source build; you pay for your own Jev calls (image access required). Checked 2026-10-20. Source inspected; live app not run on the review host.

[Full SplitSeek guide](splitseek.md) · [Source](https://github.com/okoryem/split-seek)

### SpotAsk

`Open source` · `Free`

Native macOS menu-bar assistant: summon it with a hotkey to ask your own model (BYOK), act on selected text in any app, or route a question to web AI, desktop apps or local CLI agents, with an optional Jev decision that picks the destination and shows its confidence before sending.

**Jev's role:** Optional: Jev picks which destination (web AI, desktop app or CLI agent) a question should go to, with a confidence shown before sending.

**Platform:** macOS 15+ (Apple Silicon and Intel); DMG releases (v0.3.1 on 2026-10-19) and Homebrew cask.

**Product:** [shiquda.github.io/SpotAsk/](https://shiquda.github.io/SpotAsk/)

**Pricing / access:** Free AGPL-3.0 app; you pay your own model provider and Jev calls. Checked 2026-10-20. Source inspected; live app not run on the review host.

[Full SpotAsk guide](spotask.md) · [Source](https://github.com/shiquda/SpotAsk)

### Suddenly

`Open source` · `Free source build` · `Commercial`

Comic maker for the Mac that turns photos or drawings and a text script into lettered pages, with optional Jev assistance for dialogue delivery and picture matching.

**Jev's role:** Optional. With the user's TypeSafe key, jev-latest chooses how each script line is delivered, matches pictures to panels and locates named characters in pictures.

**Platform:** macOS 14 or later; build from source with Xcode 16 or later.

**Pricing / access:** Free to build from source under MIT. Manual comic making needs no AI. Optional Jev features use your own TypeSafe key, and OpenRouter keys are used for script writing and drawing; both may incur [provider charges](https://typesafe.ai/pricing). A separate hosted plan pays for writing and drawing on Suddenly's server after a few free uses; see the [plan definitions](https://github.com/tiagoantunespt/suddenly/blob/0136a002a103ec5644f698cb6e9a1a62039edc69/server/plans.toml). Commercial service; this is not an endorsement. Checked 2026-12-31. License: MIT.

[Full Suddenly guide](suddenly.md) · [Source](https://github.com/tiagoantunespt/suddenly)

### Switchyard

`Open source` · `Free source build` · `BYOK`

macOS menu-bar app that opens every link in the right Dia/Chrome profile; TypeSafe Jev decides uncovered links and confident answers become local rules.

**Access:** Build the [MIT source](https://github.com/kevinebaugh/switchyard) on macOS with a TypeSafe API key. No app purchase fee; each Jev judgment can incur provider charges. Source inspected; macOS build/live routing not run on the Linux review host. Distinct from FrancoisChastel/jev-router's Switchyard-style naming.

[Full Switchyard guide](switchyard.md) · [Source](https://github.com/kevinebaugh/switchyard)

### Tab (Mac next-action autocomplete)

`Source available` · `Free source build` · `BYOK`

Hackathon proof of concept that predicts your next action on a Mac and shows it as a gray ghost (a highlighted button or gray text); press Tab to do it. Jev picks among code-proposed candidate actions, and x402 paywalls become testnet payments with an amount check.

**Jev's role:** Jev picks the next action from code-proposed candidates, with a calibrated confidence.

**Platform:** macOS (source build; work in progress)

**Product:** [github.com/alaramartin/paradigmhacks](https://github.com/alaramartin/paradigmhacks)

**Pricing / access:** Free source; no license file on the reviewed commit (all rights reserved by default). Testnet payments only. Checked 2026-10-16. Source inspected; live app not run on the review host.

[Full Tab (Mac next-action autocomplete) guide](tab-mac-next-action.md) · [Source](https://github.com/alaramartin/paradigmhacks)

### Tally (automatic time, income and evidence tracking for hourly contract work)

`Open source` · `Free source build`

Menu bar app for hourly contractors that records which app, window and tab you are in every few seconds, assigns time to projects by your rules, seals intervals into a hash-chained ledger and bills only explicit client sessions; optionally Jev assigns unmatched windows to projects (at 80% confidence or more) and to activity categories.

**Jev's role:** Optional classifier: windows no rule matches go to Jev once per window for a project or category; Jev never puts time on a client.

**Platform:** macOS; build from source (self-signed release builds).

**Product:** [github.com/0Calories/tally](https://github.com/0Calories/tally)

**Pricing / access:** Open source (MIT); free source build. Optional Jev calls are billed to your own TypeSafe key. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full Tally (automatic time, income and evidence tracking for hourly contract work) guide](tally-contract-time.md) · [Source](https://github.com/0Calories/tally)

### Third Hand by shhivv (macOS chat assistant that operates apps, with Jev choosing the control when a step is ambiguous)

`Open source` · `Free` · `BYOK`

A macOS assistant you chat with: tag an app ("@Spotify play something chill") and Third Hand reads its accessibility controls, clicks and types, and checks the result, in the foreground or in the background. ChatGPT plans the steps, and Jev picks the right control when a label is ambiguous. It is built on the author's arc-cua driver, and the author describes it as a proof that Jev can be used for computer use.

**Jev's role:** Grounding: ChatGPT plans the steps; when a step's label is ambiguous or doesn't match exactly, Jev picks the control from the candidates that fit. A TypeSafe key is required.

**Platform:** macOS 14+ on Apple Silicon (signed, notarized release v0.1.3) or an Xcode 15+ source build.

**Product:** [github.com/shhivv/third-hand](https://github.com/shhivv/third-hand)

**Pricing / access:** Free MIT app. Requires a ChatGPT plan that allows third-party apps (sign in with ChatGPT) and your own TypeSafe key; both are billed by their providers. Checked 2026-12-16. Source inspected; live app not run on the review host.

[Full Third Hand by shhivv (macOS chat assistant that operates apps, with Jev choosing the control when a step is ambiguous) guide](third-hand.md) · [Source](https://github.com/shhivv/third-hand)

### TipTour

`Open source` · `Free source build` · `BYOK`

Use a macOS menu bar companion to act on typed click requests. Jev chooses among locally detected controls and judges completion or missing targets. A separate Gemini mode handles voice and writing.

**Access:** macOS 14.2+, a source build with Xcode, a TypeSafe key, and desktop permissions. Gemini mode needs its own key. Source is MIT licensed; provider usage can incur charges. Eight isolated decision tests passed; the full app, packaged releases, and live desktop actions were not tested.

[Full TipTour guide](tiptour.md) · [Source](https://github.com/milind-soni/tiptour-macos)

### Usher (macOS menu bar app that sizes the focused window by the kind of work, classified by Jev)

`Open source` · `Free source build` · `BYOK`

When you switch windows, Usher sends the app name and window title to Jev on OpenRouter, sorts the window into Code, Reference, Media, Writing, Chat or Ambient, gives it that category's share of the screen (two-thirds for code, full for media) and arranges the other windows around it. Shares are adjustable from the menu bar, answers are cached per app and title, and with no network or key it guesses from the app.

**Jev's role:** Classifies the focused window's kind of work so Usher can size it.

**Platform:** macOS 13+; build from source with Swift (no release binary verified).

**Product:** [github.com/jabreeflor/usher](https://github.com/jabreeflor/usher)

**Pricing / access:** Free source build; bring your own OpenRouter key. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full Usher (macOS menu bar app that sizes the focused window by the kind of work, classified by Jev) guide](usher.md) · [Source](https://github.com/jabreeflor/usher)

### voice-browser

`Open source` · `Free source build` · `BYOK`

macOS command bar that drives Chromium, Dia, Arc or Chrome from plain English; TypeSafe Jev (or SubQ Snap) picks clicks and targets for fast single actions and goal chains.

**Jev's role:** Jev decides intent and UI targets for spoken or typed browser commands before Playwright/automation acts.

**Platform:** macOS (source build)

**Product:** [github.com/ken-code-wq/voice-browser#readme](https://github.com/ken-code-wq/voice-browser#readme)

**Pricing / access:** Free MIT source; TypeSafe or SubQ key for decisions.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full voice-browser guide](voice-browser.md) · [Source](https://github.com/ken-code-wq/voice-browser)

### voicecom-jev by Matthew Ruiz Diaz (hold a key, say several commands at once, and Jev decides what your Mac does)

`Open source` · `Free source build` · `BYOK`

Push-to-talk voice control for macOS: local faster-whisper transcribes, Jev decides which command each part of the sentence is, whether it is destructive or just filler, and which button you meant, and plain code runs the actions with a confirm step for risky or unsure ones.

**Jev's role:** Choice over the command set for the whole sentence and each candidate split, plus Noul checks for destructive steps and filler; thresholds decide run, ask or ignore.

**Platform:** macOS (Apple Silicon or Intel).

**Product:** [github.com/MatthewRuizDiaz/voicecom-jev](https://github.com/MatthewRuizDiaz/voicecom-jev)

**Pricing / access:** Free MIT source build; Jev calls are billed to your own TypeSafe key. Speech-to-text runs locally. Checked 2026-11-20. Source inspected; live app not run on the review host.

[Full voicecom-jev by Matthew Ruiz Diaz (hold a key, say several commands at once, and Jev decides what your Mac does) guide](voicecom-jev.md) · [Source](https://github.com/MatthewRuizDiaz/voicecom-jev)

### voicenav by Lucas Young (operate a Mac by voice through a router: fixed intents, saved routines, Jev, then Claude computer use)

`Open source` · `Free source build` · `BYOK`

Voice control for the whole Mac: local streaming Whisper feeds a router that tries fixed intents first, then routines learned from Claude's own successful runs, then Jev picking one control or routine from the front window's accessibility tree in about 0.2 s, and only then Claude computer use. On the author's 32-case bench Jev got 30 exact with no wrong actions at a 186 ms median against Claude's 1,501 ms. Run and decision logs feed routine promotion and labelled examples for the Jev tier, with eval harnesses for every tier.

**Jev's role:** The fast decision tier: picks a control or saved routine from the accessibility tree, with a confidence threshold before falling back to Claude.

**Platform:** macOS (Python 3.12 + Swift accessibility helper); build from source.

**Product:** [github.com/Giant-Leap-ai/voicenav](https://github.com/Giant-Leap-ai/voicenav)

**Pricing / access:** Free MIT source build; you pay your own Anthropic and TypeSafe usage. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full voicenav by Lucas Young (operate a Mac by voice through a router: fixed intents, saved routines, Jev, then Claude computer use) guide](voicenav.md) · [Source](https://github.com/Giant-Leap-ai/voicenav)

### Wingman by chyiiiiiiiiiiii (macOS menu-bar reply helper where Jev reads the chat and ranks drafts)

`Open source` · `Free source build` · `BYOK`

A macOS menu-bar companion that reads the chat in front of you (Slack, Discord, Messenger, Instagram, Threads, LINE, Telegram) and suggests three replies. Jev decides what the message wants, whether and how soon to reply and which reply strategies fit, an LLM writes one draft per strategy, and Jev scores the drafts. Wingman types the one you pick; you press Enter yourself. Distinct from the listed Wingman by adrianliechti.

**Jev's role:** Decider and ranker: Jev answers six typed questions about the last messages, the app keeps the three likeliest reply strategies (or stops when no reply is needed), and Jev scores the drafts. The LLM only writes text.

**Platform:** macOS 14+; built from source with Xcode 16+ (`scripts/install.sh`).

**Product:** [github.com/chyiiiiiiiiiiii/jev-wingman](https://github.com/chyiiiiiiiiiiii/jev-wingman)

**Pricing / access:** Free MIT source build. An OpenRouter key is required for drafting (DeepSeek V4.1 Flash by default); a TypeSafe key is optional. Usage is billed to your own keys. Checked 2026-12-17. Source inspected; live app not run on the review host.

[Full Wingman by chyiiiiiiiiiiii (macOS menu-bar reply helper where Jev reads the chat and ranks drafts) guide](jev-wingman.md) · [Source](https://github.com/chyiiiiiiiiiiii/jev-wingman)

### YapCut (local talking-head video editor that cuts, titles, zooms, captions and grades a take, with an optional Jev frame check)

`Open source` · `Free source build` · `BYOK`

Mac app and Claude Code plugin that turns a raw talking-head video into cut, titled, zoomed and captioned vertical Reel versions, each graded with a list of failed checks. The edit runs on your Mac with the Claude Code or Codex CLI you already use. An optional TypeSafe frame check sends frames at 2 fps to Jev with yes/no questions and face and problem boxes (text over the face, cut-off text, broken frames), grouped into issues with a fix each.

**Jev's role:** Optional frame check that answers yes/no questions and returns face and problem boxes for each frame of an edited video, so layout issues become fixable checks.

**Platform:** macOS on Apple silicon (local web studio at localhost:4901; Claude Code plugin)

**Product:** [tools.techguyverlabs.org/t/yapcut](https://tools.techguyverlabs.org/t/yapcut)

**Pricing / access:** Free source build (MIT). It uses the Claude Code or Codex plan you already have; the optional TypeSafe frame check is billed to your own key (about $0.042 per million input tokens per the source). Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full YapCut (local talking-head video editor that cuts, titles, zooms, captions and grades a take, with an optional Jev frame check) guide](yapcut.md) · [Source](https://github.com/royherma/yapcut)

### YapSketch

`Open source` · `Free source build` · `BYOK`

macOS app for explaining bugs by talking and pointing: record your screen and voice, and Jev splits what you said into points, matches each to what you showed, and picks the clearest screenshot, then puts numbered text plus images on your clipboard for a coding agent.

**Jev's role:** Jev aligns transcript segments with on-screen gestures and picks the best frame for each point.

**Platform:** macOS 15+ (build from source with `./scripts/build-app.sh`).

**Product:** [github.com/farouqaldori/yapsketch](https://github.com/farouqaldori/yapsketch)

**Pricing / access:** Free source build; Jev calls are billed by TypeSafe, Opper, or OpenRouter. Speech-to-text runs locally by default. Source inspected; live app not run on the review host.

[Full YapSketch guide](yapsketch.md) · [Source](https://github.com/farouqaldori/yapsketch)

### zapzero (inbox zero for WhatsApp on your Mac, where Jev triages every chat and you send each draft yourself)

`Open source` · `Free source build` · `BYOK`

Mac tool that reads the WhatsApp Desktop app's own database read-only and triages every chat: who is waiting on whom, how urgent, and who the person is to you. Jev does the triage and a small chat model drafts replies in your own tone; you review each draft and press Enter in WhatsApp yourself. The panel UI is in Portuguese.

**Jev's role:** Triages each WhatsApp chat for wait state, urgency, person and area.

**Platform:** macOS with WhatsApp Desktop (source build; launchd agent installed by setup).

**Product:** [zapzero.dev](https://zapzero.dev)

**Pricing / access:** Free source build under MIT; you pay OpenRouter through your own key. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full zapzero (inbox zero for WhatsApp on your Mac, where Jev triages every chat and you send each draft yourself) guide](zapzero.md) · [Source](https://github.com/vibegui/zapzero)

## Android apps

### Android Voice Control by dbrodie (say a task and GPT-Live hands it to an on-device loop where Jev picks each tap, type or swipe)

`Open source` · `Free source build` · `BYOK`

Floating mic bubble over every app: you say a task such as "open settings and turn on Bluetooth", GPT-Live turns it into a crisp instruction, and the phone runs a screenshot → decide → act loop through an accessibility service, asking Jev which tap, typing or swipe comes next until the task is done. Based on System One Computer Use by brainstormity.

**Jev's role:** Jev chooses the next tap, typing or swipe from each screenshot until the spoken task is done.

**Platform:** Android 11+ (arm64 APK v0.1.1 on GitHub Releases, published 2026-11-13); no Play Store listing verified

**Product:** [github.com/dbrodie/android-voice-control](https://github.com/dbrodie/android-voice-control)

**Pricing / access:** Free APK and source; TypeSafe usage on your key, plus a ChatGPT Plus/Pro plan or OpenAI API usage for voice. Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full Android Voice Control by dbrodie (say a task and GPT-Live hands it to an on-device loop where Jev picks each tap, type or swipe) guide](android-voice-control-dbrodie.md) · [Source](https://github.com/dbrodie/android-voice-control)

### Audience Moderator (Android counter for people and raised hands, with an optional Jev round insight)

`Open source` · `Free source build`

Android helper for event moderators: counts people and raised hands on-device (MediaPipe or YOLOv8n-pose), runs timed question rounds, picks a random audience member, and can optionally send round results, or one photo you confirm, to Jev for a short insight and a second count; camera pictures are never saved and there is no face recognition.

**Jev's role:** Optional insight: one Choice and one Noul question about a round, plus an experimental photo check.

**Platform:** Android arm64; debug APK built from source. The author notes the APK had not been run on a device at the time of writing.

**Product:** [github.com/irvan-putra/jev-moderator](https://github.com/irvan-putra/jev-moderator)

**Pricing / access:** Open source (AGPL-3.0); free source build. Optional Jev calls are billed to your own TypeSafe key. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full Audience Moderator (Android counter for people and raised hands, with an optional Jev round insight) guide](audience-moderator-jev.md) · [Source](https://github.com/irvan-putra/jev-moderator)

### axo-launcher

`Open source` · `Free source build` · `BYOK`

Minimalist Android launcher (Portuguese docs): text-only home, grayscale screen and delays for distracting apps; quick-capture phrases are classified offline, with TypeSafe Jev deciding the ambiguous ones.

**Jev's role:** When the offline keyword classifier is unsure what kind of item a phrase is, Jev (`typesafe/jev-1.13` via OpenRouter) chooses among the offered types; cached, capped at 300 calls/day.

**Platform:** Android 8+ (build from source; tuned for Xiaomi HyperOS)

**Product:** [github.com/axolutions/axo-launcher#readme](https://github.com/axolutions/axo-launcher#readme)

**Pricing / access:** Free MIT source; optional OpenRouter key for Jev (reported ~US$0.000018 per phrase).

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full axo-launcher guide](axo-launcher.md) · [Source](https://github.com/axolutions/axo-launcher)

### bianzhu-android (personal Android assistant fork with TypeSafe Jev as a judge provider)

`Open source` · `Free source build` · `BYOK`

Personal-maintained Android assistant based on jev-chat/jev-chat-jarvis: visible-text OCR, WeChat helpers, local contact memory and reply suggestions, with TypeSafe direct connect among several judge providers for decisions users confirm before send.

**Jev's role:** Optional TypeSafe-direct judge provider among OpenRouter / Bocha Jev / Vercel / OpenCode Zen / custom endpoints for reply and relationship suggestions; messages are user-confirmed before send.

**Platform:** Android (personal fork of jev-chat-jarvis).

**Product:** [github.com/xlgbyyds/bianzhu-android](https://github.com/xlgbyyds/bianzhu-android)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full bianzhu-android (personal Android assistant fork with TypeSafe Jev as a judge provider) guide](bianzhu-android.md) · [Source](https://github.com/xlgbyyds/bianzhu-android)

### Der Jev (Android scanner where Jev picks the answer to each multiple-choice question)

`Open source` · `Free source build` · `BYOK`

Android app that reads a photo of multiple-choice questions on the phone (Google ML Kit OCR), has a reader model on OpenRouter pull out each question and its options, and asks Jev 1.14 to choose an answer, showing Jev's probability for every option, a per-question retry and a "check before submitting" note. Only the scanned text is sent, never the image.

**Jev's role:** Gets one choice question per extracted multiple-choice question and picks the answer, returning a probability for every option; a separate reader model turns the scanned text into questions first.

**Platform:** Android (API 24+); arm64 testing-build APK v1.7.2 on GitHub Releases (pre-release, published 2026-12-12), or a development build from source. Does not run in Expo Go.

**Product:** [github.com/boredom1234/der-jev](https://github.com/boredom1234/der-jev)

**Pricing / access:** Free MIT source and free testing-build APKs on GitHub Releases (pre-release, sideload only; no Play Store listing). You need your own OpenRouter key: Jev 1.14 calls and any paid reader model are billed to it, and free reader models have OpenRouter request caps. Checked 2026-12-12. Source inspected; live app not run on the review host.

[Full Der Jev (Android scanner where Jev picks the answer to each multiple-choice question) guide](der-jev.md) · [Source](https://github.com/boredom1234/der-jev)

### DotLauncher (Android home app in a waybar/walker style where Jev finds apps by meaning and sorts them into categories)

`Open source` · `Free source build` · `BYOK`

Simple Android home app with a pixel-font, Omarchy-style bar and search: when no name matches, Jev picks installed apps by meaning ("music" finds music apps), and apps with no or too-broad categories are sorted into category pages by Jev once, with the answer kept on the device.

**Jev's role:** Jev picks matching apps by meaning when name search finds nothing, and assigns categories to apps that declare none or only "Productivity".

**Platform:** Android (tested by the author on Android 13 and 16); source build, no store release verified

**Product:** [github.com/ptyhard/dot-launcher](https://github.com/ptyhard/dot-launcher)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full DotLauncher (Android home app in a waybar/walker style where Jev finds apps by meaning and sorts them into categories) guide](dotlauncher-android.md) · [Source](https://github.com/ptyhard/dot-launcher)

### DSB (trust-first Android AI assistant with a Jev command gate)

`Open source` · `Free source build`

Open-source Android assistant built on DeepSeek Harness that operates apps on a background virtual display of your own phone, with execution gates, a task ledger and audit logs; an optional Jev gate classifies suspicious shell commands before they run.

**Jev's role:** Optional safety gate: Jev classifies the kind of each suspicious shell command and whether it would leak secrets, in shadow (log-only) mode by default.

**Platform:** Android 11+ via the project's installer; validated so far on the maintainer's device and an arm64 emulator.

**Product:** [github.com/tianye1999/dsb](https://github.com/tianye1999/dsb)

**Pricing / access:** Open source (Apache-2.0); free to install. DeepSeek and TypeSafe usage are billed to your keys. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full DSB (trust-first Android AI assistant with a Jev command gate) guide](dsb.md) · [Source](https://github.com/tianye1999/dsb)

### Edge Hybrid Agent by knarayanareddy (an on-device plus cloud AI agent for Android where Jev routes prompts and guards tools)

`Source available` · `Free source build` · `BYOK`

An Android agent that pairs on-device inference (MediaPipe / LiteRT) with cloud models through OpenRouter, Anthropic or Gemini. Before dispatch Jev scores prompt complexity, risk and token budget to pick the tier, blocks destructive tool actions, prunes tools, and checks answers afterwards; the app also keeps a learning ledger and supports MCP.

**Jev's role:** Routes each prompt between on-device and cloud tiers, scores destructive tool actions and prunes the tool list before the model runs.

**Platform:** Android app (Kotlin, Gradle); build from source and sideload.

**Product:** [github.com/knarayanareddy/edge-hybrid-agent](https://github.com/knarayanareddy/edge-hybrid-agent)

**Pricing / access:** Free source build (no licence file); cloud model and Jev calls on your own keys. Checked 2026-12-05. Source inspected; live app not run on the review host.

[Full Edge Hybrid Agent by knarayanareddy (an on-device plus cloud AI agent for Android where Jev routes prompts and guards tools) guide](edge-hybrid-agent.md) · [Source](https://github.com/knarayanareddy/edge-hybrid-agent)

### Jev Chat Assistant

`Open source` · `Free source build` · `BYOK`

Non-invasive Android overlay: Accessibility reads on-screen chat; TypeSafe Jev (OpenRouter Decisions) judges intent/danger/action and ranks drafted replies; fill-only paste (never auto-send). WeChat first.

**Access:** build the [MIT source](https://github.com/jev-chat/jev-chat-jarvis) (JDK 17, Android SDK 35) with an OpenRouter API key plus Accessibility/overlay permissions. No app purchase fee; OpenRouter/Jev usage is separate. Source inspected; APK build and live calls not run on the Linux review host. Distinct from desktop WeChat-log analyzers and the separate Android UI-agent SDK listed under Developer tools.

[Full Jev Chat Assistant guide](jev-chat-jarvis.md) · [Source](https://github.com/jev-chat/jev-chat-jarvis)

### Jev Universal OCR (Android 11+ chat copilot that reads chats with on-device OCR and uses Jev to judge intent and rank replies)

`Open source` · `Free source build` · `BYOK`

An Android fork of jev-chat/jev-chat-jarvis that reads the visible chat with bundled offline ML Kit OCR (so it works where the accessibility tree is empty), shows the exact recognised conversation for one-tap correction, and suggests ranked replies in your tone per contact. It only appears on apps you allowlist, runs on manual trigger, and never sends a message for you.

**Jev's role:** Judge: Jev (`typesafe/jev-1.13` on OpenRouter by default, `jev-latest` with TypeSafe direct) judges the conversation's intent and ranks candidate replies; a separate OpenAI-compatible model you configure writes the reply drafts.

**Platform:** Android 11+ (arm64-v8a) APK; sideloaded, not on Google Play.

**Product:** [github.com/qhp54457-lang/jev-universal-ocr](https://github.com/qhp54457-lang/jev-universal-ocr)

**Pricing / access:** Free APK on [GitHub Releases](https://github.com/qhp54457-lang/jev-universal-ocr/releases) (v1.4.2, 2026-12-14) or build from MIT source. Bring your own judge key (OpenRouter by default, or TypeSafe direct, Vercel AI Gateway, OpenCode Zen, Bocha or a custom endpoint) and a reply-model key; provider charges apply. Checked 2026-12-14. Source inspected; live app not run on the review host.

[Full Jev Universal OCR (Android 11+ chat copilot that reads chats with on-device OCR and uses Jev to judge intent and rank replies) guide](jev-universal-ocr.md) · [Source](https://github.com/qhp54457-lang/jev-universal-ocr)

### JevBystander

`Open source` · `Free source build` · `BYOK`

Android Accessibility WeChat reader: TypeSafe Jev judges intent/emotion/urgency/stance and shows three Toasts only (~861 KB APK, zero third-party deps).

**Access:** install the [MIT Release APK](https://github.com/Nisaka520/JevBystander/releases/latest) or build the [source](https://github.com/Nisaka520/JevBystander) (JDK 17, Android SDK 35) with a TypeSafe key and Accessibility enabled. No app purchase fee; TypeSafe usage is separate. Source inspected; APK/device/live not run on the Linux review host. Sister of JevIntent; judgment-only vs reply-drafting Jev Chat Assistant.

[Full JevBystander guide](jev-bystander.md) · [Source](https://github.com/Nisaka520/JevBystander) · [Product page](https://nisaka520.github.io/JevBystander/)

### JevGuide

`Open source` · `Free source build` · `BYOK`

Android WeChat relationship-progress assistant: Accessibility or screenshot vision reads the chat; TypeSafe Jev scores intent/emotion/affinity; a chat model drafts three reply candidates on a sticky overlay (never auto-sends).

**Access:** install the [MIT Release APK](https://github.com/Nisaka520/JevGuide/releases/latest) or build the [source](https://github.com/Nisaka520/JevGuide) (JDK 17, Android SDK 35) with a TypeSafe key plus optional chat/vision keys. No app purchase fee; provider usage is separate. Source inspected; APK/device/live not run on the Linux review host. Sister of JevBystander/JevIntent; distinct from reply-drafting Jev Chat Assistant.

[Full JevGuide guide](jevguide-nisaka520.md) · [Source](https://github.com/Nisaka520/JevGuide) · [Product page](https://nisaka520.github.io/JevGuide/)

### JevIntent

`Open source` · `Free source build` · `BYOK`

FkWeChat/LSPosed WeChat plugin: long-press a message for TypeSafe Jev intent/emotion/urgency/stance overlays—no reply text, no send.

**Access:** copy the [MIT plugin files](https://github.com/Nisaka520/JevIntent) into FkWeChat with a TypeSafe API key. No app purchase fee; TypeSafe usage is separate. Source inspected; device/live calls not run on the Linux review host. Sister of JevBystander; distinct from reply-drafting Jev Chat Assistant.

[Full JevIntent guide](jev-intent.md) · [Source](https://github.com/Nisaka520/JevIntent)

### Mika by WangZan (on-device Android AI agent that operates apps and the web, with an optional Jev mode for intent and route decisions)

`Open source` · `Free` · `BYOK`

Android agent that opens apps, taps, types and scrolls on a separate background screen while you keep using the phone, with a built-in browser, schedules, memory and a Linux sandbox for files. There is no Mika server: you bring your own model key or sign in with a supported account. An optional Jev decision mode classifies each request as discussion, reading or action and picks saved routes for repeat tasks, falling back to the main model when unsure.

**Jev's role:** Optional router. When enabled under Settings › Models › Decision model · Jev, Jev classifies intent at the chat entry point and selects saved routes when experience replay is on; the main model still plans and calls tools, and Jev never operates the phone or replaces confirmation gates.

**Platform:** Android phone (APK from GitHub Releases); phone control needs wireless-debugging pairing.

**Product:** [github.com/wangzan101/Mika/releases/latest](https://github.com/wangzan101/Mika/releases/latest)

**Pricing / access:** Free Apache-2.0 app and source. You pay your own model provider; Jev calls are billed by TypeSafe or OpenRouter when the optional mode is on. Checked 2026-11-27. Source inspected; live app not run on the review host.

[Full Mika by WangZan (on-device Android AI agent that operates apps and the web, with an optional Jev mode for intent and route decisions) guide](mika.md) · [Source](https://github.com/wangzan101/Mika)

### Mobile Agent (KYRIE66nb)

`Open source` · `Free` · `BYOK`

Open-source on-device Android AI agent (Chinese/English) that sees and taps the screen, with an optional dedicated decision backend — TypeSafe Jev or self-hosted Laya over `/v1/systemone` — for safety-gate verdicts and low-risk navigation choices; off by default, SHADOW/ENFORCE modes, explicit consent.

**Access:** install the free APK from [GitHub Releases](https://github.com/KYRIE66nb/mobile-agent/releases/latest) or build the [Apache-2.0 source](https://github.com/KYRIE66nb/mobile-agent). Requires your own model key; the optional Jev backend uses your own TypeSafe key (usage billed by TypeSafe). Early-stage; source inspected, app not run on the review host.

[Full Mobile Agent (KYRIE66nb) guide](mobile-agent.md) · [Source](https://github.com/KYRIE66nb/mobile-agent)

### Notiq

`Source available` · `Free source build` · `BYOK`

Native Android notification filter: natural-language rules plus TypeSafe Jev (or self-hosted FastJev) Choice keep/filter/uncertain.

**Access:** build the [source](https://github.com/chengyongru/notiq) (JDK/Android SDK) with Notification Access and a TypeSafe or FastJev endpoint/key. No app purchase fee; inference separate. **No LICENSE** at tip—not Open source. Source inspected; device/live not run on Linux review host.

[Full Notiq guide](notiq.md) · [Source](https://github.com/chengyongru/notiq)

### NotiSift (Android notification organizer where a decision model such as Jev sorts each notification)

`Open source` · `Free`

Open-source Android app that rebuilds your notification drawer: each notification is decided as Important, Later or Junk and grouped, with important ones on top and the rest in quiet day and group stacks. Decision models (Jev, Perplexity's, or a self-hosted one) or chat models can do the sorting with your own key; codes, chats, calls and alarms never leave the phone, and your own rules always win. Works offline without AI.

**Jev's role:** Optional per-notification decision: Important, Later or Junk, plus its group.

**Platform:** Android; build from source and sideload (no store listing verified).

**Product:** [github.com/procoder-net/notisift](https://github.com/procoder-net/notisift)

**Pricing / access:** Open source (MIT); free. AI sorting is billed to your own provider key. Checked 2026-10-28. Source inspected; live app not run on the review host.

[Full NotiSift (Android notification organizer where a decision model such as Jev sorts each notification) guide](notisift.md) · [Source](https://github.com/procoder-net/notisift)

### OpenMob (self-hosted server and Android companion app that lets AI agents use a phone over REST or MCP, with optional Jev for screen and tap checks)

`Open source` · `Free source build` · `BYOK`

Self-hosted server with a REST API and an MCP endpoint that lets an AI agent operate a real Android phone, either on its own goal ("open Settings and go to Display") or step by step from your agent. A companion app pairs by QR code, reads the screen through Android Accessibility and checks every action on the phone, refusing banking and password apps. With a TypeSafe key, Jev classifies screen state, rates how risky a tap is and picks the next step; a Faster mode can also send small screenshots.

**Jev's role:** Optional classifier for screen state, tap risk and next step.

**Platform:** Self-hosted server with an Android companion app (Android 11+, ARM64, per the README).

**Product:** [github.com/andkhong/openmob](https://github.com/andkhong/openmob)

**Pricing / access:** Free source build under MIT; you supply model provider keys, optional TypeSafe key and hosting. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full OpenMob (self-hosted server and Android companion app that lets AI agents use a phone over REST or MCP, with optional Jev for screen and tap checks) guide](openmob.md) · [Source](https://github.com/andkhong/openmob)

### QuietFlow (Android notification attention manager with opt-in Jev classification)

`Open source` · `Free source build` · `BYOK`

Android proof of concept that listens to notifications and sorts them into five attention classes, from action required to hide; local safety rules protect OTP, security, finance, calls and system notifications, Jev classifies the rest when you opt in, and observation mode (never dismissing anything) is the default.

**Jev's role:** Optional but central: with a key and explicit permission, Jev picks one of the five classes for redacted notification text, with confidence; high-confidence results drive active-mode actions.

**Platform:** Android 10+, built from source or from the CI debug APK artifact; not on Google Play.

**Product:** [github.com/KoheiTakada/QuietFlow](https://github.com/KoheiTakada/QuietFlow)

**Pricing / access:** Open source (MIT); free source build. Jev calls are billed to your TypeSafe key. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full QuietFlow (Android notification attention manager with opt-in Jev classification) guide](quietflow.md) · [Source](https://github.com/KoheiTakada/QuietFlow)

### Simple Launcher

`Open source` · `Free source build` · `BYOK`

Minimal Android home app styled after Omarchy's waybar and walker: status bar, next event, notifications, recent apps, and a fuzzy app search where Jev picks the app by meaning when nothing matches by name.

**Jev's role:** Semantic fallback in search: when no prefix or word-start match exists, Jev chooses the app that fits the query (for example "music" finds the music app).

**Platform:** Android (build from source and sideload; tested on Pixel 4a, Android 13; no Play Store listing verified).

**Product:** [github.com/polidog/simple-launcher](https://github.com/polidog/simple-launcher)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Simple Launcher guide](simple-launcher.md) · [Source](https://github.com/polidog/simple-launcher)

### Winnow by Eric Florenzano (Android SMS app that classifies every text before it can buzz your phone, Jev first)

`Open source` · `Free` · `BYOK`

Full SMS/MMS app for Android that replaces Google Messages as your default and decides, for each incoming text, whether it deserves your attention: personal and transactional notify, marketing arrives silently, political and spam go to Filtered with no notification, and nothing is deleted. Decisions come from rules on the phone, an on-phone model you train with one-tap labels, and an optional classifier service: Jev by TypeSafe or OpenRouter, any System One server, or any OpenAI-compatible model. Each filtered conversation says what decided it and why.

**Jev's role:** Optional classifier service: answers a typed choice over five categories for texts the on-phone rules and model leave undecided, after redaction.

**Platform:** Android 12 or later; APK from GitHub Releases (v0.1.73 on 2026-11-06), not on Google Play. SMS/MMS only, no RCS.

**Product:** [github.com/ericflo/winnow](https://github.com/ericflo/winnow)

**Pricing / access:** Free APK and MIT source; the optional Jev service is billed to your own TypeSafe or OpenRouter key (the author estimates about $0.0001 a text). Checked 2026-11-19. Source inspected; live app not run on the review host.

[Full Winnow by Eric Florenzano (Android SMS app that classifies every text before it can buzz your phone, Jev first) guide](winnow-sms-ericflo.md) · [Source](https://github.com/ericflo/winnow)

## iOS apps

### Agent Approve by Agent Approve LLC (iPhone and Apple Watch approvals for AI coding agents, with Jev-powered Policy Rules that check each action)

`Closed source` · `Paid` · `Commercial`

Monitor Claude Code, Codex, Cursor and other coding agents from an iPhone or Apple Watch and approve or deny their requests away from the keyboard. Version 0.9 adds Policy Rules powered by Jev: rules you write (with examples and counterexamples) are checked against agent actions that the Allow, Deny and Ask lists have not already decided.

**Jev's role:** Per the vendor, Jev is the default decision model behind Agent Approve Fast: it checks each undecided agent action against your Policy Rules, with a per-rule match threshold; you can connect your own decision-model provider instead.

**Platform:** iPhone and Apple Watch app (App Store) plus an installer that adds hooks to the coding agents on your computer (Cursor, Claude Code, Codex, Antigravity, OpenCode, Pi, Hermes, OpenClaw, OpenHands, VS Code Copilot, Copilot CLI, Windsurf).

**Product:** [agentapprove.com](https://agentapprove.com)

**Pricing / access:** Paid subscription: Solo $7.99/month (5,000 AI credits, 3 agents or subagents at once) and Pro $14.99/month (15,000 AI credits, 7 at once), chosen in the app; eligible new subscribers get a 7-day free trial with 2,000 AI credits ([pricing](https://agentapprove.com/pricing), checked 2026-11-26). Rule checks through Agent Approve Fast use plan credits; no separate TypeSafe key is needed. Closed source — implementation not inspected; Jev evidence is the vendor's changelog, pricing page and [X post](https://x.com/agentapprove/status/2125009080440025264). Not an endorsement.

[Full Agent Approve by Agent Approve LLC (iPhone and Apple Watch approvals for AI coding agents, with Jev-powered Policy Rules that check each action) guide](agent-approve.md) · [Source](https://agentapprove.com) · [Product homepage](https://agentapprove.com)

### Bearly (smart-glasses shopping helper where Jev reads what each spoken sentence asks for and boxes the items you look at)

`Source available` · `Free source build` · `BYOK`

Hackathon prototype for Meta smart glasses: look at something and say what you want, and Bearly identifies it, finds the cheapest match in the Shopify catalog and buys it on "yup" (Stripe test mode), can email the invoice and logs inspection notes with photos. Gemini Live is the voice agent; Jev classifies each sentence into intents like find, buy, skip or note and draws the boxes around items in view.

**Jev's role:** Jev classifies each spoken sentence into a shopping or inspection intent and draws boxes around items in the camera view.

**Platform:** iPhone app with Meta smart glasses plus a laptop web screen; source build only, no App Store listing verified

**Product:** [github.com/jungkeun-hong/bearly](https://github.com/jungkeun-hong/bearly)

**Pricing / access:** Public source with no license file (all rights reserved by default); no purchase fee, provider usage on your keys, Stripe in test mode. Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full Bearly (smart-glasses shopping helper where Jev reads what each spoken sentence asks for and boxes the items you look at) guide](bearly-smart-glasses-shopping.md) · [Source](https://github.com/jungkeun-hong/bearly)

### CareBridge by Anand Rajaram (older people ask for help by speaking in their own language; Jev sorts each request)

`Open source` · `Free source build` · `BYOK`

Expo app with its own API: an older person records a request in their own language, on-device Whisper transcribes and translates it to English on the phone, and the server sorts it into food, medicine, transport, household or personal care with Jev so helpers see it in the right queue. Requests keep the original transcript and a step-by-step status history; without a TypeSafe key everything still works and requests are saved as not sorted yet.

**Jev's role:** Classifies each translated request into a care category on the server.

**Platform:** iOS and Android (Expo development build; Expo Go cannot run the speech model); build from source.

**Product:** [github.com/anandrajaram21/CareBridge](https://github.com/anandrajaram21/CareBridge)

**Pricing / access:** Free source build (MIT); Jev calls use your own TypeSafe key. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full CareBridge by Anand Rajaram (older people ask for help by speaking in their own language; Jev sorts each request) guide](carebridge.md) · [Source](https://github.com/anandrajaram21/CareBridge)

### Dishworthy (private food journal and dinner picker where Jev matches dish photos to menus, crops photos and reranks what to order)

`Closed source` · `Paid` · `Commercial`

An iPhone app for remembering the restaurant dishes your household liked and agreeing on what to order. Snap or import a dish photo and it matches the photo to a nearby restaurant's menu; a dinner picker reranks your saved dishes as people vote Yes, No or Meh. Android is in closed beta, and there is a desktop web companion and a Chrome extension for importing DoorDash and Uber Eats orders.

**Jev's role:** Per the maker, Jev (`jev-1.13.0` and `jev-1.14.0`) gates photos (food present, problematic image), picks which candidate menu item a photo shows, proposes square food crops, reranks dinner-picker batches from your votes and modifiers, and triages feedback. Menu text extraction uses a separate OpenAI model.

**Platform:** iPhone app ([App Store](https://apps.apple.com/us/app/dishworthy/id6816595289)); Android closed beta; desktop web companion and Chrome extension.

**Product:** [dishworthy.app](https://dishworthy.app)

**Pricing / access:** [Pricing](https://dishworthy.app/#pricing): 21-day free trial with no card, then $3.99/month or $39.99/year for up to two adults; saved dishes stay viewable after cancelling. iOS on the App Store; Android in closed beta. Checked 2026-12-14. Source inspected; live app not run on the review host.

[Full Dishworthy (private food journal and dinner picker where Jev matches dish photos to menus, crops photos and reranks what to order) guide](dishworthy.md) · [Source](https://dishworthy.app)

### Jev Jarvis for iOS (custom keyboard that shows a chat message's intent, risk and ranked reply suggestions in any chat app)

`Open source` · `Free source build` · `BYOK`

iPhone custom keyboard from the jev-chat-jarvis family: copy a message (or turn on Live Mode, which reads the screen with on-device OCR), and the keyboard shows the message's intent and risk and ranks drafted reply candidates with Jev; one tap inserts a reply. Chinese and English UI.

**Jev's role:** Jev judges each message's intent and risk and ranks the drafted reply candidates.

**Platform:** iPhone, iOS 16+; self-built and signed in Xcode (no App Store listing verified)

**Product:** [github.com/jev-chat/jev-chat-jarvis-ios](https://github.com/jev-chat/jev-chat-jarvis-ios)

**Pricing / access:** Free source build (a free Apple ID works for signing); judge and LLM usage on your own keys. Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full Jev Jarvis for iOS (custom keyboard that shows a chat message's intent, risk and ranked reply suggestions in any chat app) guide](jev-chat-jarvis-ios.md) · [Source](https://github.com/jev-chat/jev-chat-jarvis-ios)

### Jevvy AI: Food Label Scanner by Yash Patidar (iPhone app that scores a food label with Jev and gives a verdict, reasons and swaps)

`Closed source` · `Free`

iPhone food-label scanner: scan a barcode or photograph a label and Jevvy gives a Yum or bleh verdict, a score out of 100 and one line on why; the maker says scores are made by Jev.

**Jev's role:** Per the maker: Jev weighs the whole label (Open Food Facts data or a label photo) and produces the score, checked against UK traffic-light limits for sugar, salt and fat. Which other models, if any, write the explanations or answer questions was not stated.

**Platform:** iPhone (iOS 26 or later; also listed for Apple silicon Macs and visionOS); App Store release. No Android app yet.

**Product:** [jevvyai.app](https://jevvyai.app)

**Pricing / access:** Free, with no account, ads or tracking ([App Store](https://apps.apple.com/us/app/jevvy-ai-food-label-scanner/id6836675657); the [site](https://jevvyai.app) FAQ says "Jevvy is free to use"; checked 2026-11-23). Closed source — implementation not inspected; Jev evidence is the maker's App Store listing, website and [X post](https://x.com/yash_patidar_ai/status/2124664321011769806). Not an endorsement.

[Full Jevvy AI: Food Label Scanner by Yash Patidar (iPhone app that scores a food label with Jev and gives a verdict, reasons and swaps) guide](jevvy-food-label-scanner.md) · [Source](https://jevvyai.app) · [Product homepage](https://jevvyai.app)

## Windows apps

### Booksmith (Calibre ebooks to Plex audiobooks, with Jev-planned pauses)

`Source available` · `Free source build` · `BYOK`

Early Windows-first app that turns DRM-free Calibre ebooks into chaptered audiobooks narrated locally with Kokoro and imports them into Plex; optional Jev annotation proposes sentence pauses, reviews them in paragraph context and suggests pronunciations for ambiguous words.

**Jev's role:** Optional: when contextual pauses or pronunciation help are enabled, Jev picks pause boundaries and timing variants and suggests pronunciations; narration itself is local and Jev never rewrites the text.

**Platform:** Windows (service lock, scheduled task and Plex credential discovery are Windows-only); source release, not an installer.

**Product:** [github.com/neuralcataccel/booksmith](https://github.com/neuralcataccel/booksmith)

**Pricing / access:** Free source build; public source with no license file (no open-source license granted). Jev calls go to the decision endpoint you configure, with your own key and monthly spend limits in config. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Booksmith (Calibre ebooks to Plex audiobooks, with Jev-planned pauses) guide](booksmith.md) · [Source](https://github.com/neuralcataccel/booksmith)

### BUTLR.ai (Windows desktop assistant that operates the focused app, choosing each UI action with Jev)

`Open source` · `Free source build` · `BYOK`

Focus any Windows app, press Ctrl+Win and type what you want done. BUTLR.ai reads the app's accessible controls through Windows UI Automation, asks Jev (through Vercel AI Gateway) to pick the next action, then types, clicks and checks the result. Steps such as Submit, Send, Pay, Delete or Install always wait for your approval, password fields and card numbers are never captured, and password managers are blocked.

**Jev's role:** Picks the next UI action for each step of your instruction.

**Platform:** Windows x64; source build (no GitHub release published when reviewed).

**Product:** [github.com/notyourgiantcoder/BUTLR.ai](https://github.com/notyourgiantcoder/BUTLR.ai)

**Pricing / access:** Free source build; bring your own Vercel AI Gateway key. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full BUTLR.ai (Windows desktop assistant that operates the focused app, choosing each UI action with Jev) guide](butlr-ai.md) · [Source](https://github.com/notyourgiantcoder/BUTLR.ai)

### Conclave (local multi-model council app with Jev routing and answer checks)

`Open source` · `Free source build` · `BYOK`

Local Windows app that sends one question to a council of up to 13 AI providers, has a chosen model synthesise their answers blind and an optional model from another company audit the result; optional Jev checks route questions, flag refusals or off-topic answers and test draft claims, in shadow (record-only) mode by default.

**Jev's role:** Optional: Jev routes questions, checks each council answer and the draft's claims; modes are Off, Shadow (record only, default) and Active.

**Platform:** Windows 10/11, runs locally on 127.0.0.1 in an Edge app window; keys are stored with Windows DPAPI.

**Product:** [github.com/btrischetta/conclave](https://github.com/btrischetta/conclave)

**Pricing / access:** Open source (Apache-2.0); free source build. Each provider, including TypeSafe, bills your own key; Conclave shows live per-call costs. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Conclave (local multi-model council app with Jev routing and answer checks) guide](conclave.md) · [Source](https://github.com/btrischetta/conclave)

### Emc² (desktop email client with Jev sorting)

`Open source` · `Free`

Desktop email client for Windows (macOS build from source) with a bundled mail service and encrypted SQLite storage; Jev sorts mail into Important and Other and gives each row a fixed label such as "Needs a reply".

**Jev's role:** Classifies each message and rates relevance in one call; sender rules and Teach corrections take priority.

**Platform:** Windows installer from GitHub Releases (unsigned); macOS build from source.

**Product:** [github.com/collection-of-things/aggregate-mail](https://github.com/collection-of-things/aggregate-mail)

**Pricing / access:** Open source (MIT); free download. Jev sorting uses your own provider key. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Emc² (desktop email client with Jev sorting) guide](emc2-mail.md) · [Source](https://github.com/collection-of-things/aggregate-mail)

### fine-file (Windows file explorer with optional Jev risk badges)

`Open source` · `Free` · `BYOK`

Korean-language Windows file explorer with folder sizes, instant search from an NTFS MFT scan and live updates, plus optional AI clean-up plans where Jev adds fast safe, caution or risky badges and a second risk check on each step.

**Jev's role:** Optional: Jev scores whether each item is safe to delete and whether a program recreates it; the explorer works fully without it.

**Platform:** Windows (installer on GitHub Releases); interface in Korean.

**Product:** [github.com/toxh13/fine-file/releases](https://github.com/toxh13/fine-file/releases)

**Pricing / access:** Free MIT/Apache-2.0 app; Jev calls are billed to your own key. Checked 2026-10-22. Source inspected; live app not run on the review host.

[Full fine-file (Windows file explorer with optional Jev risk badges) guide](fine-file.md) · [Source](https://github.com/toxh13/fine-file)

### FlowMesh

`Open source` · `Free`

Windows voice-workflow app built for the Wispr No Hands challenge: dictate into the command box, review an exact plan, then approve; Jev picks which registered routine (focus, meeting, research or none) fits, and a local runtime runs only allowlisted actions with receipts.

**Jev's role:** Jev answers one Choice question to route a spoken request among three registered routines or none; it never generates shell commands or unregistered device actions.

**Platform:** Windows (unsigned release zip; Windows may show a publisher warning).

**Product:** [github.com/HamzaShaikh-source/flowmesh/releases/latest](https://github.com/HamzaShaikh-source/flowmesh/releases/latest)

**Pricing / access:** Free download from GitHub Releases (v1.0.0, checked 2026-10-20); you pay for your own Jev calls. Source inspected; live app not run on the review host.

[Full FlowMesh guide](flowmesh-voice.md) · [Source](https://github.com/HamzaShaikh-source/flowmesh)

### FlowPilot by Rohit (Windows 11 command palette for typed or dictated desktop tasks; Jev picks which on-screen control to use)

`Open source` · `Free source build` · `BYOK`

Press Ctrl+Alt+Space, type or dictate a task ("reduce the brightness", "copy folder notes from Desktop to Documents") and FlowPilot carries it out and checks the result on your real screen. Everyday commands run locally without a key. For app and browser tasks it reads the screen with UI Automation and Windows OCR, builds a numbered menu of safe options and asks Jev to pick one ID; an opt-in Jev 1.14 image mode can point at a target in a screenshot. Codex or Antigravity can plan multi-step tasks.

**Jev's role:** Picks one option from the numbered list of on-screen controls (or a box on a screenshot) for each step; it never executes input itself.

**Platform:** Windows 11 desktop (tray app; start from the repo's .cmd launcher).

**Product:** [github.com/rohitrppatil9188/FlowPilot](https://github.com/rohitrppatil9188/FlowPilot)

**Pricing / access:** Free MIT/Apache-2.0 source build; BYOK TypeSafe costs. The README mentions a Releases installer, but no release was published when checked on 2026-12-03. Source inspected; live app not run on the review host.

[Full FlowPilot by Rohit (Windows 11 command palette for typed or dictated desktop tasks; Jev picks which on-screen control to use) guide](flowpilot.md) · [Source](https://github.com/rohitrppatil9188/FlowPilot)

### gent (NVDA screen-reader add-on that changes speech settings from a plain-words request, with Jev choosing the setting through a relay)

`Open source` · `Pricing unverified`

NVDA add-on from Blind Ant: press NVDA+G, type what you want changed in plain words ("talk a bit faster", "stop reading so much punctuation", "undo that") and gent works out which speech, typing or keys setting you mean and changes it. If it is unsure it asks "Did you mean...?" first, and it can undo the last five changes. The repository also holds the Cloudflare Worker relay that holds the TypeSafe key and asks Jev the one question. The authors call it a design-fiction experiment.

**Jev's role:** Chooses which NVDA setting a typed request means and how big the change is.

**Platform:** Windows with NVDA 2025.1 or later; needs the maintainer's hosted relay.

**Product:** [github.com/Carrados/nvda-addons](https://github.com/Carrados/nvda-addons)

**Pricing / access:** The add-on is distributed from GitHub releases and no price or relay usage terms are stated in the README, so pricing and long-term relay availability are unverified. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full gent (NVDA screen-reader add-on that changes speech settings from a plain-words request, with Jev choosing the setting through a relay) guide](gent-nvda-addon.md) · [Source](https://github.com/Carrados/nvda-addons)

### GraphPaper by Aron Bijl (local-first Windows writing studio with source graphs and an optional Jev decision studio)

`Open source` · `Free` · `BYOK`

Writing studio for nonfiction, fiction, polemic and scientific manuscripts: upload sources, explore them as a knowledge graph, pick an angle, outline and draft in a saved author voice, then review and export to PDF or Word with citations. An optional Jev connection guides source selection, graph exploration, edit checks and research triage, shows its questions and distributions, and lets you save corrections and train a local preference ranker.

**Jev's role:** Optional: Jev answers typed questions for source selection, graph candidates, evidence gaps, intent repair and edit checks; GraphPaper shows each distribution and the action taken.

**Platform:** Windows x64 desktop app (release ZIP, needs Edge WebView2); Python 3.11+ source edition.

**Product:** [github.com/AronAxe/GraphPaper](https://github.com/AronAxe/GraphPaper)

**Pricing / access:** Free download (Windows x64 ZIP on GitHub Releases) and MIT source; writing needs your own ChatGPT/Codex sign-in or provider keys, and Jev an OpenRouter or TypeSafe key. Checked 2026-11-28. Source inspected; live app not run on the review host.

[Full GraphPaper by Aron Bijl (local-first Windows writing studio with source graphs and an optional Jev decision studio) guide](graphpaper.md) · [Source](https://github.com/AronAxe/GraphPaper)

### INployed

`Open source` · `Free source build` · `BYOK`

Windows desktop app with a cloud pipeline that collects job postings, ranks them against your background, writes grounded one-page résumés, and fills and sends queued applications; Jev makes the yes-or-no calls in scoring and reads each application page when it is on.

**Jev's role:** Optional judge for scoring and for reading application pages before code fills them from your data.

**Platform:** Windows 11 (install from source per README).

**Product:** [github.com/yib7/INployed](https://github.com/yib7/INployed)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full INployed guide](inployed.md) · [Source](https://github.com/yib7/INployed)

### Jev Chat Windows

`Open source` · `Free source build` · `BYOK`

Windows WeChat (4.x) side panel: local offline OCR reads the chat window; TypeSafe Jev (OpenRouter Decisions) judges intent/emotion and ranks three fill-only reply candidates; send stays manual.

**Access:** download the [MIT Release zip](https://github.com/jev-chat/jev-chat-windows/releases) (`jev-chat-windows.exe`) or run the [source](https://github.com/jev-chat/jev-chat-windows) on Windows with an OpenRouter API key (optional DeepSeek). No app purchase fee; provider usage is separate. Source inspected on Linux; Windows GUI/OCR/live calls not run on the review host. Distinct from the Android Jev Chat Assistant listing.

[Full Jev Chat Windows guide](jev-chat-windows.md) · [Source](https://github.com/jev-chat/jev-chat-windows)

### jev-desktop

`Open source` · `Free source build` · `BYOK`

Windows desktop agent: UI Automation observes controls, TypeSafe Jev chooses the next action, and a small LLM types text when needed (`jevd`).

**Access:** Windows PowerShell install script or clone the MIT source; requires TypeSafe + OpenRouter keys. Experimental—moves the real mouse/keyboard. No app purchase fee; provider usage separate. Source inspected on Linux; Windows GUI/live paths not run on the review host.

[Full jev-desktop guide](ehtan-smaltai-jev-desktop.md) · [Source](https://github.com/ehtan-smaltai/jev-desktop)

### JevMail (Outlook)

`Open source` · `Free source build` · `BYOK`

Outlook add-in for Microsoft 365 work and school accounts, powered by TypeSafe Jev.

**Jev's role:** Jev powers mail decisions inside the Outlook add-in API surface.

**Platform:** Microsoft 365 Outlook (work/school)

**Product:** [github.com/koh-henry/jevmail](https://github.com/koh-henry/jevmail)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JevMail (Outlook) guide](koh-henry-jevmail.md) · [Source](https://github.com/koh-henry/jevmail)

### KeyFlip (Windows tray app that picks the right Hebrew or English layout per text field)

`Open source` · `Free source build` · `BYOK`

Windows tray app for people who type in Hebrew and English: when you focus a text field it chooses the layout from what it learned for that field, the text already there, or Jev's reading of the app, site, page title and field label, and it fixes a word you typed on the wrong layout.

**Jev's role:** Layout classifier: Jev decides Hebrew or English from the field's context when local rules cannot, above a configurable threshold (default 0.70).

**Platform:** Windows 10/11; source build with `dotnet publish` (no published release at review time).

**Product:** [github.com/kivimedia/keyflip](https://github.com/kivimedia/keyflip)

**Pricing / access:** Open source (MIT); free source build. Jev calls (about $0.00002 each per the README) are billed to your TypeSafe account; the optional Haiku fixer to Anthropic. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full KeyFlip (Windows tray app that picks the right Hebrew or English layout per text field) guide](keyflip.md) · [Source](https://github.com/kivimedia/keyflip)

### Neutron Email Triage

`Open source` · `Free source build` · `BYOK`

Jev-first email classifier for Proton Mail through Proton Mail Bridge, with a Windows Electron GUI and a source CLI: dry-run by default, with optional moves to trash or archive above a confidence threshold.

**Jev's role:** Jev classifies each Proton Mail message so the app can keep, archive or trash it.

**Platform:** Windows x64 (preview installer, v0.1.0 pre-release); source CLI elsewhere is unofficial

**Product:** [github.com/Geneonosis/neutron-email-triage](https://github.com/Geneonosis/neutron-email-triage)

**Pricing / access:** Free preview installer and source build; you need a Proton plan with Bridge and pay your own TypeSafe usage. Checked 2026-10-17. Source inspected; live app not run on the review host.

[Full Neutron Email Triage guide](neutron-email-triage.md) · [Source](https://github.com/Geneonosis/neutron-email-triage)

### PasteGuard (free Windows tray agent that asks Jev how dangerous a copied command is and removes risky ones from the clipboard to stop ClickFix attacks)

`Open source` · `Free` · `BYOK`

Small Windows tray agent against ClickFix attacks, where a fake CAPTCHA or error page tricks you into pasting a malicious command into Win+R, a terminal or PowerShell. It watches the clipboard, sends only command-like text to Jev with a yes/no danger question, and if the risk score reaches your threshold it removes the text from the clipboard and warns you. Each block is listed under Threat activity, and it never runs anything it inspects.

**Jev's role:** Scores each copied command-like text for danger so risky commands can be removed from the clipboard.

**Platform:** Windows tray app; no installer or admin rights, per the README.

**Product:** [github.com/Ryankapa/PasteGuard](https://github.com/Ryankapa/PasteGuard)

**Pricing / access:** The app is described as free; you pay TypeSafe through your own Jev key. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full PasteGuard (free Windows tray agent that asks Jev how dangerous a copied command is and removes risky ones from the clipboard to stop ClickFix attacks) guide](pasteguard.md) · [Source](https://github.com/Ryankapa/PasteGuard)

### Qoresence

`Open source` · `Free` · `BYOK`

Local-first Windows 'gaming streaming observatory' for PS5 + capture card + DualSense (Madden 27 / College Football): HDMI video, controller HID and game situation become one causal event bus surfaced through overlays, clips and a pull-only AgentGlass/MCP; with opt-in TypeSafe Jev, typed score-plausibility and ticket checks keep the board dark instead of painting an unconfirmed score — Jev never mints score digits.

**Access:** clone the [MIT source](https://github.com/ConWan30/Qoresence) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Qoresence guide](qoresence.md) · [Source](https://github.com/ConWan30/Qoresence)

### RimWorld Autopilot

`Open source` · `Free`

Experimental autonomous colony manager for RimWorld 1.6 on Windows: Laya — the open, Jev-compatible System One decision model — runs locally, reads the map through a bundled RIMAPI mod, picks what matters next and issues real in-game orders (food, building, work, trade, caravans, raids), with a desktop app to watch its reasoning and change priorities.

**Access:** download the free Windows installer or build the [GPL-3.0 source](https://github.com/Georgy-hook/rimworld-autopilot). Local Laya model, no API key. Source inspected; app not run on the review host.

[Full RimWorld Autopilot guide](rimworld-autopilot.md) · [Source](https://github.com/Georgy-hook/rimworld-autopilot)

### SignalLens

`Open source` · `Free source build` · `BYOK`

Privacy-conscious local-first chat signal analyzer: on-device redaction, then TypeSafe Jev judges emotion, intent, and engagement for a closeness index. Windows portable exe or Streamlit source.

**Access:** download the [MIT Windows portable release](https://github.com/xinian5216/chat-signal-analyzer/releases) or run the [source](https://github.com/xinian5216/chat-signal-analyzer) with a TypeSafe API key. No app purchase fee; TypeSafe usage is separate. Source inspected on Linux; Windows GUI/live Jev not run. Distinct from Crush Monitor / tg-crush.

[Full SignalLens guide](signal-lens.md) · [Source](https://github.com/xinian5216/chat-signal-analyzer)

### SoluTerminal (Windows workspace for Claude Code and Codex, with Jev smart approvals)

`Open source` · `Free`

Windows workspace that runs Claude Code and Codex side by side in PowerShell and WSL panes, keeps them running when the window closes, lets one agent ask another for a second opinion, and stops agents approving their own requests; Jev classifies each task into a tier and answers cautious permission prompts as smart approvals.

**Jev's role:** Tier classification and smart approvals: one Choice for the task tier and one Noul risk question, gated on confidence.

**Platform:** Windows; installer from soluterminal.com (free during beta) or build from source.

**Product:** [soluterminal.com/](https://soluterminal.com/)

**Pricing / access:** Open source (Apache-2.0); the Windows app is free during beta per soluterminal.com (future pricing not published). With your own key, Jev calls are billed to your TypeSafe account. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full SoluTerminal (Windows workspace for Claude Code and Codex, with Jev smart approvals) guide](soluterminal.md) · [Source](https://github.com/soluterminal/soluterminal)

### SpaceSniffer, Jev edition (3D disk-space map for Windows that asks Jev which folders are safe to clear)

`Open source` · `Free` · `BYOK`

Windows disk-space map that draws your drive as a 3D city: every folder is a district sized by the space it takes. As soon as a folder is scanned, Jev labels what kind of folder it is, whether it only holds regenerable data such as caches, temp files and old installers, and how confident it is; safe-looking folders get a neon outline and land in a Reclaimable list. Jev never deletes anything; you confirm every deletion. Not affiliated with the original SpaceSniffer.

**Jev's role:** Labels each scanned folder and scores whether it is safe to clear.

**Platform:** Windows; portable exe on GitHub Releases (v0.1.1) or build from source.

**Product:** [github.com/NoxLoveYa/space-sniffer](https://github.com/NoxLoveYa/space-sniffer)

**Pricing / access:** Free and open source; uses OpenCode's limited-time free Jev tier when available, otherwise your own OpenCode or TypeSafe key. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full SpaceSniffer, Jev edition (3D disk-space map for Windows that asks Jev which folders are safe to clear) guide](space-sniffer-jev.md) · [Source](https://github.com/NoxLoveYa/space-sniffer)

### Study Tracker by Lazuli05 (a local Windows app that watches your screen and optionally your webcam and has Jev label whether you are studying, distracted, on your phone or away)

`Source available` · `Free source build` · `BYOK`

A Python app for Windows with a local web dashboard. Every 5 seconds it takes tiny grayscale thumbnails of the screen and webcam on your machine; only when something changes (window switch, mouse movement, new screen content, head movement) or a 90-second heartbeat is due does it send full images to Jev. Jev labels the screen (study material, distraction, other) and the desk (attentive, phone, looking away, away), and the dashboard shows study time, phone pickups, desk departures, top distracting apps and a 7-day trend against a daily goal. The maintainer estimates about $0.17 an hour.

**Jev's role:** Two choice questions per check: what is on screen, and (with a webcam) what the student at the desk is doing; the answers become the logged label for that sample.

**Platform:** Windows 10/11 with Python 3.10+; dashboard on localhost.

**Product:** [github.com/Lazuli05/studytracker](https://github.com/Lazuli05/studytracker)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Study Tracker by Lazuli05 (a local Windows app that watches your screen and optionally your webcam and has Jev label whether you are studying, distracted, on your phone or away) guide](study-tracker-lazuli05.md) · [Source](https://github.com/Lazuli05/studytracker)

### StudyWhisper (Windows study assistant that listens only when you switch monitoring on and uses Jev to decide which transcribed speech is a real study question)

`Open source` · `Free` · `BYOK`

Windows 10/11 tray app (README in Portuguese) that listens on a pausable microphone or system source, filters silence locally with Silero VAD, transcribes through OpenRouter, and sends only the transcribed text to a Jev classifier. Clear study questions get a short text answer from a model you choose; comments and interjections are ignored, and incomplete speech waits up to 12 seconds. Monitoring always starts off.

**Jev's role:** Text classifier that decides which transcribed speech is a clear study question to answer and which comments to ignore.

**Platform:** Windows 10/11 x64 (per-user installer from GitHub Releases)

**Product:** [github.com/rnahumaf/StudyWhisper](https://github.com/rnahumaf/StudyWhisper)

**Pricing / access:** Free and open source (MIT) with no subscription or included balance; transcription, Jev, answer and search calls are billed to your own OpenRouter key. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full StudyWhisper (Windows study assistant that listens only when you switch monitoring on and uses Jev to decide which transcribed speech is a real study question) guide](studywhisper.md) · [Source](https://github.com/rnahumaf/StudyWhisper)

### wechat-triage-hud (WeChat PC overlay where Jev decides who in a chat needs you)

`Open source` · `Free source build` · `BYOK`

Windows overlay for PC WeChat that reads the open chat with local offline OCR, groups messages by speaker and asks Jev who actually needs you (alert, todo or silent), with separate ad, scam, flame and policy risk scores. It never sends or drafts replies.

**Jev's role:** Jev judges, per speaker, whether a chat turn needs you and scores ad, scam, flame and policy risks.

**Platform:** Windows 10/11 with PC WeChat (source build or self-packaged exe)

**Product:** [github.com/ops120/wechat-triage-hud](https://github.com/ops120/wechat-triage-hud)

**Pricing / access:** Free Apache-2.0 source; you supply your own TypeSafe key and pay its usage. Checked 2026-11-10. Source inspected; live app not run on the review host.

[Full wechat-triage-hud (WeChat PC overlay where Jev decides who in a chat needs you) guide](wechat-triage-hud.md) · [Source](https://github.com/ops120/wechat-triage-hud)

## Browser extensions

### Ad Library Saver by Jim Banks (Chrome extension that saves Meta Ad Library ads as you scroll and has Jev tag their format, call to action and funnel stage)

`Open source` · `Free source build`

Manifest V3 Chrome extension for competitor ad research. As you scroll the Meta Ad Library, each ad that comes into view is saved to a database inside the extension (copy, headline, call-to-action button, landing URL with tracking parameters stripped, media, run dates, country). Jev tags each ad's format, call to action and funnel stage, three at a time, and everything exports to CSV. Saving and export work without a key; only tagging needs one.

**Jev's role:** Tags each saved ad with format, call to action and funnel stage using typed questions.

**Platform:** Chrome, loaded unpacked (not on the Chrome Web Store); English Meta UI only

**Product:** [github.com/jimbanks/ad-library-saver](https://github.com/jimbanks/ad-library-saver)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Ad Library Saver by Jim Banks (Chrome extension that saves Meta Ad Library ads as you scroll and has Jev tag their format, call to action and funnel stage) guide](ad-library-saver.md) · [Source](https://github.com/jimbanks/ad-library-saver)

### Adnihilator (a Chrome extension that hides Facebook feed ads, including unlabelled ones, by having Jev judge each post)

`Open source` · `Free source build` · `BYOK`

A Manifest V3 Chrome extension for the Facebook news feed. It reads each post's label, call-to-action buttons, link domains and ad-slot markers, sends posts with ad evidence to Jev in batches, and hides a post when Jev rates it as sponsored, or when it sits in the ad slot with no readable label and its content scores as promotional. Borderline posts can optionally get a second opinion from Claude. An accuracy dashboard and an audit mode let you measure precision and recall yourself; the maintainer's own audit found 13 of 14 ads hidden and none of 43 normal posts. Without a Jev key it falls back to label-only rules.

**Jev's role:** Answers two yes/no questions per post (is it a paid ad; is the content promotional, ignoring the label) and one choice question on the ad format; code turns those into hide or show with fixed thresholds.

**Platform:** Chrome (and Chromium browsers), loaded unpacked from a source build; no Chrome Web Store listing was found when checked.

**Product:** [github.com/alohatracker/adnihilator](https://github.com/alohatracker/adnihilator)

**Pricing / access:** Free source build. You supply your own TypeSafe key (and optionally an Anthropic key); usage is billed to your accounts. Checked 2026-12-07. Source inspected; live app not run on the review host.

[Full Adnihilator (a Chrome extension that hides Facebook feed ads, including unlabelled ones, by having Jev judge each post) guide](adnihilator.md) · [Source](https://github.com/alohatracker/adnihilator)

### AI Reply Detector for X by Amicatek (Chrome extension that badges likely AI-written posts and replies using Jev probabilities)

`Open source` · `Free source build` · `BYOK`

A Chrome extension that puts a small `AI 86%` / `AI bait 74%` / `unsure` pill on X posts and replies that look machine-generated. A free local pre-filter runs first; only posts that pass go to an OpenRouter decision model (Jev 1.14 by default) with your own key, and the probabilities drive a threshold you set. No server of its own, opt-in privacy checkbox, muted accounts, a per-minute call cap and a spend counter.

**Jev's role:** Default classifier (`typesafe/jev-1.14` on OpenRouter): answers typed questions such as "was this written by a model?" and "human, generated or engagement bait?" with probabilities, which drive the badge thresholds.

**Platform:** Chrome 116+ (load unpacked from a local build); works on x.com.

**Product:** [github.com/amicatek/ai-reply-detector](https://github.com/amicatek/ai-reply-detector)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full AI Reply Detector for X by Amicatek (Chrome extension that badges likely AI-written posts and replies using Jev probabilities) guide](ai-reply-detector-x.md) · [Source](https://github.com/amicatek/ai-reply-detector)

### AI, SI, or Whatever

`Open source` · `Free source build` · `BYOK`

Chrome extension that lets TypeSafe Jev choose AI / SI / alternating / custom webpage terminology per page.

**Jev's role:** Optional Jev path scores short candidate snippets and picks the terminology mode.

**Platform:** Chrome extension

**Product:** [github.com/SjJ1017/ai-si-or-whatever#readme](https://github.com/SjJ1017/ai-si-or-whatever#readme)

**Pricing / access:** Free MIT source; optional TypeSafe key for Jev mode.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full AI, SI, or Whatever guide](ai-si-or-whatever.md) · [Source](https://github.com/SjJ1017/ai-si-or-whatever)

### AI-SLOP by Weizhi Wang (a Chrome extension that stamps AI slop, clickbait covers and shill posts on Xiaohongshu and X, with TypeSafe Jev as an optional decision provider)

`Open source` · `Free` · `BYOK`

A Manifest V3 Chrome extension for Xiaohongshu (RedNote) and X. As you scroll feeds and comment sections it scores each card's cover image and copy and slams a transparent `SLOP` stamp (or a red X or badge) on AI slop, clickbait covers, soft ads, shill replies and engagement-bait templates, with one-click peek, a live page "SLOP concentration" meter, optional stamp sound and a privacy blur for screen recordings. Xiaohongshu cards in the 30–70% gray zone are rechecked against their full note body under strict rate limits.

**Jev's role:** Optional provider: scores feed cards, cover images and replies for AI slop, clickbait and shilling; the threshold, stamp overlay, meter and rate limits are code. Google `gemini-decision-1` is the default provider.

**Platform:** Chrome (Manifest V3) extension, loaded unpacked from the GitHub release or a clone; works on xiaohongshu.com and x.com.

**Product:** [github.com/Popcornnnnnnnn/ai-slop](https://github.com/Popcornnnnnnnn/ai-slop)

**Pricing / access:** Free under MIT; you bring a Google AI Studio key (default) or a TypeSafe key for Jev (`jev-latest`), and pay that provider's usage. Checked 2026-12-09. Source inspected; live app not run on the review host.

[Full AI-SLOP by Weizhi Wang (a Chrome extension that stamps AI slop, clickbait covers and shill posts on Xiaohongshu and X, with TypeSafe Jev as an optional decision provider) guide](ai-slop-stamp.md) · [Source](https://github.com/Popcornnnnnnnn/ai-slop)

### Anti Slop for X (Chrome extension that folds AI-bait and bot replies on X, scored by Jev)

`Open source` · `Free source build` · `BYOK`

Chrome extension for x.com that pre-screens replies with local keywords, then optionally sends a post and its parent to a decision model through your own proxy worker. Jev answers whether it reads like AI engagement bait, which kind of bait it is and how strongly; replies over the threshold are folded with the score and reason shown, and mute or block only happens when you click. Inspired by slop-filter (MIT) but written independently. README in Chinese.

**Jev's role:** Scores each reply for AI engagement bait so the extension can fold it.

**Platform:** Desktop Chrome; build and load unpacked (no Chrome Web Store listing verified).

**Product:** [github.com/Caph-dev/anti-slop-for-x](https://github.com/Caph-dev/anti-slop-for-x)

**Pricing / access:** Free source build; you run the proxy and bring your own TypeSafe key. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full Anti Slop for X (Chrome extension that folds AI-bait and bot replies on X, scored by Jev) guide](anti-slop-for-x.md) · [Source](https://github.com/Caph-dev/anti-slop-for-x)

### Antibait by mormonnegro (a Chrome and Brave extension that hides ragebait in your X feed, with Jev judging each post's tone and a local filter that learns from your marks)

`Source available` · `Free source build` · `BYOK`

A Spanish-language Manifest V3 extension for x.com. Each tweet is briefly blurred while Jev answers four yes/no questions about it (does it seek anger, insult or belittle, argue in bad faith, bait engagement), plus an optional question with your own definition. Local multilingual embeddings remember the posts you mark 🚫 or 👍, and a small logistic regression blends Jev's answers with your marks, giving your judgment up to 85% of the weight over time. Posts above the threshold collapse with the reason, or vanish entirely, and near-duplicates are caught too; a dashboard shows what was hidden.

**Jev's role:** Answers four or five typed yes/no questions about each tweet's tone; the extension combines the probabilities with your personal filter.

**Platform:** Chrome or Brave (unpacked extension built from source), on x.com.

**Product:** [github.com/mormonnegro/antibait](https://github.com/mormonnegro/antibait)

**Pricing / access:** Free source build. You supply your own TypeSafe key; usage is billed to your account. The local embedding model (~118 MB) downloads once. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full Antibait by mormonnegro (a Chrome and Brave extension that hides ragebait in your X feed, with Jev judging each post's tone and a local filter that learns from your marks) guide](antibait.md) · [Source](https://github.com/mormonnegro/antibait)

### Attention Vaccine (Chrome extension that flags manipulation techniques with Jev)

`Open source` · `Free`

Chrome extension that tags posts and articles using manipulation techniques such as rage bait, easy-money pitches, impersonation notices, dehumanizing language and unsupported assertions, without judging viewpoints or fact-checking.

**Jev's role:** Core: Jev answers one yes/no question per technique; a tag appears only above your sensitivity threshold.

**Platform:** Desktop Chrome, installed with Load unpacked (not on the Chrome Web Store yet).

**Product:** [github.com/nevrs/attention-vaccine](https://github.com/nevrs/attention-vaccine)

**Pricing / access:** Open source (MIT); free to install from source. Detection uses your own TypeSafe key. Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Attention Vaccine (Chrome extension that flags manipulation techniques with Jev) guide](attention-vaccine.md) · [Source](https://github.com/nevrs/attention-vaccine)

### Auto-Oui

`Open source` · `Free` · `BYOK`

Chrome extension (French UI) that watches a tab you enable and answers "Oui" — or clicks the approve button — when an AI agent on supported sites stops to ask for permission; detection is local rules by default with no network calls, and an optional Jev mode with your TypeSafe key judges ambiguous wording against a probability threshold (0.90 default). The README warns to keep it off for payments, messages, deletions and production actions.

**Access:** load the free [MIT extension](https://github.com/jasondupontbizz/auto-oui) unpacked; Jev mode is optional BYOK. Source inspected; extension not run on the review host.

[Full Auto-Oui guide](auto-oui.md) · [Source](https://github.com/jasondupontbizz/auto-oui)

### betterx

`Source available` · `Free source build` · `BYOK`

Chrome/Brave extension that classifies posts and replies on x.com with TypeSafe Jev as you browse — seven questions per post in one ~150–250 ms request (tone, post type, argument quality, racist, contempt for a nationality or immigrants, antisemitic, sexually explicit) — and labels, dims, blurs or hides them by your rules.

**Access:** load the [source](https://github.com/kalowery/betterx) (no LICENSE file — Source available) as an unpacked extension. No fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full betterx guide](betterx.md) · [Source](https://github.com/kalowery/betterx)

### Bilibili noise filter for Firefox (JEV)

`Open source` · `Free source build` · `BYOK`

Firefox (and Chrome) port of littlewindy123/jev-bili-filter: toggles for spoilers, trolling, ads and partisan chants, plus your own one-sentence rules, filter Bilibili comments and danmaku with TypeSafe Jev; adds local keywords that work without a key, per-item Canvas danmaku filtering, a block log and usage tracking.

**Access:** clone the [MIT source](https://github.com/Ray4AI/jev-bili-filter) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Bilibili noise filter for Firefox (JEV) guide](ray4ai-jev-bili-filter.md) · [Source](https://github.com/Ray4AI/jev-bili-filter)

### BookmarX by Peter Rauscher (Chrome extension that sorts your X bookmarks into folders with Jev)

`Open source` · `Free source build` · `BYOK`

Scans the bookmarks you already have on X, suggests one of your existing bookmark folders for each with Jev, keeps low-confidence suggestions in a Review list, and files accepted results through the official X API.

**Jev's role:** One narrow choice question per bookmark over your existing folder names; low-confidence answers are left for review instead of being filed.

**Platform:** Chrome or another Chromium browser (Manifest V3), loaded unpacked.

**Product:** [github.com/peterrauscher/BookmarX](https://github.com/peterrauscher/BookmarX)

**Pricing / access:** Free MIT source, loaded unpacked; you supply your own TypeSafe key and an X developer app with bookmark API access (X Premium is needed for bookmark folders). Checked 2026-11-21. Source inspected; live app not run on the review host.

[Full BookmarX by Peter Rauscher (Chrome extension that sorts your X bookmarks into folders with Jev) guide](bookmarx.md) · [Source](https://github.com/peterrauscher/BookmarX)

### BOOTH AISLOP Filter

`Source unverified` · `Free source build` · `BYOK`

Japanese-language Chrome extension that hides apparently mass-produced 3D model listings on BOOTH, using local heuristics and Jev by default.

**Jev's role:** In the default hybrid mode, Jev judges listings that local heuristics could not decide.

**Platform:** Chrome, version 0.2.2 loaded manually as an unpacked extension.

**Pricing / access:** No app purchase fee is documented; the repository explicitly grants no software license. Jev is the default model and uses the user's own key, which may incur [provider charges](https://typesafe.ai/pricing); heuristic-only and local-model modes are also available. Checked 2026-12-31. License: No license file.

[Full BOOTH AISLOP Filter guide](booth-aislop-filter.md) · [Source](https://github.com/ok69/booth-aislop-filter-public)

### Brailly

`Source unverified` · `Free source build` · `BYOK`

Accessibility reader and Chrome extension that uses Jev to prioritize webpage content for a task and present it on a simulated Braille display.

**Jev's role:** Jev rates webpage blocks by relevance, labels their content type and decides whether page changes should interrupt the reader.

**Platform:** Web and Chrome; hackathon prototype with a hosted demo and an unpacked extension, not listed in the Chrome Web Store.

**Pricing / access:** [Source setup instructions](https://github.com/CiegosNoven/Brailly#run-locally); local use requires your own TypeSafe key, and visual or voice features add provider costs. Hosted demo pricing was not documented. Checked 2027-01-02. License: No license file.

[Full Brailly guide](brailly.md) · [Source](https://github.com/CiegosNoven/Brailly)

### Busted! (browser extension that blurs GTA VI spoilers on YouTube, X and Reddit, judged by Cloudflare Clef or Jev)

`Open source` · `Free` · `BYOK`

Browser extension that asks a yes/no decision model whether each video, post or link preview spoils GTA VI and hides the ones that do behind a blurred "BUSTED!" stamp you can click through; Cloudflare Clef on your own account is the default, and TypeSafe Jev is a built-in alternative.

**Jev's role:** Optional: in TypeSafe mode, Jev answers whether each item spoils GTA VI; the default judge is Cloudflare Clef.

**Platform:** Desktop Chrome, Chromium and Edge (Chrome Web Store) and Firefox 142+ (Firefox Add-ons); store listings checked 2026-11-13

**Product:** [chromewebstore.google.com/detail/busted-%E2%80%94-spoiler-blocker/eggbgmgafnkeckpopfcmnnopcjgnbnfb](https://chromewebstore.google.com/detail/busted-%E2%80%94-spoiler-blocker/eggbgmgafnkeckpopfcmnnopcjgnbnfb)

**Pricing / access:** Free extension on the Chrome Web Store and Firefox Add-ons; Cloudflare Clef runs on your own (free-for-normal-use) account, TypeSafe mode is pay per use on your key. Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full Busted! (browser extension that blurs GTA VI spoilers on YouTube, X and Reddit, judged by Cloudflare Clef or Jev) guide](busted-spoiler-blocker.md) · [Source](https://github.com/canvural/busted)

### B站降噪 · JEV (Bilibili noise filter)

`Open source` · `Free` · `BYOK`

Original Chrome/Edge extension (Chinese, with English README) that filters Bilibili comments and plain-text danmaku on the page with TypeSafe Jev: four toggles — spoilers, trolling, ads and fandom flame wars — plus one-sentence custom rules, no blocklists or prompts to maintain. Upstream of the listed Firefox port.

**Access:** clone the [MIT source](https://github.com/littlewindy123/jev-bili-filter) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full B站降噪 · JEV (Bilibili noise filter) guide](jev-bili-filter.md) · [Source](https://github.com/littlewindy123/jev-bili-filter)

### Cookie Away (Chrome extension that rejects cookie banners for you, with optional Jev help on banners it can't read)

`Open source` · `Free`

Free Chrome extension that rejects cookie banners, including ones that hide Reject behind a settings screen: it knows 27 consent platforms, reads other banners in about 20 languages, and checks the banner is gone after each click. For banners it still can't read, it can ask Jev which button is which; that is off by default and uses your own key.

**Jev's role:** Picks the reject button on banners the heuristics can't read (optional).

**Platform:** Chrome, Edge, Brave, Arc (load unpacked; Chrome Web Store in review).

**Product:** [www.cookieaway.com](https://www.cookieaway.com)

**Pricing / access:** Free extension under MIT; the optional Jev feature is billed to your own TypeSafe key. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full Cookie Away (Chrome extension that rejects cookie banners for you, with optional Jev help on banners it can't read) guide](cookie-away.md) · [Source](https://github.com/upstrategylab/cookie-away)

### Danmaku spoiler filter (JEV)

`Open source` · `Free source build` · `BYOK`

Zero-dependency Chrome extension (plus CLI) that has TypeSafe Jev judge whether Bilibili danmaku comments are spoilers and filters the hits, batching comments per request with a local cache; built to add other danmaku sites later. Docs in Chinese and English.

**Access:** clone the [MIT source](https://github.com/meetchen/jev-danmaku-filter) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Danmaku spoiler filter (JEV) guide](jev-danmaku-filter.md) · [Source](https://github.com/meetchen/jev-danmaku-filter)

### Fallacy Lens

`Open source` · `Free source build` · `BYOK`

Chrome extension: select text, right-click and Jev (via OpenRouter, your own key) scores it for 69 logical fallacies, showing the highest-scoring ones first with explanations.

**Jev's role:** Jev scores the text for each fallacy.

**Platform:** Chrome (load unpacked from source)

**Product:** [github.com/cobmuddybug/fallacylens-extension](https://github.com/cobmuddybug/fallacylens-extension)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Fallacy Lens guide](fallacy-lens.md) · [Source](https://github.com/cobmuddybug/fallacylens-extension)

### Feed Filter (Chrome extension that blurs YouTube feed cards until Jev checks each video against goals you write)

`Open source` · `Free source build` · `BYOK`

Desktop Chrome extension for YouTube's home feed and watch sidebar: every card stays blurred until Jev has checked the video against your goals. Clearly on-goal videos get an ON GOAL badge, clearly off-goal ones are filtered out, and the rest show normally; any filtered card can be revealed with the reason or kept/hidden by hand. A dashboard shows what got through by goal and over time, and a daily call limit guards spending. An optional local Python proxy keeps the key out of the browser.

**Jev's role:** Jev scores each recommended video against your written goals before the card is shown.

**Platform:** Desktop Chrome (unpacked Manifest V3 extension; YouTube home feed and watch sidebar)

**Product:** [github.com/ranawaqas-ai/feed-filter](https://github.com/ranawaqas-ai/feed-filter)

**Pricing / access:** Free source build (MIT); not in the Chrome Web Store. You pay TypeSafe for your own calls (a long evening with three goals can use a few thousand calls, per the maker). Checked 2026-11-16. Source inspected; live app not run on the review host.

[Full Feed Filter (Chrome extension that blurs YouTube feed cards until Jev checks each video against goals you write) guide](feed-filter-youtube.md) · [Source](https://github.com/ranawaqas-ai/feed-filter)

### Feed Firewall

`Open source` · `Free` · `BYOK`

Chrome, Brave and Edge extension that has an AI model read the posts in your X feed and hides, labels, stamps, blurs or collapses the ones you describe in plain words; TypeSafe Jev is one of the judge options.

**Jev's role:** Optional judge. extension/background/backends.js includes a Jev backend that sends posts to `https://api.typesafe.ai/v1/systemone` with the user's TypeSafe key (or the same model through Cloudflare Workers AI); other judges are Claude, OpenAI-compatible APIs, a local model, or rules only.

**Platform:** Chrome, Brave or Edge; installed unpacked from the downloaded repository.

**Pricing / access:** Free (MIT), loaded unpacked. AI judging needs your own provider key or plan unless you use rules only. Checked 2026-12-28. License: MIT.

[Full Feed Firewall guide](feed-firewall.md) · [Source](https://github.com/monst3r99/epic_twitter_extension)

### Feed Sieve by nebanche (Chrome extension that screens X Home posts with a Jev yes/no question before showing them)

`Open source` · `Free source build` · `BYOK`

A Chrome extension inspired by Bouncer that filters posts on X Home (For You, optionally Following) before you see them. Select Jev, write the judge question, and posts Jev says match are collapsed; Show once reveals one, and an archive lets you review, search and export hidden posts. A test form checks a sample post without touching your feed.

**Jev's role:** Judge (optional): Jev answers one yes/no question per post ("yes" means hide) at an 80% default threshold. Without a key, a few narrow offline rules run instead; no other decision model is offered.

**Platform:** Chrome (load unpacked from source; no build step).

**Product:** [github.com/nebanche/feed-sieve](https://github.com/nebanche/feed-sieve)

**Pricing / access:** Free MIT source build; Jev calls are billed to your own TypeSafe key. The optional AI-writing check uses a separate paid Pangram key. Checked 2026-12-16. Source inspected; live app not run on the review host.

[Full Feed Sieve by nebanche (Chrome extension that screens X Home posts with a Jev yes/no question before showing them) guide](feed-sieve.md) · [Source](https://github.com/nebanche/feed-sieve)

### FeedLens (Chrome extension that tracks the LinkedIn posts you see and has Jev sort each one as In Focus or Off Topic for your own interests)

`Open source` · `Free source build` · `BYOK`

Local Chrome extension: you describe your interests in your own words, and FeedLens sends the text of each LinkedIn feed post you view to Jev as one Choice question (one option per interest plus irrelevant). A side panel shows today's In Focus and Off Topic totals, expanded posts and a by-interest breakdown, plus monthly history. Only IDs, classifications and timestamps are stored. LinkedIn is supported today; other networks are open for contributions.

**Jev's role:** Jev classifies each viewed post into one of your interests or off topic.

**Platform:** Chrome (unpacked Manifest V3 extension; LinkedIn feed)

**Product:** [github.com/IuryCavalcante/FeedLens](https://github.com/IuryCavalcante/FeedLens)

**Pricing / access:** Free source build (MIT); not in the Chrome Web Store. You pay TypeSafe for your own Jev calls. Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full FeedLens (Chrome extension that tracks the LinkedIn posts you see and has Jev sort each one as In Focus or Off Topic for your own interests) guide](feedlens.md) · [Source](https://github.com/IuryCavalcante/FeedLens)

### Flash (YouTube Q&A)

`Source available` · `Free` · `BYOK`

Chrome extension: ask a YouTube video a question by voice or text and it jumps to the answer, or highlights where the topic comes up, using TypeSafe Jev to score transcript segments.

**Jev's role:** Jev scores transcript passages (with chapter context) against your question; a confident top passage triggers a jump, otherwise lime peaks mark matching regions on the progress bar.

**Platform:** Chrome (Chrome Web Store 0.1.0, or load unpacked from source) · YouTube videos with English captions

**Product:** [chromewebstore.google.com/detail/flash/mcfkndmlbcdlmjgkdkjkaolcodjjopbp](https://chromewebstore.google.com/detail/flash/mcfkndmlbcdlmjgkdkjkaolcodjjopbp)

**Pricing / access:** Free on the Chrome Web Store (checked 2026-10-13); needs your own TypeSafe key (billed per search); optional OpenAI key for the Accurate voice mode.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Try Flash (YouTube Q&A)](https://chromewebstore.google.com/detail/flash/mcfkndmlbcdlmjgkdkjkaolcodjjopbp) · [Full Flash (YouTube Q&A) guide](flash-youtube.md) · [Source](https://github.com/surbhit20/jev-on-yt)

### Focus

`Open source` · `Free source build` · `BYOK`

Browser extension that uses TypeSafe Jev (via OpenRouter Decisions) to classify domains as productive or distracting and block distracting navigations, with local allow/block lists and cache.

**Access:** [load the GPL-3.0 source unpacked](https://github.com/bramtechs/Focus#install-chrome--edge--brave) (Chrome/Edge/Brave; Firefox temporary; Safari packaging script) with an OpenRouter API key. No app purchase fee; Decisions/Jev usage can incur charges. Source inspected; browser install and live calls not tested on the review host.

[Full Focus guide](focus.md) · [Source](https://github.com/bramtechs/Focus)

### Focus by rhithesh (Chrome extension that blurs clickbait, scams and off-goal posts on YouTube, X and LinkedIn using Jev)

`Source available` · `Free`

Write down what you're on YouTube, X or LinkedIn for, and Focus blurs clickbait, spam and posts that don't serve that goal; hover any item to see it anyway. One request judges every item in view, and a toolbar popup shows the week's tally. Works in Chrome and other Chromium browsers, with a Firefox temporary-add-on path from source.

**Jev's role:** Judge: for each item Jev answers two 4-level `score` questions (engagement bait, off-goal) and one `noul` (spam or scam). The extension's own thresholds and a minimum-confidence gate decide what blurs.

**Platform:** Chrome Web Store extension (Chrome, Brave, Edge, Arc); Firefox 140+ as a temporary add-on from source.

**Product:** [ff.hithesh.online](https://ff.hithesh.online)

**Pricing / access:** Free on the [Chrome Web Store](https://chromewebstore.google.com/detail/mfcjcbmgdedipgjenjcalfmmdnoejaik) with no key: requests go through the maker's free-tier proxy, which uses the project's own key and has per-IP and global daily caps (keyword rules stand in when a cap is hit). Optionally add your own OpenRouter or TypeSafe key so requests go direct. Checked 2026-12-14. Source inspected; live app not run on the review host.

[Full Focus by rhithesh (Chrome extension that blurs clickbait, scams and off-goal posts on YouTube, X and LinkedIn using Jev) guide](focus-goal-feeds.md) · [Source](https://github.com/rhithesh/youtube-focus)

### GitMemoMark (Chrome extension that saves X posts and web pages to your GitHub repo as Markdown, with optional Jev folder sorting)

`Open source` · `Free source build` · `BYOK`

Chrome extension (Manifest V3) that saves X posts, web articles, selections, links and images to a GitHub repository you own as Markdown, with folders, tags and notes. Folder choice goes domain rules first, then Jev if you turned it on, then an unsorted folder. Japanese UI and docs; developer preview, not on the Chrome Web Store.

**Jev's role:** Optional: picks the destination folder for a saved page from your folder list and descriptions.

**Platform:** Desktop Chrome; load unpacked from the cloned repo (developer preview).

**Product:** [github.com/Aero123421/gitmemomark](https://github.com/Aero123421/gitmemomark)

**Pricing / access:** Open source (Apache-2.0); free source build. Jev is off by default; usage is billed to your TypeSafe key. Checked 2026-10-29. Source inspected; live app not run on the review host.

[Full GitMemoMark (Chrome extension that saves X posts and web pages to your GitHub repo as Markdown, with optional Jev folder sorting) guide](gitmemomark.md) · [Source](https://github.com/Aero123421/gitmemomark)

### Gmail notifications with Jev (Safari)

`Open source` · `Free source build` · `BYOK`

Free, open-source Safari extension for Gmail on Mac: write in plain language which emails deserve your attention, and Jev decides which new messages trigger a floating alert. Interface and docs are in Spanish.

**Jev's role:** Jev judges each new email against your plain-language alert criterion.

**Platform:** macOS Safari (source build)

**Product:** [github.com/jaumesaa/gmail-jev-notifications](https://github.com/jaumesaa/gmail-jev-notifications)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Gmail notifications with Jev (Safari) guide](gmail-jev-notifications-safari.md) · [Source](https://github.com/jaumesaa/gmail-jev-notifications)

### gmessages-filter (Google Messages Web auto-filter with one-call multi-category Jev classification and KDE alerts)

`Open source` · `Free source build` · `BYOK`

WebExtension plus local sync daemon for Google Messages Web: it blocks spam, cleans up messages by age, classifies non-contact messages against all your AI categories in one OpenRouter call to `typesafe/jev-router` with disk caching and per-category age thresholds, and raises KDE Plasma 6 alerts for VIP senders.

**Jev's role:** Classifies non-contact messages against your categories in one call.

**Platform:** Chromium browser on Linux (KDE Plasma 6 Wayland for alerts).

**Product:** [github.com/russellmilliner/gmessages-filter](https://github.com/russellmilliner/gmessages-filter)

**Pricing / access:** Free source build (Apache-2.0); you supply an OpenRouter key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full gmessages-filter (Google Messages Web auto-filter with one-call multi-category Jev classification and KDE alerts) guide](gmessages-filter.md) · [Source](https://github.com/russellmilliner/gmessages-filter)

### HookMeter

`Open source` · `Free source build` · `BYOK`

Chrome extension (optional FastAPI / Cloudflare Worker) that scores social-post drafts as you type with TypeSafe Jev—curiosity, emotional arousal, hook pattern, and clickbait risk—then shows a short rewrite hint. Distinct from jevx and Vibe Check for X.

**Access:** [load the MIT source unpacked](https://github.com/ehui1226/hookmeter-jev) (`extension/`) with a TypeSafe or OpenRouter key; optional local server or Cloudflare Worker. No app purchase fee; inference can incur charges. Source inspected; Chrome install and live calls not tested on the review host; bundled engine unit tests were not green without live mocks.

[Full HookMeter guide](hookmeter.md) · [Source](https://github.com/ehui1226/hookmeter-jev)

### JEV Autofill by Atharva Joshi (Chrome extension that fills job applications from a local profile, with optional Jev field mapping)

`Open source` · `Free source build` · `BYOK`

Manifest V3 Chrome extension that fills the repetitive fields of a job application (name, contact, education, links, work authorization, EEO and screening questions) from a profile file on your own machine, including Workday's multi-step flow and React or Material UI widgets. It never clicks Submit, Next or Apply and never overwrites a field that has a value. Mapping is regex rules by default; the hybrid and jev modes ask Jev to map fields the rules miss and to pick dropdown and screening answers, seeing only labels, option text and your `facts` list. A JSON report of filled and skipped fields is left on the page for agents.

**Jev's role:** In hybrid/jev modes, maps unmatched form fields to profile keys and picks the best dropdown or screening option; the default static mode makes no Jev calls.

**Platform:** Chrome or Chromium on macOS or Linux, loaded unpacked, with a local native-messaging helper.

**Product:** [github.com/a3harva/jev-autofill](https://github.com/a3harva/jev-autofill)

**Pricing / access:** Free source build (MIT); Jev modes use your own TypeSafe key and are billed to you. Checked 2026-11-19. Source inspected; live app not run on the review host.

[Full JEV Autofill by Atharva Joshi (Chrome extension that fills job applications from a local profile, with optional Jev field mapping) guide](jev-autofill.md) · [Source](https://github.com/a3harva/jev-autofill)

### Jev Check (browser extension)

`Open source` · `Free` · `BYOK`

Chrome and Firefox side-panel extension that asks the page you are reading your own question sets (yes/no, choice, score, multi-pick) and shows probability-ranked answers from Jev, optionally judged against your uploaded resume or checklist.

**Jev's role:** Answers each question in a set about the page's Markdown with typed probabilities; the panel ranks answers and highlights the winner.

**Platform:** Chrome (Chrome Web Store) and Firefox (Firefox Add-ons), Manifest V3.

**Product:** [chromewebstore.google.com/detail/acobeddijnaokjkpkmcdfoepbmibpicc](https://chromewebstore.google.com/detail/acobeddijnaokjkpkmcdfoepbmibpicc)

**Pricing / access:** Free extension on the Chrome Web Store and Firefox Add-ons; you pay your chosen provider for Jev calls. Checked 2026-10-19. Source inspected; live app not run on the review host.

[Full Jev Check (browser extension) guide](jev-check-extension.md) · [Source](https://github.com/amir9480/JevCheck)

### Jev Content Filter (hide classified ads that don't match your plain-language criteria)

`Open source` · `Free source build`

Browser extension for classified-ad and auction sites: you write what you want in plain Czech or English (price range, model year, condition), it asks Jev one yes/no question per ad in batches of ten, and collapses or dims the ads that don't match; works on Bazos.cz/.sk/.pl/.at today, with a modular design for other sites.

**Jev's role:** Per-ad yes/no filter: each ad's text goes to Jev as a Noul question against your criteria.

**Platform:** Chromium-based browsers; build from source and load unpacked. Work in progress.

**Product:** [github.com/Aladincz/Jev-Content-Filter](https://github.com/Aladincz/Jev-Content-Filter)

**Pricing / access:** Open source (MIT); free source build. Jev calls are billed to your own TypeSafe key. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full Jev Content Filter (hide classified ads that don't match your plain-language criteria) guide](jev-content-filter.md) · [Source](https://github.com/Aladincz/Jev-Content-Filter)

### Jev Content Guard

`Open source` · `Free source build` · `BYOK`

Chrome Manifest V3 extension that scans page text for fraud, advertising, AI slop, spam, clickbait, infobusiness, and toxicity with TypeSafe Jev (`jev-latest`), then shows badges or blur overlays from two-tier thresholds.

**Access:** install from the [Chrome Web Store](https://chromewebstore.google.com/detail/jev-content-guard/icdfmbedfjfodocdhpnecdjgofakeemn) or [load the MIT source unpacked](https://github.com/serejkaaa512/jev-content-guard-ext) (Developer mode) and paste a TypeSafe API key in the popup (`chrome.storage.local`). No app purchase fee; each analyzed block can incur provider charges. Source inspected; Chrome install and live page analysis not tested on the review host. Distinct from TypeSafe Fun AdBlocker (heuristic DOM ads) and Unclutter (clutter rules).

[Full Jev Content Guard guide](jev-content-guard.md) · [Source](https://github.com/serejkaaa512/jev-content-guard-ext)

### Jev Feed Filter by Sam (Chrome extension that asks Jev which posts to show in X's For You feed and collapses the rest)

`Source available` · `Free source build` · `BYOK`

Chrome extension plus a tiny local Node server that filters X's For You feed. Each post's text goes to Jev as one Choice question with two labels, show or hide; hidden posts collapse into a pink row with a Show post button. The included criteria favour AI, software engineering and thoughtful literature and hide clickbait, engagement bait and emotional manipulation; you rewrite the question in `server.mjs` for your own feed. Decisions are cached in Chrome, and a sample feed lets you try it without X.

**Jev's role:** Decides show or hide for every post in the For You feed.

**Platform:** Desktop Chrome (load unpacked) with a local Node server on 127.0.0.1.

**Product:** [github.com/gadri-07/jev-feed](https://github.com/gadri-07/jev-feed)

**Pricing / access:** Free source build; Jev calls are billed to your own OpenRouter account. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full Jev Feed Filter by Sam (Chrome extension that asks Jev which posts to show in X's For You feed and collapses the rest) guide](jev-feed-filter.md) · [Source](https://github.com/gadri-07/jev-feed)

### Jev Fit Scorer

`Open source` · `Free source build` · `BYOK`

Chromium extension (plus a dependency-free Node CLI) that scores the job posting you have open against your saved resume with one TypeSafe Jev request — fit 0–4 shown out of 10 with confidence, the single strongest factor, and optionally how likely the employer sponsors US visas — with cached results and per-call time and cost.

**Access:** load the [MIT source](https://github.com/akhil-neelam-ai/jev-fit-scorer) as an unpacked Chromium extension, or run the CLI. No fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full Jev Fit Scorer guide](jev-fit-scorer.md) · [Source](https://github.com/akhil-neelam-ai/jev-fit-scorer)

### Jev Focus (MateusRogien)

`Open source` · `Free source build` · `BYOK`

Chrome extension: keep YouTube for focus music/learning while TypeSafe Jev hides the rest (distinct from Focus / jev-focus-guard).

**Access:** Clone the [MIT source](https://github.com/MateusRogien/jev-focus) and follow upstream setup. No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live install/inference not tested on the review host.

[Full Jev Focus (MateusRogien) guide](mateusrogien-jev-focus.md) · [Source](https://github.com/MateusRogien/jev-focus)

### Jev Focus Guard

`Open source` · `Free source build` · `BYOK`

Local Chrome MV3 extension that asks TypeSafe Jev whether heuristically selected page elements are ads or distractions, then hides matches. Candidate state is metadata-only (no page body text). Distinct from Focus (domain block) and TypeSafe Fun AdBlocker.

**Access:** [load the MIT source unpacked](https://github.com/tx-smitht/jev-focus-guard) (Developer mode) with a TypeSafe API key. No app purchase fee; each judgment can incur provider charges. Source inspected; Chrome install and live browsing not tested on the review host.

[Full Jev Focus Guard guide](jev-focus-guard.md) · [Source](https://github.com/tx-smitht/jev-focus-guard)

### Jev for Chrome

`Open source` · `Free source build` · `BYOK`

Drive the Chrome tab you already have open with TypeSafe Jev. Community Manifest V3 port of browser-use/jev-ultrafast: Jev picks each click/keystroke/dropdown; a small text model fills TYPE_TEXT.

**Access:** build or load the [MIT source / releases](https://github.com/chy4pro/jev-for-chrome) as an unpacked Chromium extension with a TypeSafe (or OpenRouter/Cloudflare) key plus an OpenAI-compatible text helper. No app purchase fee; provider usage can incur charges. Offline vitest: 73 passed; Chrome install and live driving not tested on the review host.

[Full Jev for Chrome guide](jev-for-chrome.md) · [Source](https://github.com/chy4pro/jev-for-chrome)

### Jev for Gmail

`Open source` · `Free source build` · `BYOK`

Chrome extension: TypeSafe Jev priority-score badges on Gmail Primary (7-day window) with local redaction and patient-mail locks—does not change labels or read state.

**Access:** [load the MIT source unpacked](https://github.com/JeonKH81/jev-for-gmail) (Developer mode) with a TypeSafe API key in options. No app purchase fee; TypeSafe usage can incur charges. Source inspected; Chrome install and live Gmail/Jev not tested on the review host. Distinct from Jev Inbox (reorder) and Inbox Triage (label writes).

[Full Jev for Gmail guide](jev-for-gmail.md) · [Source](https://github.com/JeonKH81/jev-for-gmail)

### Jev Form Fill

`Open source` · `Free source build` · `BYOK`

Chrome extension that matches clipboard/source text to form fields with TypeSafe Jev, lets you review proposals, fill selected fields in page order, read back values, and undo—you submit the form yourself.

**Access:** Load unpacked from the [MIT source](https://github.com/takasek/jev-form-fill) (Chrome 116+). Bring a TypeSafe API key in the popup. No app purchase fee; TypeSafe usage billed separately. Source inspected; live form fills not run on the review host.

[Full Jev Form Fill guide](jev-form-fill.md) · [Source](https://github.com/takasek/jev-form-fill)

### Jev Inbox

`Open source` · `Free source build` · `BYOK`

Chrome extension that reorders Gmail’s list: unread first, critical on top, with your label chips—TypeSafe Jev (or Vercel AI Gateway) over row metadata only. Distinct from Jev Inbox Queue.

**Access:** [build and load unpacked](https://github.com/iamomiid/jev-inbox#install-from-source) (`npm run build` → `dist/`) with a TypeSafe or Vercel AI Gateway key. No app purchase fee; inference can incur charges. Source inspected; Chrome install and live Gmail/Jev not tested on the review host.

[Full Jev Inbox guide](jev-inbox.md) · [Source](https://github.com/iamomiid/jev-inbox)

### Jev Investment Forecast (jev-investment-forecast)

`Open source` · `Free source build` · `BYOK`

Chrome extension that inspects any displayed web page and uses TypeSafe Jev to forecast investment potential across 27 category judgments (50% positive-value threshold, 25% risk threshold) plus 2 choice questions (investment amount and duration).

**Access:** clone or load the MIT source (or the Chrome Web Store listing linked from the root README) with a TypeSafe Jev API key. No app purchase fee; API usage costs are separate. Source inspected; live calls not run on the review host.

[Full Jev Investment Forecast guide](jev-investment-forecast.md) · [Source](https://github.com/serejkaaa512/jev-investment-forecast)

### Jev Mail (Gmail extension)

`Open source` · `Free source build` · `BYOK`

Open-source Chrome/Brave extension that classifies Gmail with TypeSafe Jev — category, priority, important, needs-reply and junk as separate narrow questions — then applies `Jev/...` labels and previews safe, Trash-only cleanup with Undo; runs in the browser with your TypeSafe or OpenRouter key.

**Access:** load the [MIT source](https://github.com/KirtanUgreja/jev-mail) as an unpacked extension. No fee; bring your own TypeSafe or OpenRouter key (usage billed by the provider). Source inspected; not run on the review host.

[Full Jev Mail (Gmail extension) guide](kirtanugreja-jev-mail.md) · [Source](https://github.com/KirtanUgreja/jev-mail)

### Jev Review (Gmail)

`Open source` · `Free source build` · `BYOK`

Chrome extension that grades Gmail compose/reply text with TypeSafe Jev on configurable criteria and tracks which questions from the other person's email remain unanswered.

**Access:** Load unpacked from the [MIT source](https://github.com/petrzpav/jev-review) in chrome://extensions; paste a TypeSafe key in options. No app purchase fee; TypeSafe usage billed separately. Source inspected; live Gmail grading not run on the review host.

[Full Jev Review (Gmail) guide](petrzpav-jev-review.md) · [Source](https://github.com/petrzpav/jev-review)

### Jev Slop Detector

`Source available` · `Free source build` · `BYOK`

Unofficial Chrome extension (with a local Node relay holding your key) that labels posts on your X feed with a TypeSafe Jev classification probability such as `● Slop | 83%`; it never hides or edits posts. The repo also holds SylphAI's class material for teaching Jev and the demo-recording scripts.

**Access:** clone the [source](https://github.com/SylphAI-Inc/jev-slop-detector) (no LICENSE file — source available), start the relay and load the extension unpacked. No app fee; requires your own TypeSafe key (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full Jev Slop Detector guide](jev-slop-detector.md) · [Source](https://github.com/SylphAI-Inc/jev-slop-detector)

### Jev Slop Guard

`Open source` · `Free source build` · `BYOK`

Chrome extension that scores and stamps AI slop on X and LinkedIn feeds with TypeSafe Jev as you scroll.

**Access:** [build/load the MIT source unpacked](https://github.com/davertor/jev-slop-guard) (Chrome MV3) with a TypeSafe API key. No app purchase fee; inference can incur charges. Source inspected; Chrome install and live feed scoring not tested on the review host. Distinct from LinkedIn Slop Filter and JevSlop.

[Full Jev Slop Guard guide](jev-slop-guard.md) · [Source](https://github.com/davertor/jev-slop-guard)

### Jev Tab Switcher (Chrome extension where you type a vague phrase and Jev picks the open tab to jump to)

`Source available` · `Free source build` · `BYOK`

Press ⌘⇧K, type a vague phrase like "board slides", and Chrome jumps to the right tab: instant local matches appear first, and on Enter Jev chooses among up to 80 candidate tabs (with a `none` option); below 55% confidence you get a ranked list with probabilities instead.

**Jev's role:** Jev chooses which open tab matches your phrase, or says none match.

**Platform:** Desktop Chrome (load unpacked); no Chrome Web Store listing verified

**Product:** [github.com/ido-foundation/jev-tab-switcher](https://github.com/ido-foundation/jev-tab-switcher)

**Pricing / access:** Public source with no license file (all rights reserved by default); no purchase fee, OpenRouter usage on your key. Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full Jev Tab Switcher (Chrome extension where you type a vague phrase and Jev picks the open tab to jump to) guide](jev-tab-switcher.md) · [Source](https://github.com/ido-foundation/jev-tab-switcher)

### Jev ToS Checker (Chrome extension that flags terms-of-service clauses that may work against you)

`Open source` · `Free` · `BYOK`

Chrome extension that, on request, splits the terms of service or privacy policy on the current page into clauses, has Jev check each against five risk types, and lists the flagged clauses with their original text, scrolling to each on the page; works on any site and in any language; English and Japanese UI.

**Jev's role:** Clause judge: each clause is asked five typed risk questions, and the flagged ones are shown.

**Platform:** Chrome (installed from a downloaded release folder; not on the Chrome Web Store at review time).

**Product:** [shohei81.github.io/jev-tos-checker/](https://shohei81.github.io/jev-tos-checker/)

**Pricing / access:** Open source (MIT); free from GitHub Releases (v0.3.1). Jev calls are billed to your TypeSafe key, or handled by a server you are given. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Jev ToS Checker (Chrome extension that flags terms-of-service clauses that may work against you) guide](jev-tos-checker.md) · [Source](https://github.com/shohei81/jev-tos-checker)

### Jev Tweet Radar

`Open source` · `Free source build` · `BYOK`

Chrome MV3 (optional iOS Safari Web Extension) that scores each visible X post with one TypeSafe Jev System One call—worth engaging, buzz, spam, AI-ish, and related tags—shown in the avatar column. Distinct from Jev Slop Guard and jev-x-filter.

**Access:** [load the MIT source unpacked](https://github.com/DDnim/jev-tweet-radar) with a TypeSafe API key in options; optional Xcode Safari project for iOS. No app purchase fee; each judgment can incur provider charges. Source inspected; Chrome/Safari install and live X scoring not tested on the review host.

[Full Jev Tweet Radar guide](jev-tweet-radar.md) · [Source](https://github.com/DDnim/jev-tweet-radar)

### Jev X Blocker (Chrome extension that hides high-confidence porn and spam on X with your own Jev key)

`Open source` · `Free` · `BYOK`

Local-first Chrome extension that uses your own TypeSafe key to cover high-confidence pornographic, sexually suggestive and porn-funnel posts and replies on X with restorable placeholders, across timelines, search, profiles and threads; a refactor and extension of bugkiwi's elons-job; Chinese documentation.

**Jev's role:** Content judge: the username and post or reply text go to Jev, and items above the confidence threshold are hidden behind a placeholder.

**Platform:** Chrome and Edge (unpacked from the v1.0.0 release zip); not on the Chrome Web Store at review time.

**Product:** [github.com/bit-cook/Jev-X-Blocker](https://github.com/bit-cook/Jev-X-Blocker)

**Pricing / access:** Open source (MIT); free download from GitHub Releases. Jev calls are billed to your TypeSafe account. Without a key nothing is hidden. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Jev X Blocker (Chrome extension that hides high-confidence porn and spam on X with your own Jev key) guide](jev-x-blocker.md) · [Source](https://github.com/bit-cook/Jev-X-Blocker)

### jev · youtube by Luca Baeyens (filters your YouTube home feed by sending titles and thumbnails to Jev)

`Open source` · `Free source build` · `BYOK`

A Chrome/Safari extension that sends the title, channel and thumbnail of each long video in your YouTube home feed to Jev and hides whatever scores below your threshold; shorts, lives and similar cards are hidden without a call, and decisions are cached, capped per load and logged so you can mark them right or wrong.

**Jev's role:** Scores each home-feed video against your stated taste from its title and thumbnail; the score is compared with your threshold.

**Platform:** Chrome or Safari (Manifest V3), loaded unpacked. UI in Spanish; code and docs in English.

**Product:** [github.com/lucabae/jev-youtube](https://github.com/lucabae/jev-youtube)

**Pricing / access:** Free MIT source, loaded unpacked; Jev calls are billed to your own OpenRouter key, with a per-load cap and an hourly call limit. Checked 2026-11-21. Source inspected; live app not run on the review host.

[Full jev · youtube by Luca Baeyens (filters your YouTube home feed by sending titles and thumbnails to Jev) guide](jev-youtube.md) · [Source](https://github.com/lucabae/jev-youtube)

### Jev × WebMCP

`Open source` · `Free source build` · `BYOK`

Chrome side panel that uses TypeSafe Jev to select and populate WebMCP tool calls from keystrokes on the current page; converts page tool schemas into Jev questions and shows confidence/latency, with per-site permissions and confirmation for non-readOnly/consequential tools.

**Access:** [load the Apache-2.0 source unpacked](https://github.com/sdras/jev-webmcp-extension#set-it-up) on Chrome 149+ with WebMCP (origin trial or `chrome://flags/#enable-webmcp-testing`) and a TypeSafe API key in extension settings (`chrome.storage.local`). No app purchase fee; TypeSafe usage can incur charges. Not verified on the Chrome Web Store. Offline `npm test`: 16 passed on the review host; Chrome install and live TypeSafe/WebMCP not tested.

[Full Jev × WebMCP guide](jev-webmcp-extension.md) · [Source](https://github.com/sdras/jev-webmcp-extension)

### Jev-Ad blocker by yuseisakai (Chrome extension that has Jev judge ad candidates on a page and removes them reversibly)

`Open source` · `Free source build` · `BYOK`

Chrome extension that collects ad candidates on each page, asks Jev whether each is an ad, and removes the ones above an adjustable threshold (default 80%), with undo for the last or all removals and no URL history kept.

**Jev's role:** Jev decides whether each collected page element is an ad; the extension removes those above your threshold.

**Platform:** Chrome desktop (load unpacked); no Chrome Web Store listing

**Product:** [github.com/yuseisakai/jev-adblock](https://github.com/yuseisakai/jev-adblock)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jev-Ad blocker by yuseisakai (Chrome extension that has Jev judge ad candidates on a page and removes them reversibly) guide](jev-ad-blocker-yuseisakai.md) · [Source](https://github.com/yuseisakai/jev-adblock)

### jev-email-classifier

`Open source` · `Free source build` · `BYOK`

Chrome MV3 extension that classifies Gmail rows with TypeSafe Jev (Choice/Score/Noul); metadata-only, BYOK.

**Access:** Clone the [MIT source](https://github.com/AkashNaickar/jev-email-classifier) and follow upstream setup with a TypeSafe/provider key when live. No app purchase fee for the source build; provider usage is separate. Source inspected; live install/inference not tested on the review host.

[Full jev-email-classifier guide](jev-email-classifier.md) · [Source](https://github.com/AkashNaickar/jev-email-classifier)

### jev-tabs (Chrome extension that groups and suggests closing tabs with Jev)

`Open source` · `Free source build` · `BYOK`

Chrome extension that asks TypeSafe Jev (or OpenRouter/Workers AI decision endpoints) to place each tab into a colored group from its title and URL, and to suggest which tabs are safe to close.

**Jev's role:** Classifies tabs into user-defined groups and close-suggestions via typed System One questions to TypeSafe Jev (`jev-latest` at api.typesafe.ai/v1/systemone) or compatible OpenRouter/Workers AI endpoints.

**Platform:** Chromium browser extension (Manifest V3).

**Product:** [github.com/fatalbazuka/jev-tabs](https://github.com/fatalbazuka/jev-tabs)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full jev-tabs (Chrome extension that groups and suggests closing tabs with Jev) guide](jev-tabs.md) · [Source](https://github.com/fatalbazuka/jev-tabs)

### jev-x-filter

`Open source` · `Free source build` · `BYOK`

Chrome MV3 extension: TypeSafe Jev filters X timeline spam (six classes) with high-confidence mute/block and default dry-run.

**Access:** load the [MIT source](https://github.com/harodggg/jev-x-filter) unpacked in Chrome with a TypeSafe key. No app purchase fee; provider usage separate. Source inspected; live X filtering not tested.

[Full jev-x-filter guide](jev-x-filter.md) · [Source](https://github.com/harodggg/jev-x-filter)

### Jevfill

`Open source` · `Free source build` · `BYOK`

Chrome extension that autofills web forms from unstructured personal notes with TypeSafe Jev field-to-line matching. Distinct from Smart Paste (exact clipboard paste/verify).

**Access:** [build and load unpacked](https://github.com/imohitmayank/jevfill) (`npm run build` → `dist/`) with a TypeSafe API key in options. No app purchase fee; TypeSafe usage can incur charges. Offline vitest: 7 passed; Chrome install and live calls not tested on the review host.

[Full Jevfill guide](jevfill.md) · [Source](https://github.com/imohitmayank/jevfill)

### JevLens by Albert Hsieh (Chrome extension that badges X, Threads and article content with Jev signals for spam, engagement bait, AI content farms, bot-like accounts, political framing and adult promotion)

`Open source` · `Free source build` · `BYOK`

Manifest V3 Chrome extension that annotates articles and X/Twitter and Threads posts with typed Jev decisions, then shows badges and can mark, dim or collapse posts. Since v0.5 it also extracts up to three post images and analyses them locally (Chrome's built-in Prompt API, OCR and QR detection where available), so Jev sees structured image evidence instead of the raw image. There is no proxy: the extension calls TypeSafe directly with your key. The interface is in Traditional Chinese. Distinct from the listed k4its1t/jevlens evaluation tool.

**Jev's role:** Classifies each post or article into typed signals; the extension decides how to badge, dim or collapse.

**Platform:** Chrome (Manifest V3), loaded unpacked from the repository; not in the Chrome Web Store.

**Product:** [github.com/knowlet/jevlens](https://github.com/knowlet/jevlens)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full JevLens by Albert Hsieh (Chrome extension that badges X, Threads and article content with Jev signals for spam, engagement bait, AI content farms, bot-like accounts, political framing and adult promotion) guide](knowlet-jevlens.md) · [Source](https://github.com/knowlet/jevlens)

### jevx

`Open source` · `Free source build` · `BYOK`

Find relevant X posts for your interests and optionally score unpublished drafts with TypeSafe Jev. Chrome/Firefox BYOK extension with no backend—local profile/key storage; consented text goes only to TypeSafe.

**Access:** [build and load unpacked](https://github.com/hawkyre/jevx#install) (Chrome MV3 / Firefox temporary) with a TypeSafe API key. No app purchase fee; TypeSafe usage can incur charges. Offline vitest: 87 passed; browser install and live calls not tested on the review host.

[Full jevx guide](jevx.md) · [Source](https://github.com/hawkyre/jevx)

### JevX by Pratik Pakhale (a BYOK Chrome extension that filters your X timeline with plain-English rules judged by Jev)

`Open source` · `Free source build` · `BYOK`

A Chrome extension that cleans up the X timeline: you write rules in plain English ("written mainly to provoke anger", "promotes a memecoin"), each with a threshold and an action, and Jev checks each post before it scrolls into view. Hide rules can label, blur, collapse or remove a post; highlight rules add a gold border or pin it to a floating list. It includes templates (rage bait, engagement bait, AI slop, crypto shilling, self-promotion, deep technical insight), a rule tester, per-post caching so threshold changes don't call Jev again, account lists and auto-mute, correction-based threshold learning, a daily digest and spend controls. It fails open: with no key, a reached cap or an API error, posts stay visible. Not the same project as the separately listed hawkyre jevx.

**Jev's role:** Answers each rule's question for each post; the extension applies the threshold and action.

**Platform:** Chrome (Manifest V3), loaded unpacked from a source build; not verified on the Chrome Web Store.

**Product:** [github.com/pratikpakhale/jevx](https://github.com/pratikpakhale/jevx)

**Pricing / access:** Free source build. You supply your own TypeSafe API key; usage is billed to your TypeSafe account, with a daily call cap and monthly budget alert in the extension. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full JevX by Pratik Pakhale (a BYOK Chrome extension that filters your X timeline with plain-English rules judged by Jev) guide](pratikpakhale-jevx.md) · [Source](https://github.com/pratikpakhale/jevx)

### JingLiu (净流) by tinchak0207 (Chrome extension that ranks text feeds with Jev and hides most items)

`Source available` · `Free source build` · `BYOK`

Chrome extension (README in Chinese) for scrolling text feeds: before items appear, Jev scores them against your preference prompt and each site keeps only the top-ranked ones (80% removed by default, adjustable with a slider). It has global filtering with block and allow lists, a custom judging prompt, a log of removed items, and shows items unchanged when a call times out or fails. Early version: the author says ranking and the slider haven't been fully tested in a real browser, and logged-in sites such as X, Reddit and Zhihu aren't adapted yet.

**Jev's role:** Scores each visible feed item against your preference so the extension can keep the top-ranked share.

**Platform:** Desktop Chrome, loaded unpacked from source (`extension/`).

**Product:** [github.com/tinchak0207/JingLiu](https://github.com/tinchak0207/JingLiu)

**Pricing / access:** Free source build (no licence file); Jev calls use your own TypeSafe key. Checked 2026-12-04. Source inspected; live app not run on the review host.

[Full JingLiu (净流) by tinchak0207 (Chrome extension that ranks text feeds with Jev and hides most items) guide](jingliu.md) · [Source](https://github.com/tinchak0207/JingLiu)

### Kuro (Chrome reading aid for ADHD with bold word starts, a focus reader and optional Jev paragraph triage)

`Open source` · `Free source build` · `BYOK`

Manifest V3 Chrome extension that bolds the start of every word, enlarges the paragraph you are reading while the rest of the page dims, and optionally summarizes dense pages. Jev scores how dense each paragraph is and whether it carries the argument, so only the right paragraphs are turned into bullets or marked in the margin.

**Jev's role:** Scores paragraph density and importance to decide what to summarize or mark.

**Platform:** Chrome (load unpacked).

**Product:** [github.com/builtbyd3v/kuro](https://github.com/builtbyd3v/kuro)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Kuro (Chrome reading aid for ADHD with bold word starts, a focus reader and optional Jev paragraph triage) guide](kuro.md) · [Source](https://github.com/builtbyd3v/kuro)

### L Ragebait

`Open source` · `Free`

Chrome extension that conservatively hides high-confidence ragebait, hostile threads and sensationalised tragedy commentary on X and YouTube, using three Jev noul scores per item in one request against a threshold you set (default 0.85).

**Jev's role:** Jev scores each visible item on three yes/no questions; the extension hides items above your threshold.

**Platform:** Chrome or Chromium desktop; build from source and load unpacked.

**Product:** [github.com/davidherring123/l-ragebait](https://github.com/davidherring123/l-ragebait)

**Pricing / access:** Free MIT source; you pay for your own Jev calls. Checked 2026-10-20. Source inspected; live app not run on the review host.

[Full L Ragebait guide](l-ragebait.md) · [Source](https://github.com/davidherring123/l-ragebait)

### Last Call by MustafaB3irat (Chrome extension that ranks open tabs to close, with optional Jev judgement)

`Open source` · `Free source build` · `BYOK`

A Chrome extension that ranks your open tabs, gives a reason for each ("untouched for 4 days, about 680 MB"), merges duplicates, and closes or sleeps the ones you won't miss, with undo. Without a key everything runs offline on local signals; with a TypeSafe key, Jev adds a judgement on each tab from its title, cleaned address and usage stats.

**Jev's role:** Optional judge: with a key, Jev answers three typed questions per tab (still needed?, category, cost of closing) that feed the Let go / Not sure / Keep buckets. Without a key, local signals (idle time, visits, memory) decide.

**Platform:** Google Chrome 121+ (Manifest V3, loaded unpacked).

**Product:** [github.com/MustafaB3irat/last-call](https://github.com/MustafaB3irat/last-call)

**Pricing / access:** Free source build under MIT. Jev is optional and billed to your own TypeSafe key. Checked 2026-12-16. Source inspected; live app not run on the review host.

[Full Last Call by MustafaB3irat (Chrome extension that ranks open tabs to close, with optional Jev judgement) guide](last-call.md) · [Source](https://github.com/MustafaB3irat/last-call)

### Linis (Chromium extension that captures loaded page evidence, asks Jev which blocks are useful for your goal, and exports the originals)

`Open source` · `Free source build` · `BYOK`

Manifest V3 extension for Chrome and Brave: on click it collects the loaded page's blocks (text, headings, links, image descriptions) by snapshot or scroll capture, asks Jev which blocks fit your extraction goal, and lets you review the result and save Markdown, text or full JSON with the original evidence. No local server or build step. Works with your own TypeSafe key or through OpenRouter.

**Jev's role:** Jev decides which captured page blocks are useful evidence for your stated goal.

**Platform:** Chrome and Brave (unpacked Manifest V3 extension; release ZIP buildable locally)

**Product:** [github.com/TheFindingPath/linis](https://github.com/TheFindingPath/linis)

**Pricing / access:** Free source build (Apache-2.0); not in a browser store. You pay TypeSafe or OpenRouter for your own calls. Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full Linis (Chromium extension that captures loaded page evidence, asks Jev which blocks are useful for your goal, and exports the originals) guide](linis.md) · [Source](https://github.com/TheFindingPath/linis)

### LinkedIn Clean Feed by lautigrz (an Edge and Chrome extension that uses Jev to collapse LinkedIn feed noise and keep job opportunities)

`Source available` · `Free source build` · `BYOK`

A Spanish-language Manifest V3 extension that cleans the LinkedIn feed as you scroll. Each visible post is classified by Jev into 11 categories with signals such as active hiring, recruiter posts, remote or hybrid work, skills and engagement bait; noise collapses into a slim dark bar you can expand, re-hide or send to LinkedIn as "Not interested", while job offers and useful posts stay visible with a label. Strict, professional and other filter modes decide what is shown, and a usage tab tracks Jev tokens, estimated cost, latency and cache savings.

**Jev's role:** Classifier: each visible post goes to Jev with typed questions (11 categories, active hiring, recruiter, work mode, skills, engagement bait, professional value); the filter modes, collapse bar and caches are code.

**Platform:** Microsoft Edge or Google Chrome (Manifest V3, loaded unpacked) on linkedin.com, plus a local Node backend.

**Product:** [github.com/lautigrz/clean-feed-linkedin](https://github.com/lautigrz/clean-feed-linkedin)

**Pricing / access:** Free source build (no licence file); Jev calls are billed to your own TypeSafe account, and the popup shows tokens, estimated USD and cache savings. Checked 2026-12-10. Source inspected; live app not run on the review host.

[Full LinkedIn Clean Feed by lautigrz (an Edge and Chrome extension that uses Jev to collapse LinkedIn feed noise and keep job opportunities) guide](linkedin-clean-feed.md) · [Source](https://github.com/lautigrz/clean-feed-linkedin)

### LinkedIn Slop Filter

`Open source` · `Free source build` · `BYOK`

Chrome extension + local Node proxy: TypeSafe Jev stamps LinkedIn posts Bait/Corp/Brag/Slop (distinct from Slop Mop writing scores).

**Access:** clone the [MIT source](https://github.com/Arpit-Khandelwal/jev-linkedin-slop-filter) (Node ≥ 20 for `server/`), put a TypeSafe key in `.env`, run the localhost proxy, load `extension/` unpacked. No Chrome Web Store listing (key stays local). Source inspected; Chrome/live Jev not run on the review host.

[Full LinkedIn Slop Filter guide](jev-linkedin-slop-filter.md) · [Source](https://github.com/Arpit-Khandelwal/jev-linkedin-slop-filter)

### LinkScout

`Open source` · `Free source build` · `BYOK`

Browser extension plus your own Cloudflare Worker that scores Google, Bing and DuckDuckGo results before you click: pages are fetched as Markdown and TypeSafe Jev judges relevance, depth, SEO spam and category and picks a key passage.

**Access:** deploy the [MIT source](https://github.com/ianTPE/linkscout) Worker with Wrangler and load the extension unpacked. No fee; your Cloudflare, TypeSafe and optional Jina usage is billed by those providers. Source inspected; not run on the review host.

[Full LinkScout guide](linkscout.md) · [Source](https://github.com/ianTPE/linkscout)

### MarkPerch by soloshow-labs (Chrome extension that suggests the right bookmark folder, with TypeSafe Jev as one of its providers)

`Open source` · `Free source build` · `BYOK`

Chrome extension (English and Chinese) for saving a bookmark into the right folder of a large bookmark tree. It searches your folders by name, full path or pinyin, shows instant local picks, and streams AI recommendations with match scores and one-line reasons; you always confirm before saving. Providers include mainstream chat LLMs, local Ollama and TypeSafe Jev. In Jev mode it routes through the tree in two stages, asking a Choice question for where the page belongs and a suitability check per folder, so large libraries are never sent whole; the README reports 72% top-1 and 82% top-3 on an 822-folder library with Jev.

**Jev's role:** Optional provider: picks the folder and checks that it suits the page.

**Platform:** Desktop Chrome (load unpacked from the release ZIP; not on the Chrome Web Store yet).

**Product:** [github.com/soloshow-labs/markperch-chrome-extension](https://github.com/soloshow-labs/markperch-chrome-extension)

**Pricing / access:** Free (MIT); manual bookmarking needs no key, and AI calls are billed to your own provider account. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full MarkPerch by soloshow-labs (Chrome extension that suggests the right bookmark folder, with TypeSafe Jev as one of its providers) guide](markperch.md) · [Source](https://github.com/soloshow-labs/markperch-chrome-extension)

### Naukri Job Fit by kundalik-dev (Chrome extension where Jev colours each Naukri job card by fit with your resume)

`Source available` · `Free source build` · `BYOK`

A Chrome extension that paints a red, orange or green bar on each Naukri job card as you scroll, scored against your own profile and tech stack. Jev (`typesafe/jev-1.14` via OpenRouter's Decisions API) does the scoring; a chat model you choose parses your profile once and writes a gap analysis only when you click a job.

**Jev's role:** Scorer: Jev answers a four-way fit question for each job card; a chat model only parses the profile and writes on-demand gap analyses, never the score.

**Platform:** Chrome (load the built `dist/` folder unpacked); works on naukri.com search pages.

**Product:** [github.com/kundalik-dev/naukari-jev-chrome-extension](https://github.com/kundalik-dev/naukari-jev-chrome-extension)

**Pricing / access:** Free source build with no LICENSE file; Jev and chat-model calls are billed to your own OpenRouter key (the README estimates about $0.04 per 1,000 jobs scored). Checked 2026-12-17. Source inspected; live app not run on the review host.

[Full Naukri Job Fit by kundalik-dev (Chrome extension where Jev colours each Naukri job card by fit with your resume) guide](naukri-job-fit.md) · [Source](https://github.com/kundalik-dev/naukari-jev-chrome-extension)

### Noa

`Open source` · `Pricing unverified` · `BYOK`

Chrome extension for browser automation in your own logged-in Chrome: Claude Code plans each task and TypeSafe Jev picks what to click and type step by step.

**Jev's role:** Jev carries out single steps (which element to click, what to type) so runs don't wait on a full Claude turn per click; Claude plans and handles the rest.

**Platform:** Chrome extension + local helper

**Product:** [www.noa.bot](https://www.noa.bot)

**Pricing / access:** Free MIT source with your own Claude plan/key and Jev key; voice and Noa-hosted Jev need a Noa account plan ([pricing](https://www.noa.bot/pricing), not verified here).

**Access:** Source inspected at a pinned commit; not run on the review host.

[Try Noa](https://www.noa.bot) · [Full Noa guide](noa.md) · [Source](https://github.com/m0dE/noa)

### Noisefilter for X by tpa339 (Chrome extension that collapses low-substance and engagement-bait posts, rated by Jev)

`Open source` · `Free source build` · `BYOK`

Chrome extension (Manifest V3) that rates every post in your X timeline, search, lists and profiles with two Jev yes/no questions: does it say something concrete, and is it mainly built for reaction (rage bait, clickbait). Posts that fail are collapsed, not hidden. An optional switch rates replies under an open post for relevance and substance. Near-duplicate texts and emoji-only replies are caught locally without a call, up to 10 posts go in one request, and your last few manual markings are sent as examples. UI and docs are in German.

**Jev's role:** Answers two `noul` questions per post (substance, bait) and two per reply (relevance, substance); the extension collapses posts by fixed thresholds.

**Platform:** Chrome (desktop), loaded as an unpacked extension.

**Product:** [github.com/tpa339/x-noisefilter](https://github.com/tpa339/x-noisefilter)

**Pricing / access:** Free source build; you pay OpenRouter for the Jev calls on your own key. Checked 2026-11-19. Source inspected; live app not run on the review host.

[Full Noisefilter for X by tpa339 (Chrome extension that collapses low-substance and engagement-bait posts, rated by Jev) guide](x-noisefilter.md) · [Source](https://github.com/tpa339/x-noisefilter)

### NotForMe (Chrome extension that folds PR, product-launch and off-topic articles in Korean news lists using Jev)

`Open source` · `Free` · `BYOK`

Chrome extension (README in Korean and English) that collapses, blurs, dims or hides advertorial PR articles, product-launch pieces and off-topic stories in the article lists of ZDNet Korea, Yonhap, Hankyoreh and other Korean news sites. It only changes how the list is shown in your browser.

**Jev's role:** Classifies each headline as PR, product launch or off-topic.

**Platform:** Chrome (desktop), unpacked extension.

**Product:** [github.com/x-mesh/notforme](https://github.com/x-mesh/notforme)

**Pricing / access:** Free (MIT); you supply a TypeSafe key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full NotForMe (Chrome extension that folds PR, product-launch and off-topic articles in Korean news lists using Jev) guide](notforme.md) · [Source](https://github.com/x-mesh/notforme)

### OpenSidekick (MIT Chrome side-panel browser agent with optional beta Jev smart checks as a second opinion on risky actions)

`Open source` · `Free source build` · `BYOK`

Open-source Chrome side-panel agent that reads the page and clicks, types, navigates and works across tabs with any model you choose (OpenRouter, OpenAI, Claude, Gemini, Groq, local). Optional beta Smart checks use TypeSafe's Jev for yes/no safety verdicts and are off until you switch them on; Jev is used for those checks only, not as the chat model.

**Jev's role:** Optional Smart checks: typed yes/no safety verdicts before or after agent actions.

**Platform:** Chrome side-panel extension (source build / unpacked)

**Product:** [github.com/esterhuizen/opensidekick](https://github.com/esterhuizen/opensidekick)

**Pricing / access:** Free per the README (MIT, no account or telemetry); provider keys and usage are your own cost. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full OpenSidekick (MIT Chrome side-panel browser agent with optional beta Jev smart checks as a second opinion on risky actions) guide](opensidekick.md) · [Source](https://github.com/esterhuizen/opensidekick)

### Osso

`Open source` · `Free` · `BYOK`

Chrome extension that asks Jev which sentences of a web page are relevant and visibly strikes through the rest.

**Jev's role:** Asks jev-latest whether each sentence, with neighboring context, carries what the reader came for; a local slider controls which sentences are struck through.

**Platform:** Chrome; other Chromium browsers should work according to the author. Available from the Chrome Web Store and as a downloadable prebuilt release.

**Pricing / access:** Free extension, as stated in the [project README](https://github.com/Fars29/osso); requires your own TypeSafe API key, and Jev requests may incur [provider charges](https://typesafe.ai/pricing). Checked 2026-12-30. License: GPL-3.0.

[Full Osso guide](osso.md) · [Source](https://github.com/Fars29/osso)

### OwnYourTimeline (Chrome and Edge extension that filters your X Home feed with a plain-language rule, classified by Jev)

`Open source` · `Free source build`

Manifest V3 extension that filters both X Home tabs with an instruction such as "Nothing political": it holds each timeline response, sends its posts (text, quotes, images) to Jev in one bulk request, and removes posts scoring 0.90 or more before X renders them. It fails open and has an optional Filtered tab.

**Jev's role:** Scores each Home-feed post against your instruction.

**Platform:** Chrome or Edge (load unpacked).

**Product:** [github.com/raghavio/ownyourtimeline](https://github.com/raghavio/ownyourtimeline)

**Pricing / access:** Free source build under MIT; TypeSafe calls are billed to your own key. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full OwnYourTimeline (Chrome and Edge extension that filters your X Home feed with a plain-language rule, classified by Jev) guide](ownyourtimeline.md) · [Source](https://github.com/raghavio/ownyourtimeline)

### PageGrade

`Open source` · `Free source build` · `BYOK`

Grade readable page sections for clarity, writing, and on-page SEO with TypeSafe Jev Score rubrics via the Vercel AI Gateway; inspect an A–E page summary in Chrome's side panel.

**Access:** [build with Bun and load unpacked](https://github.com/kitze/pagegrade#install-locally) (`.output/chrome-mv3`) with a Vercel AI Gateway API key. No app purchase fee; Gateway/Jev usage can incur charges. Source inspected; Chrome install and live grading not tested on the review host.

[Full PageGrade guide](pagegrade.md) · [Source](https://github.com/kitze/pagegrade)

### Peekray (free scam-link checker that asks Jev five questions about links no threat list knows)

`Closed source` · `Free`

A free Chrome extension and website that check where a link really goes before you open it: Peekray unwraps short links and redirects, looks the destination up in OpenPhish, PhishTank and URLhaus, and for links no list knows asks Jev five questions in one call (phishing?, does the link text name a different place?, spammy?, overall Safe/Suspicious/Scam, would reading the page change the answer?). Its own rules sit on top and can only make the verdict more careful. Formerly LinkGuard.

**Jev's role:** Judges links that none of the three public threat lists know: four scores and one choice, which Peekray's rules turn into Safe, Check first, Suspicious or Scam (vendor-documented).

**Platform:** Chrome extension; web checker at peekray.com (works on phones).

**Product:** [peekray.com](https://peekray.com)

**Pricing / access:** Free Chrome extension ([Chrome Web Store](https://chromewebstore.google.com/detail/peekray/bmiolholodlhbdfecjihpkencpccknjp)) and free paste-a-link checker on [peekray.com](https://peekray.com); no account needed. Checked 2026-12-12. Source inspected; live app not run on the review host.

[Full Peekray (free scam-link checker that asks Jev five questions about links no threat list knows) guide](peekray.md) · [Source](https://peekray.com)

### Please.exe

`Open source` · `Free`

Private tone coach for Claude and ChatGPT prompts: a local tone meter with suggested edits, plus an optional, explicitly confirmed TypeSafe Jev second opinion.

**Jev's role:** Optional: after you confirm, Jev gives a second opinion on a draft's tone in a separate extension tab; local rules do the default rating.

**Platform:** Chrome extension (beta release zip) · web playground

**Product:** [hyper186.github.io/please-exe/](https://hyper186.github.io/please-exe/)

**Pricing / access:** Free; local mode needs no key. Jev second opinions use your own TypeSafe key (see docs/JEV-SETUP.md).

**Access:** Source inspected at a pinned commit; not run on the review host.

[Try Please.exe](https://hyper186.github.io/please-exe/) · [Full Please.exe guide](please-exe.md) · [Source](https://github.com/hyper186/please-exe)

### Polymorph

`Open source` · `Free source build` · `BYOK`

Collapse posts that match English rules you wrote; TypeSafe Jev via OpenRouter Decisions is the judge. Matched posts become your images/GIFs or a compact card—Show original restores them.

**Access:** [build with pnpm and load unpacked](https://github.com/moomooskycow/polymorph#load) (`dist/`) with an OpenRouter API key. No app purchase fee; Decisions/Jev usage can incur charges. Not Chrome Web Store listed. Source inspected; Chrome install and live feed judging not tested on the review host.

[Full Polymorph guide](polymorph.md) · [Source](https://github.com/moomooskycow/polymorph)

### Practical Data (Chrome extension that shades comparable table columns, with Jev deciding which columns and which end is better)

`Open source` · `Free`

Chrome extension that colour-shades the comparable columns of HTML tables on any page. A small decision model picks which columns to shade and which end of each is better; code does the parsing, arithmetic and colours. The default Free provider forwards table text through the author's Cloudflare Worker to Jev; you can instead use your own TypeSafe key from the browser, or Cloudflare's Clef. The README reports 284 of 285 labelled columns matched on 26 pages, with labels and thresholds tuned on those pages.

**Jev's role:** Decides which table columns are comparable and which end of each column is better; code shades them.

**Platform:** Desktop Chrome (Chrome Web Store listing and source build).

**Product:** [practicaldata.dev](https://practicaldata.dev)

**Pricing / access:** The extension is MIT and the default Free provider needs no key; it has a per-install daily request limit and the author's server funds the calls, so availability may change. Using your own key bills your TypeSafe account. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Practical Data (Chrome extension that shades comparable table columns, with Jev deciding which columns and which end is better) guide](practical-data.md) · [Source](https://github.com/philrenaud/practical-data)

### Qiaomu Banbot (乔木净评)

`Free` · `Source available` · `BYOK`

Chrome extension preview that uses TypeSafe Jev (or Magpie / OpenRouter / Vercel gateways) to fold suspected AI, low-signal, and promo replies on X, with optional natural-language rules and hot-post probability estimates.

**Jev's role:** Jev scores each reply (and optional hot-post questions) over the System One or Decisions wire format; the extension folds or marks based on thresholds you set.

**Platform:** Chrome / Chromium (preview release; not yet on the Chrome Web Store).

**Product:** [github.com/joeseesun/qiaomu-ban-bot](https://github.com/joeseesun/qiaomu-ban-bot)

**Pricing / access:** Free source / preview build; you supply your own provider key and pay that provider. Source inspected; live app not run on the review host.

[Full Qiaomu Banbot (乔木净评) guide](qiaomu-ban-bot.md) · [Source](https://github.com/joeseesun/qiaomu-ban-bot)

### Quiet X

`Open source` · `Free source build` · `BYOK`

Open-source Chrome extension that silently hides X ads and posts by account country, language or topic; optional language/topic rules are judged by TypeSafe Jev on the rendered post text through a small local proxy that holds your key.

**Access:** build from the [MIT source](https://github.com/arzumanabbasov/quiet-x) or download the v1.2.2 release and load it unpacked. AI filters need your own TypeSafe key in the local proxy (usage billed by TypeSafe). Source inspected; not run on the review host.

[Full Quiet X guide](quiet-x.md) · [Source](https://github.com/arzumanabbasov/quiet-x)

### Raindrop Autosort (Chrome extension that saves the current tab to Raindrop.io and lets Jev pick the collection and tags)

`Open source` · `Free source build` · `BYOK`

Unofficial Manifest V3 extension for Raindrop.io: you list your collections with a short criterion each, and when you save a tab Jev reads the page and picks one collection from that list, plus up to four tags from your tag vocabulary. If Jev is unsure (below 0.7 by default), the bookmark goes to a fallback collection, and the popup lets you change it before saving. Rules can force a collection; a keyboard shortcut and a right-click menu save without the popup. English and Korean docs.

**Jev's role:** Jev picks the Raindrop.io collection and tags for each saved page from your own list and criteria.

**Platform:** Chrome and other Chromium browsers (unpacked Manifest V3 extension)

**Product:** [github.com/x-mesh/raindrop-autosort](https://github.com/x-mesh/raindrop-autosort)

**Pricing / access:** Free source build (MIT); not in the Chrome Web Store. Requires a Raindrop.io account; you pay TypeSafe for your own calls. Checked 2026-11-16. Source inspected; live app not run on the review host.

[Full Raindrop Autosort (Chrome extension that saves the current tab to Raindrop.io and lets Jev pick the collection and tags) guide](raindrop-autosort.md) · [Source](https://github.com/x-mesh/raindrop-autosort)

### Recall (Chrome history search with a local index, browsing stats and optional Jev ranking)

`Open source` · `Free` · `BYOK`

Desktop Chrome extension for finding a page you remember visiting. It builds a local index of your history, shows a browsing overview, and if you opt in with your own TypeSafe key, Jev re-ranks a shortlist of local matches by meaning.

**Jev's role:** Optional re-ranking of a local shortlist of history matches.

**Platform:** Desktop Chrome (unpacked extension).

**Product:** [github.com/ebuojr/recall](https://github.com/ebuojr/recall)

**Pricing / access:** Free download and source (MIT); Jev ranking uses your own TypeSafe key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full Recall (Chrome history search with a local index, browsing stats and optional Jev ranking) guide](recall.md) · [Source](https://github.com/ebuojr/recall)

### Reddit Pain

`Open source` · `Free` · `BYOK`

Chrome extension that labels Reddit posts and comments as you scroll and boxes the ones asking for a product or describing a pain (with intensity 0–3), using TypeSafe Jev with your own key.

**Jev's role:** Jev labels each post/comment that scrolls into view (product request, pain, intensity); the extension draws boxes and caches labels.

**Platform:** Chrome (unpacked extension from release zip)

**Product:** [github.com/Tribespencer/reddit-pain#readme](https://github.com/Tribespencer/reddit-pain#readme)

**Pricing / access:** Free MIT extension; every labelled item is one TypeSafe API call billed to your key. Checked 2026-10-13.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Reddit Pain guide](reddit-pain.md) · [Source](https://github.com/Tribespencer/reddit-pain)

### Regret Check

`Open source` · `Free source build` · `BYOK`

Chrome extension + local FastAPI server that pauses commit-like clicks when TypeSafe Jev (OpenRouter) scores high regret risk.

**Access:** run the [MIT source](https://github.com/danilocecilia/sleep-on-it) server (`uvicorn` :8001) with an OpenRouter key as `TYPESAFE_API_KEY`, then Load unpacked `extension/`. No app purchase fee; provider usage is separate. Keep keys on the server only. Source inspected; Chrome/live scoring not run on the review host.

[Full Regret Check guide](regret-check.md) · [Source](https://github.com/danilocecilia/sleep-on-it)

### Ripple in awesome-llm-apps (Google Docs extension: change one fact and Jev finds the other sentences that now disagree)

`Open source` · `Free source build` · `BYOK`

Chrome or Brave extension plus a small local backend from the awesome-llm-apps collection. Enable it on a Google Doc, change a date, plan or requirement, and about two seconds after you stop typing Jev flags the sentences that conflict with the edit, marked with numbered margin notes. Gemini 3.5 Flash-Lite then drafts a fix for each one (replace, remove, keep or ask for missing information); nothing changes until you click.

**Jev's role:** Finds the sentences that contradict the edited fact; Gemini only drafts the suggested fixes.

**Platform:** Chrome or Brave (load unpacked) with a local Node backend on 127.0.0.1:4212.

**Product:** [github.com/Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

**Pricing / access:** Free Apache-2.0 source build; BYOK TypeSafe and Gemini costs. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Ripple in awesome-llm-apps (Google Docs extension: change one fact and Jev finds the other sentences that now disagree) guide](ripple-docs-consistency.md) · [Source](https://github.com/Shubhamsaboo/awesome-llm-apps)

### ScrollPatrol

`Open source` · `Free source build` · `BYOK`

Chrome extension that mutes feed posts by meaning: TypeSafe Jev scores each post against your mute rules on LinkedIn, Reddit, Hacker News, and selected short-video surfaces.

**Access:** build and [load the MIT source unpacked](https://github.com/ennsharma/scrollpatrol) (`npm run build`, Chromium) with a TypeSafe API key. No app purchase fee; TypeSafe usage can incur charges. Offline vitest 40 passed after build; Chrome install and live calls not run on the review host.

[Full ScrollPatrol guide](scrollpatrol.md) · [Source](https://github.com/ennsharma/scrollpatrol)

### SearchJev

`Open source` · `Free` · `BYOK`

Firefox extension (Japanese UI) that asks Jev six questions about each Google result, then shows 0 to 100 scores and reorders the page to push mass-produced SEO and affiliate articles down and first-hand sources up; one click restores Google's order.

**Jev's role:** Jev answers six typed questions per search result; the extension weights the answers into a score and reorders the page.

**Platform:** Firefox desktop and Android

**Product:** [addons.mozilla.org/ja/firefox/addon/searchjev/](https://addons.mozilla.org/ja/firefox/addon/searchjev/)

**Pricing / access:** Free add-on (MIT); you pay your own TypeSafe usage. Checked 2026-10-18. Source inspected; live app not run on the review host.

[Full SearchJev guide](searchjev.md) · [Source](https://github.com/mita-pixels/searchjev)

### Sift (Chrome extension that reranks Google results with Jev and folds away sales pages and SEO filler)

`Open source` · `Free source build` · `BYOK`

Chrome extension that moves Google results that actually answer your query to the top and folds away sales pages and SEO filler. Each search gets one extra question about whether it is transactional ("buy nike pegasus 41"), so shopping searches keep their sales pages.

**Jev's role:** Per-result relevance and page-type decisions, plus one search-intent question per query.

**Platform:** Chrome; build from source and load unpacked (no store listing verified).

**Product:** [github.com/tylergibbs1/sift](https://github.com/tylergibbs1/sift)

**Pricing / access:** Open source (MIT); free. Jev calls are billed to your own TypeSafe key. Checked 2026-10-28. Source inspected; live app not run on the review host.

[Full Sift (Chrome extension that reranks Google results with Jev and folds away sales pages and SEO filler) guide](sift-google-rerank.md) · [Source](https://github.com/tylergibbs1/sift)

### Signal & Noise

`Source unverified` · `Free source build` · `BYOK`

Chrome extension that hides X timeline posts you don't want: tap noise bubbles (rage bait, crypto shilling, engagement bait, spoilers…) or write your own in plain words, and TypeSafe Jev judges each tweet with one `choice` question (keep vs each mute) before it scrolls into view; hidden posts fold into a bar that says why, and your Good hide / Shouldn't have hidden feedback is kept locally.

**Access:** load the [source](https://github.com/icpmacdo/signal-and-noise) as an unpacked Chrome extension. No fee; requires your own TypeSafe API key (usage billed by TypeSafe) or another configured route. No LICENSE file. Source inspected; extension not run on the review host.

[Full Signal & Noise guide](signal-and-noise.md) · [Source](https://github.com/icpmacdo/signal-and-noise)

### Signal Feed (X and YouTube bait filter with Jev)

`Open source` · `Free source build`

Chromium extension that folds ragebait, empty hype and engagement bait on the X timeline and YouTube before you scroll to them, each with the reason, highlights posts on topics you choose, and shows what the Jev calls cost.

**Jev's role:** Jev answers one yes-or-no question per post (hide under your list?) plus one for highlights, in batches ahead of your scroll.

**Platform:** Chromium browsers, loaded unpacked from source or a release zip; Chrome Web Store listing announced as coming soon.

**Product:** [github.com/harish-anumula/signal-feed](https://github.com/harish-anumula/signal-feed)

**Pricing / access:** Open source (MIT); free to load. Jev usage is billed to your OpenRouter key; the author measured about $0.02 per 1,000 posts on 2026-10-23. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full Signal Feed (X and YouTube bait filter with Jev) guide](signal-feed.md) · [Source](https://github.com/harish-anumula/signal-feed)

### Skipto

`Open source` · `Free source build` · `BYOK`

Chrome extension that answers a question about a YouTube video by asking TypeSafe Jev a Choice over ~30-second transcript windows plus a yes/no “is it covered at all?” check, then highlights the progress bar and jumps to the best moment.

**Access:** load the [MIT source](https://github.com/jinukuntlaakhilakumargoud-web/skipto) as an unpacked extension. No fee; bring your own key (usage billed by the provider). Source inspected; not run on the review host.

[Full Skipto guide](skipto.md) · [Source](https://github.com/jinukuntlaakhilakumargoud-web/skipto)

### Slop Mop

`Open source` · `Free` · `BYOK`

Judge LinkedIn post writing with TypeSafe Jev (11–12 typed questions), then fold or highlight suspected slop with inspectable scores and local overrides. Not an AI detector. Distinct from JevSlop (note/article scoring).

**Access:** free hosted use via [slopmop.lol](https://slopmop.lol) (no signup; daily check limits on the maintainer's server, default 250/install/UTC day) or [self-host the MIT source](https://github.com/tomfrazier/slopmop) with your own TypeSafe/AI Gateway key. Desktop Chromium / LinkedIn only; load unpacked from a local build. No Chrome Web Store listing verified. Source and offline vitest inspected; Chrome install and live LinkedIn/Jev not tested on the review host.

[Full Slop Mop guide](slop-mop.md) · [Source](https://github.com/tomfrazier/slopmop)

### SlopFilter (Chrome extension that folds or hides AI-generated slop on X, judged by Jev and local rules)

`Open source` · `Free source build` · `BYOK`

Chrome extension for X: local rules scan each post, then Jev answers three questions (is it AI slop, what kind, does it show a human touch) and posts above your threshold are folded to one line or hidden. A floating counter shows how many were caught, you can pick lenient, balanced or strict, and marking a false positive restores the post and stops filtering that author. Without a key it runs on local rules only. Interface in Chinese.

**Jev's role:** Judges each X post for AI slop so the extension can fold or hide it.

**Platform:** Desktop Chrome; load unpacked from the cloned repo (no Chrome Web Store listing verified).

**Product:** [github.com/HerrysYu/SlopFilter](https://github.com/HerrysYu/SlopFilter)

**Pricing / access:** Free source build; bring your own TypeSafe key (optional). Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full SlopFilter (Chrome extension that folds or hides AI-generated slop on X, judged by Jev and local rules) guide](slopfilter.md) · [Source](https://github.com/HerrysYu/SlopFilter)

### SlopGuard by stevyhacker (Chrome extension that folds AI-bot replies on X, with Jev among benchmarked decision-model presets)

`Open source` · `Free source build` · `BYOK`

Chrome extension that reads the replies under an X post, asks a decision model two yes/no questions per reply (written by an AI reply bot? assistant tone?) and folds the ones scoring at least 90% into a one-line bar, with per-account trust and a 14-day verdict cache. Jev 1.14 via OpenRouter is one of the presets; the default is Perplexity Decider, chosen from the author's benchmark.

**Jev's role:** Optional preset: Jev scores whether each reply is AI-bot slop; the default judge is Perplexity Decider.

**Platform:** Desktop Chrome (load unpacked); no Chrome Web Store listing verified

**Product:** [github.com/stevyhacker/SlopGuard](https://github.com/stevyhacker/SlopGuard)

**Pricing / access:** Free source build; OpenRouter usage on your key (the default preset uses a free tier with paid fallback). Checked 2026-11-13. Source inspected; live app not run on the review host.

[Full SlopGuard by stevyhacker (Chrome extension that folds AI-bot replies on X, with Jev among benchmarked decision-model presets) guide](slopguard-stevyhacker.md) · [Source](https://github.com/stevyhacker/SlopGuard)

### Smart Dark (adaptive dark mode with optional Jev screenshot checks)

`Open source` · `Free source build`

Chrome extension that darkens websites by using a site's own dark theme when it has one and otherwise rewriting its colours while keeping layout, hover states and brand colours; optional Jev screenshot checks decide whether a page should stay dark or return to its original look.

**Jev's role:** Optional: Jev looks at a screenshot of the darkened page and decides whether to keep the dark theme or restore the original.

**Platform:** Chrome desktop, loaded unpacked from a release zip or source build; not on the Chrome Web Store.

**Product:** [github.com/ThrownLemon/smart-dark](https://github.com/ThrownLemon/smart-dark)

**Pricing / access:** Open source (MIT); free to load from a release or source. Jev checks use your own TypeSafe key and are capped at 30 image checks per UTC day. Checked 2026-10-23. Source inspected; live app not run on the review host.

[Full Smart Dark (adaptive dark mode with optional Jev screenshot checks) guide](smart-dark.md) · [Source](https://github.com/ThrownLemon/smart-dark)

### Smart Find

`Open source` · `Free source build` · `BYOK`

Chrome extension that works like Ctrl+F for questions: ask a page a question and TypeSafe Jev scores page passages so the answers are highlighted.

**Jev's role:** Jev scores each passage (with its section heading) against your question, 8 passages per request; code highlights matches and marks the scrollbar.

**Platform:** Chrome (load unpacked)

**Product:** [github.com/eduardoalba00/smart-find#readme](https://github.com/eduardoalba00/smart-find#readme)

**Pricing / access:** Free MIT extension; each search is billed to your TypeSafe key (upstream reports US$0.0005–0.007).

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Smart Find guide](smart-find.md) · [Source](https://github.com/eduardoalba00/smart-find)

### Smart Paste

`Open source` · `Free source build` · `BYOK`

Paste a block of text into supported web form fields with undo. Jev chooses relevant passages, selects value boundaries, and verifies the proposed matches; JavaScript copies exact source text and checks that the page retains it.

**Access:** load the [MIT source as an unpacked Chrome extension](https://github.com/nomanjack/smart-paste#install), add a TypeSafe key, and enable matching. No app purchase is required for this source distribution; each paste can make up to three potentially billable provider requests. The extension is experimental, sends pasted text and limited form context to TypeSafe, and can replace the focused field. Source and mocked tests were checked; Chrome installation and live matching were not tested.

[Full Smart Paste guide](smart-paste.md) · [Source](https://github.com/nomanjack/smart-paste)

### Sponsor Skip

`Source unverified` · `Pricing unverified` · `BYOK`

Find sponsor reads on YouTube using Jev judgments over transcript lines or live speech text, then inspect or skip them.

**Access:** [load the Chrome extension from source](https://github.com/trungdq88/youtube-sponsor-detection#chrome-extension) with a TypeSafe key; audio modes also need Deepgram. Auto-skip defaults on. Provider fees apply; no license or app pricing terms were found. Source inspected only; live playback and accuracy untested.

[Full Sponsor Skip guide](sponsor-skip.md) · [Source](https://github.com/trungdq88/youtube-sponsor-detection)

### Tab Bouncer

`Open source` · `Free source build` · `BYOK`

Rate open tabs for a task you type with TypeSafe Jev, then close the ones that do not belong. Distinct from Jev for Chrome (computer-use driver): bulk triage with keep noul + kind choice per tab, batches of up to 120.

**Access:** [load the MIT source as an unpacked Chromium extension](https://github.com/MANISH007700/tab-bouncer#install) and paste a TypeSafe key in options. No app purchase fee; inference usage can incur charges. Offline `node --test`: 7 passed; Chrome install and live TypeSafe calls not tested on the review host.

[Full Tab Bouncer guide](tab-bouncer.md) · [Source](https://github.com/MANISH007700/tab-bouncer)

### Tab Land

`Open source` · `Free source build` · `BYOK`

Chrome extension that finds any tab fast, groups tabs by the job you are doing, and closes stale ones; with a Jev key, Jev double-checks each group, removes tabs that do not fit, and names groups.

**Jev's role:** Optional judge that asks typed questions like whether tabs serve one goal and what kind of work a tab is.

**Platform:** Chrome (load unpacked from source; no Chrome Web Store listing verified).

**Product:** [github.com/robin-anil/tab-land](https://github.com/robin-anil/tab-land)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Tab Land guide](tab-land.md) · [Source](https://github.com/robin-anil/tab-land)

### Tabfold (Chrome extension that groups and folds crowded tabs, with Jev classifying tabs when you add a key)

`Source available` · `Free source build` · `BYOK`

Manifest V3 Chrome extension that proposes tab groups, lets you review them, then applies and collapses them without merging windows. It works without AI using local title similarity; with an OpenRouter or TypeSafe key, Jev (1.13) classifies tabs into your categories and can suggest new ones. Pinned, audible, incognito and internal tabs are protected, and the last grouping can be undone.

**Jev's role:** Optionally classifies open tabs into your categories and suggests new groups; local similarity is the default.

**Platform:** Desktop Chrome; load unpacked from the cloned repo (no Chrome Web Store listing verified).

**Product:** [github.com/JayYun98/tabfold](https://github.com/JayYun98/tabfold)

**Pricing / access:** Free to load from source; no account or paid plan was found. The AI preview needs your own TypeSafe or OpenRouter key and incurs provider charges. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Tabfold (Chrome extension that groups and folds crowded tabs, with Jev classifying tabs when you add a key) guide](tabfold.md) · [Source](https://github.com/JayYun98/tabfold)

### TabTidy

`Open source` · `Free source build` · `BYOK`

Chrome MV3 extension that filters tabs locally (active, pinned, audible, downloading stay), then sends one Jev request with a KEEP / CLOSE / UNCERTAIN choice question per remaining tab; it closes only what you confirm (one-click undo through Chrome sessions) and turns your corrections into domain rules that override Jev next time.

**Access:** load the [MIT source](https://github.com/123456342g-lang/tabtidy) as an unpacked Chrome extension. No fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; extension not run on the review host.

[Full TabTidy guide](tabtidy.md) · [Source](https://github.com/123456342g-lang/tabtidy)

### Tabwerk

`Open source` · `Free`

German-language Chrome extension for people with many tabs: quick search, groups, sorting, duplicates, page watchers and full history, where exact work is done in code and optional Jev calls answer the semantic questions (find a tab by description, suggest groups, rank priority, judge watcher conditions).

**Jev's role:** Optional: Jev handles the semantic features (find, group, prioritise, duplicate content, watchers); everything else works without it.

**Platform:** Chrome Web Store; interface in German.

**Product:** [chromewebstore.google.com/detail/tabwerk/jimalfhplojokembebogjlplobgoobdg](https://chromewebstore.google.com/detail/tabwerk/jimalfhplojokembebogjlplobgoobdg)

**Pricing / access:** Free MIT extension; Jev calls are billed to your own OpenRouter or TypeSafe key. Checked 2026-10-21. Source inspected; live app not run on the review host.

[Full Tabwerk guide](tabwerk.md) · [Source](https://github.com/DigitalIQ/tabwerk)

### tailor by rawsab (Chrome extension where Jev picks which resume version to send for a job posting)

`Open source` · `Free source build` · `BYOK`

Right-click a job posting and choose Pick resume: tailor finds the job description (LinkedIn, Glassdoor, JobPosting data, or highlighted text), asks Jev which of your resume versions fits best, flags eligibility blockers and missing skills, and keeps a history of what you sent. It only names the file; it never stores or uploads resumes.

**Jev's role:** Matcher: Jev compares the posting with your resume-version descriptions and check questions and picks the version to send; the extension does nothing without a Jev key.

**Platform:** Chrome (load unpacked from source).

**Product:** [github.com/rawsab/tailor](https://github.com/rawsab/tailor)

**Pricing / access:** Free MIT source build; Jev calls are billed to your own TypeSafe key. Checked 2026-12-16. Source inspected; live app not run on the review host.

[Full tailor by rawsab (Chrome extension where Jev picks which resume version to send for a job posting) guide](tailor.md) · [Source](https://github.com/rawsab/tailor)

### Text-Only YouTube (userscript with Jev genre tags)

`Open source` · `Free`

Violentmonkey userscript that turns YouTube into a plain list of titles without thumbnails, avatars or Shorts; one click sends the visible titles to Jev to tag each video with a genre icon you can filter by.

**Jev's role:** Optional: one choice question per video assigns a genre from the list in `GENRES`; a ring marks low-confidence answers.

**Platform:** Desktop browsers with Violentmonkey.

**Product:** [github.com/JohnVonDrashek/youtube-text-only](https://github.com/JohnVonDrashek/youtube-text-only)

**Pricing / access:** Open source (MIT); free userscript. Genre tagging uses your own TypeSafe key (the README estimates about a twentieth of a cent per 30 videos). Checked 2026-10-24. Source inspected; live app not run on the review host.

[Full Text-Only YouTube (userscript with Jev genre tags) guide](text-only-youtube.md) · [Source](https://github.com/JohnVonDrashek/youtube-text-only)

### Tolerable X Feed by Nikko Gonzales (userscript that folds away engagement bait, promos, politics and showbiz on X, judged by Jev)

`Open source` · `Free source build` · `BYOK`

Tampermonkey or Violentmonkey userscript that reads your X timeline and collapses posts that exist only to farm replies or sell something. Jev scores every post from 0 to 1 for four filters (bait, promo, politics, showbiz), each with its own threshold; posts X labels as ads are caught from the page without any AI call. Collapsed posts show the author and can be opened with one click, your own posts are never classified, and scores are cached by post ID so nothing is paid for twice.

**Jev's role:** Classifies each timeline post against the bait, promo, politics and showbiz filters.

**Platform:** Browser userscript (Tampermonkey or Violentmonkey) on x.com.

**Product:** [github.com/nikkoxgonzales/tolerable-x-feed](https://github.com/nikkoxgonzales/tolerable-x-feed)

**Pricing / access:** Free source build (MIT); BYOK provider costs, about half a cent per 1,000 posts on hosted Jev per the README. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full Tolerable X Feed by Nikko Gonzales (userscript that folds away engagement bait, promos, politics and showbiz on X, judged by Jev) guide](tolerable-x-feed.md) · [Source](https://github.com/nikkoxgonzales/tolerable-x-feed)

### ToS Decipher (terms-of-service and privacy-policy reviewer whose claims are checked by Jev)

`Open source` · `Free source build` · `BYOK`

English and Spanish web app, Chrome/Edge MV3 extension and Python API that summarise terms of service and privacy policies, highlight important clauses next to their source text and find policy links on a page; Jev classifies links and verifies each finding against the source passages.

**Jev's role:** Core: with `TYPESAFE_API_KEY` set, Jev classifies policy links and verifies the generated claims in one bundled request; policy analysis itself uses an OpenRouter model.

**Platform:** Chrome/Edge extension loaded unpacked, talking to a local API at `localhost:8000`; not packaged for general distribution.

**Product:** [github.com/javierBrenesAI/ToS-Defender](https://github.com/javierBrenesAI/ToS-Defender)

**Pricing / access:** Open source (MIT); free source build. You supply OpenRouter and TypeSafe keys. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full ToS Decipher (terms-of-service and privacy-policy reviewer whose claims are checked by Jev) guide](tos-decipher.md) · [Source](https://github.com/javierBrenesAI/ToS-Defender)

### Tube Focus Mode

`Open source` · `Free source build` · `BYOK`

Chrome extension that filters YouTube down to your channels, playlists and chosen topics: Jev scores each other video against your focus topics, and off-topic videos are blurred or blocked.

**Jev's role:** Jev decides whether each non-allowlisted video matches your focus topics.

**Platform:** Chrome and Chromium browsers (unpacked source build)

**Product:** [github.com/OriolSegarra/tube-focus-mode](https://github.com/OriolSegarra/tube-focus-mode)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Tube Focus Mode guide](tube-focus-mode.md) · [Source](https://github.com/OriolSegarra/tube-focus-mode)

### TypeSafe Fun AdBlocker

`Open source` · `Free source build` · `BYOK`

Ask Jev whether heuristically selected DOM elements are ads, then remove or highlight matches in an experimental Chrome extension.

**Access:** [load the MIT source as an unpacked Chrome extension](https://github.com/realZachi/typesafe-adblock#install) and paste a TypeSafe key. No app purchase fee; each batch can incur provider charges. Explicit fun demo, not a production ad blocker. Source inspected; Chrome installation and live browsing were not tested.

[Full TypeSafe Fun AdBlocker guide](typesafe-adblock.md) · [Source](https://github.com/realZachi/typesafe-adblock)

### Unclutter

`Open source` · `Free source build` · `BYOK`

Hide page clutter with Jev classifications and reusable local rules, with pause and per-element controls.

**Access:** build the [MIT source](https://github.com/kitze/unclutter#install-from-source) using Bun and Node.js 22.12+ for Chromium or Firefox 140+. Supply a TypeSafe or Vercel AI Gateway key; inference charges apply. Manual analysis is the default; optional automatic analysis sends snippets on page visits. Source was inspected; installation and live browsing were not tested.

[Full Unclutter guide](unclutter.md) · [Source](https://github.com/kitze/unclutter)

### Vertika Command

`Closed source` · `Free` · `BYOK`

Chrome extension that runs your browser from spoken or typed English commands, with free in-browser Laya or TypeSafe Jev online with your own key.

**Jev's role:** Optional fast cloud model that turns a command plus page context into the browser action to run.

**Platform:** Chrome extension (Chrome Web Store 0.7.0) · English only

**Product:** [command.vertika.io](https://command.vertika.io/)

**Pricing / access:** Free; Jev option needs your own TypeSafe or OpenRouter key (about $0.0002 per command per the site). Closed source. Checked 2026-10-19.

**Access:** No public source; product site and Chrome Web Store listing reviewed; not run on the review host.

[Try Vertika Command](https://chromewebstore.google.com/detail/vertika-command-run-your/lhjeopjappljkcdgjhiafhobjafmmhmh) · [Full Vertika Command guide](vertika-command.md) · [Product site](https://command.vertika.io/)

### Vibe Check for X

`Source unverified` · `Pricing unverified` · `BYOK`

Review draft X posts, replies, and quote posts with a scorecard inside the composer. Jev judges qualities such as clarity, humor, and regret risk; JavaScript combines the judgments into a verdict. Optional OpenAI vision calls describe media for Jev.

**Access:** load the source folder as an unpacked Chrome extension and supply a TypeSafe key; media descriptions need an OpenAI key. No license file or explicit app pricing terms were found. Provider calls can incur charges, auto-analysis is enabled by default, and keys use Chrome sync storage. Source and syntax were checked; Chrome installation and live scoring were not tested.

[Full Vibe Check guide](vibecheck.md) · [Source](https://github.com/RafalWilinski/vibecheck)

### VocabBoost by Ömer Faruk Kavlak (Chrome extension that explains a subtitle word in its line without leaving the video; Jev picks the sense)

`Open source` · `Free source build` · `BYOK`

Chrome extension for learning words from films and videos: press a shortcut, the video pauses, the subtitle words become clickable, and clicking one shows the meaning it has in that line with an example. A small built-in model picks the WordNet sense offline; with your own key, Jev picks the sense instead (82.4% on the author's 51 held-out lines, versus 64.7% offline), or Claude or OpenAI write an explanation and translation. Looked-up words go into a local, searchable log linked back to the moment in the video.

**Jev's role:** Jev picks the WordNet sense a word has in its subtitle line; it writes no explanation.

**Platform:** Chrome extension (load unpacked from source).

**Product:** [github.com/farukkavlak/vocabboost](https://github.com/farukkavlak/vocabboost)

**Pricing / access:** Free MIT source build (load unpacked in Chrome); the built-in model is offline and free, the Jev, Claude and OpenAI modes need your own key. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full VocabBoost by Ömer Faruk Kavlak (Chrome extension that explains a subtitle word in its line without leaving the video; Jev picks the sense) guide](vocabboost.md) · [Source](https://github.com/farukkavlak/vocabboost)

### X Semantic Filter (Chrome extension that folds low-value X posts by your plain-language rules, with Jev)

`Open source` · `Free source build` · `BYOK`

Chrome extension that folds posts on X in real time: describe what you don't want in plain language, every post gets a probability per rule, and anything above your threshold collapses into a one-line bar you can expand. Backends are Jev, Cloudflare's Clef-omni (which also reads images) or an OpenAI-compatible model; bilingual Chinese and English UI, no backend of its own.

**Jev's role:** Per-post decision: the probability that a post matches each of your rules.

**Platform:** Chrome or Chromium; load unpacked from source (no store listing verified).

**Product:** [github.com/Nixz0824/x-semantic-filter](https://github.com/Nixz0824/x-semantic-filter)

**Pricing / access:** Open source (MIT); free. Model calls are billed to your own key. Checked 2026-10-28. Source inspected; live app not run on the review host.

[Full X Semantic Filter (Chrome extension that folds low-value X posts by your plain-language rules, with Jev) guide](x-semantic-filter.md) · [Source](https://github.com/Nixz0824/x-semantic-filter)

### X Vagueness Signal

`Source unverified` · `Free source build` · `BYOK`

Firefox extension that classifies loaded posts and comments on x.com and twitter.com as vague or not vague with TypeSafe Jev (typesafe/jev-1.16) through OpenRouter, and shows the signal at the start of each post.

**Jev's role:** background.js sends each post's text to the OpenRouter Decisions endpoint with model typesafe/jev-1.16 and a typed noul question; the content script shows a question mark for vague, a check mark for not vague, and status icons while pending or failed.

**Platform:** Firefox; loaded temporarily from about:debugging or installed as described in the README.

**Pricing / access:** Free to build from source. No LICENSE file at the reviewed commit, so reuse terms are unverified. Needs your own OpenRouter API key. Checked 2026-12-28. License: No license file.

[Full X Vagueness Signal guide](x-vagueness-signal.md) · [Source](https://github.com/AlJ95/x-vagueness-signal)

### XClean by YSoung99 (Chrome extension that hides ad, affiliate-spam and promo-account posts on X, with Jev judging what local filters miss)

`Open source` · `Free source build` · `BYOK`

Korean-language Manifest V3 Chrome extension for the main feed on x.com: an instant local keyword and account filter runs first, then Jev judges the remaining nearby posts in batches of 30 and hides likely ads with a one-line summary bar, thumbnail and text preview. Uncertain posts get a one-click feedback bar. Includes allow and block lists, custom keywords, JSON backup and gateway presets (LLM Gateway, Vercel AI Gateway, Pydantic AI Gateway or TypeSafe direct). A fork of the listed TypeSafe Adblock, redesigned for X.

**Jev's role:** Gives each remaining feed post a probability that it is an ad or promotion; posts over your threshold are hidden.

**Platform:** Chrome (load unpacked); x.com and twitter.com main feed.

**Product:** [github.com/YSoung99/xclean](https://github.com/YSoung99/xclean)

**Pricing / access:** Free MIT source build; BYOK Jev or gateway costs. Not on the Chrome Web Store. Checked 2026-12-03. Source inspected; live app not run on the review host.

[Full XClean by YSoung99 (Chrome extension that hides ad, affiliate-spam and promo-account posts on X, with Jev judging what local filters miss) guide](xclean.md) · [Source](https://github.com/YSoung99/xclean)

### Xift

`Open source` · `Free source build` · `BYOK`

Firefox add-on that collapses noise on your X timeline: TypeSafe Jev (via OpenRouter) scores each post for engagement bait, rage bait, low substance, and self-promotion, and posts over your thresholds fold to a one-line reason.

**Jev's role:** Jev answers four probability questions per post (text plus first photo); your thresholds, adjusted by Keep and Hide feedback, decide what collapses.

**Platform:** Firefox 140+ (run with web-ext or self-sign; no addons.mozilla.org listing verified).

**Product:** [github.com/asaidaoui-netria/xift](https://github.com/asaidaoui-netria/xift)

**Pricing / access:** Free source build; you pay OpenRouter per post judged (README estimates about 3 cents per 1,000 posts) with a default $1/month spending limit. Source inspected; live app not run on the review host.

[Full Xift guide](xift.md) · [Source](https://github.com/asaidaoui-netria/xift)

### XPostFilterPlus (Chrome extension that hides X posts by keyword or by Jev classification)

`Open source` · `Free source build`

Unofficial Chrome extension that hides X posts using keyword rules with case, accent and symbol normalisation, plus optional semantic exclusion conditions judged by Jev, OpenAI Decisions or Cloudflare Clef with your own key; settings open over the X page and a chip counts hidden posts; Japanese and English documentation.

**Jev's role:** Optional semantic filter: each post is checked against your exclusion conditions, one of three selectable providers.

**Platform:** Chrome (load unpacked from the dist folder); not in the Chrome Web Store at review time.

**Product:** [github.com/doraTeX/XPostFilterPlus](https://github.com/doraTeX/XPostFilterPlus)

**Pricing / access:** Open source (MIT); free source build. AI classification is billed by the provider you choose. Checked 2026-10-27. Source inspected; live app not run on the review host.

[Full XPostFilterPlus (Chrome extension that hides X posts by keyword or by Jev classification) guide](xpostfilterplus.md) · [Source](https://github.com/doraTeX/XPostFilterPlus)

### Xtags

`Open source` · `Free source build` · `BYOK`

Label each X timeline post with intent and thresholded risk signals. Jev answers four typed questions per post; the extension renders tags in the timeline.

**Access:** load the [MIT `extension/` folder unpacked](https://github.com/manifoldor/xtags#安装) (or the Tampermonkey userscript) and paste a TypeSafe key. No app purchase fee; provider usage can incur charges. Independent of X Corp. Source inspected; Chrome install and live labeling not tested.

[Full Xtags guide](xtags.md) · [Source](https://github.com/manifoldor/xtags)

### YouTube AI Video Filter by Hoàng Thành Tiến (Chrome and Edge extension that blurs YouTube videos whose titles Jev says match your blocking prompt)

`Source available` · `Free source build` · `BYOK`

Write a natural-language rule such as "block AI slop, brain rot and bad stock market news" and the extension checks YouTube titles against it. Matching videos are blurred, title and thumbnail, rather than removed, with a badge showing Jev's probability and a click-to-peek toggle; results are cached per rule and title.

**Jev's role:** Jev answers one Noul question per video title in a batch ("should this video be blocked based strictly on the rule?"); the extension blurs titles above its threshold.

**Platform:** Chrome and Edge (Manifest V3), loaded unpacked; not on a store.

**Product:** [github.com/tim-polodev/yt-ai-filter](https://github.com/tim-polodev/yt-ai-filter)

**Pricing / access:** Free source build, loaded unpacked; you supply a Command Code API key, and Jev calls are billed to that account. No license file, so reuse terms are not granted. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full YouTube AI Video Filter by Hoàng Thành Tiến (Chrome and Edge extension that blurs YouTube videos whose titles Jev says match your blocking prompt) guide](yt-ai-filter.md) · [Source](https://github.com/tim-polodev/yt-ai-filter)

### YouTube Jev Filter (Chrome extension that hides clickbait, hype and Shorts on YouTube using Jev)

`Open source` · `Free source build` · `BYOK`

Manifest V3 Chrome extension: for each video card it sends the title, channel, length and description to Jev with three questions (clickbait yes/no, hype yes/no, substance score 0-3) and hides or dims the video when a threshold is crossed, with soft, normal and strict modes. Shorts are removed. Answers are cached per video ID; the README estimates about 3 cents per 1,000 videos. README in Russian.

**Jev's role:** Scores each video card for clickbait, hype and substance so the extension can hide or dim it.

**Platform:** Desktop Chrome; load unpacked from the cloned repo (no Chrome Web Store listing verified).

**Product:** [github.com/Vlad0n1m/youtube-jev-filter](https://github.com/Vlad0n1m/youtube-jev-filter)

**Pricing / access:** Free source build; bring your own TypeSafe key (README estimates about 3 cents per 1,000 videos). Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full YouTube Jev Filter (Chrome extension that hides clickbait, hype and Shorts on YouTube using Jev) guide](youtube-jev-filter.md) · [Source](https://github.com/Vlad0n1m/youtube-jev-filter)

### YouTube Sponsor Skip (Jev)

`Open source` · `Free` · `BYOK`

Chrome and Safari extension that detects in-video spoken sponsorships on Russian-language YouTube using TypeSafe Jev over subtitles and auto-skips them (pause, timecodes, daily spend cap).

**Jev's role:** Classifies subtitle windows as sponsor vs content (via OpenRouter `typesafe/jev-1.13`).

**Platform:** Chrome, Safari (macOS) · Manifest V3

**Product:** [GitHub README](https://github.com/AnatoliyLikarchuk/youtube-sponsor-skip#readme)

**Pricing / access:** Free MIT source build; needs your OpenRouter/TypeSafe-compatible key (usage billed by provider). Checked 2026-10-12.

**Access:** Load unpacked from source per README. Source inspected; extension not run on the review host.

[Full YouTube Sponsor Skip (Jev) guide](youtube-sponsor-skip.md) · [Source](https://github.com/AnatoliyLikarchuk/youtube-sponsor-skip)

## Command-line apps

### actual-jev by Alessandro Cifani (CLI that categorises uncategorised Actual Budget transactions with Jev)

`Open source` · `Free source build` · `BYOK`

Command-line tool for Actual Budget users: it finds uncategorised transactions and split items, asks Jev to pick a category from your own category list (using a few already-categorised examples per category), and lets you review each suggestion, preview with `--dry-run`, or apply only suggestions at or above a confidence threshold with `--auto`. Transfers are skipped and conflicting payee history is left for manual review.

**Jev's role:** Jev picks a category from your list with a confidence; you or the threshold decide what is applied.

**Platform:** Node.js 24 CLI (npm `actual-jev`).

**Product:** [github.com/acifani/actual-jev](https://github.com/acifani/actual-jev)

**Pricing / access:** Free MIT CLI on npm; you supply an Actual Budget server and a TypeSafe API key. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full actual-jev by Alessandro Cifani (CLI that categorises uncategorised Actual Budget transactions with Jev) guide](actual-jev.md) · [Source](https://github.com/acifani/actual-jev)

### Agent AFK (local coding agent you can walk away from, with optional Jev as the what-if verification judge)

`Open source` · `Free source build` · `BYOK`

Local coding-agent harness (`afk`) that builds a feature, verifies its own work and texts you when done. Optional Jev integration: configure Jev as an MCP judge so `afk whatif --judge auto` grades verification episodes with calibrated probabilities instead of the same-family model.

**Jev's role:** Optional external judge for what-if verification episodes (`--judge auto` prefers Jev when configured; falls back to Claude).

**Platform:** CLI on macOS/Linux/Windows (Node). Product site agentafk.com.

**Product:** [agentafk.com](https://agentafk.com)

**Pricing / access:** Free source build / npm package; bring your own model and optional TypeSafe keys. Checked 2026-11-06. Source inspected; live app not run on the review host.

[Full Agent AFK (local coding agent you can walk away from, with optional Jev as the what-if verification judge) guide](agent-afk.md) · [Source](https://github.com/griffinwork40/agent-afk)

### Albatross

`Open source` · `Free source build` · `BYOK`

Terminal-first coding harness (bring your own model, key or MCP server) with an experimental Jev Mode that puts TypeSafe's decision model before the main LLM.

**Jev's role:** Optional pre-LLM decision layer for supported questions.

**Platform:** macOS / Linux terminal (Homebrew or source)

**Product:** [github.com/morganlinton/Albatross](https://github.com/morganlinton/Albatross)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Albatross guide](albatross.md) · [Source](https://github.com/morganlinton/Albatross)

### Anki Review-Finder

`Open source` · `Free source build` · `BYOK`

Alpha CLI that audits Anki flashcards through AnkiConnect with TypeSafe Jev, flagging structural defects such as answer leaks, missing context, scope problems and binary questions, then writes priority and defect tags back to Anki (never card text) and produces an HTML report.

**Access:** clone the [MIT source](https://github.com/elias170105/anki-review-finder) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full Anki Review-Finder guide](anki-review-finder.md) · [Source](https://github.com/elias170105/anki-review-finder)

### arJev

`Open source` · `Free source build` · `BYOK`

Daily arXiv digest engine: lexical front-line plus TypeSafe Jev confidence-gated rerank against an Obsidian vault.

**Access:** Clone the [Apache-2.0 source](https://github.com/harmoniqs/arjev) and follow upstream setup with a TypeSafe/provider key when live. No app purchase fee for the source build; provider usage is separate. Source inspected; live install/inference not tested on the review host.

[Full arJev guide](arjev.md) · [Source](https://github.com/harmoniqs/arjev)

### Better Email Filter (local Gmail triage with Jev that learns from your corrections)

`Source available` · `Free source build` · `BYOK`

Local command-line Gmail triage: Jev sorts messages into Spam, Ignore or Important, sends uncertain ones to Review, and the labels you correct in Gmail become examples for future classifications.

**Jev's role:** Core: Jev classifies each message and its confidence decides whether a label or Review is used.

**Platform:** macOS and Linux command line, run from source; Windows not supported.

**Product:** [github.com/miguelgarcia/better-email-filter](https://github.com/miguelgarcia/better-email-filter)

**Pricing / access:** Free source build; public source with no license file (no open-source license granted). Jev calls use your own TypeSafe key and are billed by TypeSafe. Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full Better Email Filter (local Gmail triage with Jev that learns from your corrections) guide](better-email-filter.md) · [Source](https://github.com/miguelgarcia/better-email-filter)

### buildornot (BUILD, MAYBE or DON'T BUILD verdicts on side-project ideas, judged by Jev)

`Open source` · `Free source build` · `BYOK`

Command-line tool that judges a side-project idea: it searches GitHub and Hacker News for prior art, has Jev rate pain, reach, feasibility and deal-breakers and how likely each match does the same job, and prints BUILD, MAYBE or DON'T BUILD with the reasons.

**Jev's role:** Core: Jev answers every judgment (levels out of five, deal-breakers, prior-art matches) and code turns them into a score and verdict.

**Platform:** Any OS with Python 3.10+; install with uvx or pipx from GitHub.

**Product:** [github.com/blakestone-x/buildornot](https://github.com/blakestone-x/buildornot)

**Pricing / access:** Open source (MIT); free. Jev calls use your own TypeSafe key (the README says a run is well under a cent). Checked 2026-10-25. Source inspected; live app not run on the review host.

[Full buildornot (BUILD, MAYBE or DON'T BUILD verdicts on side-project ideas, judged by Jev) guide](buildornot.md) · [Source](https://github.com/blakestone-x/buildornot)

### Buzzard (AUR helper that reviews every package with rules, Jev and a sandbox before install)

`Open source` · `Free source build` · `BYOK`

Arch Linux AUR helper written in Rust that reads each PKGBUILD, runs local rules, asks Jev about credential exfiltration and download-and-run risks, optionally asks a local LLM for an advisory review, and only then builds in a sandbox after you confirm.

**Jev's role:** Optional but primary risk scorer: Jev estimates maliciousness and specific risk flags on each PKGBUILD before install.

**Platform:** Arch Linux CLI; install from source or releases.

**Product:** [github.com/kanyefue/buzzard](https://github.com/kanyefue/buzzard)

**Pricing / access:** Free source build; you supply TypeSafe (and optional local LLM) keys. Checked 2026-11-06. Source inspected; live app not run on the review host.

[Full Buzzard (AUR helper that reviews every package with rules, Jev and a sandbox before install) guide](buzzard.md) · [Source](https://github.com/kanyefue/buzzard)

### Clasificador de noticias regionales con Jev

`Open source` · `Free source build` · `BYOK`

Spanish-language Windows workflow that turns a monthly multi-portal news Excel into a reviewed list of Arequipa economic news, using Jev to classify headlines before scraping.

**Jev's role:** Jev classifies each Arequipa headline/summary as economic news before scraping.

**Platform:** Windows (Python source build)

**Product:** [github.com/EdgarTapara/clasificador-noticias-jev](https://github.com/EdgarTapara/clasificador-noticias-jev)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Clasificador de noticias regionales con Jev guide](clasificador-noticias-jev.md) · [Source](https://github.com/EdgarTapara/clasificador-noticias-jev)

### Círculo by cmatosengenharia (a self-evolving "Jev First" agent loop in Portuguese that turns requests into missions, with Jev deciding every step before an LLM runs)

`Source available` · `Free source build` · `BYOK`

A Portuguese-language, always-on local system that takes any request (its first domain is family finance tracking), turns it into a mission, researches, builds, measures and keeps improving it and itself. Every decision goes through a cost cascade, rule or cache, then Jev, then a small LLM, then a large one: Jev picks the step and model, decides whether spending is worth it and checks LLM output for format, injection, personal data and fit before it moves on. Missions have hidden acceptance criteria, a ratchet that discards worse versions, and lessons held in quarantine; a local panel runs at 127.0.0.1:8765. With GitHub and Claude Code configured, a Developer agent opens PRs against the loop's own code and a merge gate can merge them automatically.

**Jev's role:** First rung of every decision: chooses the cascade step, model and budget use, and checks LLM outputs before they are accepted.

**Platform:** macOS or Linux daemon (launchd or systemd) with a local web panel.

**Product:** [github.com/cmatosengenharia/circulo](https://github.com/cmatosengenharia/circulo)

**Pricing / access:** Free source build. You supply your own TypeSafe key (and optionally Anthropic, GitHub and Claude Code); usage is billed to your accounts. Without a TypeSafe key a local decider with the same contract stands in. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full Círculo by cmatosengenharia (a self-evolving "Jev First" agent loop in Portuguese that turns requests into missions, with Jev deciding every step before an LLM runs) guide](circulo-jev-first.md) · [Source](https://github.com/cmatosengenharia/circulo)

### Gavel (jif)

`Open source` · `Free source build` · `BYOK`

Unix pipe filter (`jif`, judge-if) in Rust that works like `grep` by asking Jev a typed yes/no, choice, or score question per record.

**Jev's role:** Evaluates one typed `noul`, `choice`, or `score` question per input record via Jev; Rust code handles framing, byte/record caps, fail-closed gating, receipts, and offline replay.

**Platform:** Cross-platform CLI built with Cargo (Rust)

**Product:** [copyleftdev.github.io/gavel/](https://copyleftdev.github.io/gavel/)

**Pricing / access:** Free source build (dual-licensed Apache-2.0 / MIT); bring your own TypeSafe API key for live filtering. Checked 2026-12-19. Source inspected; live app not run on the review host.

[Full Gavel (jif) guide](gavel-jif.md) · [Source](https://github.com/copyleftdev/gavel)

### Gmail Classifier

`Open source` · `Free source build` · `BYOK`

Local Gmail triage CLI (uv): TypeSafe Jev classifies threads (category/priority), with phishing/unsubscribe helpers, confirm-then-apply labels, undo, and an optional Chrome sidebar panel.

**Access:** clone the [MIT source](https://github.com/leomfu/gmail-classifier) (`uv sync`) with Google OAuth desktop credentials and `TYPESAFE_API_KEY`. No app purchase fee; Google/TypeSafe billed separately. Source inspected; live Gmail/Jev not run. Distinct from Inbox Triage / JevZero.

[Full Gmail Classifier guide](gmail-classifier.md) · [Source](https://github.com/leomfu/gmail-classifier)

### Gmail Email Classifier Agent by Chain Ring Labs (a self-hosted service that labels unread Gmail with Jev: one yes/no question per label, multi-label, with tunable thresholds)

`Open source` · `Free source build` · `BYOK`

A long-running agent that polls a Gmail inbox for unread mail and labels it. Labels and their descriptions live in a JSON file; each email goes to Jev once with one yes/no question per label and one best-fit choice. Every label at or above the label threshold (0.7 by default) is applied, otherwise the best choice if it clears the fallback confidence, otherwise nothing (optionally a review label). Includes a dry-run mode, state persistence so mail isn't reprocessed, a one-call setup check and Docker files.

**Jev's role:** Answers one Noul per configured label plus one Choice across all labels (and `None`) for each unread email; code applies thresholds, validates labels against your config and writes them to Gmail.

**Platform:** Self-hosted Python service (uv or Docker) that polls one Gmail inbox through the Gmail API.

**Product:** [github.com/chainringlabs/gmailclassifier](https://github.com/chainringlabs/gmailclassifier)

**Pricing / access:** Free source build under MIT; you need your own OpenRouter key (Jev `typesafe/jev-1.13`), roughly $0.00007 per email by the author's estimate. Checked 2026-12-11. Source inspected; live app not run on the review host.

[Full Gmail Email Classifier Agent by Chain Ring Labs (a self-hosted service that labels unread Gmail with Jev: one yes/no question per label, multi-label, with tunable thresholds) guide](gmailclassifier-chainringlabs.md) · [Source](https://github.com/chainringlabs/gmailclassifier)

### ifseen by Krish Joshi (plain-English triggers for your screen, camera and mic, judged by decision models such as Jev)

`Open source` · `Free source build` · `BYOK`

Write rules such as "the washing machine's display shows the cycle has finished"; ifseen grabs a frame or audio clip every few seconds, asks all rules at once and fires actions (ntfy, MQTT, speech, webhooks) when one comes true.

**Jev's role:** One of several supported providers: with the `jev` provider each rule becomes a yes/no question about the current frame, and the probability gates the action.

**Platform:** macOS, Windows and Linux CLI, Docker image, Home Assistant add-on and a JS/TS client.

**Product:** [krishj.com/ifseen/](https://krishj.com/ifseen/)

**Pricing / access:** Free MIT source and standalone binaries; hosted decision models are billed to your own TypeSafe, Google or Azure key (a local SigLIP provider is free and offline). Checked 2026-11-20. Source inspected; live app not run on the review host.

[Full ifseen by Krish Joshi (plain-English triggers for your screen, camera and mic, judged by decision models such as Jev) guide](ifseen.md) · [Source](https://github.com/KrishJoshi/ifseen)

### Inbox Triage

`Open source` · `Free source build` · `BYOK`

Private-by-default Gmail labeler: local policy asks TypeSafe Jev (or OpenAI/Anthropic/rules) focused yes/no questions over trimmed excerpts, then adds triage labels only.

**Access:** clone the [MIT source](https://github.com/shimoverse/inbox-triage) (Python 3.11+, uv) with your Google OAuth desktop client; `TYPESAFE_API_KEY` for `--provider jev`. No app purchase fee; Google/TypeSafe billed separately. Source inspected; live Gmail/Jev not run.

[Full Inbox Triage guide](inbox-triage.md) · [Source](https://github.com/shimoverse/inbox-triage)

### inbox-jev

`Open source` · `Free source build` · `BYOK`

Self-hosted Gmail triage: every few minutes it asks Jev which category each new email belongs to, then labels, archives, unsubscribes from verified marketing and cold outreach, moves scams to Spam and leaves uncertain mail in the inbox for review.

**Jev's role:** Jev classifies each new email with a calibrated confidence; code applies per-category thresholds and actions.

**Platform:** Linux/macOS server or desktop (self-hosted Python service)

**Product:** [inboxjev.dev](https://inboxjev.dev)

**Pricing / access:** Free and MIT-licensed; self-hosted, you pay your own TypeSafe usage. Checked 2026-10-17. Source inspected; live app not run on the review host.

[Full inbox-jev guide](inbox-jev.md) · [Source](https://github.com/hellolitebox/litebox-inbox-jev)

### Jarvis by craigraphics (macOS voice-command CLI where patterns go first, Jev decides the rest and an LLM only writes)

`Open source` · `Free source build` · `BYOK`

Say "Jarvis, ..." and it opens apps, plays music, sets reminders, checks the calendar, drafts emails (always left for you to send), writes Obsidian notes and runs Shortcuts. Exact command shapes are handled by patterns; with a TypeSafe key, Jev picks the action for natural phrasing and ignores questions and small talk; an optional LLM only fills details and writes drafts. Early experiment, macOS only.

**Jev's role:** Picks which skill action a spoken or typed command means, and answers 'unknown' for questions and small talk.

**Platform:** macOS (terminal command installed with uv); no other platform.

**Product:** [github.com/craigraphics/jarvis](https://github.com/craigraphics/jarvis)

**Pricing / access:** Free source build under MIT; Jev needs your own TypeSafe key and an LLM key is optional, each with provider charges. No hosted plan found. Checked 2026-11-05. Source inspected; live app not run on the review host.

[Full Jarvis by craigraphics (macOS voice-command CLI where patterns go first, Jev decides the rest and an LLM only writes) guide](jarvis-craigraphics.md) · [Source](https://github.com/craigraphics/jarvis)

### Jev job router by Raviteja Bejawada (a CLI that gates job postings: plain rules reject the obvious, Jev decides apply, skip or unsure for the rest)

`Open source` · `Free source build` · `BYOK`

A command-line gate and ranker for job postings you have already fetched. Python rules first reject postings on location, required years, pay floor, staffing reposts, sponsorship or clearance and seniority; what remains goes to one Jev call that answers apply/skip/unsure, a 0–4 fit score and checks such as minimum years and US location. APPLY postings are ranked (with a sponsorship boost from a local USCIS lookup); UNSURE is the only verdict meant for a stronger model or a person, and every decision is logged.

**Jev's role:** Answers APPLY, SKIP or UNSURE, a fit score and several yes/no and choice checks for each posting that survives the rule-based gates.

**Platform:** Python CLI (`jev` / `python -m jev_router`) on your own computer; fetching postings is left to you.

**Product:** [github.com/Raviteja-1851/jev-job-router](https://github.com/Raviteja-1851/jev-job-router)

**Pricing / access:** Free source build; you supply a TypeSafe API key and pay for Jev calls (the README estimates about $0.0002 per scored posting). Checked 2026-12-06. Source inspected; live app not run on the review host.

[Full Jev job router by Raviteja Bejawada (a CLI that gates job postings: plain rules reject the obvious, Jev decides apply, skip or unsure for the rest) guide](jev-job-router.md) · [Source](https://github.com/Raviteja-1851/jev-job-router)

### Jev Mail Classifier

`Open source` · `Free source build` · `BYOK`

Classify IMAP mail with Jev yes/no category judgments, then tag, move, flag, or notify from a Textual TUI and cron-friendly CLI.

**Access:** clone and run the [MIT source](https://github.com/parth-kp/jev-mail-classifier) (Python 3.10+) with `./install.sh`, a Jev provider key (TypeSafe, OpenRouter, or Vercel AI Gateway), and IMAP credentials (often an app password). No app purchase fee; provider and mailbox-host usage can incur charges. Offline pytest: 61 passed on the review host; live mailbox classification not run.

[Full Jev Mail Classifier guide](jev-mail-classifier.md) · [Source](https://github.com/parth-kp/jev-mail-classifier)

### Jev Mail Triage

`Open source` · `Free source build` · `BYOK`

Dry-run-first Proton Mail Bridge triage that uses TypeSafe Jev to flag spam and phishing before touching your mailbox.

**Jev's role:** Jev classifies messages for spam/phishing triage.

**Platform:** CLI with Proton Mail Bridge

**Product:** [github.com/soderlind/jev-mail-triage](https://github.com/soderlind/jev-mail-triage)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Jev Mail Triage guide](soderlind-jev-mail-triage.md) · [Source](https://github.com/soderlind/jev-mail-triage)

### Jev Personal Radar

`Source unverified` · `Free source build` · `BYOK`

Privacy-first daily info radar (Go): ranks GitHub Trending / Hacker News / inbox links with TypeSafe Jev into private GitHub Issues; MiniMax explains selected public items. Secrets stay in a private runner repo.

**Access:** clone the [public source](https://github.com/zhazhahuiyuxiaoxiao/jev-personal-radar) (Go 1.25+) and pin it from a private Actions repo with `TYPESAFE_API_KEY` + `MINIMAX_API_KEY`. No app purchase fee; providers billed separately. **No LICENSE file at tip**—not tagged Open source. Source inspected; live Jev/MiniMax/Actions not run.

[Full Jev Personal Radar guide](jev-personal-radar.md) · [Source](https://github.com/zhazhahuiyuxiaoxiao/jev-personal-radar)

### Jev Quiz Pilot

`Open source` · `Free source build` · `BYOK`

Python CLI that lets TypeSafe Jev navigate web quizzes in Chrome and logs every pick for measurement.

**Access:** clone the [MIT source](https://github.com/juanfabrega/jev-quiz-pilot) with TypeSafe credentials and Chrome. No app purchase fee; provider usage separate. Source inspected; live quiz runs not executed on the review host.

[Full Jev Quiz Pilot guide](juanfabrega-jev-quiz-pilot.md) · [Source](https://github.com/juanfabrega/jev-quiz-pilot)

### Jev Soundboard

`Open source` · `Free source build` · `BYOK`

Live AI soundboard that listens to a call (FaceTime, Zoom, Meet, Discord or a stream), transcribes it and lets TypeSafe Jev decide whether to react and which clip to play within about a second; 15 built-in synthesized sounds, local control panel and an optional Discord bot.

**Access:** clone the [MIT source](https://github.com/Kiggsworthy/jev-soundboard) and run with uv. No app fee; bring TypeSafe and OpenAI keys (usage billed by each provider). Source inspected; not run on the review host.

[Full Jev Soundboard guide](jev-soundboard.md) · [Source](https://github.com/Kiggsworthy/jev-soundboard)

### jev-crypto-scout

`Open source` · `Free source build` · `BYOK`

Crypto screening pipeline: quant signals from CoinGecko stay in code; TypeSafe Jev System One judges news for sentiment/catalyst/confirmed labels. Explicitly not a trading bot.

**Access:** Clone the [MIT source](https://github.com/yasdelayu/jev-crypto-scout) and follow README/USAGE with `TYPESAFE_API_KEY`. No app purchase fee; TypeSafe and market-data usage are separate. Source inspected; live scout runs not executed on the review host.

[Full jev-crypto-scout guide](jev-crypto-scout.md) · [Source](https://github.com/yasdelayu/jev-crypto-scout)

### jev-detect-ai

`Open source` · `Free source build` · `BYOK`

Zero-dependency Python CLI and agent skill that pairs `jev-1.16.0` prose/rhetorical screening with deterministic writing-tell checks.

**Jev's role:** Runs two-stage `jev-1.16.0` prose, polish, and rhetorical-contrast screening while Python handles literal pattern rules, budget caps, and `--local` offline checks.

**Platform:** Cross-platform CLI (Python 3.10+ standard library only)

**Product:** [github.com/RickTorresJr/jev-detect-ai](https://github.com/RickTorresJr/jev-detect-ai)

**Pricing / access:** Free source build (MIT); `--local` runs deterministic checks offline, and live Jev screening uses your own `TYPESAFE_API_KEY`. Checked 2026-12-19. Source inspected; live app not run on the review host.

[Full jev-detect-ai guide](jev-detect-ai.md) · [Source](https://github.com/RickTorresJr/jev-detect-ai)

### jevelry

`Open source` · `Free source build` · `BYOK`

Terminal app to make and track everyday decisions with TypeSafe Jev, storing reusable “jevels” locally.

**Access:** Install from the [MIT npm/source](https://github.com/backant-io/jevelry) (Node ≥22) with a TypeSafe API key. No app purchase fee; TypeSafe usage may incur charges. Source inspected; live Jev not run.

[Full jevelry guide](jevelry.md) · [Source](https://github.com/backant-io/jevelry)

### Jevmeter

`Open source` · `Free source build` · `BYOK`

Annotate videos with Jev judgments about sentence-level rhetoric, then render overlays and highlights.

**Access:** [build the MIT Python CLI](https://github.com/ChetasLua/jevmeter#-command-line-for-power-users) with a Whisper backend, FFmpeg support and TypeSafe key. Source has no purchase fee; inference charges apply. The review inspected source only. Scores are model judgments, not fact-checks; failed sentences can be omitted.

[Full Jevmeter guide](jevmeter.md) · [Source](https://github.com/ChetasLua/jevmeter)

### jevsort

`Open source` · `Free source build` · `BYOK`

macOS command-line tool that uses Jev to organize Google Photos into albums and propose duplicate or unwanted photos for review.

**Jev's role:** Jev chooses an album and estimates whether each photo should be proposed for deletion, based on text descriptions produced locally.

**Platform:** macOS with Google Chrome; hackathon prototype installed from source.

**Pricing / access:** [Source repository](https://github.com/Oyang278/jevathon); requires a Google account and a TypeSafe API key, with inference charges separate. Checked 2027-01-02. License: MIT.

[Full jevsort guide](jevsort.md) · [Source](https://github.com/Oyang278/jevathon)

### Kaseifu by routeflags (macOS file organizer CLI where Jev picks which existing folder a file belongs in)

`Open source` · `Free source build` · `BYOK`

A Rust command-line tool for macOS that answers "where does this file belong?". It reads file metadata, Spotlight attributes and extracted text, finds folders that already exist, and asks Jev which one fits. It is a dry run by default, moves only with `--execute`, journals every move in SQLite with `undo`, and never deletes files.

**Jev's role:** Classifier: Jev picks one of the folders that Spotlight already found and returns a confidence; below the threshold Kaseifu asks instead of moving. Discovery, moves, journal and undo are code.

**Platform:** macOS command line (Rust with a Swift bridge; source build needs Xcode 26 or later), Homebrew tap or source build.

**Product:** [github.com/routeflags/kaseifu](https://github.com/routeflags/kaseifu)

**Pricing / access:** Free source build under MIT; Jev calls are billed to your own TypeSafe key. The README's `cargo install kaseifu` path was not found on crates.io at review time; use the Homebrew tap or a source build. Checked 2026-12-16. Source inspected; live app not run on the review host.

[Full Kaseifu by routeflags (macOS file organizer CLI where Jev picks which existing folder a file belongs in) guide](kaseifu.md) · [Source](https://github.com/routeflags/kaseifu)

### keyed james bible

`Open source` · `Free source build` · `BYOK`

Turns a question into a span of King James Version verses by keying it through TypeSafe Jev choice requests (book and extent → chapter → verse) and clipping the passage verbatim from a local KJV corpus; nothing is generated, and the author documents measured Jev quirks.

**Access:** clone the [MIT source](https://github.com/mccartykim/keyed_james_bible) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full keyed james bible guide](keyed-james-bible.md) · [Source](https://github.com/mccartykim/keyed_james_bible)

### kureksistant

`Source available` · `Free source build` · `BYOK`

Arch Linux (Hyprland) personal AI assistant that uses TypeSafe Jev for sub-second decisions.

**Jev's role:** Jev makes fast personal-assistant judgments in the local loop.

**Platform:** Linux/Arch (source build)

**Product:** [github.com/nodaysidle/kureksistant](https://github.com/nodaysidle/kureksistant)

**Pricing / access:** Free source build where licensed; uses your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full kureksistant guide](kureksistant.md) · [Source](https://github.com/nodaysidle/kureksistant)

### LYRCENSOR (C terminal app that redacts slurs in Russian and English lyrics using Jev probabilities, editing letters locally)

`Open source` · `Free source build` · `BYOK`

Native C17 terminal application for context-sensitive lyrics redaction: it asks one OpenRouter Decisions model (Jev by default) for noul probabilities and replaces selected letters locally in C, so the model never writes output text. Russian and English text, line endings and spacing are preserved.

**Jev's role:** Scores words and phrases for redaction; code edits the letters.

**Platform:** Terminal on Linux/macOS (POSIX).

**Product:** [github.com/qememe/LYRCENSOR](https://github.com/qememe/LYRCENSOR)

**Pricing / access:** Free source build (MIT); you supply an OpenRouter key. Checked 2026-11-01. Source inspected; live app not run on the review host.

[Full LYRCENSOR (C terminal app that redacts slurs in Russian and English lyrics using Jev probabilities, editing letters locally) guide](lyrcensor.md) · [Source](https://github.com/qememe/LYRCENSOR)

### Mail Assistant by jmdurgali03 (local-first Gmail read-only assistant that stages GPT preparation, a Jev priority decision and GPT rendering)

`Open source` · `Free source build` · `BYOK`

Experimental email assistant in Python and SQLite that reads Gmail read-only, gathers evidence, classifies priority and drafts short summaries, with private Telegram notifications through OpenClaw. Each analysis is staged: GPT prepares verified facts, Jev answers typed questions on priority, promotional and financial content, and GPT renders the result. It never sends, archives or changes mail, and the core and demo run without accounts. English and Spanish READMEs.

**Jev's role:** Classifies each prepared email's priority, promotional and financial nature as typed decisions.

**Platform:** Linux (reference platform), run from source; Telegram notifications through OpenClaw.

**Product:** [github.com/jmdurgali03/mail-assistant](https://github.com/jmdurgali03/mail-assistant)

**Pricing / access:** Free source build under MIT; live use needs your own GPT, OpenClaw and TypeSafe access with their charges. No hosted plan was found. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Mail Assistant by jmdurgali03 (local-first Gmail read-only assistant that stages GPT preparation, a Jev priority decision and GPT rendering) guide](mail-assistant-jmdurgali03.md) · [Source](https://github.com/jmdurgali03/mail-assistant)

### Mardi Gras

`Open source` · `Free source build` · `BYOK`

Terminal UI for Beads agent issues that can use Jev as an optional fast judge for duplicate checks, focus order, formula choice and Codex approval risk advice.

**Jev's role:** Jev judges duplicates, ordering and risk; code and the user decide.

**Platform:** macOS / Linux terminal (Homebrew or source)

**Product:** [github.com/quietpublish/mardi-gras](https://github.com/quietpublish/mardi-gras)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full Mardi Gras guide](mardi-gras.md) · [Source](https://github.com/quietpublish/mardi-gras)

### meeting-ledger

`Open source` · `Free source build` · `BYOK`

Terminal app that keeps meetings on the record: Claude extracts decisions, action items, promises and open questions with cited transcript lines, a System One model (TypeSafe Jev or local Kev) checks proposed status changes across meetings, and anything the two disagree on waits for your review; stale promises are flagged.

**Access:** clone the [MIT source](https://github.com/owen-alderson/meeting-ledger) and run locally. No app purchase fee; requires your own TypeSafe API key (usage billed by TypeSafe). Source inspected; live app not run on the review host.

[Full meeting-ledger guide](meeting-ledger.md) · [Source](https://github.com/owen-alderson/meeting-ledger)

### Nectra

`Open source` · `Free source build` · `BYOK`

One chat in front of Claude Code, Codex, Gemini CLI and Ollama: each message is classified and routed to the model that should answer it, then that provider's real terminal opens.

**Jev's role:** Jev classifies each prompt's task type and needed capability; Nectra's scorer picks the model and runtime and explains why.

**Platform:** Command line (Rust)

**Product:** [github.com/MBarc/nectra#readme](https://github.com/MBarc/nectra#readme)

**Pricing / access:** Free MIT source; you use your existing provider subscriptions/keys plus a TypeSafe key.

**Access:** Source inspected at a pinned commit; not run on the review host.

[Full Nectra guide](nectra.md) · [Source](https://github.com/MBarc/nectra)

### Nouli (terminal app, CLI and Rust library that keeps connected decision histories, with Jev through its TypeSafe connection)

`Open source` · `Free source build` · `BYOK`

Terminal app, command-line tool and Rust library for decision histories: you add facts as context, ask a plain question, and earlier answers and files stay in a ledger-backed graph you can reference with `@`. It connects to any service that supports System One or OpenAI Decisions, and `nouli connect` has a TypeSafe recipe with `jev-latest` as the model; the project also publishes nine small task-specific models.

**Jev's role:** One of the connectable decision services; answers typed questions about the facts in a session.

**Platform:** Terminal on Apple silicon macOS and ARM64/x86_64 GNU/Linux (Homebrew, install script or source).

**Product:** [nouli.ai/](https://nouli.ai/)

**Pricing / access:** Free to install and run (MIT); remote inference through your own TypeSafe key is billed by TypeSafe. No paid Nouli plan was found. Checked 2026-11-04. Source inspected; live app not run on the review host.

[Full Nouli (terminal app, CLI and Rust library that keeps connected decision histories, with Jev through its TypeSafe connection) guide](nouli.md) · [Source](https://github.com/nouli-ai/nouli)

### Odin (French-language personal AI agent for terminal, web and Telegram, with an optional Jev judge for its action-severity questions)

`Open source` · `Free source build` · `BYOK`

Personal AI agent with a local web UI, terminal, Telegram and HTTP API, built with no runtime dependencies. Before any action that writes, runs or sends, Odin asks itself seven simple questions and classifies the action as routine, important, serious or blocked; a local rules judge answers by default, and a Jev judge can be added to answer only when the local judge hesitates (or on every question). The documentation is in French.

**Jev's role:** Optional second-opinion judge on action-severity questions when the local judge is unsure.

**Platform:** macOS, Linux and Windows (installer script or source; Docker).

**Product:** [github.com/TOUFATECH/Odin](https://github.com/TOUFATECH/Odin)

**Pricing / access:** Free source build under MIT; you pay your model provider and, if enabled, TypeSafe through your own keys. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full Odin (French-language personal AI agent for terminal, web and Telegram, with an optional Jev judge for its action-severity questions) guide](odin-toufatech.md) · [Source](https://github.com/TOUFATECH/Odin)

### Omarchy Mail

`Open source` · `Free source build` · `BYOK`

Terminal Gmail client for Omarchy; TypeSafe Jev files inbox into labels.

**Access:** Clone the [MIT source](https://github.com/petrzpav/omarchy-mail) and follow upstream setup. No app purchase fee for the described path; TypeSafe usage is separate. Source inspected; live install/inference not tested on the review host.

[Full Omarchy Mail guide](omarchy-mail.md) · [Source](https://github.com/petrzpav/omarchy-mail)

### pitwall

`Open source` · `Free` · `BYOK`

Native terminal multiplexer for coding agents (live status, persistent sessions, tabs/panes) that can connect TypeSafe Jev (`pitwall jev login`) to answer quick questions about your agents: is this permission request safe, how urgent is this pane, has a hook-less agent finished, does this turn need review.

**Access:** install the free [MIT binaries](https://github.com/quanticstudios/pitwall) with the upstream script (checksums verified). Jev decisions are opt-in and use your own TypeSafe key (usage billed by TypeSafe). Alpha software; source inspected, not run on the review host.

[Full pitwall guide](pitwall.md) · [Source](https://github.com/quanticstudios/pitwall)

### System IQ by Harsh Tomar (CLI that turns a project idea into a system design, with Jev making the bounded architecture choices and checking the result)

`Source available` · `Free source build` · `BYOK`

Send an idea from the command line to a small FastAPI backend: an LLM extracts the requirements, Jev decides API style, database, architecture, caching, async work and scaling as probabilities, the LLM writes a 13-section design around those decisions, and Jev then asks validation questions about the finished design. No application code is generated.

**Jev's role:** Jev answers Choice and Noul questions for each architecture decision and for validation of the written design; the LLM writes the text.

**Platform:** Python CLI with a FastAPI backend (local or the author's hosted demo).

**Product:** [system-iq.onrender.com](https://system-iq.onrender.com)

**Pricing / access:** Free source build with your own Groq and OpenCode keys. The author also runs a hosted demo on free tiers that needs an access code from the project page and has daily limits (author statement; not used for this review). No license file, so reuse terms are not granted. Checked 2026-11-23. Source inspected; live app not run on the review host.

[Full System IQ by Harsh Tomar (CLI that turns a project idea into a system design, with Jev making the bounded architecture choices and checking the result) guide](system-iq.md) · [Source](https://github.com/TFD666/system-iq)

### SystemOne Mailsift by Naraku J (an IMAP mail sorter that asks a decision model, Jev via OpenRouter or a local model, for each message's category)

`Open source` · `Free source build` · `BYOK`

A standard-library Python script you run on a schedule. It reads IMAP folders over TLS, asks a decision model for one category and a probability per category for each message (text, and images with Pillow), and moves a message only when its winning category has a routing rule and clears its threshold; everything else stays where it is and unread. Dry-run by default, with a lock file against overlapping runs. Two backends: a local oMLX `/v1/systemone` server (the default) or OpenRouter's Decisions API, where the default model is TypeSafe's Jev.

**Jev's role:** On the OpenRouter backend, Jev (`typesafe/jev-1.14`) picks each message's category with probabilities; the script applies your thresholds and rules.

**Platform:** Python script for macOS or Linux (cron, launchd or another scheduler); any IMAP mailbox.

**Product:** [github.com/Narakuku/s1-mailsift](https://github.com/Narakuku/s1-mailsift)

**Pricing / access:** Free source build. The default backend is a local oMLX model; the Jev path needs your own OpenRouter key, billed to your account. Checked 2026-12-08. Source inspected; live app not run on the review host.

[Full SystemOne Mailsift by Naraku J (an IMAP mail sorter that asks a decision model, Jev via OpenRouter or a local model, for each message's category) guide](s1-mailsift.md) · [Source](https://github.com/Narakuku/s1-mailsift)

### Tape

`Source unverified` · `Free source build` · `BYOK`

Command-line pipeline that uses Jev to score SEC 8-K filings for materiality and routes notable filings to briefs and digests.

**Jev's role:** Asks Jev (jev-latest by default) about each filing's materiality, event type, direction, surprise and boilerplate; code routes filings to immediate briefs, a digest or a log.

**Platform:** Command line; run from source with Python. Early-stage (version 0.1.0).

**Pricing / access:** No app purchase fee is documented for running from source; no license file, so reuse terms are unverified. Requires your own TypeSafe API key, and [TypeSafe](https://typesafe.ai/pricing) may charge for requests. Briefing through Agent37 is a separate service. Checked 2026-12-30. License: No license file.

[Full Tape guide](tape.md) · [Source](https://github.com/Nameahs/tape)

### Tidyward (private file housekeeper for macOS where Jev answers what each file is)

`Open source` · `Free source build` · `BYOK`

Early macOS command-line housekeeper: it identifies files locally first, masks real names before anything leaves the machine, asks Jev only semantic yes/no questions such as "is this an invoice?", and your plain-text rules turn the answers into a keep, archive or Trash plan you confirm; every move can be undone.

**Jev's role:** Core for semantic matching: Jev returns calibrated yes/no probabilities for each rule's description; exact conditions run locally and the model never chooses an action.

**Platform:** macOS command line (`cargo install`); no scheduler or GUI yet, Windows planned.

**Product:** [github.com/chatpoc-ai/tidyward](https://github.com/chatpoc-ai/tidyward)

**Pricing / access:** Open source (Apache-2.0); free source build. Jev calls are billed to your TypeSafe or Vercel AI Gateway account. Checked 2026-10-26. Source inspected; live app not run on the review host.

[Full Tidyward (private file housekeeper for macOS where Jev answers what each file is) guide](tidyward.md) · [Source](https://github.com/chatpoc-ai/tidyward)

### WhatsApp Tasks by Eric Esposito-Cornelio (turns incoming WhatsApp messages into tasks: Jev decides what is a task, Claude drafts, you review in Telegram)

`Source available` · `Free source build` · `BYOK`

Self-hosted Python service that reads incoming WhatsApp messages through Beeper Desktop, asks Jev whether each one is a task, and stores tasks in SQLite with optional TickTick sync. When text alone can finish the job (a translation or a rewrite), Claude Haiku writes a draft, and you approve or reject it in Telegram. Nothing is ever sent back to WhatsApp, and your own messages are not read. The README opens with a frank privacy table of what each service receives.

**Jev's role:** Decides whether each incoming message is a task, using the message, sender, chat type and up to six earlier messages from the last six hours.

**Platform:** Self-hosted on your own computer (Python), with Beeper Desktop open and WhatsApp connected.

**Product:** [github.com/EEC14/whatsapp-tasks](https://github.com/EEC14/whatsapp-tasks)

**Pricing / access:** Free source build; Jev, Claude and other provider calls are billed to your own accounts. Checked 2026-12-02. Source inspected; live app not run on the review host.

[Full WhatsApp Tasks by Eric Esposito-Cornelio (turns incoming WhatsApp messages into tasks: Jev decides what is a task, Claude drafts, you review in Telegram) guide](whatsapp-tasks.md) · [Source](https://github.com/EEC14/whatsapp-tasks)

## Discord bots

### Discord newcomer spam detector by Parumezatizu (a Discord bot that watches new members' first messages and uses Jev to flag spam, scams and phishing)

`Open source` · `Free source build` · `BYOK`

A self-hosted Discord bot that watches only new members' first 100 messages (configurable) for spam, scams, phishing and, optionally, abusive or sensitive content. It tries Jev 1.13 Free through OpenCode first, then Jev 1.14 through paid OpenCode Go if you configure a budget, then a local Laya model; a circuit breaker isolates failing backends. Dry run is the default; when enabled, action (timeout by default, or ban) needs both a high-probability Jev verdict and a check of the conversation context, never the local model alone. README in Japanese.

**Jev's role:** Classifies each watched message (normal, spam, scam, phishing and separate abuse or sensitive questions) with probabilities; only high-probability Jev verdicts plus a context check can trigger a timeout or ban.

**Platform:** Self-hosted Python bot on your own machine or server, connected to your Discord server.

**Product:** [github.com/Parumezatizu/discord-spam-detector](https://github.com/Parumezatizu/discord-spam-detector)

**Pricing / access:** Free source build. Jev 1.13 Free on OpenCode is a limited-time offer; OpenCode Go (Jev 1.14) is paid. You supply your own Discord bot token and OpenCode key. Checked 2026-12-06. Source inspected; live app not run on the review host.

[Full Discord newcomer spam detector by Parumezatizu (a Discord bot that watches new members' first messages and uses Jev to flag spam, scams and phishing) guide](discord-newcomer-spam-detector.md) · [Source](https://github.com/Parumezatizu/discord-spam-detector)

### home-bot by Varshneya Bhushan (control Home Assistant from a Discord channel; Jev picks the command, code decides whether to run, ask or ignore)

`Open source` · `Free source build` · `BYOK`

Self-hosted Discord bot for Home Assistant. Each message goes to Jev with the list of possible device commands; Jev says which command is meant and whether it is a command at all, and plain code runs it, offers buttons when the target or value is unclear, asks for confirmation when Jev is unsure, or does nothing. No language model writes text or chooses actions. Supports lights, climate, media players and switches; listens to one user in one channel.

**Jev's role:** Jev classifies each message against the available commands and devices; deterministic code acts on the probabilities and never lets a model call Home Assistant directly.

**Platform:** Discord bot, self-hosted with Docker next to Home Assistant.

**Product:** [github.com/Varshneyabhushan/home-bot](https://github.com/Varshneyabhushan/home-bot)

**Pricing / access:** Free source build (Docker); you supply a Home Assistant instance, a Discord bot and an OpenRouter key, whose Jev usage is billed by OpenRouter. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full home-bot by Varshneya Bhushan (control Home Assistant from a Discord channel; Jev picks the command, code decides whether to run, ask or ignore) guide](home-bot-discord-ha.md) · [Source](https://github.com/Varshneyabhushan/home-bot)

### Jarvis (Discord voice assistant for game nights, with Jev deciding whether a follow-up was meant for the bot)

`Open source` · `Free source build` · `BYOK`

Say "Hey Jarvis" in a Discord voice channel, ask out loud, and hear the answer in the call. Each speaker gets their own wake-word detector, answers start speaking before they are finished, and per-game patch notes keep answers current. After a reply the person can carry on without the wake word; with a TypeSafe key, Jev checks whether each follow-up was meant for the bot or a friend, so it stays quiet when unsure. Answers come from Qwen on Cerebras.

**Jev's role:** Optional addressee check: decides whether a follow-up was meant for the bot.

**Platform:** Self-hosted Discord bot; no public instance verified.

**Product:** [github.com/DarrenRM/jarvis-voice](https://github.com/DarrenRM/jarvis-voice)

**Pricing / access:** Free source build; bring your own Discord, Cerebras, Groq and Inworld keys, plus TypeSafe for Jev. Checked 2026-10-30. Source inspected; live app not run on the review host.

[Full Jarvis (Discord voice assistant for game nights, with Jev deciding whether a follow-up was meant for the bot) guide](jarvis-voice.md) · [Source](https://github.com/DarrenRM/jarvis-voice)

### jeff (Discord bot)

`Open source` · `Free source build` · `BYOK`

Discord bot built with botbox where every feature is a typed Jev question: settle debates, rank lists, tag forum posts with the forum's own tags, answer FAQ repeats, and track unanswered help questions.

**Jev's role:** Every command is one Jev request with a few typed questions; code owns the thresholds.

**Platform:** Self-hosted Discord bot.

**Product:** [github.com/saembit/jeff-bot](https://github.com/saembit/jeff-bot)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full jeff (Discord bot) guide](jeff-discord-bot.md) · [Source](https://github.com/saembit/jeff-bot)

### Jev Moderation Bot

`Source unverified` · `Pricing unverified` · `BYOK`

Moderate Discord messages with Jev classifications, configurable escalation and member activity summaries.

**Access:** [self-host the Python bot](https://github.com/brainstormity/Jev-Moderation-Bot#setup) with Discord bot permissions and a TypeSafe key. Starting it enables automatic message deletion and escalating timeouts; no review-only mode was established. Inference/hosting costs apply. README declares MIT but a complete license was not found. Source reviewed; live moderation and accuracy untested.

[Full Jev Moderation Bot guide](jev-moderation-bot.md) · [Source](https://github.com/brainstormity/Jev-Moderation-Bot)

### Jev-Mod (undeemed)

`Open source` · `Free source build` · `BYOK`

Discord moderation bot powered by TypeSafe Jev rules: hosted dashboard or self-host on Cloudflare/Docker with your own API key.

**Access:** use the [hosted dashboard](https://app.jevmod.us) (Discord sign-in + your TypeSafe key) or self-host the [MIT source](https://github.com/undeemed/jev-mod) via Docker/Cloudflare. No bot-token setup needed for the hosted path. TypeSafe usage separate. Distinct from brainstormity/Jev-Moderation-Bot and Soter.

[Full Jev-Mod (undeemed) guide](undeemed-jev-mod.md) · [Source](https://github.com/undeemed/jev-mod) · [Product page](https://jevmod.us)

### NiceNovember (Discord bot that uses Jev to judge hostile chat and voice)

`Open source` · `Free source build` · `BYOK`

Discord bot that listens in voice and text, asks TypeSafe Jev whether speech or messages are hostile toward a person (not just swear words), and applies short server-mute timeouts with an announce-channel quote and audit log.

**Jev's role:** Judges whether chat, edits, reactions and transcribed speech are hostile toward a person via typed questions to TypeSafe Jev (`jev-latest` at api.typesafe.ai/v1/systemone).

**Platform:** Self-hosted Discord bot (Rust).

**Product:** [github.com/SAUCE-2/NiceNovember](https://github.com/SAUCE-2/NiceNovember)

**Pricing / access:** Free source build; Discord and TypeSafe usage on your keys. Checked 2026-11-06. Source inspected; live app not run on the review host.

[Full NiceNovember (Discord bot that uses Jev to judge hostile chat and voice) guide](nicenovember.md) · [Source](https://github.com/SAUCE-2/NiceNovember)

### Soter

`Open source` · `Free source build` · `BYOK`

Automated Discord moderation: TypeSafe Jev (OpenRouter Decisions) scores hate speech and spam; code deletes clear hits, flags borderline cases, and can timeout repeat violators.

**Access:** self-host the [MIT Bun source](https://github.com/frolleks/soter) with `DISCORD_TOKEN` + `OPENROUTER_API_KEY`, or try the early hosted invite (not 24/7). No app purchase fee; OpenRouter/Jev usage separate. Source inspected; live moderation accuracy not measured.

[Full Soter guide](soter.md) · [Source](https://github.com/frolleks/soter) · [Product page](https://soter.frolleks.site)

## Telegram bots

### BanHammerBot (Telegram group moderation bot where Jev scores each message, avatar and recent history for ads and spam before any ban)

`Source available` · `Free source build` · `BYOK`

Self-hosted Telegram bot that sends Jev the sender's display name, username, visible avatar, current message (with hidden link targets and images) and up to five recent messages, and asks three yes/no questions: unsolicited ad, spam and profile promotion. Scores from 0.70 go to review; only 0.98 or higher bans and deletes, and dry run is available per group. Adds a private admin menu, new-member mutes and an audit log in SQLite.

**Jev's role:** Jev scores each group message and its sender's profile for unsolicited ads, spam and profile promotion; the bot's thresholds decide review or ban.

**Platform:** Telegram (self-hosted bot, long polling; no public server needed)

**Product:** [github.com/crzidea/BanHammerBot](https://github.com/crzidea/BanHammerBot)

**Pricing / access:** Public source with no license file (all rights reserved by default); no purchase fee; you host it and pay TypeSafe usage on your key. Checked 2026-11-15. Source inspected; live app not run on the review host.

[Full BanHammerBot (Telegram group moderation bot where Jev scores each message, avatar and recent history for ads and spam before any ban) guide](banhammerbot.md) · [Source](https://github.com/crzidea/BanHammerBot)

### Dealbot by Hem Bahadur Pun (Hacksgiving Telegram sales agent for one-off sellers; Jev decides, the writer talks, code enforces)

`Open source` · `Free source build` · `BYOK`

Fly.io Hacksgiving 2026 project: a personal sales agent that answers buyer DMs on Telegram from your live stock (built for second-hand phones). Jev decides buyer type, intent, next step and follow-up; a writer model only words the replies; code enforces the rules, so it bargains above your floor without ever sending the floor price to the language model, holds items for ready buyers, says "sorry, it's sold" kindly and messages waitlisted buyers first when a similar item arrives. A seller dashboard shows every decision with Jev's probabilities.

**Jev's role:** Jev makes each decision about a buyer message; code enforces prices and holds; an LLM writes the wording.

**Platform:** Telegram bot on one Fly.io Sprite (Rust server + web dashboard).

**Product:** [github.com/hempun10/dealbot](https://github.com/hempun10/dealbot)

**Pricing / access:** Free MIT source build; you run it on your own Fly.io Sprite with a Telegram bot, a TypeSafe key and an LLM key. Checked 2026-11-29. Source inspected; live app not run on the review host.

[Full Dealbot by Hem Bahadur Pun (Hacksgiving Telegram sales agent for one-off sellers; Jev decides, the writer talks, code enforces) guide](dealbot-sales-agent.md) · [Source](https://github.com/hempun10/dealbot)

### Jev Anti-Spam Bot

`Open source` · `Free source build` · `BYOK`

Delete high-confidence Telegram group spam with TypeSafe Jev Noul signals and fail-open errors; optional Postgres stats without storing message text.

**Access:** [self-host with Bun or Docker](https://github.com/backmeupplz/jev_antispam_bot#setup) using a Telegram bot token (privacy mode disabled) and a TypeSafe key. Adding the bot as a group admin with delete permission enables automatic deletions. Inference/hosting costs apply. MIT source; live moderation accuracy untested in this catalog review.

[Full Jev Anti-Spam Bot guide](jev-antispam-bot.md) · [Source](https://github.com/backmeupplz/jev_antispam_bot)

### Jevchik (Telegram group bot: karma for useful messages, anti-spam for newcomers, judged by Jev)

`Open source` · `Free source build` · `BYOK`

Self-hosted Telegram bot for group chats: members earn karma from reactions, replies, thanks and from messages Jev judges useful, a karma number appears next to their names, newcomers get spam screening, and a Mini App shows weekly, monthly and all-time leaderboards. Bot texts are in Russian; docs in Russian and English.

**Jev's role:** Scores messages for usefulness and screens newcomers' messages for spam.

**Platform:** Self-hosted with Docker Compose; no public instance verified.

**Product:** [github.com/smixs/jevchik](https://github.com/smixs/jevchik)

**Pricing / access:** Open source (MIT); free to self-host. TypeSafe usage is billed to your key. Checked 2026-10-29. Source inspected; live app not run on the review host.

[Full Jevchik (Telegram group bot: karma for useful messages, anti-spam for newcomers, judged by Jev) guide](jevchik.md) · [Source](https://github.com/smixs/jevchik)

### judge-jev by Mikhail Levchenko (Telegram Guest Mode bot that answers yes/no and pick-one questions about a message with Jev probabilities)

`Source available` · `Free` · `BYOK`

Cloudflare Worker behind the Telegram bot @judge_jev_bot: mention it in any chat (Guest Mode) with a question, or reply to a message with `/is_this_true`, `/classify a | b` or `/judge`, and it returns Jev's probabilities for each option. The Worker owns parsing, thresholds and formatting; Jev only returns typed Noul and Choice answers. Examples are in Russian.

**Jev's role:** Jev answers one Noul or Choice question per command about the replied-to text or caption; the Worker sorts the options by probability and bolds the top one.

**Platform:** Telegram (public bot @judge_jev_bot, or self-host the Cloudflare Worker).

**Product:** [github.com/Mishkun/judge-jev](https://github.com/Mishkun/judge-jev)

**Pricing / access:** The public bot has no payment step (the README describes none); self-hosting needs your own OpenRouter key and a Cloudflare account. Checked 2026-11-26. Source inspected; live app not run on the review host.

[Full judge-jev by Mikhail Levchenko (Telegram Guest Mode bot that answers yes/no and pick-one questions about a message with Jev probabilities) guide](judge-jev-telegram.md) · [Source](https://github.com/Mishkun/judge-jev)

### Julius Money for Hacksgiving by Spenser Hale (budget check-ins on Telegram from a Fly.io Sprite; Jev picks the category for uncategorized purchases)

`Source available` · `Free` · `BYOK`

Hacksgiving edition of Julius Money: a Sprite reads a spending register from Box, asks on Telegram whether an upcoming subscription is still worth it, checks in on recent and uncategorized purchases, and flags spending that needs a budget change; you press a button, give a reason or ask a question. Jev picks the category for uncategorized purchases, with TypeSafe's companion-Noul thresholds deciding when a person chooses instead, and Ollama writes the sentence Julius says. Without Telegram the same check-ins live in a private web inbox; a static walkthrough runs on fictional data.

**Jev's role:** Jev categorizes uncategorized purchases; below the confidence thresholds the owner decides.

**Platform:** Telegram bot and web inbox on a Fly.io Sprite; static demo site.

**Product:** [hacksgiving.julius.money/](https://hacksgiving.julius.money/)

**Pricing / access:** Hacksgiving demo; the source and bundled Julius Money SDK are proprietary and shown for inspection and local evaluation only. Bring your own TypeSafe, Telegram and Ollama setup. Checked 2026-11-30. Source inspected; live app not run on the review host.

[Full Julius Money for Hacksgiving by Spenser Hale (budget check-ins on Telegram from a Fly.io Sprite; Jev picks the category for uncategorized purchases) guide](julius-money-hacksgiving.md) · [Source](https://github.com/spenserhale/JuliusMoneyHacksgiving)

### mail-agent (always-on Gmail agent that uses Jev to sort mail into alerts, digests and todos in Telegram or Lark)

`Open source` · `Free source build`

Personal email agent that runs on your own Mac or Linux machine: it watches Gmail over IMAP IDLE, Jev scores each email for importance, needed action and dates, and important mail reaches Telegram or Lark/Feishu within seconds while the rest waits for a twice-daily digest. You can chat with it to search mail or draft replies; it never sends without your tap.

**Jev's role:** Scores each email for importance, needed action and dates.

**Platform:** Self-hosted on macOS or Linux; Telegram or Lark/Feishu.

**Product:** [github.com/Jaydccq/mail-agent](https://github.com/Jaydccq/mail-agent)

**Pricing / access:** Free source build under Apache-2.0; you pay TypeSafe and any model provider through your own keys. Checked 2026-11-03. Source inspected; live app not run on the review host.

[Full mail-agent (always-on Gmail agent that uses Jev to sort mail into alerts, digests and todos in Telegram or Lark) guide](mail-agent-jaydccq.md) · [Source](https://github.com/Jaydccq/mail-agent)

### TG-Spam

`Open source` · `Free source build` · `BYOK`

Self-hosted Telegram anti-spam bot and Go library (maintained since 2023); its optional Jev provider asks one typed spam question (plus an optional gibberish question) and thresholds the returned probability.

**Access:** build from the [MIT source](https://github.com/umputun/tg-spam), install with Homebrew, or run the Docker image, then add the bot to your group. Jev is optional (`--jev.token`), uses your own TypeSafe key, and is billed separately. Source documentation inspected; live moderation not run in this catalog review.

[Full TG-Spam guide](tg-spam.md) · [Source](https://github.com/umputun/tg-spam)

### Tradingbot (French Telegram trading assistant with Jev as a second judge)

`Open source` · `Free source build` · `BYOK`

French-language Telegram bot for Bourse Direct with daily AI briefings, stop-loss/take-profit alerts and a buy gate where Jev gives a typed counter-opinion on each buy thesis and sorts news.

**Jev's role:** Jev gives a typed counter-opinion on each buy thesis and classifies news sentiment for alerts.

**Platform:** Telegram (self-hosted bot; source build)

**Product:** [github.com/myopencomm/Tradingbot](https://github.com/myopencomm/Tradingbot)

**Pricing / access:** Free source build (MIT); you host the bot and pay any model/TypeSafe usage and broker costs. Checked 2026-11-11. Source inspected; live app not run on the review host.

[Full Tradingbot (French Telegram trading assistant with Jev as a second judge) guide](tradingbot-jev-second-judge.md) · [Source](https://github.com/myopencomm/Tradingbot)

### Veritheo (Spanish theology Telegram bot with Jev guards and routing)

`Source available` · `Free source build` · `BYOK`

Spanish-language Telegram bot that answers theology questions, verifies claims and argues the opposing view, using Jev for reply routing, spam and prompt-injection guards and other typed checks.

**Jev's role:** Jev routes replies and runs typed guard checks (spam, prompt injection, claim verification) before the chat model answers.

**Platform:** Telegram (self-hosted bot; source build)

**Product:** [github.com/alambertt/veritheo](https://github.com/alambertt/veritheo)

**Pricing / access:** Free source; no license file on the reviewed commit. You host the bot and pay for Telegram-side hosting and model/TypeSafe usage. Checked 2026-11-10. Source inspected; live app not run on the review host.

[Full Veritheo (Spanish theology Telegram bot with Jev guards and routing) guide](veritheo-telegram-bot.md) · [Source](https://github.com/alambertt/veritheo)

## QQ bots

### qqbot by Mist-wu (QQ group chat bot where Jev decides whether to speak and DeepSeek decides what to say)

`Open source` · `Free source build` · `BYOK`

A self-hosted QQ bot on NapCat. New group messages are batched and Jev gives the probability that the bot should join in; being @-mentioned or replied to lowers the bar but does not force a reply. DeepSeek writes the replies, describes images and stickers, and the bot keeps long-term memory of private chats. Chinese README.

**Jev's role:** Jev returns Noul probabilities for whether to reply to the current batch of messages; code applies the thresholds. Without a TypeSafe key the bot only speaks in private chats, on @, replies or when named.

**Platform:** Self-hosted Node.js bot for QQ via NapCat (OneBot v11 WebSocket).

**Product:** [github.com/Mist-wu/qqbot](https://github.com/Mist-wu/qqbot)

**Pricing / access:** Free source build; bring your own TypeSafe/provider key when live. Source inspected; live app not run on the review host.

[Full qqbot by Mist-wu (QQ group chat bot where Jev decides whether to speak and DeepSeek decides what to say) guide](qqbot-jev.md) · [Source](https://github.com/Mist-wu/qqbot)

## Before you get started

Each guide records supported platforms, setup, accounts and keys, data recipients, costs, limitations, and the version reviewed. Follow its launch or build path. Source availability does not imply a downloadable release or free inference, and an app listing does not certify production readiness.

For components to integrate into your own project, browse [tools and integrations](../tools/README.md). For a small offline introduction, try the repository's [teaching examples](../../../examples/README.md).

## List your app

Self-submissions are welcome, including open-source, closed-source, free, and paid apps. Provide a working product or source-build link, official pricing/access information, evidence of Jev use, and your affiliation. Apply the [source/pricing tags and disclosures](../../APP_TAGS.md). Closed-source listings must identify what could not be independently inspected; commercial listings must visibly identify paid access.

Follow [List a Jev-powered app](../../../CONTRIBUTING.md#list-a-jev-powered-app) and the [project-page template](../../PROJECT_TEMPLATE.md), or [open an app suggestion](https://github.com/AppitStudio/awesome-jev/issues/new?template=resource.yml). App pages live in this folder, one full page per app.

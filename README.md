# PayPerQ pricing: what you'll actually spend per month, the cheapest models worth using, and when a $20 subscription still wins

PayPerQ pricing has no plans to compare. There is no monthly fee at all: you top up a balance with as little as $0.10, pick a model, and every message is billed by its tokens at that model's own rate. PayPerQ (ppq.ai) is a pay-per-prompt AI aggregator that puts 359 text models alongside image, video and audio models behind one browser chat and one OpenAI-compatible API. Its price page puts the typical web app user at about $4.00 a month, with the average query costing 1.5¢, and the cheapest text models charging around $0.01 per 1M input tokens.

That makes this a different decision from picking between ChatGPT Plus and Claude Pro, and most comparison articles skip the parts that actually move the bill. This piece covers the two billing modes and the 56% gap between them, real model prices by tier, where the breakeven against a $20 subscription sits, and the fine print (credit IDs you can't recover, HTTP 429 errors, what the privacy enclave doesn't cover).

> **Quick picks**
> **Light users:** Claude Haiku 5.5 or GPT-6 Luna at $0.1055 input / $0.5275 output per 1M tokens (API rate). That works out to roughly 2,290 prompts per $1, so a $2 top-up covers a month of casual chatting.
> **Flagship work:** Claude Fable 5.2 or GPT-6.3 Astra at $8.44 / $42.20 per 1M tokens (API rate). You pay only when a prompt is sent, which suits people whose heavy sessions come in bursts.
> **Just testing:** a Free Model sits in the model menu and costs nothing, and the minimum top-up is $0.10.
>
> 👉 [Check PayPerQ's live price list and start with a $0.10 top-up](https://ppq.ai/invite/febae3ed)

## Two billing modes, and a 56% gap most reviews miss

Every model has two published price rows. The API rate applies when you call the OpenAI-compatible endpoint (`https://api.ppq.ai/v1`) or plug the key into tools like Claude Code and Cursor. The web app rate applies to browser chat, and it runs exactly 1.5625× the API rate on every model where both rates are published:

| Model | API: input / output ($/1M tokens) | Web app: input / output ($/1M tokens) |
| --- | --- | --- |
| Claude Fable 5.2 | $8.44 / $42.20 | $13.20 / $66.00 |
| Claude Opus 5.5 | $4.22 / $21.10 | $6.60 / $33.00 |
| Claude Sonnet 5.5 | $2.11 / $10.55 | $3.30 / $16.50 |
| Claude Haiku 5.5 | $0.1055 / $0.5275 | $0.165 / $0.825 |

Cache reads follow the same ratio, and so do audio models. Deepgram Nova 3 speech-to-text costs $0.0043 per minute on the API versus $0.006 per minute in the web app; ElevenLabs Flash v2.5 text-to-speech is $0.04 versus $0.066 per 1K characters. If you were ever going to touch the API anyway, the web app rate is a surcharge for convenience. If you only want the browser chat, treat the web app column as your real price.

👉 [Compare both rates for all 359 models on the full price list](https://ppq.ai/invite/febae3ed)

## What models actually cost, by tier

All prices below are API rates, in USD per 1M tokens, taken from PayPerQ's complete price list, which the site timestamps as "Prices fetched: Dec 13, 2026, 10:12 UTC." Treat them as a snapshot; rates move as models get revised. The "Prompts / $1" column is PayPerQ's own measured median, meaning how many typical queries one dollar buys on that model.

**Flagship tier** (these models carry 1M to 1.05M context windows):

| Model | Input | Output | Cache read | Prompts / $1 |
| --- | --- | --- | --- | --- |
| Claude Fable 5.2 | $8.44 | $42.20 | $0.211 | 9 |
| GPT-6.3 Astra | $8.44 | $42.20 | $0.422 | 40 |
| GPT-5.5 | $5.275 | $31.65 | $0.5275 | — |
| Claude Opus 5.5 | $4.22 | $21.10 | $0.211 | 18 |
| Gemini 4 Carbon | $4.22 | $21.10 | $0.211 | 25 |

**Mid tier:**

| Model | Input | Output | Cache read | Prompts / $1 |
| --- | --- | --- | --- | --- |
| Claude Sonnet 5.5 (1M ctx) | $2.11 | $10.55 | $0.1055 | 35 |
| GPT-6.2 Sol | $2.11 | $10.55 | — | — |
| Kimi K3.1 Pro | $2.11 | $10.55 | $0.211 | — |
| Grok 4.7 (500K ctx) | $2.11 | $6.33 | $0.5275 | — |
| GPT-6.1 Terra (1.05M ctx) | $1.055 | $5.275 | $0.05275 | 136 |
| GLM 5.4 | $1.477 | $4.642 | $0.2743 | — |

**Budget tier**, where the money barely moves:

| Model | Input | Output | Cache read | Prompts / $1 |
| --- | --- | --- | --- | --- |
| Claude Haiku 5.5 (1M ctx) | $0.1055 | $0.5275 | $0.01055 | 2,290 |
| GPT-6 Luna | $0.1055 | $0.5275 | $0.01055 | 2,248 |
| GPT-5.4 Nano (400K ctx) | $0.211 | $1.31875 | $0.0211 | 1,981 |
| Gemini 3.5 Flash Lite (1.05M ctx) | $0.3165 | $2.6375 | $0.03165 | 741 |
| DeepSeek V3.2 | $0.2954 | $0.4431 | $0.02954 | — |
| gpt-oss-120b (131K ctx) | $0.09495 | $0.3798 | — | 11,945 |

Two reads on these tables. First, the cache read column is the one long-conversation users should watch, because your input includes the whole chat history. Sonnet 5.5's cached input costs $0.1055 per 1M tokens, a twentieth of its $2.11 uncached rate, and Terra's cached input is $0.05275 against $1.055. Second, there's also an Auto Model with a 2M context window that routes each request to a suitable model at variable pricing, plus open-weight micro-models like gpt-oss-20b at $0.03165 / $0.13715 that cost pennies even under abuse.

## What $4 a month buys against a $20 subscription

At the official average of 1.5¢ per query, $20 buys about 1,333 queries. So if you send fewer than roughly 1,300 average-cost queries a month, pay-per-prompt comes out cheaper than any $20 plan, and the typical user profile PayPerQ publishes ($4/month) means spending a fifth of what a subscription costs. There's also no account-level rate limiting on PayPerQ's side, though individual models can still return HTTP 429 errors when their upstream providers throttle.

The honest flip side: heavy flagship use can outspend a subscription. At the web app rate, Claude Fable 5.2 output alone is $66 per 1M tokens, so an all-day, every-day habit of long flagship conversations can pass $20 in a month. A subscription caps your bill in exchange for capping your access to one vendor's models and rate-limiting you at peak times. Pick based on which constraint annoys you more.

## TEE models: paying extra for privacy, sometimes getting paid for it

Models with a `:tee` suffix run on confidential-computing GPUs, so the model provider can't read your prompt. On regular models, the provider sees the prompt content (without your identity), which is the enclave's main known limitation. The pricing on TEE variants is genuinely unpredictable, so check before assuming it's a privacy tax:

| Model | Standard (input / output) | TEE variant (input / output) |
| --- | --- | --- |
| Gemma 4 26B A4B | $0.0712125 / $0.2136375 | $0.03376 / $0.123435 (cheaper) |
| Inkling 2 Mini | $0.0633 / $0.2532 | $0.0254255 / $0.1018075 (cheaper) |
| DeepSeek Flash Latest | ~$0.02743 / $0.2743 | $0.3165 / $1.266 (10×+ more) |

Gemma 4 26B A4B and Inkling 2 Mini get cheaper under TEE, DeepSeek Flash Latest gets dramatically more expensive, and DeepSeek V4.1 Flash 1017's TEE variant costs exactly the same as its standard one. If privacy matters to you, the TEE row is sometimes the deal, not the markup.

## The fine print that changes the math

**Your credit ID is cash.** PayPerQ needs no account, no email, no phone number. Access is a credit ID, and whoever holds it can spend the balance; PayPerQ can't recover a lost one. Add a passkey or an email, Google or GitHub login as a way back in. One catch there: chats synced through a passkey are AES-256-GCM encrypted before they leave your browser, but the synced copy for email/Google/GitHub logins sits on PayPerQ's servers without end-to-end encryption. No account at all keeps chats in your browser only.

**The enclave has three documented gaps.** Text requests (web and API) are processed inside an AWS Nitro Enclave that neither PayPerQ staff nor AWS can log in to; PayPerQ's servers see only billing metadata like your credit ID, model, token counts and timestamps. But on most models the AI provider still reads your prompt, image, video and audio requests bypass the enclave entirely, and your IP address is visible at the network edge and stored with request records. The enclave code is open source and the web app verifies its attestation before sending, which is more verifiability than most services offer.

**Payment links to identity at exactly one point.** A card is tied to your credit ID at PayPerQ (never at the model provider). Bitcoin, Lightning or Monero break that link. Top-up credit is spendable balance rather than a refundable purchase, so size deposits to what you'll actually use and check the current terms for refund handling before loading up.

👉 [Set up a PayPerQ credit balance and pick your first model](https://ppq.ai/invite/febae3ed)

## Who should skip this pricing model

Three groups will be happier elsewhere. If you need a fixed, predictable monthly bill for budgeting, per-token pricing will always feel like a meter running. If audio and video are your main use, note that those models bill per generation or per minute (ElevenLabs Music Generator: $0.42 API / $0.50 web app per generation; Grok Realtime Voice: $0.05 per minute on both) and get none of the enclave protection. And teams that need invoiced enterprise billing or centralized spend controls won't find that here; the service is presented as an independent project with no published company entity, which matters for procurement even if it doesn't for personal use.

## Picking your setup

- **Occasional questions, curious about the whole catalog:** Free Model plus a $0.10–$2 top-up. Haiku 5.5 or GPT-6 Luna as your daily driver at ~2,290 prompts per $1.
- **Regular mixed use:** mid-tier models over the API, where rates are 36% lower than the web app, and lean on cached input for long chats. Sonnet 5.5 or GPT-6.1 Terra covers most serious work.
- **Sensitive text:** `:tee` variants of the budget models, a passkey for storage, crypto for payment.
- **Heavy daily flagship chatting on a strict budget:** a $20 subscription is the better fit, and pay-per-prompt would cost you more.

Before you fund anything, open the model's own page to confirm its live rate (prices get revised), and store your credit ID somewhere safe the moment it's generated, because there is no recovery flow. If that tradeoff works for you:

👉 [Start on PayPerQ with a $0.10 top-up and the Free Model](https://ppq.ai/invite/febae3ed)

# ReelAutopsy — Architecture & Engineering Case Study

**Live product:** [reelautopsy.com](https://www.reelautopsy.com/)
**Role:** Solo founder & full-stack developer — designed, built, and shipped end to end
**Status:** Live, in production, with paying customers

> The full source is closed (it's a live commercial product), but this repo documents the
> architecture, the technical decisions behind it, and why they were made — for anyone
> evaluating my engineering approach.

---

## What it does

ReelAutopsy is an AI-powered tool that analyzes Instagram Reels scripts and scores them
across 8 dimensions — hook strength, scroll risk, CTA effectiveness, pacing, and others —
giving creators structured, actionable feedback instead of a vague "looks good" from a
generic chatbot.

## The core problem

LLMs are good at generating opinions, bad at generating *consistent, structured* opinions.
Ask an LLM to score a script twice and you'll get differently shaped output both times —
different field names, different scales, sometimes prose where you expected a number. That's
unusable in a product that needs to render a UI and store comparable data over time.

The engineering problem, then, wasn't "call an LLM" — it was **guaranteeing structured,
validated output from an inherently unstructured system**, reliably, at production scale.

## Architecture

```
User submits script
      │
      ▼
Next.js API route (App Router)
      │
      ▼
Prompt construction (script + scoring rubric)
      │
      ▼
Gemini 2.5 Flash → raw model output
      │
      ▼
Zod schema validation ──── fails ────► retry / structured error path
      │
    passes
      │
      ▼
Validated, typed result → Prisma → Neon Postgres
      │
      ▼
Rendered scorecard (8 dimensions) → client
```

### AI scoring pipeline (Gemini 2.5 Flash + Zod)

- Defined a strict Zod schema for the expected output shape — 8 named dimensions, each with
  a numeric score and a short rationale string.
- The model's raw response is parsed against this schema before it ever reaches application
  code. If it fails validation, the pipeline treats that as a first-class failure mode (not
  an exception to swallow) — it retries with a tightened prompt rather than surfacing broken
  output to the user.
- This turns "the LLM said something" into "the LLM produced a typed object I can safely
  store, compare, and render" — which is what makes the product usable at all.

### Billing & webhooks

- Razorpay handles subscription billing.
- Webhooks are HMAC-verified before any billing state is trusted or written to the database —
  a webhook payload is treated as untrusted input until its signature is checked, not after.
- Example pattern (illustrative, not the production secret-handling code):

```ts
import crypto from "crypto";

function isValidWebhookSignature(rawBody: string, signature: string, secret: string) {
  const expected = crypto
    .createHmac("sha256", secret)
    .update(rawBody)
    .digest("hex");

  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(signature));
}
```

### Auth, data, and infra

- **Auth:** Google OAuth — kept the login surface minimal rather than building custom
  credential handling.
- **Data:** Prisma + Neon Postgres for typed, migration-safe schema management.
- **Caching/rate control:** Upstash Redis, to protect the Gemini API from being hit
  redundantly on repeat or near-duplicate submissions.
- **Email:** Resend, for transactional email (receipts, auth flows).
- **Deploy:** Vercel, with CI/CD on every push to main.

## Go-to-market

Built and launched solo, including the product decisions around it — targeted a content-led
strategy at US/UK creators across Twitter/X, Reddit, and creator communities, rather than
paid acquisition, to validate demand before spending on ads.

## What I'd do differently

- Add an async job queue for scoring instead of handling it inline in the API route — works
  fine at current volume, but would be the first bottleneck under real concurrent load.
- Add structured logging around Gemini failure/retry rates specifically, rather than generic
  error logging — that number is the single most important health metric for this product
  and currently requires manually checking logs.

## Stack summary

`Next.js (App Router)` · `React` · `TypeScript` · `Prisma` · `Neon Postgres` ·
`Gemini 2.5 Flash` · `Zod` · `Razorpay` · `Upstash Redis` · `Resend` · `Google OAuth` ·
`Vercel CI/CD`

---

**Contact:** [dixitsubham12@gmail.com](mailto:dixitsubham12@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/subham-dixit-9b00a0105/) ·
[GitHub](https://github.com/Subham2512)

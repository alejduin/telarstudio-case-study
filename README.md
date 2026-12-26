# Telar Studio: case study

**Phone photos of clothing in, catalog-ready product photography out.**

I built Telar Studio to solve a real problem for my wife. It grew into a complete
web app for small fashion boutiques: they upload casual photos of their garments,
an AI pipeline produces three professional shots of each one, and they review and
download the results from a private gallery.

[Live site](https://telarstudio.vercel.app) (in Spanish) · Status: live, preparing
for a pilot · Role: product, design and engineering

![A phone photo of a pink top and denim shorts on a green sheet, followed by two generated shots: a styled flat lay and a model wearing the outfit on a street](images/before-after.webp)

*Left: the original phone photo. Center and right: two generated results.*

> The application code is private. This repository explains the product, the
> architecture and the main engineering decisions.

## The problem

Small boutiques sell through Instagram and WhatsApp, where the photo does most of
the selling. A studio session for every new batch of clothing is slow and
expensive, so many garments end up photographed on a bed or on the floor.

The people using this work from a phone, often inside the store. That set three
rules for the product:

- **No accounts or passwords** for clients.
- **Designed for a 360 px screen first.**
- **The garment has to stay true to the original.** A beautiful photo of the wrong
  product is a failed result.

## The product

![Four mobile screens: landing page, sign-up form with plans, private gallery and before/after viewer](images/client-flow.webp)

1. The client chooses a plan and uploads one photo per garment.
2. The operator approves the order, so no AI cost is incurred by accident.
3. The pipeline generates three shots per garment.
4. The client receives a private link on WhatsApp, compares each result with the
   original, and approves it or asks for a change.
5. Previews are watermarked until the order is paid.

The operator runs everything from a dashboard that shows what needs attention,
including orders with missing photos.

![Operations dashboard listing orders with their status, photo count and payment](images/operations.webp)

*The gallery and dashboard screens use fictional data.*

## Architecture

```mermaid
flowchart LR
    C[Client's phone] --> A[Next.js app<br/>on Vercel]
    O[Operator] --> A
    A <--> S[(Supabase<br/>Postgres and private storage)]
    A -- "order approved" --> N[n8n workflow]
    N <--> V[Vertex AI<br/>Gemini]
    N -- "one callback per photo" --> A
    N -- "signed upload, one file at a time" --> S
```

| Area | Technology |
|---|---|
| Web app | Next.js (App Router), React, TypeScript, Tailwind CSS |
| Data | Supabase: Postgres, Storage, Auth for the operator |
| AI pipeline | n8n, Vertex AI (Gemini) |
| Image processing | sharp |
| Hosting | Vercel |

## Key decisions

| Decision | Why | Trade-off |
|---|---|---|
| A long random link opens the gallery, with an optional PIN | Clients get in with one tap from WhatsApp | The link is the credential, so it must be replaceable at any time |
| Generation runs outside the web app | It takes minutes, far longer than a web request should | Results arrive asynchronously and can arrive late, twice or not at all |
| A person approves each order | Every photo has a real generation cost | Adds a manual step, acceptable at pilot scale |
| Images stay in private storage | They belong to the client | Every view needs a short-lived signed URL |
| Payments are manual for now | Validates demand before building checkout | Does not scale past the pilot |

## Making an unreliable step reliable

Image generation fails in ordinary ways: rate limits, safety filters, timeouts.
The system is designed around that.

- **Failures stay small.** Each shot is tracked separately. If one of three fails,
  the other two are delivered and only the missing one is generated again.
- **Repeated callbacks are harmless.** A database constraint allows one result per
  garment and shot, so a duplicate delivery cannot create a duplicate photo.
- **Every failure leaves a reason.** Errors are stored with the order, where the
  operator can see them and retry.

## Two problems worth telling

### The build was green and production was down

An order got stuck, and the endpoint that receives results was returning a 500 to
every request. The same build worked locally.

My first two explanations, a timeout and a configuration change, were plausible
and wrong. Instead of trying a third, I made the endpoint record its own error.
The answer came on the next attempt: a native library used by `sharp` had not been
included in the deployment, because the bundler follows JavaScript imports and
cannot see a library loaded at runtime.

The fix was a few lines of configuration. I also changed the endpoint to load the
image library only when it needs it, so a similar fault now costs one photo
instead of the whole route.

**What I took from it:** after two failed guesses, stop guessing and add
instrumentation.

### Better images did not fit through the door

Results originally traveled inside the callback request. At higher resolution they
exceeded the platform's 4.5 MB request limit and every upload was rejected.

Now the workflow asks the app for a signed URL and uploads each image straight to
storage. The callback carries only a reference. This removed the size limit and
kept permissions narrow: the workflow can write one specific file and never holds
the database's administrative key.

## Privacy and security

- Row-level security on every table, and no direct database access from the browser.
- PINs stored as hashes, with a limited number of attempts.
- Webhooks authenticated with a shared secret, and all input validated.
- Client photos and data deleted automatically 90 days after delivery.

## What I learned

- **Test with real photos early.** Two test runs with real photos exposed problems
  that no synthetic test had found.
- **Check fidelity, not just beauty.** One generated image showed a back design
  that the real garment did not have. It looked great and was unusable.
- **Partial success needs its own design.** "Done" and "done, with one photo
  missing" once looked identical on the dashboard.

## What comes next

A pilot with a small group of boutiques, to validate color fidelity, pricing and
turnaround with real orders. Online payments come after that.

---

Built by [Jhony Alejandro Hernández Duin](https://github.com/alejduin), using Claude Code as a
development assistant.

© 2026 Jhony Alejandro Hernández Duin. All rights reserved. The text and images in this repository
may not be reused without permission.

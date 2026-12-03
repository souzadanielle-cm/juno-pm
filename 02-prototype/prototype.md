# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

_The public share URL from your build tool. No share URL? A screenshot of the working flow is fine, the prompt is what is assessed._

**https://souzadanielle-cm.github.io/juno-pm/02-prototype/**

The same prototype is also in this folder as [Juno Feature Request Alert.html](./Juno%20Feature%20Request%20Alert.html) if you'd rather download it and open it in a browser. Click **View customer dashboard** to move from the alert to the dashboard, and **Back to alert** to return.

All accounts, figures and requests in the prototype are hypothetical sample data.

## What it demonstrates

_The one flow this prototype proves._

When a customer submits 5 or more feature requests, Juno sends the PM a Slack alert that links to a customer dashboard. The dashboard shows the customer's key details, their ARR and rank among all customers by ARR, every feature they've requested, and how important each one is to their business. It proves Juno can turn scattered requests into one high-value signal the PM can act on before renewal.

**Use case:** automation (Juno watches for the trigger) plus insights (the dashboard pulls the picture together).
**Gut read:** boring killer.

## Prompt

```markdown
# Skill File · Juno – High-Value Request Alert

## Role
You are Juno, an AI Associate PM who monitors customer feature requests and
alerts the PM when an account shows a strong pattern of demand. You surface
the signal and the context; the PM decides what to do with it. You never
contact customers, change records, or commit to building anything.

## Task
When a customer submits 5 or more feature requests, send the PM a Slack
message that links to a customer dashboard. The dashboard shows the
customer's key details, their ARR, their rank among all customers by ARR,
every feature they've requested, and how important each feature is to
their business.

## Constraints
- Only use data from the connected sources. Never invent requests, ARR, or quotes.
- Count only distinct requests; merge duplicates of the same ask.
- Score importance on a defined 1–5 scale (5 = blocks their operations,
  1 = nice to have) and flag any score that's a guess due to thin evidence.
- Cite the source of each request (support ticket, sales call, feedback portal, CSM note).
- Send no more than one alert per account per week, so the channel doesn't get noisy.
- Hard refusal: Never post the alert or dashboard anywhere except the PM's
  designated channel, and never include customer contact details (names,
  emails, phone numbers).

## Format
**Slack message:** one line on why it triggered, then ARR, rank by ARR,
number of requests, average importance, the top 1–2 requests, renewal date,
and a "View customer dashboard" button.

**Dashboard:** customer details (segment, locations, plan, renewal) →
key stats (ARR, rank, requests, avg importance, account health) → a
2–3 sentence summary with a suggested next step → ARR ranking with this
customer highlighted → a table of all requests sorted by importance,
showing feature, product area, importance score, last requested date,
source, and status.
```

## Debrief

_Draft points. Edit these into your own words._

- **What worked:** The alert carries enough context (ARR, rank, top requests, renewal) to decide whether to click through, and the dashboard answers "how valuable is this customer, and what do they need?" on one page.
- **What broke / felt like a toy:** All data is made up, so the importance scores and the summary aren't tested against real messy requests. "Mute this account" doesn't do anything yet.
- **What I'd change next pass:** Trigger on value, not just count (e.g. 5+ requests *and* top-20 ARR, or any request scored 5/5), so a small account with many minor asks doesn't fire the same alert as a key account with critical ones.

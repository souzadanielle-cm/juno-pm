# Harness Sketch

Describe Juno's role and task: Juno alerts the PM in Slack when a customer reaches 5+ feature requests and links to a customer page showing their ARR, ARR rank, every request, and how important each is to their business.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
- Feature requests from Slack threads, support tickets, and the feedback portal
- Sales pipeline / CRM for ARR, renewal date, and rank by ARR
- Product roadmap, to show each request's status (planned, under review, not planned)

## 02 · Tools
Read: Slack, support tickets, feedback portal, CRM, roadmap
Write: send a Slack alert to the PM's channel; create/update the customer page

## 03 · Loop
One pass each time a customer crosses the 5-request threshold. If a source fails or data is missing (e.g. no ARR), retry once, then send the alert with the gap flagged instead of guessing.

## 04 · Memory
- Customer page, updated with each new request
- Running request count per customer, with duplicates merged
- Alert history, so the same customer isn't alerted twice in a week

## 05 · Permissions
- Without asking: read all sources, create/update the customer page, send
  the alert to the PM's channel
- Needs PM approval: sharing the page outside the product team
- Never: contact customers, edit CRM or ticket records, change the roadmap,  include customer contact details

## 06 · Verification
Before this ships, a sample of alerts must pass:
- Request count matches the raw sources (no duplicates, nothing missed)
- ARR and rank match the CRM
- Every request on the page links back to its source
- No alert fires for a customer under 5 requests

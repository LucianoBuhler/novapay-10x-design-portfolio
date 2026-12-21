# NovaPay — Three Architectures to Grow 10× and a Cost Model on AWS, with AI Agents

**Role:** Cloud Architect

Hands-on project based on a real-world fintech scenario: three architecture options for a payments platform,
deployed in my own AWS account, to grow ten times, designed and priced by directing a team of AI agents
(Claude Code).

| (a) Keep the legacy server, bigger | (b) Retire it: serverless payouts | (c) (b) + a second region |
|---|---|---|
| ![a](design-a.en.png) | ![b](design-b.en.png) | ![c](design-c.en.png) |

## The problem
The CTO (the stakeholder in this scenario) expected ten times more merchants and asked for priced options, in a
one-page brief. Every merchant payout depended on a single legacy server: the serverless core scales on its own,
that server does not.

## What I did
- Turned the CTO's brief into a spec in the repository, had the agent return the open questions, and wrote
  "done when" checks that I could verify.
- Made "read the brief first" a team rule in `CLAUDE.md`.
- Directed the `cloud-architect` agent to design and draw three options as code, side by side, read-only.
- Directed the `cost-analyst` agent to price each option at today's size and at 10× with the AWS Price List,
  every unit price with its source and every assumption written down; I challenged a number and checked it myself.
- Wrote a decision record (ADR, status "proposed") and a one-page recommendation for the CTO.
- Turned the procedure into a reusable skill, `/design-option`, and proved it repeats on a fourth option.

## Results
| Option | $/month at 1× | $/month at 10× | What it gives up |
|---|---|---|---|
| (a) Keep the legacy server, bigger | $90.68 | $859.20 | Still a single point of failure, and it can't finish payouts by 22:00 at 10× (about a 6-hour run) |
| (b) Retire it: serverless payouts | $89.41 | $859.08 | No second region for Checkout; the job must be rewritten and cut over without paying twice |
| (c) (b) + a second region | $95.73 | $922.24 | +$63.16/month at 10×; two regions writing the same payment, and the payment POST doesn't fail over on its own |

All three stay under the $3,000/month ceiling at 10×. Prices from the AWS Price List, us-east-1, no free tier.

![Monthly cost of each option at 1× and 10×](cost-chart.png)

- **Recommendation:** option (b), the only cheap option that pays every merchant by 22:00 (about 16 minutes at
  10×), the cheapest at 10×, and it removes the single point of failure. Recorded in an ADR with what we give up;
  the decision stays with the CTO.
- **A reusable skill:** `/design-option` designs, draws, prices at 1× and 10×, and adds a new option to the
  decision record, the same way every time.

## Evidence
| What it shows | Screenshot |
|---|---|
| The brief and the "done when" checks | ![brief](01-brief-do-when.png) |
| The price table at 1× and 10× | ![prices](03-prices.png) |
| The decision record | ![adr](04-adr.png) |
| The one-pager for the CTO | ![one-pager](05-one-pager.png) |
| The skill | ![skill](06-skill.png) |

## How it works
1. The CTO's brief lives in the repository as a spec, with "done when" checks.
2. The agents read the brief first (a rule in `CLAUDE.md`), then design, draw and price, read-only.
3. I review each plan, challenge the numbers and approve.
4. The decision record and the one-pager go to the CTO; the procedure is saved as a skill.

## What I learned
- **The fundamentals still decide the outcome.** Old engineering practices are alive in the AI era: the quality of work with agents, skills, specs and rules depends on them.
- **Good skills and rules come from a sound process, not from adopting AI blindly.**
- **Strategic decisions are still a human responsibility.** The agents designed and priced the options; the decision stays with the CTO.

## Technologies
AWS (Lambda, API Gateway, DynamoDB, EventBridge Scheduler, CloudFront, EC2, Price List) · Python `diagrams` ·
Claude Code skills · AI agents · Git/GitHub

---
Luciano Buhler · [https://www.linkedin.com/in/luciano-buhler/]

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).

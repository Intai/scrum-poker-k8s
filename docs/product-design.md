# Product Design Documentation — Index

This is the entry point for Scrum Poker's product design documentation. The docs define what the product is trying to be, who it serves, and how we will know it is working.

## Why this doc set exists

This doc set is the source of truth for Scrum Poker's product behaviour and intent. Implementation — code, tests, accessibility checks — derives from the decisions recorded here. When behaviour is ambiguous, the doc set decides.

It articulates a north star and principles that make future product decisions cheaper.

## How these documents relate to each other

```
          product-vision.md
                 |
                 v
            personas.md
                 |
                 v
          user-journeys.md
                 |
                 v
            metrics.md
```

- `product-vision.md` — the north star and the principles everything else must be consistent with.
- `personas.md` — the four people the product has to serve.
- `user-journeys.md` — four end-to-end journeys showing where the flows succeed and where they hurt.
- `metrics.md` — how we will know any of this worked.

## Where each reader should start

**Product manager:** Read `product-vision.md`, skim `personas.md`, then read `metrics.md`. Come back to `user-journeys.md` when you need to ground a decision in a specific flow.

**Designer (new to the product):** Read `product-vision.md`, then `personas.md`, then `user-journeys.md`. That will give you the shape of the product before you look at any screen.

**Designer (working on a specific area):** Start from `user-journeys.md` to find the flows your area touches. Check that what you are proposing does not contradict `product-vision.md`.

**Engineer:** `product-vision.md` for non-goals and principles. `user-journeys.md` to understand the user context around the code you are touching.

**Accessibility reviewer:** `personas.md` has an Accessibility-dependent Participant persona grounded in accessibility requirements. `product-vision.md` principle 6 (accessibility is correctness) is the non-negotiable.

**Stakeholder asking "why is this a priority":** `metrics.md` shows which outcome each principle maps to. `product-vision.md` explains the non-goals.

## Scope boundaries

These documents cover product design strategy only. They do not prescribe:

- Component implementation, Tailwind classes, or React structure.
- Infrastructure, deployment, or database design.
- Business model, pricing, or go-to-market.

## Writing standard

- Opinionated. A product designer's job is to make calls and defend the tradeoff. Hedged language is a bug here.
- Every claim is self-contained and decides the behaviour. If two docs disagree, reconcile them — don't leave ambiguity for implementation to resolve.
- No emoji except the dice indicator, which already carries product meaning.

## Maintenance

This doc set should be revisited when accessibility requirements change, when a new persona emerges from user research, or when principles in `product-vision.md` are challenged by new evidence. Anything older than two quarters without revision should be considered suspect.

## Document map (one line each)

| File | Purpose | Primary audience |
|---|---|---|
| `product-design.md` | Index and how-to-read guide | Everyone, first read |
| `product-vision.md` | North star, principles, non-goals | PM, Design, Eng leadership |
| `personas.md` | Four personas the product must serve | Design, PM |
| `user-journeys.md` | Four end-to-end journeys | Design, PM, QA |
| `metrics.md` | Outcome metrics per principle | PM, Data, Design |


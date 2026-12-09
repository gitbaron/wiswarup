# 0001 · First scope for Vishwaroop

Status: draft, for Sharad to push back on
Date: 2026-12-09

Anything marked **(guess)** is my assumption, not something Sharad has said. Those are the first things to confirm or kill.

## The problem

Feeds learn what you like and give you more of it. Over time your picture of the world narrows to the shape of your interests, and the stuff outside it stops existing for you.

The tools that try to show "the whole world" go the other way. World Monitor puts hundreds of feeds, layers and panels on one dashboard, God's Eye View puts every plane, ship and satellite on a globe. Both are impressive and both assume you already want to look at everything. A person who mostly follows, say, cricket and Indian tech startups has no way in.

Nothing meets you where you are and then walks you out.

## What Vishwaroop is

A guided widening. You pick a handful of interests, Vishwaroop starts with stories inside them, then keeps offering a next step that's a little further from home: the same story told by another country's press, a related story from somewhere you never look, the people on the other end of the thing you care about. You choose whether to take each step.

It does not try to tell you what's true or argue you out of anything. It shows you that other people are living a different version of the same events, and lets that do the work.

## Who it's for

**(guess)** First user is Sharad. Design for one curious person who knows their feed is narrow and wants out, not for analysts, OSINT people or newsrooms who already have World Monitor.

Later, maybe: people who'd never go looking for a world dashboard but would try something that starts from their own interests. That's a much harder audience and shouldn't drive MVP choices.

## Principles

1. **Ease in, don't ambush.** Research on forced exposure is not encouraging, Bail et al. (PNAS, 2018) paid Twitter users to follow accounts from the other side and many became *more* polarized. So steps are small, optional, and start close to home.
2. **Show, don't preach.** "Here's how this looks from Lagos" not "you're wrong about this". No scores telling the user how biased they are.
3. **Alternate reality is a framing, not a truth claim.** Showing a state outlet's version of a story is not endorsing it. Every source carries visible context: country, ownership, credibility tier, known propaganda risk.
4. **Credibility is shown, not hidden.** AI summaries and framing labels can be confidently wrong. Every label points at the quoted text it came from, so the user can check it in one tap.
5. **Your interests are sensitive, keep them local.** A list of someone's interests and biases is exactly the data that shouldn't leave their machine. Default to local-first, no account, no telemetry. (World Monitor sends a lot back to its maintainer's servers, that's the anti-pattern.)
6. **Not built for engagement.** No streaks, no infinite scroll. A good session might be ten minutes and three steps.

## Core loop

```
pick interests ──> home view (stories inside your interests)
                        │
                        ▼
                 open a story
                        │
                        ▼
          "another view" doors on every story:
            · same story, other countries' press
            · nearby story you'd never see
            · who's affected on the other side
            · the numbers behind it (base rates)
                        │
            take a step (or don't)
                        │
                        ▼
      your map grows: where your attention has been,
      and the obvious blank spots
                        │
                        ▼
        next session starts a little wider
```

The "map" is the payoff. Over a few weeks you can literally see your world getting bigger, and the empty regions on it are an invitation, not a scolding.

## MVP scope

What a first usable version has, and nothing more:

- **Onboarding**: pick 3 to 5 interests from ~30 tags, plus a home country. No account. **(guess)** Don't ask for political stances at MVP, interests alone are enough to start and asking for beliefs up front feels like a quiz.
- **Sources**: a hand-curated list of ~60 to 100 outlets across ~20 countries, each with country, language, ownership type and a credibility tier. Can seed this from public feed lists, World Monitor's included, as data not code.
- **Story clustering**: pull feeds, group articles about the same event across outlets. Embeddings plus a time window is probably enough.
- **Perspective card**: for one story, show how outlets from different countries headline and frame it, with a short framing label (favorable, neutral, critical, hostile, like World Monitor uses) and the quote that justifies each label.
- **Step out**: one or two suggested next steps per story, each a small move away from the user's interests or geography.
- **Attention map**: a simple world map (2D is fine) shading where the user's reading came from and what it was about.
- **Local storage only**: everything about the user lives in the browser or on disk.

## Non-goals for now

- Live tracking of planes, ships, satellites, cameras (God's Eye View's thing, cool but not this project)
- Alerts, risk scores, market data, OSINT tooling (World Monitor's thing)
- A 3D cinematic globe **(guess)**, nice later, heavy now. Revisit once the loop works.
- Accounts, sync, social, sharing
- Fact-checking or declaring which version is "right"
- Mobile apps
- Making money

## What to borrow, what not to

| From | Borrow | Don't |
|---|---|---|
| World Monitor (AGPL-3.0) | The Media Perspective idea: same story grouped by outlet country, with framing labels and propaganda-risk tags. Focus mode (scope by country and time window). The "happy news" variant as proof a softer lens works. Its public feed lists as a starting data set. | Its code. AGPL means a hosted fork has to publish its source, and the codebase is huge. Reimplement the idea, don't copy files. |
| God's Eye View (MIT) | Director Mode guided tours, a good model for "walk me through this region". The voice agent idea for later. Local-first setup. | The real-time sensor layers, they pull toward spectacle rather than understanding. |

See [decisions/0001-build-fresh.md](../decisions/0001-build-fresh.md).

## Risks

- **Framing labels are wrong a lot.** LLMs will misread sarcasm, translation and context. Mitigation: always show the evidence quote, let the user flag a label, keep a small eval set (World Monitor has a `docs/research/media-framing-eval` worth reading for method).
- **"Alternate reality" becomes a misinformation pipe.** Showing a state propaganda outlet's take next to a wire service can launder it. Mitigation: credibility tier and ownership always visible, propaganda-risk sources clearly marked, never presented alone.
- **Backfire.** Per the principle above, too much too fast hardens views. Pace is the user's.
- **Language.** The most different perspectives are often not in English. Translation quality will shape what "the other side" sounds like. **(guess)** Start with English-language outlets from many countries, add translated sources in a later phase.
- **Feed terms of use.** Some outlets don't allow republishing. Show headlines and short excerpts with links out, not full text.
- **Cost.** Clustering and labelling every story with an LLM adds up. Cache hard, label only stories someone opens.

## Open questions for Sharad

1. Is the first user you, or do you want strangers using it early? It changes how much polish onboarding needs.
2. Interests only, or should users also state where they stand on things (the "biases" part)? Stating stances makes the "alternate reality" sharper but is more invasive.
3. Which axes of "other" matter most to you: geography, politics, class, religion, generation? Geography is easiest to build first since outlets map cleanly to countries.
4. How central is the globe? Core experience, or garnish once the loop works?
5. Local LLM (private, slower, weaker) or an API (better labels, data leaves the machine)?
6. What does success look like after a month of use? A feeling, a number, a changed mind?
7. Name: the repo is `wiswarup`, the project is Vishwaroop. Keep both, or align them?

## Rough phases

Detailed road mapping goes in [road-mapping/](../road-mapping/), but roughly:

0. **Scoping** (now): settle the open questions above.
1. **Spike**: a script that pulls ~50 feeds, clusters one day of stories and prints a perspective card for a chosen story. Proves the hard part is feasible before any UI.
2. **MVP**: onboarding, home view, perspective cards, step-out suggestions, attention map, local storage.
3. **Wider**: guided tours, translated sources, maybe the globe.

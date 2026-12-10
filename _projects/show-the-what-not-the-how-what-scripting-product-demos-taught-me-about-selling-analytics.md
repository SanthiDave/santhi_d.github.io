---
title: >-
  Show the What, Not the How: What Scripting Product Demos Taught Me About
  Selling Analytics
category: technical
summary: >-
  At a glance

  Role: Planned, scripted and recorded product demo videos. Designed and
  developed some of the apps myself (frontend, backend and solution design) and
  implemented some for clients in production; my team members built the others.

  Scope: 25+ demo videos for forecasting, planning and sales analytics apps,
  each about two to four minutes. The apps range from proofs of concept on
  synthetic data to solutions running in production on client data.

  Used in: the company website, social media, prospect email outreach, client
  presentations (followed by live app demos) and investor pitches.

  Outcome: greater product visibility, more inbound inquiries and a reusable
  playbook for every new demo.
date: 2026-12-10
featured: false
---
A product demo video looks like a marketing asset. In practice, it is a set of decisions about disclosure, credibility and commitment, made in public and hard to take back. Across these demos, the hard questions were rarely about production. They were about what to reveal, what to claim and what the video was really for.

## How each demo comes together

1. **Understand the app.** Whether I built it or a teammate did, I work through the live app screen by screen, noting what each view answers.
2. **Frame the story.** Who owns the decision, what it costs to leave unsolved, and the one moment where the app changes a decision.
3. **Script against the screen.** On-screen actions, narration and notes for the editor sit side by side, followed by an accuracy check and an IP check.
4. **Rehearse on the live app** to check every number and click.
5. **Record and edit** with the graphics team, who produce the full video and the shorter cuts.

## 1. Generate demand without publishing the blueprint

A public video has to create demand for a capability without teaching a competitor how to rebuild it. 

The principle I now apply to every script is to **show outputs, decisions and business value, and hide inputs and mechanics.** Forecasts, confidence ranges, recommendations and simulations go on screen. Model choices, input variables, weightings, decision thresholds, data sources and configuration screens don't. Capabilities are named at headline level only.

Two tests decide each line. **Could a competent analyst rebuild the logic from it?** If so, cut it back to the outcome. **Could a buyer repeat the value to their own leadership?** If not, it needs more business framing.

The opposite failure is just as real. Too much secrecy turns the product into a black box, and buyers in finance and supply chain discount black boxes heavily. So a few credibility signals stay in deliberately: a confidence level, one headline backtest result, and a visible point where a person makes the final call. Rigour should be evident even when the method isn't.

It also helps to treat the video as the first stage of staged disclosure. The video builds awareness, a live demo deepens interest, and the architecture conversation happens under NDA. Seen that way, an unanswered "how does it know?" is a feature, not a gap. It is the question that turns into a meeting, which is why each video ends on "what would this look like on your data?" rather than a summary.

## 2. Assume the surface will be copied

With today's AI tools, anyone can watch a demo and build something that looks like it in a day or two: the screens, the charts, even a plausible forecasting model running on its own synthetic data. It is safest to treat the interface and the general idea as public the moment a video goes out.

Having built and deployed some of these apps, I know where the effort really goes, and very little of it is visible in a video. What a video cannot hand over is what actually makes the product work for a client:

- **Accuracy on real data.** A copycat model that looks good on its own synthetic data falls apart on a client's messy history. The tuning, the validation and the times a simpler model was chosen over a fancier one are invisible on screen.
- **Domain judgement.** What to forecast, which decisions matter and how to frame confidence for a buyer all come from the client conversations behind the app.
- **Integration and delivery.** Connecting to the client's systems, cleaning their data and getting buyers to trust and use the output is most of the real work.
- **Track record.** "We've done this for companies like yours" can't be cloned.

So the moat was never in the video, and that is fine: its job is to make the right buyer call. But the IP check matters more now, not less, because exact rules and thresholds are precisely what an AI tool needs to turn a lookalike into a working copy. Positioning should sell the outcome on the buyer's own data, which is far harder to clone than a dashboard. And speed is the real defence: by the time someone copies one app, the next should already be in market.

## 3. Sample data is a liability unless you reframe it

Prospects are not buying the sample company's results. Interpreting those numbers spends runtime on analysis nobody asked for, and invites scrutiny of figures that were never meant to be scrutinised.

The more useful move is to frame each screen around what it would reveal in the viewer's own business: "this tells you whether your revenue depends on one product line or is spread across many." Sample numbers appear only as brief illustrations. The one exception is a single "aha" moment, where the app visibly changes a decision and the numbers are walked through in full. In one forecasting demo, that was a simulation in which a cautious, intuition-led plan cost noticeably more than following the model. One moment like that carries the video. Several compete with each other.

Synthetic data is also an IP control. Labels need the same scrub as the numbers, because a region plus an industry can identify a client as surely as a name.

## 4. Create urgency without inventing it

The problem statement is where demand is created, and where credibility is most easily lost. A one-line setup leaves the viewer with no reason to care about the screens that follow, so after the first recordings I gave it about a minute, structured around who owns the decision, how it is handled today, what it costs to leave unsolved and what a solution must do.

The constraint that keeps this honest is simple: describe widely recognised practice, but never invent statistics. A plausible but unsupported figure is exactly what a sceptical buyer remembers.

## 5. Every claim in a demo is a pre-sales commitment

What a video shows becomes what prospects expect in scope. So every capability mentioned has to be visible in the app, and every claim has to trace back to something on screen. That means no "AI-powered" where there is no AI, and no talk of margin where there is no cost data.

Holding scripts to that standard had a side effect I came to rely on: rehearsal became a quality pass on the product itself. It surfaced figures that disagreed between screens, typos, a partial first month that produced a misleading growth spike, and in-app explanatory text that gave away more logic than intended. Some of those became fixes for the product team. Others became deliberate choices about what stays off camera. Either way, it is far cheaper to find them in rehearsal than in a prospect's question.

## 6. Design the production workflow around the people in it

I use two complementary ways of working with the graphics team. A shared narration script gives the editor the story, scene order and key messages up front, so the edit can be planned before recording. Recording live in a video meeting, with the editor attending and instructions spoken as short asides, ties direction to the exact moment on screen, such as a chart worth highlighting or a figure that should stay unreadable. Both rely on on-screen actions simple enough to repeat, with every scene noting how to get back to its starting state so a retake is cheap.

The bigger lesson was about direction. My early scripts and asides specified visual treatment in detail. Later ones flagged only intent: what must not be missed and what must not be shown. Giving the editor the outcome rather than the method produced better videos and fewer revisions. It is the same principle as the IP rule, applied inside the team.

## 7. Codify the judgement so it compounds

After each video, I folded the decisions into a written playbook: the problem structure, the screen pattern, the accuracy rules and the IP check. A video is short-lived. The playbook behind it lasts much longer.

## What it delivered

Because the videos run across the full funnel, from first awareness to investor pitches, they have raised the products' visibility, brought in inquiries and given sales conversations a stronger starting point, often leading into a live demo of the app.

If you are responsible for taking a technical B2B product to market, I hope this saves you a few of those versions.
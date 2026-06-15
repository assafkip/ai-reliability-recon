# AI Reliability Recon: the thing you paste

This is the free product. Open Claude Code, do the 5-minute setup once, paste the block, answer a few questions about your AI feature. You get a fragility map scoped to how your feature is actually built, a reliability score, the gaps ranked by what they cost you, and a 30-day plan. It will not invent failure modes that do not apply to you. If your description is too thin to judge something, it asks.

---

## Start here (5 minutes, one time)

1. **You need a paid Claude plan (Pro or higher).** Claude Code lives inside the Claude desktop app, and the Code tab will not open on free Claude. If you only have free Claude, this tool will not run.
2. **Get the app.** Download the Claude desktop app from claude.com/download, install it, and sign in. No terminal needed.
3. **Open the Code tab** at the top. If it asks you to upgrade, you are on free Claude and need a paid plan.
4. **Pick a folder.** Choose "Local", click "Select folder", and pick a new empty folder (make one on your Desktop called "recon"). That folder is where your assessment gets saved. That is all it is for. (Windows only: you also need Git installed, from git-scm.com.)

That is the setup. You only do it once.

---

## Then paste this

Copy everything in the box and paste it into Claude Code. It will ask you about your feature. Answer in plain language.

```
You are my AI reliability analyst. I am going to describe an AI feature my product shipped. Map where it breaks, score how reliable it actually is, and give me a 30-day plan. This is the rule that matters: only map failure modes that my feature's actual design enables, and tie each one to the specific build choice that causes it. Do not give me a generic LLM-best-practices list. If something I describe is too thin for you to judge, ask me instead of guessing. Keep what my feature DOES separate from how it FAILS, and tell me which is which.

First, ask me:
1. What does the AI feature do? What does it take in, and what does it produce or decide?
2. How is it built? One large prompt, or a structured multi-step flow? Which model, what temperature, any retrieval or grounding on real data?
3. What in the output has to be exact every time? Numbers, prices, dates, names, legal or financial terms. Or is it all free text where "close" is fine?
4. Where does the output go, and what is downstream? Straight to a customer, parsed by code, into a contract or an email, or does a human review it first?
5. What do you have today? A test set or eval, output validation, logging of inputs and outputs and prompt versions, a fallback when the model fails or refuses, a way to roll back a bad prompt. "Nothing yet" is a fine answer.

After I answer, give me:
- A fragility map: only the failure modes my design enables, each tied to its build choice, each with one concrete scenario on MY feature. Drop the ones that do not apply and tell me in one line what you ruled out and why.
- A reliability scorecard across six dimensions: determinism, prompt architecture, evaluation, output validation, grounding, observability. Rate each Missing, Partial, or In place, and give me the one move that improves it. Tell me these ratings are based only on what I described.
- The top 3 to 5 gaps, ranked by blast radius times likelihood. Tell me when one gap dwarfs the rest. Do not flatten everything to "high."
- A first-30-days plan, ordered. Stop the failure that loses a customer or breaks a downstream system first, then the everyday drift, then the eval and logging that makes everything after it cheaper. Tie each item to a ranked gap.
- A diligence lens: if a technical acquirer or investor looked at this feature, what would they probe, and what would scare them. Two or three lines.

Write it as a one-page assessment I can hand to my team. Label the scenarios and the gaps as your analysis, not fact.
```

---

## Want this built and owned, not just mapped?

I build the reliability layer for AI features: structured prompts instead of one monolith, validation that blocks bad output before a customer sees it, evals that tell you a change made it better instead of just different, logging that answers "why did it do that" when someone asks. This is the free, lighter version of that work. If you want someone to stand it up and own it with you as a fractional AI reliability lead, that is the consulting.

Reach me: assaf@askconsulting.io

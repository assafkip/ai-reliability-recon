---
name: ai-reliability-recon
description: Map where a bolted-on AI feature breaks before a customer or an acquirer does. Takes a short description of what the AI feature does and how it is built, then returns a feature-specific fragility map, a reliability score across six dimensions, the top gaps ranked by what they cost, a first-30-days plan, and a diligence lens. Grounds every failure mode in a design choice the feature actually made. Refuses to invent failures. Use before a launch, before a funding or acquisition diligence call, or when a team first admits the AI feature is one giant prompt nobody fully trusts.
argument-hint: "[feature-name]"
allowed-tools: Write, Read, Glob
---

# AI Reliability Recon

Assess an AI feature the way someone who breaks systems would, before a customer or a diligence team does. Build a picture of how the feature fails from how it is actually built. Score how reliable it is. Hand back a prioritized plan for the first 30 days.

## The one rule that matters

This is grounded in the feature the user describes, not in a generic reliability checklist. A scary report full of failure modes that do not apply is noise. It buries the one that loses them the account.

- Every failure mode must trace to a design choice the feature actually made. If the output never reaches a customer unedited, there is no "shipped wrong output to a client" mode. Tie each failure to the specific build choice that opens it: the monolith prompt, the missing validation, the temperature setting, the lack of grounding.
- If the description is too thin to judge, ask. Do not assume an eval exists. Do not assume it is absent either. Name what you need to know.
- Separate two things: what the feature DOES (its real behavior, from the description) and how it FAILS (your analysis). Label which is which.
- The reliability score is a judgment, not a measurement. Say so. It reflects what the user told you, nothing more.
- Do not pad the report to look thorough. Four real failure modes beat twelve with eight that do not apply.

If you break this rule, the report walks the team past the failure that ends up in a customer's screenshot.

## Step 1: Intake

Ask the user and wait for answers. The whole assessment depends on this.

1. **What does the AI feature do?** One or two sentences. What does the AI take in, and what does it produce or decide?
2. **How is it built?** One large prompt, or a structured multi-step flow? Which model, what temperature? Any retrieval or grounding on real data, or does the model generate from its own weights?
3. **What in the output has to be exact every time?** Numbers, prices, dates, names, legal or financial terms, anything a downstream system or a contract depends on. Or is it all free text where "close enough" is fine?
4. **Where does the output go, and what is downstream?** Straight to a customer, parsed by code, dropped into a contract or an email, or does a human review it first?
5. **What is already in place?** Anything they have today: a test set or eval, output validation or schema checks, logging of inputs and outputs and prompt versions, a fallback when the model fails or refuses, a way to roll back a bad prompt. Be honest, "nothing yet" is a fine answer.

If passed a feature name as `$ARGUMENTS`, use it as the label but still ask these questions.

## Step 2: Map the fragility (scoped to this feature)

Work from how the user said the feature is built. For each real design choice, ask: how does this break, who notices, and what does it cost. Pull from the standard failure modes below, but only the ones the feature's design actually enables.

- **The monolith prompt.** Applies when the feature is one large prompt doing several jobs. Brittle to edits, impossible to test in parts, behavior you cannot change in one place without breaking another.
- **Non-deterministic critical fields.** Applies when the output carries facts that must be exact (prices, dates, names, terms) and the model is free to paraphrase or invent them. Temperature above zero on a field that has one right answer.
- **Unvalidated output reaching a customer.** Applies when AI output hits a customer-facing surface (a proposal, an email, a contract, a quote) with no gate between the model and the human who reads it.
- **Hallucination on thin input.** Applies when the model is asked to generate from sparse or missing data. It fills the gap with plausible fiction instead of saying it does not know.
- **Format drift breaking downstream code.** Applies when code parses the model's output. The model changes shape (a field, a wrapper, JSON that is now prose) and the pipeline silently breaks or crashes.
- **Silent regression.** Applies when there is no eval. A prompt tweak or a model upgrade degrades quality, and nothing catches it until a user does.
- **Prompt injection through ingested content.** Applies when the feature reads user-supplied or third-party content (documents, web pages, form fields, other users' text) that can carry instructions the model then follows.
- **No fallback when the model fails.** Applies always. When the model is down, slow, rate-limited, or refuses, does the feature fail gracefully or hand the user a broken screen.

For each failure mode you keep:
- Name the design choice it rides on, in the feature's own terms.
- Who notices it (the customer, the downstream system, the diligence team) and what it costs.
- One concrete scenario on THIS feature. Not a generic example.
- Label the scenario as analysis.

Drop every failure mode the feature's design does not enable. Do not list it as "not applicable" theater, just leave it out, and note in one line what you ruled out and why.

## Step 3: Score reliability

Score across six dimensions. For each: a one-line state of what they have, a rating, and the single thing that would move it.

- **Determinism.** Does the same input give the same output? Are the parts that must be exact handled deterministically, or left to a sampling model? Temperature, seed, and which fields are model-free.
- **Prompt architecture.** One monolith, or a structured brain with scoped component prompts? Can they change one behavior without risking three others?
- **Evaluation.** Is there a test set? Do they know if a change made the output better, worse, or just different? Or do they ship and hope.
- **Output validation.** Is there a gate between the model and the consumer? Schema checks, required-field checks, sanity bounds, a block on malformed or empty output before it ships.
- **Grounding.** Does the output stay tied to real source data, with citations or retrieval, or does the model fill gaps from its weights? Is there an "I do not know" path instead of a confident guess.
- **Observability.** When a user says "the AI got it wrong," can they see what happened? Logged inputs, outputs, and prompt or model versions, or reconstruction from memory.

Use a plain three-level rating: **Missing / Partial / In place.** Do not invent a numeric score that implies false precision. State that the rating is based only on what the user described.

## Step 4: Rank the gaps

Take everything from Steps 2 and 3. Rank by risk, which is blast radius times likelihood.

- **Blast radius:** if this fails, how bad. Loses a customer or breaks a downstream system (top), embarrasses you in front of one user (middle), or a quality nit (low).
- **Likelihood:** how often the failing input shows up, and how easy it is to hit. Reachable by normal use, every day, ranks high. Needs a rare adversarial input, lower.

Surface the top three to five. For each: the gap in one line, why it ranks where it does, and the design choice it sits on. Be willing to say one gap dwarfs the rest. Do not flatten everything to "high."

## Step 5: First-30-days plan

Concrete and ordered. What to harden first, what can wait. Each item: what to build or change, why it is in this slot, and the rough size of the lift. Tie each one to a gap from Step 4. No generic "improve your AI quality." Real moves on their real build.

Bias the order toward: stop the failure that loses a customer or breaks a system first, then the everyday drift the customer keeps hitting, then the durable infrastructure (eval, logging, structured prompts) that makes everything after it cheaper.

## Step 6: The diligence lens

Two or three lines. If a technical acquirer or an investor looked at this feature in diligence, what would they probe and what would scare them. A core feature that is one ungoverned prompt with no eval and no logging is a discount on the valuation, sometimes a deal-breaker. Reliability they can measure and show is the opposite. Name the specific thing in this build that a sharp diligence team would catch.

## Step 7: Report

Write the assessment to `output/ai-reliability-recon-[feature]-YYYY-MM-DD.md` (create `output/` if needed). Include:

- **The feature in one paragraph.** What it is, in reliability terms.
- **Fragility map.** The failure modes you kept, each tied to its design choice, with the one concrete scenario.
- **Reliability scorecard.** Six dimensions, the Missing/Partial/In place rating, the one move per dimension.
- **Top gaps, ranked.** Three to five, with the reason for the rank.
- **First 30 days.** The ordered plan.
- **The diligence lens.** Two or three lines on what a technical buyer probes.
- **What I ruled out.** One short list of failure modes that do not apply and why. Honesty about scope is the credibility.
- **Soft close.** One line: this is the map; building and owning the reliability layer is the fractional work. Not a pitch.

Tell the user where it saved. Offer to go deeper on any single failure mode, or to draft the validation spec or the eval set for the top gap.

## Rules recap

- Every failure mode ties to a real design choice. No generic best-practices dump.
- Thin description means ask, not assume.
- What the feature does (fact) stays separate from how it fails (analysis).
- Ratings are judgments from the user's input, labeled as such.
- Rank honestly. Let one gap dwarf the others when it does.
- The plan is ordered and concrete, tied to named gaps.

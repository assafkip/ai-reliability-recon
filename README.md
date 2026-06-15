# AI Reliability Recon

*(repo: `ai-reliability-recon`)*

A free Claude Code tool to test the reliability of an AI feature you bolted onto a product that already works. It returns a fragility map, a reliability score across six dimensions, the gaps ranked by what they cost you, and a 30-day plan. Scoped to your feature. It refuses to invent failure modes that do not apply to you.

You shipped an AI feature on a product that already works. The product is solid. The feature is a coin flip. It nails the demo and gets it wrong on the tenth try, and you find out when a customer screenshots it. This maps where your AI feature breaks before they do, scores how reliable it actually is, and hands you a plan for the first 30 days. Runs in Claude Code, scoped to your feature, and refuses to invent failure modes that do not apply to you.

I spent 12 years breaking systems for a living. Threat intelligence and abuse investigations at LinkedIn, Google, Meta, and ElevenLabs. The job was to look at a system the way the people attacking it do, before they got loud enough to make the news. I build with AI the same way. I assume the prompt gets pushed until it cracks, then I go find where it cracks first.

A bolted-on AI feature is a new surface with an old problem. It works on the inputs you tested. It drifts on the ones you did not. One giant prompt does five jobs, and you cannot touch one without breaking the other four. There is no eval, so a model upgrade quietly makes it worse and nobody notices until churn does.

Most teams find this one angry customer at a time. That is the expensive way.

## The rule that matters

This is grounded in your feature, not in a generic reliability checklist. You describe what the AI does, how it is built, and where its output goes. It maps only the failure modes your actual design enables, and it ties each one to the part of the build that opens it. If your output never reaches a customer unedited, you will not get a "shipped wrong output to a client" section padding the page. A report full of risks that do not apply buries the one that costs you the account.

If the description is too thin to judge, it asks. It does not guess your feature into a failure it does not have, or out of one it does.

## What it produces

- **Fragility map.** The specific ways your AI feature breaks, each tied to the design choice that causes it, with one concrete scenario on your product. Not a copy of some "LLM best practices" listicle.
- **Reliability scorecard.** Six dimensions: determinism, prompt architecture, evaluation, output validation, grounding, observability. Each rated Missing, Partial, or In place, with the one move that improves it.
- **Top gaps, ranked.** Three to five, sorted by blast radius times likelihood. The one that loses you a customer sits at the top, alone, when it should.
- **First 30 days.** An ordered plan. What to harden first, what waits, and why. Tied to the ranked gaps.
- **The diligence lens.** What a technical acquirer or investor probes when they learn your core feature is one ungoverned prompt. Reliability you can show is a valuation lever. Reliability you cannot is a discount.
- **What it ruled out.** An honest list of the failure modes that do not apply to you, and why. Scope is the credibility.

## Use it (two ways)

**Easiest, no install.** Open Claude Code, then copy the block in [`PASTE-THIS.md`](PASTE-THIS.md) and paste it in. It asks you about your feature and runs. Full setup steps (including the folder step Claude Code asks for) are in that file.

**As a command.** Install the plugin:

```
/plugin install github:assafkip/ai-reliability-recon
```

Then run `/ai-reliability-recon` in any Claude Code session.

See [`example-brief.md`](example-brief.md) for what a finished assessment looks like.

## FAQ

**Why does my AI feature nail the demo but break in production?**
The demo uses the inputs you tested. Production sends the ones you did not. A bolted-on AI feature is a new surface with an old problem: it holds on the happy path and drifts everywhere else. You find out when a customer screenshots it. This tool maps where it drifts first, before they do.

**How do I test an AI feature for reliability?**
Start with the six things that decide it: determinism, prompt architecture, evaluation, output validation, grounding, observability. Rate each one Missing, Partial, or In place. The gaps are your test plan. Most teams have no eval, so a model upgrade quietly makes the feature worse and nobody notices until churn does.

**What does "the AI is one giant prompt" actually cost me?**
One prompt doing five jobs cannot be tested in parts. You change it to fix the tone and the pricing format breaks for every output after it. There is no seam to isolate, so every edit is a gamble. The fix is structure: scoped component prompts you can change one at a time.

**How do I stop my AI feature from hallucinating?**
You do not stop it by asking the model to be careful. You put a gate between the model and the customer. Check that the facts in the output, the prices and dates and names, appear in the source. Give it an "I do not know" path instead of a confident guess. Block bad output before it ships, do not apologize for it after.

**What do acquirers and investors probe about an AI feature in diligence?**
Whether your core feature is one ungoverned prompt with no eval and no logs. Reliability you can measure and show is a valuation lever. Reliability you cannot is a discount, sometimes a deal-breaker. I spent 12 years breaking systems before they got loud enough to make the news. Diligence teams probe the same way.

## Who built this

I build the reliability layer for AI features that teams shipped fast and cannot fully trust. Structured prompts instead of one monolith. Validation that blocks bad output before a customer sees it. Evals that tell you a change made it better, not just different. This repo is the free, lighter version of the work I do paid. If you want someone to build and own that layer with you as a fractional AI reliability lead, that is what I do. Reach me at assaf@askconsulting.io.

## License

MIT. See [`LICENSE`](LICENSE).

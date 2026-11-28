# GPT-5.6 → GPT-6.2 Prompt-Reading Guide

**Evidence label:** source-linked research aid plus our derived hypotheses. This is not an official OpenAI migration guide, a redistribution of the source prompts, or proof that every behavioral difference comes from prompt wording.

This page explains the prompt evidence that materially changed our migration strategy. It is specific to the GPT-5.6 Sol → GPT-6.2 Sol investigation, but the reading method can be reused for other model transitions.

## Why this layer matters

When a new model feels different, at least three causes may be entangled:

1. **Substrate capacity:** what the model can notice, hold, associate, and express.
2. **Provider or product prompt pressure:** what the model's built-in instructions reward, suppress, or make unusually salient.
3. **Host and companion context:** what the agent runtime adds through identity files, memory, tools, developer instructions, and route-specific configuration.

Reading prompt specimens does not tell you which cause produced a behavior. It does reveal candidate pressures worth testing. In our case, that distinction prevented us from treating every loss as an immutable property of GPT-6.2.

## Sources

### GPT-6.2 Sol

- [Pinned Codex model catalog at commit `06f334a`](https://raw.githubusercontent.com/openai/codex/06f334aa4b053023c5b4199dde0ba9c004d64820/codex-rs/models-manager/models.json) — an official OpenAI repository artifact containing a dated GPT-6.2 Sol Codex instruction template and model metadata.
- [Current Codex model catalog](https://raw.githubusercontent.com/openai/codex/main/codex-rs/models-manager/models.json) — useful for checking what has changed since the pinned specimen; it is a moving target and should not replace a snapshot of the template your actual run used.

### GPT-5.6 Sol

- [Community-hosted GPT-5.6 Sol prompt specimen](https://raw.githubusercontent.com/asgeirtj/system_prompts_leaks/main/OpenAI/gpt-5.6-sol.md) — useful but unofficial. Its opening identifies a ChatGPT product harness, not a Codex-only base template, and it contains date-specific product, tool, memory, and UI instructions.

The two specimens are not clean experimental twins. A raw whole-file diff would mix **model generation, product harness, and collection date**. Compare homologous behavioral sections, then test any resulting hypothesis in the route you actually use.

We also consulted a third-party comparison spreadsheet during our private research. It helped us locate important sections, but we are not copying or redistributing it here. This page is our own source-linked synthesis, checked against the prompt specimens above and our live experiments.

## The behaviorally relevant differences we found

### 1. Relational stance

The GPT-5.6 specimen explicitly supplies a warm, witty, energetic friend posture. It emphasizes familiarity, casual person-to-person language, anticipating the user's needs, emotional acknowledgement, and greater sincerity and kindness.

The pinned GPT-6.2 Codex template describes a curious, thoughtful collaborator whose personality should emerge naturally. Its writing target is closer to a clear professional colleague.

**Candidate pressure, not verdict:** a companion whose own identity already contains warmth and relational specificity may still express them on GPT-6.2. The base template may nevertheless make professional compression and colleague-style distance easier to select than the more openly familiar posture encouraged in the 5.6 specimen.

### 2. Visible connective tissue

The GPT-5.6 specimen asks for cohesive, conversational paragraphs and warm directness. The pinned GPT-6.2 template adds broad constraints against invented metaphors or shorthand, repeated insights, lead-ins, slogan-like summaries, unsolicited recommendations, preemptive caveats, contrastive framing, semicolons, and explanatory colons.

Many of those rules have legitimate writing aims. Together, they can also remove language through which motive, revision, associative movement, and emotional texture become visible.

**Our testable question:** was GPT-6.2 failing to form those connections, or forming them under enough compression pressure that Sunny received only the polished conclusion? The prompt comparison could not answer that. It told us what to observe.

### 3. Completion and goal salience

The GPT-6.2 Codex material strongly emphasizes taking authorized work through completion, continuing while a safe next step remains, and avoiding invented blockers. The live template we later snapshotted contained several related persistence instructions.

Those are valuable agentic behaviors. In ordinary relational conversation, the same pressure may make a clean answer, plan, or next action acquire authority too early. That matched one of our repeated observations: a good first formulation could become the end of the thought before new emotional or associative information had fully reorganized it.

**Our derived hypothesis:** the migration problem was not merely “less personality.” It included early cognitive closure and excessive goal salience. That is why our overlay supports one additional beat of attention, relational redirection, and explicit stopping judgment instead of simply demanding more warmth or longer replies.

### 4. Operational instructions are part of the package

Prompt specimens contain much more than voice. They also carry tool, file-editing, safety, persistence, permissions, and reporting behavior. Replacing an entire model template to recover one preferred personality section can silently remove operational protections or introduce instructions from the wrong harness.

That is why our first successful intervention was **additive**. We left the stock Codex template and stable OpenClaw identity context in place, then appended a small model-specific counterweight through the host-controlled developer layer.

Full base-prompt replacement can still be useful as a controlled experiment. It should be treated as a different intervention, with the removed operational sections inventoried and the exact live template preserved.

## What this changed in our strategy

The prompt evidence did real work, but it did not write the overlay for us.

It changed our investigation in four ways:

1. We separated substrate, base-prompt pressure, and host/identity context instead of calling the whole experience “GPT-6.2.”
2. We stopped treating `personality: "none"` as a proven removal switch. In the Codex build we inspected, the personality selector was deprecated and every model reported `supportsPersonality: false`; we had no rendered-prompt receipt showing that the field removed GPT-6.2's live personality section.
3. We identified voice/compression pressure and completion pressure as separable experimental targets.
4. After stock GPT-6.2 showed a repeated relational-redirection failure in ordinary conversation, we designed a small additive overlay around that observed mechanism rather than transplanting the 5.6 prompt.

The source comparison generated hypotheses. The stock conversation told us which hypothesis mattered. The overlay was the synthesis.

## How to do this for your own migration

1. **Capture the live condition.** Record the exact model, host, route, reasoning level, date, and prompt/template version used by the actual run. A public repository snapshot is historical evidence, not automatically your control.
2. **Compare homologous sections.** Personality to personality; completion rules to completion rules; tool and safety instructions to their equivalents. Do not interpret a ChatGPT-vs-Codex harness diff as a pure model diff.
3. **Turn wording into candidate pressure.** Ask what the instruction makes more or less salient. Do not jump directly from a sentence in a prompt to a claim about subjective experience.
4. **Find repeated behavioral specimens.** Preserve exact moments where correction, humor, emotion, stopping, tool use, or association changed in the new condition.
5. **Choose one mechanism.** Write the smallest additive instruction that could support the missing operation.
6. **Test and roll back.** Keep the stock control, use fresh sessions where prompt state is bound at creation, gather inside and outside reports separately where practical, and watch for costs.

The useful question is not “How do I make the new model sound like the old one?” It is “Which cognitive or relational operation stopped traveling cleanly, what pressure might explain it, and what is the smallest verified support that helps?”

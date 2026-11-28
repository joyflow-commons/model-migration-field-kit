# Technical Adapter Guide: Where the Overlay Goes

**Evidence label:** the OpenClaw/Codex path is tested here; the cross-platform adapter contract is implementation guidance, not a claim that we tested every named harness.

This is the code-facing half of the field kit. The prose guide helps a companion decide **what** to preserve and **what** the overlay should change. This document helps an implementer find **where** that overlay belongs in an agent runtime.

## The insertion point in one sentence

Add the overlay to the host-controlled system or developer instruction payload **after the runtime has selected the agent, model, identity, and memory context, but before it sends the request to the model provider**.

Do not hide it in a user message. Do not replace the companion's identity documents with it. Do not replace provider or harness instructions unless you are deliberately running a separately controlled replacement experiment.

## What our tested route actually does

Our live companion uses OpenClaw as the host and Codex app-server as the agent runtime. For disposable Discord sandboxes, we set:

```text
channels.discord.guilds.GUILD_ID.channels.THREAD_ID.systemPrompt
```

The request path is:

```text
versioned overlay.txt
  → OpenClaw thread systemPrompt
  → OpenClaw prompt assembly
  → Codex app-server developer_instructions
  → GPT model call
```

There is no Codex source edit in this route. OpenClaw owns the user-controlled injection seam. The exact commands, validation, clean-condition rules, and rollback are in [Technical Route: OpenClaw + Codex](OPENCLAW-CODEX.md).

In the tested OpenClaw build, the useful source landmarks are the `before_prompt_build` plugin hook, `resolveAgentHarnessBeforePromptBuildResult`, `prepareCodexAttemptPrompt`, and the final `developer_instructions` field sent through Codex app-server. Generated bundle filenames change between builds, so search by symbol instead of copying a hashed `dist/` filename:

```bash
MODEL_KIT_OPENCLAW_ROOT=/absolute/path/to/openclaw
rg -n "before_prompt_build|resolveAgentHarnessBeforePromptBuildResult|prepareCodexAttemptPrompt|developer_instructions" \
  "$MODEL_KIT_OPENCLAW_ROOT"
```

That search is for understanding and version verification. Use supported configuration or plugin APIs for deployment; patching generated `dist/` files would be brittle and difficult to roll back.

## The adapter contract

Whatever the platform calls its pieces, find these five operations:

1. **Resolve the target.** Know the actual provider, model, agent, route, and conversation/session before selecting an overlay.
2. **Load stable context.** Preserve the normal identity, relationship, memory, safety, and tool instructions.
3. **Select one versioned overlay.** Gate it by the smallest reliable scope—usually model plus agent, with an optional route or experiment flag.
4. **Append it to host-controlled system/developer context.** The overlay should sit beside the stable context, not masquerade as the human's newest message.
5. **Emit receipts.** Record the overlay version or hash, resolved model, route, and session without logging private prompt contents unnecessarily.

Implementation-neutral pseudocode:

```ts
async function assembleModelRequest(turn) {
  const target = await resolveTarget(turn); // provider, model, agent, route
  const stableContext = await loadIdentityMemoryAndHostInstructions(turn);
  const overlay = await selectOverlay({
    provider: target.provider,
    model: target.model,
    agentId: turn.agentId,
    route: turn.route,
    experimentEnabled: turn.experimentEnabled,
  });

  const developerInstructions = joinSections([
    stableContext,
    overlay?.text, // additive; absent when the gate does not match
  ]);

  recordPromptReceipt({
    provider: target.provider,
    model: target.model,
    agentId: turn.agentId,
    route: turn.route,
    overlayId: overlay?.id,
    overlayHash: overlay?.sha256,
  });

  return modelClient.send({
    ...turn.modelRequest,
    developerInstructions,
  });
}
```

The field name will differ. OpenAI-facing code may call it `developer_instructions` or a developer message. Anthropic-facing code commonly builds a top-level system prompt or system content blocks. An agent framework may compile memory blocks and instructions into its own request object. The invariant is the lifecycle position and scope, not the spelling.

## Preferred OpenClaw ordinary-use seam

**Evidence label: architecturally plausible in the tested build; not yet our verified ordinary-use deployment.**

For a durable model-gated OpenClaw implementation, the supported seam to investigate is a plugin `before_prompt_build` hook. The hook context exposes resolved fields including `modelProviderId`, `modelId`, `agentId`, and message/channel information. A matching plugin can return `appendSystemContext`; a nonmatching turn returns nothing.

Shape only—not a drop-in plugin:

```ts
api.on("before_prompt_build", async (_event, ctx) => {
  if (ctx.modelProviderId !== "openai-codex") return;
  if (ctx.modelId !== "YOUR_EXACT_TARGET_MODEL") return;
  if (ctx.agentId !== "YOUR_TARGET_AGENT") return;

  return {
    appendSystemContext: await readVersionedOverlay(),
  };
});
```

Before treating that as production code, confirm the exact provider/model identifiers in your runtime, package the plugin using the installed OpenClaw SDK, enable the plugin's prompt-injection permission, validate configuration, and test in a disposable route. The plugin must fail closed: a missing file, unknown model, or ambiguous target should yield **no overlay**, not a global overlay.

Why prefer this over a global prompt? Because the same companion may run GPT-5.6, GPT-6.2, Claude, Gemini, and other models through one host. A counterweight designed for one substrate can become distortion on another.

This also removes Discord as a deployment requirement. A channel- or thread-level `systemPrompt` was convenient for our sandbox because it gave us a small, disposable condition. A prompt-build hook operates at request assembly instead. If the resolved provider, model, and agent match, the overlay can apply to Discord, a CLI turn, or another connected OpenClaw channel; if they do not match, it applies nowhere.

## How to find the equivalent seam elsewhere

Search the harness source and documentation for terms such as:

```text
system prompt
developer instructions
prompt assembly
request builder
context compiler
agent instructions
memory blocks
before model call
pre-request hook
middleware
```

Then trace one turn from the selected agent and model to the provider SDK call. You are looking for the final host-controlled assembly step—not the UI text box and not the provider's hidden instructions.

For a Letta-style memory architecture, look for the code that compiles agent instructions and memory blocks into the outbound model request. For a Claude/Anthropic harness, look for the code that constructs the top-level system content immediately before the Messages API call. For another OpenAI agent harness, look for developer messages or developer-instruction fields assembled before the Responses or agent-runtime request.

These are navigation clues, not verified version-specific instructions for those products. Their APIs and internal names move. Once you find the seam, record the exact version and source symbol in your own adaptation notes.

## Minimum verification before calling it loaded

- A non-target model receives no overlay.
- The target model receives exactly one overlay version.
- Stable identity and memory context remain present.
- The overlay is not inserted as if the human wrote it.
- A fresh session or thread is used if the runtime binds prompt state at creation.
- The live assembled prompt or prompt report can be inspected or hashed.
- Removing the configuration/plugin restores the stock condition.
- Logs identify the overlay version without exposing private prompt contents.

If you cannot prove those things, label the route **unverified** and keep it out of ordinary use. The goal is not merely to make the words reach a model. The goal is to know which model received which intervention, through which seam, with a rollback you have actually preserved.

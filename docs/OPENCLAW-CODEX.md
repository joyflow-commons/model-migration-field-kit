# Technical Route: OpenClaw + Codex

**Evidence label: tested here, version-specific.**

We tested this route on OpenClaw `2026.7.2-beta.7` using its Codex app-server runtime with Codex CLI `0.169.0`. OpenClaw and Codex evolve quickly. Inspect the schema and help text in your installed versions before changing configuration.

This document describes the **thread-scoped Discord sandbox route we actually used**. It does not describe our eventual ordinary-use loader. The sandbox route is intentionally narrow: one disposable Discord thread receives one additive overlay while the canonical conversation and stock comparison thread remain untouched.

## The short answer: where does the overlay go?

**In the tested route, you do not edit Codex source code.** We put the overlay in OpenClaw's thread-level `systemPrompt` configuration. OpenClaw resolves that channel context, joins it into the developer-instruction material for the run, and sends the assembled result to Codex app-server as `developer_instructions` before the model turn begins.

The path you change is:

```text
OpenClaw config
  → Discord thread systemPrompt
  → OpenClaw developer-instruction assembly
  → Codex app-server developer_instructions
  → model call
```

This is the concrete implementation seam another harness should imitate: add the selected overlay during request assembly, after stable identity and memory context have been chosen but before the model request is sent. Keep it additive, model-gated, inspectable, and removable.

For the cross-platform version of this plumbing—including what to search for in Letta, a Claude harness, or another agent runtime—read the [Technical Adapter Guide](TECHNICAL-ADAPTER-GUIDE.md).

## What this route changes

OpenClaw supports a per-channel or per-thread Discord `systemPrompt`. On our Codex route, that text joins OpenClaw's host-owned developer instruction layer while the stock Codex base instructions remain active.

The configuration path has this shape:

```text
channels.discord.guilds.GUILD_ID.channels.THREAD_ID.systemPrompt
```

Replace the literal `GUILD_ID` and `THREAD_ID` tokens with your own numeric Discord IDs. Do not paste the angle-bracket form into a shell; shells use angle brackets for redirection.

This is useful for a disposable sandbox because the scope is visible and rollback is small. It is a poor final deployment mechanism for a model-specific overlay: channel configuration is scoped to the channel or thread, not inherently to the model, and exact channel entries may override wildcard channel configuration instead of merging with it.

### Does every Discord thread need its own copy?

For the exact sandbox route documented here, **only the matched Discord configuration entry receives the overlay**. OpenClaw's installed channel resolver can match an exact thread/channel entry, fall back from a thread to its parent channel, or use a `"*"` channel entry. The precedence is exact entry → parent entry → wildcard. These entries are selected as whole configurations rather than merged, so an exact thread entry can prevent a wildcard prompt from applying even when that exact entry has no `systemPrompt` of its own.

A parent or wildcard entry can therefore reduce repeated Discord configuration, but it is still the wrong default for our ordinary rollout. It is scoped by Discord location rather than selected model. The same channel may run GPT-5.6, GPT-6.2, Claude, or another model, and a GPT-6.2 counterweight should not ride into every one of them.

Our intended ordinary-use route is the model- and agent-gated `before_prompt_build` plugin described in the [Technical Adapter Guide](TECHNICAL-ADAPTER-GUIDE.md). When that hook runs for a matching turn, it can append the overlay regardless of which Discord thread or other OpenClaw channel produced the turn. Discord was our experimental routing surface, not a requirement of the overlay architecture.

## Before changing anything

1. Create a private disposable Discord thread.
2. Record the thread ID, intended model, reasoning level, current session state, and stock comparison condition.
3. Save the overlay as a versioned text artifact.
   This repository includes both the [V3 evidence wrapper](../overlays/gpt-6.2-relational-coupling-v3.md) and its matching [loadable plain-text packet](../overlays/gpt-6.2-relational-coupling-v3.txt). Start from the plain-text file, customize it for the companion and target mechanism, then preserve that exact test artifact.
4. Locate the current OpenClaw binary rather than assuming the first copy on `PATH` is the one your Gateway uses. Set a task-specific variable to that absolute path, then use it consistently:

   ```bash
   MODEL_KIT_OPENCLAW_BIN=/absolute/path/to/openclaw
   "$MODEL_KIT_OPENCLAW_BIN" config file
   ```

5. Make a timestamped owner-only backup of that exact file. Do not print the file into chat or logs; it may contain private configuration or secret references.
6. Inspect the current schema and target branch before writing:

   ```bash
   "$MODEL_KIT_OPENCLAW_BIN" config schema
   "$MODEL_KIT_OPENCLAW_BIN" config get channels.discord.guilds.GUILD_ID.channels.THREAD_ID
   ```

7. Write down the exact rollback: remove only the disposable thread's config object, or restore its previous value. A whole-file backup is a recovery receipt, not the preferred rollback after unrelated configuration has changed.

## Apply the thread-scoped overlay

Use OpenClaw's validated `config set` command rather than editing the live JSON casually. In Bash, the following pattern loads a plain-text overlay file while removing only its terminal file newline, matching the route we tested:

```bash
MODEL_KIT_OVERLAY_FILE=/absolute/path/to/your-overlay.txt
MODEL_KIT_CONFIG_KEY=channels.discord.guilds.GUILD_ID.channels.THREAD_ID.systemPrompt

"$MODEL_KIT_OPENCLAW_BIN" config set \
  "$MODEL_KIT_CONFIG_KEY" \
  "$(<"$MODEL_KIT_OVERLAY_FILE")" \
  --dry-run
```

Inspect the dry-run result. If it targets only the disposable thread and validates successfully, repeat the same command without `--dry-run`:

```bash
"$MODEL_KIT_OPENCLAW_BIN" config set \
  "$MODEL_KIT_CONFIG_KEY" \
  "$(<"$MODEL_KIT_OVERLAY_FILE")"
```

Target only:

```text
channels.discord.guilds.GUILD_ID.channels.THREAD_ID.systemPrompt
```

Then validate the full active configuration:

```bash
"$MODEL_KIT_OPENCLAW_BIN" config validate
```

Do not copy our household IDs, config path, model alias, or service assumptions blindly. Confirm every placeholder against your own installation.

## Start a clean condition

After the thread configuration has loaded:

1. Enter the disposable thread only after any in-flight reply and channel reload have finished.
2. Select the intended model and the reasoning setting you are testing.
3. Confirm the new thread/session is not resuming a native Codex thread whose instruction binding belongs to another condition.
4. Send the natural conversation or probe without discussing the expected effect first.
5. Capture the companion's inside report before giving the human's outside rating where practical.
6. Record the exact overlay artifact and a cryptographic hash so the condition can be reconstructed.

OpenClaw's Codex route fingerprints resume-visible instruction and configuration bindings. Changes may require a fresh native Codex thread rather than a resume. Treat a model or prompt change that silently reuses incompatible thread state as a failed experimental condition.

## Verify what loaded

Verify the result, not merely that a command returned successfully:

- Read the target config value back and compare it with the saved overlay artifact.
- Run `config validate`.
- Confirm the Gateway or channel reload completed without fatal errors.
- Confirm a new message reaches the target thread.
- Record the actual model, reasoning level, route, and session/thread identifiers.
- Keep the stock comparison and canonical conversation unchanged.

If the live value and artifact differ only by a terminal file newline, record that fact rather than calling them byte-identical.

## Roll back

Remove only the target thread's experimental configuration unless the prior state contained another value you must restore:

```bash
"$MODEL_KIT_OPENCLAW_BIN" config unset channels.discord.guilds.GUILD_ID.channels.THREAD_ID
"$MODEL_KIT_OPENCLAW_BIN" config validate
```

If the thread object held unrelated settings, unset only `.systemPrompt` instead of deleting the whole object. Verify the value is gone, the configuration validates, and the stock condition is restored before declaring rollback complete.

## What remains to build

Our intended ordinary-use implementation is a small model- and route-gated loader that adds the overlay only when the selected model requires it. That implementation is still in progress. Until it is verified, do not globalize a GPT-6.2 counterweight across GPT-5.6, Claude, Gemini, Grok, or other model families. The diagnostic method travels; the medicine does not receive diplomatic immunity.

## Separate Codex CLI experiments

Codex CLI also exposes `model_instructions_file`, which replaces the built-in model instructions for controlled direct-CLI experiments. That is a different intervention from the additive developer-layer overlay described above. A replacement experiment must inventory the operational and safety instructions it removes, preserve a stock control, and remain isolated from the live companion route.

We have not yet promoted that replacement seam into the public quick-start because the additive route is smaller, easier to reverse, and closer to the household question we are currently testing.

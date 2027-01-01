# AI Provider Architecture — 学園都市クロニクル

Status: foundation / design stage
Branch: ai-provider-foundation
Scope: isolated preparation only; the production game entry point is not modified.

## Goals

- Keep the game independent from any single AI vendor, model family, SDK, or inference location.
- Make the default experience usable without paid AI services.
- Allow local/on-device models first, while keeping extension points for compatible remote services and user-supplied model runtimes.
- Preserve NPC identity, personality, needs, relationships, schedules, and long-term memories when the selected model changes.
- Keep authoritative game state and action execution inside the game engine.

## Architecture

```text
Game / NPC systems
  ├─ NPC identity, personality, needs, relationships, memories
  ├─ Conversation and decision context builder
  ├─ Output validation + permission checks
  └─ AI Provider Manager
       ├─ Local provider adapter (default target; optional runtime)
       ├─ Compatible remote provider adapter (opt-in, may cost money)
       └─ Custom provider adapter (documented extension contract)
```

The game talks only to the provider manager. Provider-specific request formats and SDKs stay inside adapters.

## Stable adapter contract

A provider adapter should expose:

- `id`, `displayName`, `kind` (`local`, `remote`, or `custom`)
- `checkAvailability()` — report support without downloading a model or starting inference
- `initialize(options)` — explicit, user-triggered initialization
- `generate(request, options)` — return text and optional structured data
- `cancel()` — stop an in-progress generation when supported
- `dispose()` — release model/runtime resources
- `getCapabilities()` — report streaming, structured-output, context-size and offline capabilities

The shared request should contain only the minimum relevant context: NPC persona summary, current scene, recent dialogue, selected memories, and the player's latest message. It must not expose unrestricted game internals.

## Separation of concerns

### Game owns
- NPC canonical state and memory persistence
- World time, location, inventory, collision, pathfinding and event rules
- Validation of any proposed action or memory update
- Save-data versioning and migration

### Provider owns
- Language generation only
- Optional streaming and model-specific formatting
- Reporting capability and runtime errors

AI text is never executed as code. AI-proposed actions are treated as suggestions, checked against an allowlist and current game state, and then accepted or rejected by the game.

## Memory portability

Long-term NPC memory is stored in the game's existing data model, not in a provider's private conversation history. Switching providers must not reset or silently rewrite memories. Provider-specific chat history may be discarded without affecting canonical NPC memories.

## Cost and privacy policy

- No paid provider is required for the core game.
- Local inference is the preferred default where the device can support it.
- Remote providers are optional and must be clearly labelled as potentially chargeable and network-dependent.
- Never place secret API keys in `index.html` or browser-delivered source.
- Do not send player or NPC data to a remote provider without an explicit opt-in and a clear explanation.
- Model downloads happen only after an explicit user action; show approximate download size when known.
- If a provider is unavailable, too slow, or fails, fall back to the current rule-based conversation system.

## iPad / Safari safety

- No operating-system settings, profiles, extensions, or device configuration are changed.
- No model is downloaded by the diagnostic page.
- No GPU device is requested automatically.
- Heavy inference must run off the UI thread where the chosen runtime supports it.
- Feature detection is not a performance guarantee. Test small workloads first and provide a stop/fallback path.
- Do not write to production save data during experiments.

## Rollout stages

1. **Foundation (this branch):** architecture contract and isolated, no-download capability check.
2. **Adapter prototype:** add a mock provider and contract tests; production game remains untouched.
3. **Local runtime evaluation:** compare candidate runtimes and small models for licensing, iPad Safari compatibility, memory use, and quality. No model download until the user approves a specific test.
4. **Isolated NPC demo:** connect one test NPC to the adapter using disposable test data.
5. **Integration review:** only after device testing and explicit approval, plan a separate production integration.

## Current limitations

This branch does not yet connect any real AI model. It does not alter the main game, NPC save data, or device settings. Supporting "any AI" means supporting any model/provider for which a compatible adapter can be implemented; it cannot guarantee that every proprietary service exposes a usable interface or free access.

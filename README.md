# Hermes Provider Extras

Custom Hermes model-provider plugins that extend the bundled plugins with smart routing, auto-cache support, and backend model tracking.

## Plugins

### OpenRouter Smart Routing (`plugins/model-providers/openrouter/`)

Replaces the bundled OpenRouter provider profile. Adds:

- **Smart routing** — uses a cheap LLM classifier to route simple tasks to a fast/cheap model and complex tasks to a powerful model. Tool-call continuations skip routing.
- **Requesty auto-cache** — reads `extra_body.requesty.auto_cache` from config.
- **Auto-router plugins** — supports OpenRouter's NotDiamond auto-router via `provider_preferences.plugins`.
- **Pareto Code router** — model-gated coding score routing.

### Resolved Backend Model (`plugins/user/resolved-backend-model/`)

User plugin that captures the resolved backend model from OpenRouter auto-routing responses. Stores it in a session-scoped dict so the status bar can display which model was actually used.

## Installation

### OpenRouter Provider Plugin

Copy into your Hermes agent plugins directory:

```bash
cp plugins/model-providers/openrouter/__init__.py \
   ~/.hermes/hermes-agent/plugins/model-providers/openrouter/__init__.py
cp plugins/model-providers/openrouter/plugin.yaml \
   ~/.hermes/hermes-agent/plugins/model-providers/openrouter/plugin.yaml
```

### Resolved Backend Model Plugin

```bash
cp -r plugins/user/resolved-backend-model \
   ~/.hermes/plugins/resolved-backend-model
```

Both plugins are autodiscovered by Hermes on restart. No core file modifications required.

## Configuration

All configuration lives in `~/.hermes/config.yaml`. The plugins read their settings from standard config sections — no custom config files needed.

### OpenRouter Smart Routing

Add an `openrouter.routing` section:

```yaml
openrouter:
  routing:
    enabled: true
    simple_model: "nvidia/nemotron-3-super-120b-a12b:free"   # fast/cheap for trivial tasks
    complex_model: "deepseek/deepseek-v4-pro"                  # powerful for hard tasks
    default_model: "nvidia/nemotron-3-super-120b:a12b"        # fallback
    router_model: "nvidia/nemotron-3-super-120b-a12b:free"    # cheap classifier
```

**How it works:**
- Every new user message (not a tool continuation) is classified as "simple" or "complex" by the `router_model`
- Simple tasks → `simple_model`; complex tasks → `complex_model`
- Tool-call continuations (last message role=`tool`) skip classification and keep the current model
- If model is set to `openrouter/auto`, local routing is skipped (OpenRouter's built-in NotDiamond router handles it)
- Classification failures silently fall back to the current model

### Requesty Auto-Cache

Add to your existing `extra_body` section:

```yaml
extra_body:
  requesty:
    auto_cache: true
```

The plugin reads this setting and injects `requesty.auto_cache: true` into the OpenRouter API request `extra_body` for supported models.

### OpenRouter Auto-Router (NotDiamond)

For zero-classifier-overhead routing, use OpenRouter's built-in auto-router:

```yaml
model: openrouter/auto

provider_preferences:
  plugins:
    - id: auto-router
      allowed_models:
        - nvidia/nemotron-3-super-120b:a12b:free    # $0.09/$0.45 — cheapest
        - deepseek/deepseek-v4-flash                  # $0.10/$0.20 — great value
        - deepseek/deepseek-v3.2                      # $0.25/$0.38 — solid reasoning
        - deepseek/deepseek-v4-pro                    # $0.43/$0.87 — deep reasoning
        - anthropic/claude-sonnet-4                   # $3/$15 — best judgment
```

When `model` is `openrouter/auto`, the local smart routing is automatically skipped.

### Pareto Code Router

Model-gated router for coding tasks. Only sends the `pareto-router` plugin when the model is `openrouter/pareto-code`:

```yaml
model: openrouter/pareto-code

openrouter:
  min_coding_score: 0.65
```

## Requirements

- Hermes Agent >= 0.15.0
- `OPENROUTER_API_KEY` environment variable

## Compatibility

These plugins override bundled plugins by living in the same canonical paths:

- `~/.hermes/hermes-agent/plugins/model-providers/openrouter/__init__.py` — overrides the bundled OpenRouter provider
- `~/.hermes/plugins/resolved-backend-model/` — standard user plugin path

No core files are modified. Plugins survive `hermes update` as long as upstream doesn't change the `ProviderProfile` base class method signatures (`prepare_messages`, `build_extra_body`, `build_api_kwargs_extras`).

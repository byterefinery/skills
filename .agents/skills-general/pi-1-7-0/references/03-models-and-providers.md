# Models and Providers

Source: `packages/coding-agent/docs/models.md`, `models-configuration.md`, `providers.md` in the pi v1.7.0 repo.

## Table of Contents

- [Choose a connection](#choose-a-connection)
- [Authenticate](#authenticate)
- [Select a model and thinking level](#select-a-model-and-thinking-level)
- [Provider API-key environment variables](#provider-api-key-environment-variables)
- [Configure a compatible endpoint](#configure-a-compatible-endpoint)
- [Model metadata: caching, thinking, sampling](#model-metadata-caching-thinking-sampling)
- [Local models with llama.cpp](#local-models-with-llamacpp)
- [Decision and image models](#decision-and-image-models)
- [Troubleshooting](#troubleshooting)

## Choose a connection

| What you have | Recommended setup |
|---|---|
| A supported subscription | Sign in through `/login` |
| A provider API key | Store it through `/login` or set its environment variable |
| A local GGUF model | Connect pi to the llama.cpp router |
| An OpenAI-, Anthropic-, or Google-compatible endpoint | Add it to `models.json` |
| A provider with a custom protocol or auth flow | Build or install a provider extension |

Pi starts with its bundled model catalog and can overlay newer catalog data from pi.dev; cached data remains available offline. Run `pi update --models` to force a refresh. Browse the catalog at pi.dev/models.

## Authenticate

`/login` stores credentials in `<agent-dir>/auth.json`; `/logout` removes them. You can instead export the provider's environment variable (useful in CI; the variable must be present in the process that starts pi).

Credential precedence when several sources are configured: runtime `--api-key` first, then a stored `auth.json` credential, then an `apiKey` from `models.json`, and finally the provider's environment variables or ambient cloud credentials. Provider extensions can define their own authentication. `auth.json` and credential commands are sensitive — keep them private.

## Select a model and thinking level

- `/model` searches models whose providers have usable authentication. `Ctrl+S` saves the selection as the default for new sessions.
- `/thinking` selects the reasoning level for the current model (`off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`), clamped to what the model supports; `Ctrl+S` saves the startup level. `Shift+Tab` cycles levels.
- `Ctrl+P` cycles through available models; `/scoped-models` controls that cycle; `enabledModels`/`--models` configure the scope.
- A session records model and thinking-level changes; resuming restores them without changing defaults for new sessions.
- CLI equivalents: `--provider`, `--model` (with optional `:<thinking>` suffix), `--thinking`, `--models`, `--list-models [search]`.

## Provider API-key environment variables

Primary key variable per provider (subset of the full list): `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `DEEPSEEK_API_KEY`, `XAI_API_KEY`, `MISTRAL_API_KEY`, `GROQ_API_KEY`, `CEREBRAS_API_KEY`, `NVIDIA_API_KEY`, `OPENROUTER_API_KEY`, `AI_GATEWAY_API_KEY` (Vercel AI Gateway), `COPILOT_GITHUB_TOKEN` (GitHub Copilot), `HF_TOKEN`, `FIREWORKS_API_KEY`, `TOGETHER_API_KEY`, `BASETEN_API_KEY`, `MOONSHOT_API_KEY`, `KIMI_API_KEY`, `MINIMAX_API_KEY`, `META_API_KEY`, `RADIUS_API_KEY`, `TYPESAFE_API_KEY`, `OPENCODE_API_KEY`, plus ZAI/Qwen/Xiaomi token-plan variants.

Anthropic additionally recognizes `ANTHROPIC_OAUTH_TOKEN` (API credential) and `ANTHROPIC_AUTH_TOKEN` (bearer), and can use workload identity federation with `ANTHROPIC_FEDERATION_RULE_ID` + `ANTHROPIC_ORGANIZATION_ID` + `ANTHROPIC_IDENTITY_TOKEN_FILE` when no key is set. Providers with extra configuration (Radius, OpenRouter, Azure OpenAI, Amazon Bedrock, Cloudflare AI Gateway/Workers AI, Google Vertex AI) are documented in the repo's `providers.md`. `auth.json` can also load a key from a command with a leading `!` (secret manager).

## Configure a compatible endpoint

Use `<agent-dir>/models.json` when an endpoint speaks an API pi already supports (most Ollama, LM Studio, vLLM, SGLang, and proxy deployments):

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [{ "id": "qwen2.5-coder:7b" }]
    }
  }
}
```

- The dummy `apiKey` makes the model available; Ollama ignores it. `apiKey` and header values accept `$NAME`/`${NAME}` environment interpolation, literals, or a leading `!command` (commands run at request time and are not cached). `$$` and `$!` produce literal `$` and `!`.
- A `models` entry adds or replaces a model with the same ID on that provider; `modelOverrides` changes metadata for an existing built-in or extension-provided model without replacing the provider's list.
- To route a built-in provider through a proxy, set only its `baseUrl` — its models and authentication stay unchanged.
- Opening `/model` reloads the file.

## Model metadata: caching, thinking, sampling

- **Image input limits** — `inputLimits.images.resize` controls how pi encodes image attachments, `read` results, and tool-result images before storing them in history (`maxWidth`, `maxHeight`, `maxBytes` on the base64 payload, `jpegQuality`; conservative defaults 2000x2000, 4.5 MiB, quality 80). Images are encoded once; changing models does not rewrite history.
- **Prompt cache lifetimes** — `promptCache: { "short": 300, "long": 3600 }` declares best-effort cache lifetime in seconds per retention tier; choose the conservative end of any published range. Only models with a lifetime for the active tier are eligible for cache warming.
- **Thinking level mapping** — `thinkingLevelMap` chooses which levels `/thinking` offers and which provider value pi sends; a string is sent as the effort value, `null` hides the level. `xhigh` and `max` are opt-in (only offered when the map gives them a string). Set it in `models.json` or a `modelOverrides` entry, not in `settings.json`.
- **Sampling** — `samplingParams` (model defaults) and `samplingParamsByThinkingLevel` (Pi thinking-level keys, not provider values) apply to `openai-completions`, `openai-responses`, and `azure-openai-responses` only. Merge order: model params, then the level override, then request-level params; later values win per key.
- Enable compatibility settings only for verified differences in the endpoint's request/response behavior, not merely because it advertises OpenAI or Anthropic compatibility.

## Local models with llama.cpp

Pi integrates directly with the llama.cpp router, which discovers GGUF files and loads models on demand. `/llama` manages the router; `/model` selects one of its loaded models (only models currently loaded appear). For server startup, model layout, downloads, and troubleshooting see the repo's `llama-cpp.md` and `nvidia-rtx-llama-cpp.md`. For Ollama, LM Studio, vLLM, SGLang, and other compatible servers, use a `models.json` endpoint instead.

## Decision and image models

Decision models (API type `classifier`) do not chat: they answer typed questions about JSON state — pick one of several choices, yes/no, or score — each with probabilities. Image models generate images from a prompt and optional input images. Neither appears in `/model`; the model reaches them through the `codemode` tool (off unless an MCP server activated it), and extensions call them directly via `ctx.modelRegistry.classify()` / `generateImages()`.

- List and call from codemode: `models.getAvailableOfType("classifier")`, `models.classify(model, { state, questions })`; question types are `choice`, `score`, `bool`. Examples: TypeSafe Jev (`typesafe/jev-latest` with `TYPESAFE_API_KEY`), OpenRouter, Cloudflare Workers AI, OpenAI GPT-6 Luna Decisions, GitHub Copilot.
- Image models: `models.getAvailableOfType("image")`, `models.generateImages(model, { input }, options?)`; show results with `image(block)`.
- Usage of classify/image calls is added to the codemode tool result and counts toward session cost.
- Full provider/model tables are in the repo's `models.md` (sections "Use decision models", "Use image models").

## Troubleshooting

- **A model does not appear** — confirm its provider has usable authentication; custom models can load from `models.json` but stay unavailable in `/model` until pi resolves credentials. For llama.cpp, only loaded models appear.
- **Authentication works in one shell only** — check whether the key came from an environment variable; it must be present in the process that starts pi.
- **Sign-in opens a browser on a remote machine** — use the provider's headless flow when available (paste the final redirect URL or authorization code back into pi).
- **A compatible endpoint rejects requests** — check its API type and compatibility settings in `models.json`; the upstream server must support the corresponding request fields.

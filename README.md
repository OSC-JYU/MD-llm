# MD-llm

Provider configurations and user help for MessyDesk's LLM services. There is no service code
here: the LLM providers (Ollama, vLLM, OpenAI, Azure OpenAI, Google Gemini) are called directly by
MD-consumers' `llm-openai` and `llm-gemini` adapters. This repository plays the part a service
repository normally does: its descriptor (`/config`) and its help (`help/index.md`).

Design: MessyDesk `plan/llm-adapter.md`.

```
providers/ollama.json   md-llm-ollama   llm-openai   on-premise   http://localhost:11434/v1   no key
providers/vllm.json     md-llm-vllm     llm-openai   on-premise   http://localhost:8000/v1    no key
providers/openai.json   md-llm-openai   llm-openai   external     api.openai.com/v1           each user's own key
providers/azure.json    md-llm-azure    llm-openai   external     your Azure resource         shared key, AZURE_OPENAI_API_KEY
providers/aitta.json    md-llm-aitta    llm-openai   external     CSC Aitta on LUMI           each user's own Aitta token
providers/gemini.json   md-llm-gemini   llm-gemini   external     Google's native API         each user's own key
help/index.md           user help, sent to MessyDesk by each consumer
compose.llm.yaml        consumers (and an optional Ollama) for MessyDesk/local/compose.yaml
```

## Quick start

You need a running MessyDesk backend and its `SERVICE_TOKEN`. Once, in MD-consumers: `npm ci`.
Then start **one consumer per provider** from the MD-consumers directory. Every command below sets
`CONFIG_JSON_PATH` (the provider's file in this repository), `MD_URL` (the backend, default
`http://localhost:8200`) and `SERVICE_TOKEN`; the service appears in MessyDesk when the consumer
has registered.

### OpenAI-compatible servers (Ollama, vLLM, OpenAI, Azure OpenAI, LM Studio, LiteLLM)

One adapter, `llm-openai`, speaks the Chat Completions API of any of them. What differs is the
config file (`base_url`, model names) and who holds the key.

```bash
cd ../MD-consumers

# Ollama or vLLM on your own server: no key
CONFIG_JSON_PATH=../MD-llm/providers/ollama.json SERVICE_TOKEN=... node src/index.mjs

# OpenAI: no key at start-up, every user types their own when they run a prompt
CONFIG_JSON_PATH=../MD-llm/providers/openai.json SERVICE_TOKEN=... node src/index.mjs

# Azure OpenAI in your own resource: one shared key, set the resource URL in azure.json first
CONFIG_JSON_PATH=../MD-llm/providers/azure.json AZURE_OPENAI_API_KEY=... SERVICE_TOKEN=... node src/index.mjs

# CSC Aitta (open models on the LUMI supercomputer): every user types their own Aitta token
CONFIG_JSON_PATH=../MD-llm/providers/aitta.json SERVICE_TOKEN=... node src/index.mjs
```

Another OpenAI-compatible server: copy `providers/ollama.json`, change `service.id` (and
`service.name`), `provider.base_url` (ending in `/v1`) and the `models`, then start it the same way.
`DEV_URL` overrides `base_url`, for example a container name instead of `localhost`.

### CSC Aitta (LUMI supercomputer)

[Aitta](https://docs.lumi-supercomputer.eu/laif/inference/aitta/) runs open-weight models on LUMI
behind an OpenAI-compatible API, so [providers/aitta.json](providers/aitta.json) uses the same
`llm-openai` adapter (`base_url` `https://aitta-api.csc.fi/openai/v1`). Things that differ:

- **Token per user.** Each user needs a LUMI project and gets a token (valid 90 days, tied to the
  project) at <https://aitta-auth.csc.fi/myToken>. That is exactly the `"user"` key mode, so
  nothing is configured on the server. For local development: `API_KEY_MODE=service AITTA_API_KEY=...`.
- **Models start on demand.** A model that is not running is loaded onto LUMI first, which can take
  several minutes, and the API gives no answer meanwhile. So `timeout_ms` is 10 minutes. Capacity is
  small (2 LUMI-G nodes) and first come first served: a request to a model that cannot be started
  may time out, and the user should pick a model that is already running (see `/worker` in the API).
- **Limits.** Requests per minute are limited per user (`429`, retry after a minute); there is no
  availability guarantee. `retry` waits 20 s and 40 s and, with `requeue: false`, then reports the
  error to the user.
- **Models.** The file lists `openai/gpt-oss-120b` and `LumiOpen/Llama-Poro-2-70B-Instruct` (text
  only) and the Gemma and Qwen models of Aitta's list (text and images; their descriptions say
  vision). `max_input_tokens` is a conservative guess: Gemma 3 has a 128K context, Gemma 4 up to
  256K, Qwen's is not given. Aitta's offer changes: with a token, list the current models with
  `curl -H "Authorization: Bearer $TOKEN" https://aitta-api.csc.fi/model` and add or remove entries in
  `models` and `provider.model_map` (the id on the left is what MessyDesk stores, the right one is
  Aitta's). Check each model's context length and set `max_input_tokens` a little under it; add
  `"image"` to `supported_types` only for models with vision.
- **JSON output** uses JSON mode with the schema in the instructions (`json_mode: object`), as
  Aitta's models do not all support JSON Schema.
- **Access.** There is no `service_groups` line, so every MessyDesk user sees it (it is useless
  without a token). Add `"service_groups": ["AITTA"]` to restrict it.

### Google Gemini

Gemini is the odd one out: it has **its own adapter** (`llm-gemini`, Google's native API, not the
OpenAI one), so there is **no `base_url` and no `/v1`**, the models are Google's own names, and the
key comes from [Google AI Studio](https://aistudio.google.com/apikey). Images are sent inline.

```bash
cd ../MD-consumers

# Every user types their own Google key when they run a prompt: the consumer needs none
CONFIG_JSON_PATH=../MD-llm/providers/gemini.json SERVICE_TOKEN=... node src/index.mjs
```

### Who provides the API key

`service.api_key_source` in the provider file decides it:

| `api_key_source` | Who pays | Where the key is | Use it for |
|---|---|---|---|
| `"user"` | each user | typed in the UI for each run, kept in MessyDesk's memory only | OpenAI and Gemini in a multi-user MessyDesk (the default in `openai.json` and `gemini.json`) |
| `"service"` or absent | the organisation | an environment variable of the consumer (`provider.api_key_env`) | local development, a shared Azure resource, servers with a fixed key |

For **local development** keep the key in your shell and override the file without editing it:

```bash
API_KEY_MODE=service OPENAI_API_KEY=sk-... \
CONFIG_JSON_PATH=../MD-llm/providers/openai.json SERVICE_TOKEN=... node src/index.mjs

API_KEY_MODE=service GOOGLE_API_KEY=... \
CONFIG_JSON_PATH=../MD-llm/providers/gemini.json SERVICE_TOKEN=... node src/index.mjs
```

Environment variables are for development only: in a multi-user setup they would give every user
the same key.

### How a user's own key is kept safe

- The UI sends the key in a request header when the run starts, never in the request body (bodies
  are stored with the run).
- The backend keeps it **in memory only**: not in the queue, `params.json`, `message.json`, the
  graph, a file or a log. The job carries only a random `secret_ref`.
- The consumer trades the ref for the key (`POST /api/queue/secret`, only for that user and that
  service) when it takes the job, uses it for that one call and forgets it. It blanks the key out of
  any error or log line before they leave the consumer.
- The key is dropped when the run ends, is paused or cancelled, and after `SECRET_IDLE_MINUTES`
  (default 360) without use. A backend restart forgets all keys: waiting jobs then fail with a clear
  message and the user starts again. Resuming a paused run asks for the key again.
- A run on a `"user"` provider without a key is refused. The env var is never used as a fallback,
  so a user cannot fall back on someone else's key.

## More about running a consumer

`TOPIC` defaults to the file's `service.id`. A consumer handles one job at a time; start several
with the same config for parallel calls to one provider.

With podman/docker, next to MessyDesk's local compose:

```bash
cd ../MessyDesk/local
podman-compose -f compose.yaml -f ../../MD-llm/compose.llm.yaml --profile llm up -d
```

## The config file

```jsonc
{
  "service": { ... },      // the service descriptor, registered with MessyDesk as is
  "provider": { ... },     // for the adapter only; never sent anywhere
  "help": "../help/index.md"   // markdown, relative to this file; sent to MessyDesk at start-up
}
```

### `service`

A normal service descriptor (MessyDesk `wiki/service-descriptor-format.md`) with
`external_tasks: "prompts"`, so the user's prompts become its tasks, plus the fixed `autotag` task.

| Field | Notes |
|---|---|
| `location`, `access` | Badges in the UI: `on-premise`/`external`, `open source`/`proprietary` |
| `service_groups` | Who may use it. Token limits are set on these groups in MessyDesk (admin) |
| `api_key_source` | `user`: each user gives their own API key for a run (see Quick start); `service` or absent: the consumer's env var. Overridable with `API_KEY_MODE` |
| `params_help` | `temperature`, `max_output_tokens`: asked from the user for each run |
| `models.<id>` | The id is what MessyDesk stores on the result |
| `models.<id>.family` | Same model on several providers: same `family`, so the UI shows it once and lets the user pick the provider |
| `models.<id>.supported_types` / `supported_formats` | `text` and/or `image`; which files the model is offered for |
| `models.<id>.max_input_tokens` | Longer texts fail with a clear message instead of being cut |
| `models.<id>.max_output_tokens` | Default answer length when the user gives none (else 4096) |
| `models.<id>.max_image_edge` | Images are scaled down to this (default 2048 px) |
| `models.<id>.temperature: false` | The model takes no temperature (reasoning models such as GPT-5) |
| `models.<id>.structured_output: false` | JSON mode with the schema in the instructions, for models without JSON Schema support |

### `provider`

| Field | Adapter | Notes |
|---|---|---|
| `name` | both | Shown in `response.json` metadata; defaults to the service id |
| `base_url` | llm-openai | Chat Completions base URL, ending in `/v1` (Azure: `https://<resource>.openai.azure.com/openai/v1/`) |
| `api_key_env` | both | **Name** of the env var holding the key, used when `api_key_source` is not `user`. Keys never go in this file |
| `auth_header` | llm-openai | `api-key` for Azure; default is `Authorization: Bearer` |
| `api_version` | llm-openai | Adds `?api-version=` (classic Azure deployment URLs) |
| `headers` | llm-openai | Extra request headers |
| `model_map` | both | Model id → the provider's own name (Azure deployment, Ollama tag, vLLM path) |
| `max_tokens_param` | llm-openai | `max_completion_tokens` (default, OpenAI/Azure) or `max_tokens` (Ollama, vLLM) |
| `json_mode` | llm-openai | `object` for servers without `json_schema` response format |
| `strict_json` | llm-openai | `true` for OpenAI strict structured outputs (the schema must allow it) |
| `store` | llm-openai | `false`: ask OpenAI/Azure not to store the request |
| `timeout_ms` | both | Per request (default 120 000) |
| `retry` | both | `{ max_attempts, initial_delay_ms, requeue }` for 429/5xx and network errors; `Retry-After` is honoured. Waits double each time (1 s, 2 s, 4 s ...). `requeue: false`: when the provider still fails after `max_attempts`, the error goes to the user at once; otherwise (default) MessyDesk's queue also tries the whole job again, up to `QUEUE_DB_MAX_ATTEMPTS` (3) times, so the provider gets `max_attempts` x 3 calls per file |

## Notes per provider

- **Ollama** reads only the first `num_ctx` tokens of a prompt and drops the rest without an
  error. Start Ollama with a context that fits the texts (`OLLAMA_CONTEXT_LENGTH=8192`) and keep
  `max_input_tokens` a little under it. Models must be pulled first (`ollama pull gemma3:4b`).
- **vLLM** serves one model per server by default; give each its own base URL (a second config
  file) or run vLLM behind a router.
- **OpenAI / Azure** GPT-5 models are reasoning models: they take no temperature, and their
  reasoning tokens count as output tokens.
- **Gemini** receives images inline; nothing is uploaded to Google's file store.

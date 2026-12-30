# Oathbreaker provider for OpenClaw

Use [Oathbreaker](https://oathbreaker.ai) models in [OpenClaw](https://openclaw.ai). Oathbreaker serves abliterated GLM-5.4, GLM-5.3, DeepSeek V4.1 Flash, Kimi K3.1 Pro, Qwen4-35B-A3B, Hy4.1 Flash and Muse Glimmer 1.5 through an OpenAI-compatible Chat Completions API with prepaid credit.

Step-by-step guide with model picks and fixes: [Use abliterated models in OpenClaw](https://oathbreaker.ai/agents/openclaw).

## Install

```bash
openclaw plugins install clawhub:@jirwincline/openclaw-oathbreaker
```

Or install it from npm:

```bash
openclaw plugins install npm:openclaw-oathbreaker
```

Then sign in. [Create an account](https://oathbreaker.ai/sign-up), add credit and create an API key, and paste the key in the Models page of the Control UI or run:

```bash
openclaw onboard --auth-choice oathbreaker-api-key
```

For a script or server, pass the key directly:

```bash
openclaw onboard --non-interactive --accept-risk --mode local \
  --auth-choice oathbreaker-api-key --oathbreaker-api-key "$OATHBREAKER_API_KEY"
```

The plugin also reads `OATHBREAKER_API_KEY` from the Gateway's environment. Setup saves only the connection (`https://oathbreaker.ai/v1`) and makes `oathbreaker/oathbreaker-glm-5.3` the default model. Check it with:

```bash
openclaw models list --provider oathbreaker
```

## Models

USD per million tokens, checked December 30, 2026 against [oathbreaker.ai/pricing](https://oathbreaker.ai/pricing) and the live model list at `https://oathbreaker.ai/v1/models`.

| Model ref | Context in OpenClaw | Max output | Input | Cached input | Output |
| --- | ---: | ---: | ---: | ---: | ---: |
| `oathbreaker/oathbreaker-glm-5.3` | 1,048,576 | 32,768 | $3.00 | $0.30 | $4.00 |
| `oathbreaker/oathbreaker-glm-5.4` | 1,048,576 | 32,768 | $3.00 | $0.30 | $4.00 |
| `oathbreaker/oathbreaker-glm-5.3-flash` | 1,048,576 | 32,768 | $0.40 | $0.05 | $1.20 |
| `oathbreaker/oathbreaker-deepseek-v4.1-flash` | 1,048,576 | 32,768 | $0.40 | $0.05 | $1.20 |
| `oathbreaker/oathbreaker-deepseek-v4.1-flash-fast` | 1,048,576 | 32,768 | $0.50 | $0.05 | $1.50 |
| `oathbreaker/oathbreaker-deepseek-v4.1-flash-1214` | 1,048,576 | 32,768 | $0.40 | $0.05 | $1.20 |
| `oathbreaker/oathbreaker-kimi-k3.1-pro` | 524,288 | 24,576 | $4.50 | $0.45 | $7.00 |
| `oathbreaker/oathbreaker-qwen4-35b-a3b` | 524,288 | 24,576 | $0.16 | $0.02 | $0.48 |
| `oathbreaker/oathbreaker-hy4.1-flash` | 356,882 | 32,768 | $0.16 | $0.02 | $0.48 |
| `oathbreaker/oathbreaker-muse-glimmer-1.5` | 131,072 | 20,480 | $0.16 | $0.02 | $0.48 |

GLM-5.4 is Z.ai's newest GLM, built for long coding and agent tasks, at the same price as GLM-5.3. Switch to it with `openclaw models set oathbreaker/oathbreaker-glm-5.4`.

`oathbreaker-deepseek-v4.1-flash-1214` is pinned to DeepSeek's December 14, 2026 V4.1 Flash 1214 checkpoint (no failover to 1017); DeepSeek Fast remains on 1017 on a faster route. Members of Oathbreaker get 25% lower rates on every model; OpenClaw shows the standard rates.

Oathbreaker admits Kimi and Qwen4-35B-A3B requests by an estimate of their input tokens plus safety headroom and the requested output, within a budget of 1,048,576 tokens. The estimate can run ahead of OpenClaw's own count, so the plugin gives those two models half the budget, 524,288 tokens, the `context_length` that `GET /v1/models` reports. Hy4.1 Flash is admitted the same way within a budget of 713,765 tokens, so it gets 356,882, and Muse Glimmer 1.5 within 262,144 tokens, so it gets 131,072. The GLM and DeepSeek models get their whole 1,048,576-token window. OpenClaw lowers `max_tokens` so input and output fit inside it, and compacts the history when the context fills.

## Thinking

Every model reasons, and reasoning cannot be turned off. The plugin offers `low` (the default), `high` and `max`. Other OpenClaw levels map down: `off`, `minimal` and `medium` send `low`, and `xhigh` sends `high`. Hy4.1 Flash always reasons at high effort, whichever level is sent. Reasoning tokens count as output.

## Tools and limits

Chat Completions tools, `tool_choice` and streamed tool calls work on all ten models. Oathbreaker accepts up to 128 tools per request and no strict tool schemas, so the plugin never sends `strict: true`. It also leaves out fields the API rejects, such as `store` and `prompt_cache_key`. All models except `oathbreaker-glm-5.3` and `oathbreaker-hy4.1-flash` accept inline base64 data-URL image input (PNG, JPEG, WebP, or GIF, up to 64 images and 4 MiB of base64 data per request; remote image URLs are refused); those two are text-only.

## Troubleshooting

`401` means the key is wrong or revoked. An insufficient-credit error means your prepaid balance is empty. A `context_limit` error means the conversation outgrew the model's context budget; run `/compact` or start a new session. Requests can run up to ten minutes; a client timeout does not prove generation stopped, so check usage in your account before you retry. More fixes are in the [OpenClaw setup guide](https://oathbreaker.ai/agents/openclaw#limits) and the [API error reference](https://oathbreaker.ai/docs#errors).

## Development

```bash
npm install
npm test
npm pack --pack-destination /tmp
openclaw plugins install npm-pack:/tmp/openclaw-oathbreaker-<version>.tgz --force
openclaw plugins inspect oathbreaker --runtime --json
```

The model catalog lives in `openclaw.plugin.json`, so OpenClaw can list the models without running plugin code.

## License

MIT

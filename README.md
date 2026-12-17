# ⚡ Karenizer

Turn a customer-service mishap into a draft complaint letter. Enter a
company, describe what happened, pick a category and slide from **Politely
Disappointed** to **PEAK KAREN**. Copy the result from the browser. The app
doesn't send letters.

The upper levels are satire. They can add demands and claims you didn't
supply. Review the facts before sharing a draft. The configured model
provider receives the company, category and grievance, so leave out personal
information, account numbers and payment details.

## Run locally

Use Python 3.11+ and [uv](https://github.com/astral-sh/uv) from the project
root. You can check the form and API without a provider key.

```bash
uv sync
uv run uvicorn app.main:app --reload
```

Open [the form](http://127.0.0.1:8000/) or [the API docs](http://127.0.0.1:8000/docs).
For a check without a model call, send an empty JSON object to the API.
Expect HTTP 422 with the missing required fields.

```sh
curl -i http://127.0.0.1:8000/api/generate -H 'Content-Type: application/json' -d '{}'
```

To generate a letter, copy [.env.example](.env.example) to `.env` if needed.
Set `LITELLM_MODEL` and the matching [provider key](https://docs.litellm.ai/docs/providers).
The default is `gpt-4o-mini` with `OPENAI_API_KEY`. Restart the server after
changing the configuration.

## Try one request

This example makes a real model call and may incur a charge.

```bash
curl -sS http://127.0.0.1:8000/api/generate \
  -H 'Content-Type: application/json' \
  -d '{"company_name":"Example Books","complaint_body":"My new book is missing the last chapter.","complaint_type":"product_quality","karen_level":1}'
```

| JSON field | Accepted values |
| --- | --- |
| `company_name` | Required, 1–200 characters |
| `complaint_body` | Required, 10–5,000 characters |
| `complaint_type` | Defaults to `customer_service`. See the [seven categories](app/dependencies/schemas.py). |
| `karen_level` | Integer from 0 to 5, defaults to 0 |

The response contains `complaint`, `company_name` and `karen_level`. HTTP 422
means validation failed. For HTTP 500, check the model name and server-side
credentials. Review error details for sensitive information before sharing.

## Changing the tone

The [Jinja template](app/templates/index.html) displays the slider and posts
JSON to the [FastAPI route](app/routers/apis.py). The
[generator](app/services/complaint_generator.py) selects a system prompt for
the chosen level and calls LiteLLM. Keep the labels, prompt keys and schema
range aligned when editing the scale.

| Level | Prompt direction |
| --- | --- |
| 0 | Calm, factual and constructive |
| 1 | Mild frustration and hints of taking business elsewhere |
| 2 | Clear annoyance and a possible negative review |
| 3 | Demand a manager and add CAPS for emphasis |
| 4 | Demand compensation and threaten escalation |
| 5 | Address the CEO and demand sweeping changes |

## Deployment notes

[vercel.json](vercel.json) selects the FastAPI preset. [api/index.py](api/index.py)
exports the same app as [app/main.py](app/main.py). Configure model credentials
in the host's environment. Keep [requirements.txt](requirements.txt) aligned
with [pyproject.toml](pyproject.toml) when changing runtime dependencies.

The generator has no authentication or rate limits and the app allows all
origins. Restrict access and set a provider spending limit before making the
endpoint public.

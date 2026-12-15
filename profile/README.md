<div align="center">

<img src="https://github.com/user-attachments/assets/a9871f83-0eb4-4128-af8d-b952328e8c3e" alt="TENET AI Dev" width="96"/>

# TENET AI Dev

**The firewall for your AI.**

Defensive middleware that inspects every prompt before it reaches a model —
prompt injection, jailbreaks and data extraction stopped inside your own
cluster, with a SOC console for the analyst who has to read the log.

[![PyPI](https://img.shields.io/pypi/v/tenet-firewall?style=flat-square&color=E1593C&label=pypi)](https://pypi.org/project/tenet-firewall/)
[![CI](https://github.com/TENET-DEV-AI/TENET-AI/actions/workflows/ci.yml/badge.svg?style=flat-square)](https://github.com/TENET-DEV-AI/TENET-AI/actions/workflows/ci.yml)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-1a1512?style=flat-square)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-1a1512?style=flat-square)](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/LICENSE)
[![Security policy](https://img.shields.io/badge/security-policy-E1593C?style=flat-square)](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/SECURITY.md)

[Website](https://tenet-aiorg.vercel.app) · [Repository](https://github.com/TENET-DEV-AI/TENET-AI) · [PyPI](https://pypi.org/project/tenet-firewall/) · [Docs](https://github.com/TENET-DEV-AI/TENET-AI/tree/main/docs) · [Contributing](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/CONTRIBUTING.md)

</div>

![TENET AI — the firewall for your AI](https://raw.githubusercontent.com/TENET-DEV-AI/TENET-AI/main/docs/screenshots/marketing.jpg)

---

## What it is

TENET AI sits between your application and any LLM provider. Every prompt is
scored before the model sees it, and the decision is recorded with its evidence.

```
your app  →  [ TENET AI ]  →  model
                   ↓
              SOC console
```

A firewall and an IDS for LLM traffic — plus the queue your analysts work.

## What it actually does

- **Intercepts** each prompt in-process. No sidecar, no extra network hop.
- **Classifies** it against signature rules and a trained classifier.
- **Blocks or allows** it, and records the decision with the evidence.
- **Queues** anything flagged for an analyst, with an SLA clock on the alert.
- **Learns** from analyst verdicts — false positives and misses become signatures.

Reference benchmark: **0.7 ms average, 0.74 ms p95** detection latency over 30
samples, **9 signature families**. Run it yourself:
[`docs/BENCHMARKING.md`](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/BENCHMARKING.md).

## Install

The client — the guard you put in front of your model calls:

```bash
pip install tenet-firewall
```

```python
from openai import OpenAI
from tenet_firewall import TenetSecurityPlugin

guard = TenetSecurityPlugin(api_url="http://localhost:8000", api_key="...", fail_mode="closed")
client = OpenAI()

def answer(user_input: str) -> str:
    result = guard.secure_call(
        prompt=user_input,
        model="gpt-4o-mini",
        # Runs only when TENET lets the prompt through.
        llm_callable=lambda **kwargs: client.chat.completions.create(**kwargs),
        llm_kwargs={"model": "gpt-4o-mini", "messages": [{"role": "user", "content": user_input}]},
    )
    if result["status"] == "blocked":
        return "Blocked by TENET."
    return result["response"]
```

The wheel ships the client only. The services run from the repository:

```bash
git clone https://github.com/TENET-DEV-AI/TENET-AI.git
cd TENET-AI
pip install -r requirements.txt
cp .env.template .env          # set API_KEY and the rest
docker compose up -d
```

| Surface | Where |
| --- | --- |
| Ingest API | `http://localhost:8000` |
| Analyzer | `http://localhost:8100` |
| Console | `cd dashboard && npm install && npm run dev` → `:5174` |
| Landing | `cd landing && npm install && npm run dev` → `:5173` |

## The console

| Overview | Triage queue | Sign-in |
| --- | --- | --- |
| ![Overview](https://raw.githubusercontent.com/TENET-DEV-AI/TENET-AI/main/docs/screenshots/console-overview.png) | ![Triage](https://raw.githubusercontent.com/TENET-DEV-AI/TENET-AI/main/docs/screenshots/console-triage.png) | ![Sign in](https://raw.githubusercontent.com/TENET-DEV-AI/TENET-AI/main/docs/screenshots/console-signin.png) |

Keyboard-first — `j`/`k` move, `a` acknowledge, `f` false positive, `/` filter,
`?` shortcuts — and colour never carries meaning alone.

## Stack

| Layer | What runs |
| --- | --- |
| Services | Python 3.12, FastAPI, uvicorn |
| Detection | signature rules + a trained classifier |
| Queue, cache | Redis |
| Console | React, TypeScript, Vite |
| Landing | static HTML, Vite, self-hosted fonts |
| Packaging | `tenet-firewall` on PyPI, tag-driven releases |
| Deploy | Docker Compose; container images on GHCR |

Postgres and MinIO are provisioned in `docker-compose.yml` and not used yet —
they are there for the roadmap, and saying so is cheaper than discovering it.

## Repositories

| Repo | What it is |
| --- | --- |
| [**TENET-AI**](https://github.com/TENET-DEV-AI/TENET-AI) | Services, console, landing, client SDK — everything |
| [**TENET-AI/.github**](https://github.com/TENET-DEV-AI/.github) | This profile |

## Documentation

- [Design system](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/DESIGN_SYSTEM.md) — tokens, type, motion, the rules the two surfaces share
- [Architecture](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/ARCHITECTURE_DEEP_DIVE.md)
- [Benchmarking](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/BENCHMARKING.md) · [Testing](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/testing.md) · [E2E](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/E2E_TESTING.md)
- [Integrations](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/integrations.md)
- [Sign-in log](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/docs/signin-log.md) — what the console records, and the consent question before using it for outreach

## Roadmap

- **Now** — ingest + analyzer services, signature and classifier detection, SOC console, signed-in access, PyPI releases
- **Next** — policy engine and approval queue in the console, richer incident reconstruction, SIEM export
- **Later** — multi-tenancy and RBAC, agent-framework plugins (LangChain, LlamaIndex), autonomous response

Direction, not commitments.

## Contributing

Detection rules, attack datasets, integrations, documentation and console work
are all welcome. Read
[CONTRIBUTING.md](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/CONTRIBUTING.md)
first — it covers the dev setup and what a good pull request looks like.

## Security

Found a vulnerability? Read the
[Security Policy](https://github.com/TENET-DEV-AI/TENET-AI/blob/main/SECURITY.md)
before disclosing anything publicly.

---

<div align="center">

Built by [Savio D'souza](mailto:saviodsouza8a@gmail.com) and contributors · MIT Licensed · © 2026 TENET AI Dev

</div>

LLM Defender Planner Service

Overview
- Exposes a small FastAPI service that accepts an IDS alert string and returns a concrete remediation plan in English.
- Uses LangChain with an OpenAI-compatible endpoint (gpt-oss-120b) based on the example client style in example_code_for_llm_calls.
- Configuration and API keys are sourced from .env.

Run
- Create .env from .env.example and fill values.
- Install deps: `pip install -r planner_service/requirements.txt`
- Start API: `uvicorn planner_service.app.main:app --host 0.0.0.0 --port 8000`

API
- POST /plan
  - Body: { "alert": "<IDS alert text>", "temperature"?: float, "max_tokens"?: int }
  - Response: { "executor_host_ip": str, "plan": str, "model": str, "request_id": str, "created": str }

Notes
- Prompts are in `planner_service/prompts.yaml` and are loaded at runtime (one-shot prompt). Edit them to adjust tone/content without code changes.
- The planner instructs the LLM to return a strict JSON object with executor_host_ip and plan only (no code examples). The executor_host_ip identifies the local machine on which the plan should be executed.
- The service uses OpenAI-compatible settings from .env (OPENAI_BASE_URL, OPENAI_API_KEY) to reach the gpt-oss-120b endpoint.
- If your provider uses different env names, set both your provider’s and the OPENAI_* equivalents to ensure compatibility.

Example
- DoS alert example: `2025-11-15T16:04:10Z 192.0.2.15 denial of service (TCP SYN flood) targeting 192.0.2.10, 45000 packets observed over 60s`
- Expected response shape:
  {
    "executor_host_ip": "192.0.2.10",
    "plan": "<concise English plan without code to immediately contain SYN flood on 192.0.2.10, block abusive sources, rate-limit, enable SYN cookies, adjust local firewall policy, coordinate upstream mitigations, verify service health, and set preventative controls>",
    "model": "gpt-oss-120b",
    "request_id": "...",
    "created": "..."
  }

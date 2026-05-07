# feat: add optional runtime provider failover for chat completions

## Summary
This PR adds an optional runtime failover path for `/api/chat/completions`.

Previously, `ENABLE_CUSTOM_MODEL_FALLBACK` only handled missing `base_model_id` metadata for custom models. It did not reroute when the active provider failed at request time (e.g. 429, 5xx, timeout, network errors).

With this change, when `ENABLE_MODEL_PROVIDER_FAILOVER=True`, failed chat completions are retried against fallback models in `DEFAULT_MODELS` order (Admin > Settings > Models > Selected Models).

## What changed

### Backend
- `backend/open_webui/env.py`
  - Added new env flag:
    - `ENABLE_MODEL_PROVIDER_FAILOVER` (default: `False`)

- `backend/open_webui/main.py`
  - Imported `ENABLE_MODEL_PROVIDER_FAILOVER`
  - Added runtime retry/failover loop in `chat_completion -> process_chat(...)`
  - Built fallback candidates from `DEFAULT_MODELS` (excluding active model)
  - Added retryable error detection for:
    - HTTP status: 408, 409, 425, 429, 500, 502, 503, 504
    - error markers: timeout/network/upstream/gateway/service unavailable/resource_exhausted/quota exceeded
  - Logs failover events:
    - `Provider failover triggered: retrying chat completion with fallback model ...`

### Config/docs
- `.env.example`
  - Added `ENABLE_MODEL_PROVIDER_FAILOVER=False` with comments

### Changelog
- `CHANGELOG.md`
  - Added entry under `0.9.2 / Added` for runtime provider failover

## Manual test plan
1. Set `ENABLE_MODEL_PROVIDER_FAILOVER=True`
2. Set model order in Admin > Settings > Models > Selected Models:
   - Primary: Gemini model
   - Secondary: OpenAI model
3. Force primary failure (quota exhausted / invalid key / upstream outage)
4. Send chat completion request
5. Verify logs contain:
   - `Provider failover triggered: retrying chat completion with fallback model ...`
6. Verify response succeeds via fallback model

## Repro (observed)
Provider failure example:
- Gemini returned `429 RESOURCE_EXHAUSTED` (quota exceeded)

Observed successful failover log:
- `WARNING | open_webui.main:process_chat - Provider failover triggered: retrying chat completion with fallback model gpt-5.4-mini`

## Notes
- Feature is opt-in and disabled by default.
- Existing `ENABLE_CUSTOM_MODEL_FALLBACK` behavior remains unchanged.
- No new dependencies.

## Suggested PR checklist status
- [x] Target branch `dev`
- [x] Changelog entry added
- [x] Docs/config example updated (`.env.example`)
- [x] Manual testing completed
- [x] Self-review completed
- [ ] Screenshots/videos (optional, can attach UI/log screenshot)
- [ ] CLA checkbox in final GitHub PR form

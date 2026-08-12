# Migration Report — Anthropic → Gemini Judge Provider

## Files changed

| File | Change |
|---|---|
| `src/judge.py` | `JudgeClient.__init__` now branches on `provider == "gemini"` and constructs `google.genai.Client(api_key=...)` instead of `anthropic.Anthropic`. `call()` uses `client.models.generate_content(model=..., contents=prompt, config=types.GenerateContentConfig(temperature=..., max_output_tokens=...))` instead of `.messages.create(...)`. Response text comes from `response.text` instead of concatenating `content` blocks. Token usage comes from `response.usage_metadata.prompt_token_count` / `.candidates_token_count` instead of `response.usage.input_tokens` / `.output_tokens`. Docstrings updated. **`JudgeResponse` (the public return type) and the `JudgeClient` public interface (`__init__(config)`, `.call(prompt) -> JudgeResponse`) are unchanged** — nothing downstream needed to change. |
| `src/config.py` | One-line change: `JUDGE_PROVIDER` default is now `"gemini"` instead of `"anthropic"`. `JudgeConfig`/`GeneratorConfig` dataclass fields are unchanged. |
| `requirements.txt` | Removed `anthropic>=0.40.0`; added `google-genai>=1.0.0`. Also dropped the commented-out `# openai>=1.50.0` note block since it was unrelated dead weight — restore it if you still want that placeholder. |
| `.env.example` | `JUDGE_MODEL=claude-opus-4-6` → `JUDGE_MODEL=gemini-2.5-flash`; `JUDGE_PROVIDER=anthropic` → `JUDGE_PROVIDER=gemini`; comment header updated. `GENERATOR_*` block, cost variables, and `JUDGE_TEMPERATURE`/`JUDGE_MAX_TOKENS` are unchanged. |
| `README.md` | One line in the architecture diagram: "Anthropic Messages API" → "Gemini API". No other section touched — rubric, bias tables, CLI commands, limitations, setup steps are all provider-agnostic and unchanged. |
| `requirements_checklist.md` | Two wording fixes referencing which judge client / package was used, for accuracy — no functional content changed. |

## Files NOT changed (verified via repo-wide grep + confirmed unaffected)

`src/models.py`, `src/parser.py`, `src/prompts.py`, `src/rubric.py`, `src/evaluator.py`, `src/aggregation.py`, `src/bias_tests.py`, `src/runner.py`, `src/utils.py`, `main.py`, `data/test_suite.json`, and every file in `tests/`. All Pydantic models are untouched. The CLI surface (`evaluate` / `bias` / `validate` / `compare`) behaves identically.

## Dependencies changed

- Removed: `anthropic>=0.40.0`
- Added: `google-genai>=1.0.0` (the current official Gemini SDK, imported as `from google import genai`)

## Configuration changes

```diff
- JUDGE_MODEL=claude-opus-4-6
- JUDGE_PROVIDER=anthropic
+ JUDGE_MODEL=gemini-2.5-flash
+ JUDGE_PROVIDER=gemini
```

`JUDGE_API_KEY`, `JUDGE_TEMPERATURE`, `JUDGE_MAX_TOKENS`, `JUDGE_INPUT_COST_PER_1M`, `JUDGE_OUTPUT_COST_PER_1M`, and the entire `GENERATOR_*` block are unchanged in name and meaning. The `JudgeConfig`/`GeneratorConfig` dataclass structure in `src/config.py` is byte-for-byte the same as before — this was a provider swap, not a config-shape change.

## Limitations of Gemini vs. Anthropic (relevant to this pipeline)

- **Token usage fields differ in what they cover.** Gemini's `usage_metadata` can also report `thoughts_token_count` (tokens used for internal "thinking," on models that support it) as a separate field from `candidates_token_count`. This implementation only records `prompt_token_count` and `candidates_token_count` into `input_tokens`/`output_tokens`, matching the existing `JudgeResponse` shape — thinking tokens, if any, are not currently captured or costed. If you use a Gemini model with thinking enabled, `estimated_cost_usd` in the suite report will undercount output tokens.
- **No explicit JSON response mode is used here.** The Gemini SDK supports `response_mime_type="application/json"` / `response_schema=...` in `GenerateContentConfig`, which could reduce malformed-JSON responses further than prompt instructions alone. This migration deliberately did **not** add that, per "do not change the architecture / parser / evaluation logic unless absolutely necessary" — the existing parser + recovery logic in `src/parser.py` is untouched and still does the work. This is worth considering as a follow-up, not part of this migration.
- **Rate limits and free-tier quotas differ** between Anthropic and Gemini API keys; if you hit `429`s during a full suite run, that surfaces as a judge API failure per-case (already handled by `evaluator.judge_case`'s try/except) rather than a pipeline crash, but you may see more `parse_status: "failed"` entries in `results/judge_runs.jsonl` under a constrained quota.
- **Model naming**: `gemini-2.5-flash` is what's now in `.env.example`; if you want a different Gemini model, only `JUDGE_MODEL` needs to change — no code changes required.

## Not done (per your instructions)

- No fake evaluation results were generated or modified. `results/` still only contains the `.gitkeep` placeholder from before — nothing in this migration ran the pipeline.
- No experiment logic, parser logic, aggregation logic, or bias-test logic was touched.
- No test files were modified — they didn't need to be (see below).

## Test verification

I inspected every file under `tests/` and confirmed none of them import `anthropic`, `google.genai`, or `JudgeClient` directly — they all inject a fake `JudgeFn` (a plain callable returning `JudgeResponse`), which is exactly the seam `judge.py` was designed around. So **no test code needed to change**, and none was changed.

I ran `python -m py_compile` on every `.py` file in the repo (including the modified `judge.py`) and all compiled cleanly — this confirms no syntax errors, not correct runtime behavior.

**I could not actually run `pytest` in this environment** — this sandbox has no network access, so `pydantic`, `pytest`, and `google-genai` cannot be installed here. I have not verified the tests pass at runtime; please run them yourself (see commands below) before trusting this migration.

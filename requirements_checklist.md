# Requirements Checklist — Problem 2: LLM-as-Judge Evaluation Pipeline

Checked against the company's assignment PDF and my own project instructions.

- [x] JSON test suite (20 cases, `data/test_suite.json`)
- [x] Structured judging prompt (`src/prompts.py`, `src/rubric.py`)
- [x] Structured verdict via Pydantic (`src/models.py: Verdict`)
- [x] Malformed JSON fallback/recovery (`src/parser.py`, tested in `tests/test_parser.py`)
- [x] Explicit rubric — 4 criteria, 1–5 anchors, not a bare number (`src/rubric.py`)
- [x] Per-case aggregation (`src/evaluator.py: CaseResult`)
- [x] Suite report — JSON + Markdown (`src/aggregation.py`)
- [x] A/B comparison with a documented winner rule (`src/runner.py: cmd_compare`)
- [x] Judge/generator independently configurable (`src/config.py`)
- [x] Prompt logging (`results/judge_runs.jsonl` via `src/utils.py: append_jsonl`)
- [x] Raw response logging (same JSONL record)
- [x] Token/call tracking, with explicit N/A when unavailable (`src/aggregation.py`)
- [x] Position bias mitigation in code (`src/bias_tests.py: position_bias_experiment`)
- [x] Position flip rate, before vs. after mitigation
- [x] Verbosity bias experiment, naive vs. mitigated prompt (`src/bias_tests.py: verbosity_bias_experiment`)
- [x] Self-enhancement mitigation documented (independent `JUDGE_MODEL`/`GENERATOR_MODEL`); experiment marked unavailable rather than fabricated
- [x] Sycophancy/adversarial probe (`src/bias_tests.py: adversarial_probe_validation`)
- [x] Score clustering analysis (`src/bias_tests.py: score_clustering_analysis`)
- [x] Judge validation — adversarial probe + test-retest (`src/bias_tests.py: test_retest_consistency`)
- [x] README with architecture, setup, rubric, bias, validation, A/B, limitations
- [x] Reproducible copy-pasteable commands (`README.md: Running`)
- [x] Unit tests: parser, evaluator, aggregation, position-bias flip calc (mocked judge, no API key needed)
- [x] No secrets committed (`.gitignore`, `.env.example` has empty key fields)
- [ ] No fabricated results — **no results files exist yet**; nothing in `results/` was generated because this environment has no `JUDGE_API_KEY` configured. Numbers must come from an actual run.
- [x] No fabricated screenshots — `screenshots/` is empty; none were created
- [x] Submission-template material prepared (architecture description, rubric, mitigation table match the template's section headers)

## What was implemented

All 11 phases of code: config, schemas, test suite, prompt construction
(mitigated + naive baseline), Gemini judge client, parser with
malformed-JSON recovery, evaluator, suite aggregation, CLI (`evaluate`,
`bias`, `validate`, `compare`), position/verbosity/sycophancy/clustering
bias experiments, test-retest validation, and unit tests for the parser,
evaluator, aggregation, and position-bias flip calculation.

## What tests passed

**Not verified in this environment.** This sandbox has no network access,
so `pydantic`, `pytest`, and `google-genai` could not be installed and the
test suite could not actually be executed here — only `python -m
py_compile` was run against every file (confirms no syntax errors, not
correct behavior). Run `pip install -r requirements.txt && pytest tests/
-v` on your machine before trusting any test result; I have not verified
these tests pass.

## What experiments still need to be run

Every experiment in the bias/validation table — position bias,
verbosity bias, sycophancy probe, score clustering, test-retest,
suite evaluation, and the A/B comparison — requires a real
`JUDGE_API_KEY` and has not been run. `results/` is empty except for the
placeholder.

## What information only you can provide

- A real `JUDGE_API_KEY` (and optionally `GENERATOR_API_KEY`) to actually
  run the pipeline
- Candidate details (name, email, date, repo link, time spent)
- The reflection answers in section 2.5 of the submission template —
  these must be written without AI assistance
- The AI usage disclosure (which tools you used and for what)
- Screenshots of an actual prompt+response pair and a position-bias
  result, pulled from your own run's logs

## Submission-template sections you need to complete yourself

- Candidate details table
- 2.3 Evaluation Results (all numbers, once you've run the pipeline)
- 2.4 Design Decisions & Trade-offs (five short-answer prompts — I can
  help you think through these, but the assignment doesn't restrict who
  writes them the way it restricts 2.5)
- 2.5 Subtask Evidence & Reflection — explicitly required to be in your
  own words without AI help, including both screenshots

## Remaining risks / missing requirements

- Self-enhancement bias is documented but not experimentally measured
  (would need a second model-family's API key); the README states this
  honestly rather than fabricating a comparison.
- Human/gold-label agreement (Cohen's kappa) is not implemented — no
  human-labeled dataset exists for this suite. Test-retest + adversarial
  probe are used instead, which the assignment allows ("at least one").
- I could not run pytest myself in this sandbox (no network access to
  install dependencies) — please run it yourself before relying on it.
- Cost tracking depends on you filling in
  `JUDGE_INPUT_COST_PER_1M`/`JUDGE_OUTPUT_COST_PER_1M` in `.env`; without
  it, cost is correctly reported as N/A rather than omitted silently.

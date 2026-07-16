# Lab 4.2 - Enforcing Structure: tool_use Schemas with Validation & Retry

CCA-F | Module 4 | Sections S3-S4

Make a recruiting candidate-screening evaluator produce a guaranteed-valid
`{name, recommendation, score, reason}` object every time - with tool schemas,
semantic validation, and a bounded retry loop. Three self-contained scripts,
each fills in one TODO.

## Setup

```bash
# 1. Create a Python 3.9+ environment and install the SDK
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt                     # anthropic>=0.40.0

# 2. Add your API key
cp .env.example .env            # then paste your key into .env
export $(grep -v '^#' .env | xargs)

# 3. Sanity-check Exercise 2's validator offline (no API key needed)
python exercise_2_validation.py --check

# 4. Confirm the first exercise runs live
python exercise_1_tool_schema.py
```

## Exercises

| File | Section | Your TODO |
|------|---------|-----------|
| `exercise_1_tool_schema.py` | S3 | Complete `EVALUATE_TOOL`'s `input_schema`; force `tool_choice`; read `block.input`. |
| `exercise_2_validation.py` | S4 | Implement `validate(payload)` -> `(ok, errors)` with type/enum/range + cross-field policy. |
| `exercise_3_retry_loop.py` | S4 | Complete `assess_with_retry()` to feed errors back via `tool_result(is_error=True)`, capped. |

Offline modes let you verify logic before spending API calls:
`python exercise_2_validation.py --check` and `python exercise_3_retry_loop.py --demo`.

## Notes

- Each file is self-contained, so later exercises already include the earlier
  pieces (the tool schema, the validator) as working scaffolding - your job in
  each file is only the one TODO for that exercise.
- Scripts read the model from `ANTHROPIC_MODEL` (default `claude-sonnet-4-6`) and
  the key from `ANTHROPIC_API_KEY`. Keep `max_tokens` tight (~300).
- Treat candidate descriptions as professional screening notes - short,
  paraphrased role summaries.

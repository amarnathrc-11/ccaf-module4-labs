# Lab 4.3 - Scaling Output: Batch Processing & Multi-Pass Review

CCA-F | Module 4 | Sections S5-S6

Wire a news/media-monitoring pipeline (Helix Robotics coverage) to three Claude
patterns: the Message Batches API for the overnight bulk, a ThreadPoolExecutor
for a breaking-news burst, and a draft -> critique -> refine chain for the
morning briefing. Three self-contained scripts.

## Setup

```bash
# 1. Create a Python 3.9+ environment and install the SDK
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt                     # anthropic>=0.40.0

# 2. Add your API key
cp .env.example .env            # then paste your key into .env
export $(grep -v '^#' .env | xargs)

# 3. Confirm your environment with Exercise 2 (makes real API calls)
python exercise_2_parallel.py
```

## Exercises

| File | Section | Your TODO |
|------|---------|-----------|
| `exercise_1_message_batches.py` | S5 | Complete `build_requests()` and the polling loop in `main()`; submit, poll, collect by `custom_id`. |
| `exercise_2_parallel.py` | S6 | Implement `run_parallel()` with a `ThreadPoolExecutor`; compare sequential vs parallel. |
| `exercise_3_multipass.py` | S6 | Implement `critique()` (list issues, don't rewrite) and `refine()` (apply them, return only the briefing). |

## Notes

- **All three exercises make real API calls.** There is no offline mode. Complete
  each file's TODOs before running it.
- Exercise 1 submits a real batch (usually minutes, can take longer). If your
  session ends first, re-fetch later with
  `python exercise_1_message_batches.py --fetch <batch_id>`.
- Exercise 2's pool defaults to 5 workers; raise cautiously - too many hit 429s.
- Scripts read the model from `ANTHROPIC_MODEL` (default `claude-sonnet-4-6`) and
  the key from `ANTHROPIC_API_KEY`.

# CCA-F Module 4 — Labs

Completed hands-on labs for **Module 4: Prompt Engineering & Structured Output**.
Each lab is a self-contained folder with its own exercises, README, and setup.

| Lab | Folder | Topic | Sections |
|-----|--------|-------|----------|
| 4.1 | [`lab-4.1-precision-prompting`](lab-4.1-precision-prompting) | Precision Prompting: Explicit Criteria & Few-Shot Consistency | S1–S2 |
| 4.2 | [`lab-4.2-structured-output`](lab-4.2-structured-output) | Enforcing Structure: `tool_use` Schemas with Validation & Retry | S3–S4 |
| 4.3 | [`lab-4.3-batch-and-multipass`](lab-4.3-batch-and-multipass) | Scaling Output: Batch Processing & Multi-Pass Review | S5–S6 |

## Setup (per lab)

Each lab is run independently. From inside a lab folder:

```bash
# 1. Create a Python 3.9+ environment and install the SDK
python -m venv lab4-venv && source lab4-venv/bin/activate   # Windows: lab4-venv\Scripts\activate
pip install -r requirements.txt                             # anthropic>=0.40.0

# 2. Add your API key
cp .env.example .env            # then paste your key into .env
export $(grep -v '^#' .env | xargs)

# 3. Run an exercise
python exercise_1_*.py
```

See each lab's own `README.md` for its specific exercises and expected output.

## Notes

- Scripts read the model from `ANTHROPIC_MODEL` (default `claude-sonnet-4-6`) and
  the key from `ANTHROPIC_API_KEY`.
- `.env` (your real key) and the virtual environment are git-ignored and never committed.

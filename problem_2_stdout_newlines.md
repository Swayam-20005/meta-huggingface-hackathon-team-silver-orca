# Problem: STDOUT Format Violation with Newlines in Errors

**File:** `inference.py`
**Function:** `log_step` and exception handling in `run_task`

**Description:**
The mandatory STDOUT guidelines for the script state:
> "All fields on a single line with no newlines within a line."

However, if an API failure occurs, `inference.py` captures the exception and assigns it to `last_error = str(exc)`. This error string is eventually passed to `log_step` and directly interpolated into the output string via `error={error_val}`.

If the exception string contains newline characters (which is very common for traceback outputs, JSON parsing exceptions, or API error payloads like `"401: {'error': ... \n ...}"`), the STDOUT log formatting will be broken across multiple lines, causing the evaluator/validator script to fail to parse the `[STEP]` log correctly.

**Code Snippet:**
```python
def log_step(step: int, action: str, reward: float, done: bool, error: Optional[str]) -> None:
    error_val = error if error else "null"
    done_val = str(done).lower()
    print(
        f"[STEP] step={step} action={action} reward={reward:.2f} done={done_val} error={error_val}",
        flush=True,
    )
```

**Impact:**
Any multi-line error breaks the strict `grep` or parsing rules expected by the hacking assessment system.

**Proposed Fix:**
Sanitize `error_val` to replace or remove newlines before printing:
```python
    if error_val != "null":
        error_val = error_val.replace("\n", " ").replace("\r", " ")
```

# Problem: JSON Code Block Parsing Error

**File:** `inference.py`
**Function:** `_parse_json(raw: str)`

**Description:**
The `_parse_json` function attempts to strip markdown code blocks by removing the first line containing ```` ` and the trailing ```` `. However, if the text starts with ```` ` but does not contain a newline character (e.g., if the raw text is literally just `"```"` or a truncated markdown output), the `cleaned.index("\n")` call will raise a `ValueError: substring not found`.

**Code Snippet:**
```python
    if cleaned.startswith("```"):
        first_newline = cleaned.index("\n") # <--- This assumes a newline exists!
        cleaned = cleaned[first_newline + 1:]
```

**Impact:**
Instead of failing gracefully or returning an unstripped string for downstream JSON decode fallback, this crashes the parsing unconditionally, propagating a `ValueError` rather than correctly attributing a JSON structure failure.

**Proposed Fix:**
Check if `\n` is actually present before splitting, or split using a safer mechanism:
```python
    if cleaned.startswith("```"):
        if "\n" in cleaned:
            cleaned = cleaned[cleaned.index("\n") + 1:]
        else:
            cleaned = ""
```

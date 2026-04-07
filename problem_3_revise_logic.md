# Problem: Multi-line string flaw in Revise section logic

**File:** `environment/env.py`
**Function:** `_handle_revise(self, action: Action, info: dict)`

**Description:**
The `_handle_revise` logic is meant to update a specific section (Subjective `S`, Objective `O`, Assessment `A`, or Plan `P`) in the current medical draft. It relies on splitting `_current_draft` utilizing `lines = self._current_draft.split("\n")` and searching for lines beginning with a `section` prefix (e.g., `S: `). 
However, the SOAP fields are populated from LLM output, and they regularly contain multi-line text (e.g. `\n` in the user's `subjective` history). 

Because the draft is flattened initially using `\n` separated values in `_soap_to_text`:
```python
def _soap_to_text(soap: SOAPNote) -> str:
    return (
        f"S: {soap.subjective}\n"
        f"O: {soap.objective}\n"
        f"A: {soap.assessment}\n"
        f"P: {soap.plan}"
    )
```

If a section contains literal `\n` inside it, `split("\n")` will distribute one logical SOAP section across multiple elements in the array. When `_handle_revise` replaces the starting line (the only one starting with `S: `), it strands any subsequent lines of that section as orphaned pieces of text in the parsed document.

**Impact:**
Agent attempts to revise a section with multiple sentences safely will irreparably corrupt the formatting of the entire note by splicing unrelated text and stranding broken sentences.

**Proposed Fix:**
Use a more robust structured representation for the `_current_draft` (e.g. keeping it as a dictionary or the `SOAPNote` object itself) instead of manipulating string blobs, and only flatten to text strings during the observation or rendering phase.

# Problem: Revise section ignores grader checks due to Null `soap_note`

**File:** `environment/env.py`
**Function:** `_handle_revise` and `compute_reward`

**Description:**
When an agent submits a `revise_section` action, the `action.soap_note` field is left `None`.
In `environment/env.py`, `_handle_revise` processes the revision and patches the `_current_draft` string, but bypasses the actual `soap_note` building process. Finally, it calls `compute_reward(action, grader_score=0.0, ...)`. 

In `compute_reward` (in `environment/reward.py`):
```python
    conciseness  = _conciseness_bonus(action.soap_note)
    safe_lang    = _safe_language_score(action.soap_note)
    fmt          = _format_valid(action)
```
If `action.soap_note` is `None`:
- `_conciseness_bonus` returns `0.0`.
- `_safe_language_score` returns `1.0`.
- `_format_valid` evaluates to `1.0` (because `action_type != "submit_note"`).

Thus `weighted = 0.0 * 0.60 + 0.0 * 0.10 + 1.0 * 0.15 + 1.0 * 0.15 = 0.30`.
The agent will just earn the flat `0.30` score for any `revise_section` regardless of text quality, completely ignoring word limits, safe language in the revised text, or format correctness of the draft itself.

**Impact:**
Because `revise_section` doesn't populate a holistic `SOAPNote` structure to evaluate, agents are penalized by default on conciseness checks but effectively circumvent all safe language protections, as they are not tested against the real running draft. By design, the framework fails to score the revised model output.

**Proposed Fix:**
After updating `_current_draft`, the environment should structurally parse the draft back into a synthetic `SOAPNote` object and inject it into the `action.soap_note` before running `compute_reward`, or run the reward validators on `_current_draft` itself.

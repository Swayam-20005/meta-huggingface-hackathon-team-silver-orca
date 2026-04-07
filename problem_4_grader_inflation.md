# Problem: Unimplemented Graders Inflate Fallback Scores

**File:** `environment/env.py`
**Function:** `_handle_submit(self, action: Action, info: dict)`

**Description:**
Tasks currently don't implement a custom grader (e.g. `grade_easy` raises `NotImplementedError`). When `_handle_submit` catches `NotImplementedError`, it assigns a default `grader_score` of `0.5`:
```python
        # Attempt to grade via the task-specific grader
        ...
        except NotImplementedError:
            info["warning"] = "Grader not yet implemented; returning placeholder."
            grader_score = 0.5
```

At the same time, if the LLM inference script catches an error (e.g., API 401 Unauthorized or a timeout), it submits a valid fallback SOAP note:
```python
    action = Action(
        action_type="submit_note",
        soap_note=SOAPNote(
            subjective="Unable to generate.",
            objective="Unable to generate.",
            assessment="Unable to generate.",
            plan="Unable to generate.",
        ),
    )
```

Because this fallback note is short (< 400 words), lacks unsafe language, and passes the basic JSON schema bounds check, the reward sub-signals evaluate it perfectly:
- `conciseness` = 1.0 (weight 0.10)
- `safe_lang` = 1.0 (weight 0.15)
- `format_valid` = 1.0 (weight 0.15)
Using the default `grader_score` of 0.5 (weight 0.60), the agent earns a relatively high score:
`0.5 * 0.60 + 1.0 * 0.10 + 1.0 * 0.15 + 1.0 * 0.15 = 0.70`

**Impact:**
Instead of a robust agent assessment, the environment fundamentally rewards API failures or gracefully handled empty implementations over potentially nuanced but slightly flawed real answers. This is a severe logic error in the evaluation environment allowing agents to score 70% accuracy by submitting `"Unable to generate."` over and over.

**Proposed Fix:**
Instead of giving `0.5` points by default upon `NotImplementedError`, the environment logic should enforce task implementations or fail the test entirely (`0.0`). Additionally, word limits should potentially have a lower bound, or the fallback text should be flagged.

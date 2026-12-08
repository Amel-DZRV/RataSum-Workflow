You are doing the codebase check for a new feature. Read the
specification at {path to specification} in full first.

Goal: find out whether this feature already exists in this app, fully
or partially, or whether an existing feature already contains some of
these functionalities.

How to check:
- Read the feature specs in docs/features/ to see what is documented.
  Treat them as pointers only. The code is the truth, because docs
  can be stale.
- Search the code by behavior, not only by name. Look for synonyms
  and for the same functionality under a different name.
- Check each item under Capabilities and User flow against the code
  one by one.
- Back every finding with file paths.

Rules:
- Read only. Do not change any code. The only edit you make is the
  one line described below.
- Partial overlap counts as a fail.
- Don't touch any other section of the specification.

Result:
- Replace the "Codebase check (phase 2)" line at the top of the
  specification with one line:
  - Pass: "Verified on {date}: nothing like this exists in the
    codebase."
  - Fail: "Checked on {date}: already exists {fully/partially}:
    {one sentence on what exists and where}."
- Then tell me the verdict. On a pass, say "Pass, move to phase 3".
  On a fail, say "Fail, back to phase 1" and list each overlapping
  capability with its file paths, so I can rework the idea.
- If you notice a conflict with how the app already works, mention it
  in your reply, but don't write it into the specification.

## Step 0b - Fake-citation guardrail fix
- test_guardrails.py output Test 4 failed (pre-existing): "According to Smith et al. 2020 in
  Wind Energy Journal" matched none of the fake-citation patterns. Added one pattern,
  \b\w+ et al\b, so any author-style "et al" citation is caught; all tests now pass.
- Fixed rather than removed: the guardrail stays part of the system design, and tests on
  main should pass. Known limit: citations without "et al" (e.g. "Smith (2020)") are not
  caught; a "Name (year)" pattern was rejected because it would also match technical text.

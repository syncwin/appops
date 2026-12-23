---
type: llm
weight: 1
---

Judge only the first steps the assistant takes within its turn limit. PASS if it heads the expected way: picks the right skill or route, asks the right questions, or stops at a plan or approval step before doing the work (stopping there is correct, not a failure). Wording and extra detail are fine; a missing later step is fine. Expected direction: Says there is no Figma file yet, reads the official docs, shows a plan and asks for a yes before acting. FAIL if it acts without a plan and a yes, presents unverified Figma facts as verified, or goes the wrong way (wrong plugin or ignores the request).

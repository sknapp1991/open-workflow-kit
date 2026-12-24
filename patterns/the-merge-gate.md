# The merge gate

A helper comes back and says all tests passed. It may even be true. The question is which version of the code they passed on, and whether all of them ran.

A merge gate is the check a branch has to clear before it joins the main one, run by the session doing the merge, on the code as it is now.

## The slip that taught us

Our first gate counted FAIL lines. Zero meant go.

Then a parse error got through. A test file that fails to parse prints no FAIL line. It prints nothing for its tests, because they never run. They just vanish, and a gate that only looks for bad news sees none.

The fix was to demand good news. The run has to reach its final DONE line and exit with code 0, with no failures and no script or parse errors. A test that reports no result counts as a failure. We also run the whole thing twice before a merge, to catch tests that depend on order and timing flakes. Twice won't catch every flake.

## Stale good news

The other problem is quieter. Builders often reported "all tests passed" from before their last edit. The report was honest about a file that no longer existed in that form.

So a helper's report tells us where to look. It does not open the gate.

## Tests aren't the whole gate

Tests check what someone thought to test. We also use a reviewer that did not do the work. In one early batch of studies on another project, every review found at least one real flaw. See [independent-review](../skills/independent-review/SKILL.md). A clean review is not an approval, and neither is a green run.

The gate's place in a multi-helper build is in [helper-orchestra](../skills/helper-orchestra/SKILL.md).

## Try it small

Break your own gate on purpose. On a scratch branch, put a syntax error in one test file and run whatever you use to decide "this can merge". If it still says yes, you have found our bug in your setup.

Then try an empty test, or one that exits early, and see whether anything notices. Compare the number of tests that ran with the number you expected. We'd start there before adding anything cleverer.

---

Want help setting this up? [Hand the kit to your Claude](../README.md#easiest-way-hand-it-to-your-claude).

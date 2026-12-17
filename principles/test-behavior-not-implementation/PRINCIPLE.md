# Test Behavior, Not Implementation

Apply when you write, change, or keep a test.

A test is a claim about what users of the code can observe through its interface: return values, errors, state they can read back, and effects on outside systems. Private helpers, internal call order, and intermediate data are implementation.

Judge each test against two imagined edits:

- **Break the behavior** (a wrong value, a skipped or doubled effect). If the test still passes, it proves nothing. The usual causes are a loose assertion, an expected value computed by the code under test, a restated constant the code never reads, and an assertion on data the test built itself.
- **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.

Keep a test that catches the first edit and survives the second; rewrite or delete the rest. Drive the code through its public interface with a concrete input, and derive the expected value from the requirement, not from a run of the code. What an external service receives is behavior; a call to an internal helper is not. Pair "this never happens" with a case where it does happen, so the test shows it can see the effect. Assert the error type callers branch on, not the message.

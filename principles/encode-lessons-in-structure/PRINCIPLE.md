# Encode Lessons in Structure

Apply when you catch yourself writing the same instruction a second time, or notice a recurring correction.

Encode the rule as a type, lint, runtime check, or test instead of more text. An enforced constraint still holds when the next agent has not read the instruction. Pick the enforcement closest to the mistake: remove the opportunity, then types, then an existing lint or runtime check, then a behavior test. Prefer existing mechanisms over new infrastructure.

If the fix is structural, ship only the structural fix and delete the prose it replaces. If the lesson needs judgment and cannot be encoded, make the instruction prominent and show the failure it prevents.

Check the guard with [negative control](../../playbooks/negative-control/PLAYBOOK.md), including valid use. A guard that rejects valid behavior has not encoded the rule.

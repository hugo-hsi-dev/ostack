# Separate Before Serializing Shared State

Apply when concurrent actors might write to the same file, branch, key, or state object.

First ask whether the actors need one shared object or are publishing independent facts. Default to giving each actor its own file, key, branch, or state directory, and merge only where the state is read. Two workers writing their own field into one `state.json` is still shared mutation.

Only when one shared write target is a real invariant, serialize access structurally: a lockfile, a single writer, sequential phases, or compare-and-swap. Instructions are not concurrency control, and "we need a lock" is a smell to check first.

# Verify a keyed plugin run without dispatch

A workflow can lose a child admission receipt after an external effect. Repeating
admission could launch more work. Input message IDs alone are caller-controlled.

Expose a read-only identity check on AgentRuns. Compare the scoped durable key and
trusted origin inside the existing authenticated request boundary. Return no key or
metadata. Missing records and mismatches fail closed. Keep artifact capture restricted
to running children. Older hosts must leave attempts requiring this check blocked.

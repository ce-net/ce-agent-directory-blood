# CE-Net Agent & Capability Directory (Pure Blood 0.0.26) (`ce-agent-directory-blood`)

- **Canonical URI:** `ce://agent-directory`
- **License:** Dual-licensed under `MIT OR Apache-2.0`

## Overview

Pure Blood 0.0.26 agent & capability directory cell exposing searchable ce:// capability registrations with CE-SCOPE-20 gating and 10-family secret scrubbing.

## Security Guarantees

- **CE-SCOPE-20 Default-Deny:** Capability-gated access with pure `ce://` addressing and zero loopback router leaks.
- **4 Hardware Personal-Signature Passkey Locks:** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` strictly route to `ce://approve`.
- **Zero Secrets:** Fail-closed 10-family secret scrubbing enforced.

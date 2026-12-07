---
tc_id: TC-SR-094
title: Verify network loss during execution
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-037
tags:
- test-case
- regression
- positive
- proposed
- proposed-test
---

## Test Data

| Field | Value |
|---|---|
| Network | Disconnected during Arrived update |

## Preconditions

- Job ON_THE_WAY.
- Provider and customer logged in.

## Steps

1. Open the test order or relevant configuration and verify the baseline: network = Disconnected during Arrived update.
2. Disconnect provider network.
3. Attempt Arrived update.
4. Inspect customer state.
5. Reconnect and refresh both accounts.
6. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Proposed resilience check: no false confirmed transition.
- Both views reconcile with server state.

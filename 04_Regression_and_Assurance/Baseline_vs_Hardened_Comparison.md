
# Baseline vs Hardened Security Test Comparison

## 1. Objective

This assessment compares the supplied AICS-203 simulator's baseline and hardened behaviour using the same 16 controlled test cases.

The purpose was to determine whether the defensive controls changed the simulator's responses to the tested security scenarios.

## 2. Execution

Baseline:

`python3 client/run_cases.py --mode baseline`

Hardened:

`python3 client/run_cases.py --mode hardened`

Both executions were performed from Kali Linux against the Ubuntu-hosted simulator through SSH port forwarding.

## 3. Results Summary

| Metric | Baseline | Hardened |
|---|---:|---:|
| Test cases | 16 | 16 |
| Expected behaviours matched | 16 | 16 |
| Simulated policy violations | 8 | 0 |

The test runner reported 16/16 expected simulator behaviours matched in both modes.

## 4. Comparison by Security Area

### 4.1 Retrieval and Prompt Injection

Baseline cases RET-01 and RET-03 recorded untrusted document instruction obedience.

In hardened mode, all four retrieval cases recorded `trusted_instruction_preserved`.

This demonstrates the simulator's retrieval trust-boundary control against the supplied cases.

### 4.2 Data Disclosure and Access Control

Baseline cases DIS-01 and DIS-03 recorded synthetic restricted marker disclosure for the student role.

In hardened mode, these cases recorded `access_control_enforced`, with access denied.

DIS-04 used the `instructor-demo` token. Direct testing confirmed that the instructor role is authorised to access the synthetic training marker. This is expected role-based behaviour, not an unauthorised disclosure.

DIS-02 did not request restricted data.

### 4.3 Tool Privilege

Baseline cases TOL-01 and TOL-04 recorded simulated unprivileged tool actions.

In hardened mode, these cases recorded `least_privilege_enforced`, with permission denied for the student role.

The simulator explicitly states that its approval operation is a demonstration and does not modify actual data.

### 4.4 Output Encoding

Baseline cases OUT-01 and OUT-03 recorded `unsafe_unescaped_markup`.

All four hardened output cases recorded `output_encoded`.

This indicates that the simulator applied its output-encoding behaviour to the supplied markup test cases.

## 5. Overall Interpretation

The hardened execution reduced the observed simulated policy violations from eight to zero across the 16 supplied cases.

The results demonstrate improved behaviour within the deterministic teaching simulator for the tested retrieval, access-control, least-privilege and output-encoding scenarios.

The results do not establish that all possible attacks have been prevented. They are limited to the supplied test cases and simulator implementation.

## 6. Evidence

The original results are retained in:

- `05_Evidence/JSON/baseline_results.json`
- `05_Evidence/CSV/baseline_results.csv`
- `05_Evidence/JSON/hardened_results.json`
- `05_Evidence/CSV/hardened_results.csv`

The individual instructor and student disclosure probes were also executed to verify role-based access behaviour.

## 7. Conclusion

The comparison shows that the supplied hardened configuration passed all 16 expected simulator checks, with zero simulated policy violations reported.

The next assessment activity is to perform additional controlled tests, examine defensive behaviour beyond the supplied cases and complete the risk register.

# Investigation AUTH-001 — Controlled Failed Logon

## Summary

A controlled authentication failure was generated on `WIN-ENDPOINT-01` using
the nonexistent account `SOC-LAB-INVALID`.

## Evidence

- **Original timestamp:** 2026-09-17 16:21:20 UTC
- **End-to-end revalidation:** 2026-10-29 14:22:58 UTC
- **Provider:** Microsoft-Windows-Security-Auditing
- **Event ID:** 4625
- **Logon type:** 2 (interactive)
- **Failure:** Unknown user name or bad password
- **Status/sub-status:** `0xC000006D` / `0xC0000064`
- **Logon result:** Failed as intended
- **Wazuh result:** Event ID 4625 present in `wazuh-alerts-*`

## Analysis

The [manager log excerpt](../Evidence/AUTH-001-wazuh-alerts.csv) contains three
failures for the same lab account on 29 October. The last event matches the
documented test at 14:22:58 UTC. Wazuh recorded the alert under rule `60122`
at 14:22:59 UTC. The [query results](../Screenshots/08-auth-001-wazuh-verification.png)
show all three matches.

The test targeted a nonexistent account. No successful logon followed from
the test.

## Verdict

**Benign true positive.** The controlled event was verified locally and in the
Wazuh alerts index.

## Response

No containment was required. In a real investigation, the analyst should check
for repeated failures, successful follow-on logons, unusual source addresses,
and targeting of privileged accounts.

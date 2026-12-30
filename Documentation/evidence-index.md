# Evidence Index

The public repository contains the reviewed Wazuh evidence listed below.
Additional local-only screenshots remain excluded until identifiers are
redacted and the events are verified manager-side.

| File | Purpose | Review status |
|---|---|---|
| `01-wazuh-services-and-api.png` | Manager, indexer, and dashboard active; unauthenticated API request reaches the service and returns the expected HTTP 401 challenge | Published |
| `02-active-agent.png` | `WIN-ENDPOINT-01` active in Wazuh | Published |
| `03-fim-overview.png` | Current FIM added/modified/deleted overview | Published |
| `04-fim-filter-context.png` | FIM dashboard filters and current time window | Published |
| `05-fim-rule-details.png` | Rules 554, 550, and 553 with event types | Published |
| [08-auth-001-wazuh-verification.png](../Screenshots/08-auth-001-wazuh-verification.png) | Datasette query of three Windows 4625 alerts from the Wazuh manager | Published |
| [AUTH-001-wazuh-alerts.csv](../Evidence/AUTH-001-wazuh-alerts.csv) | Selected fields from the three manager records, including the Windows and Wazuh timestamps | Published |
| `PS-001-rule-test.txt` | Sanitized Wazuh 4.14.7 rule-engine output showing rule 100101 and alert generation | Published |
| `06-failed-logon-4625-clean.png` | Controlled Windows 4625 event | Local only; redact identifiers |
| `07-powershell-4104-marked.png` | Controlled PowerShell 4104 marker | Local only; redact identifiers |

## AUTH-001 source and verification

The source is the Wazuh manager's daily alert log at
`/var/ossec/logs/alerts/2026/Oct/ossec-alerts-29.json`. The CSV preserves
`data.win.system.systemTime` as `event_utc` and the Wazuh `timestamp` as
`manager_time`. It omits raw messages, source addresses and security identifiers.

To reproduce the screenshot, import the CSV into SQLite as `wazuh_alerts`
with the first row as column names. Run this query in Datasette or SQLite.

```sql
SELECT event_utc, agent, event_id, logon_type,
       rule_id, level, status, sub_status
FROM wazuh_alerts
WHERE event_id = 4625 AND target_user = 'SOC-LAB-INVALID'
ORDER BY event_utc;
```

The last Windows event occurred at 14:22:58 UTC. The manager recorded its
level 5 alert at 14:22:59 UTC. The screenshot documents the archived manager
records. The [original test notes](../Evidence/AUTH-001-event-summary.txt)
separately describe the Wazuh Discover check.

## Evidence boundaries

FIM and failed-logon manager-side evidence is verified. PS-001 has separate
proof of local Event 4104 generation and manager-side rule-engine validation.
Live endpoint-forwarded Rule 100101 indexing is outside the published evidence
scope; the repository does not claim that final hop.

## Publication set

The active publication set is:

`01-wazuh-services-and-api.png`, `02-active-agent.png`,
`03-fim-overview.png`, `04-fim-filter-context.png`,
`05-fim-rule-details.png`, and `08-auth-001-wazuh-verification.png`.

Screenshots 06-07 and images in `Screenshots/archive/` are local working
evidence and should not be published unless specifically reviewed and redacted.

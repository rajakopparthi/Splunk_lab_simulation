# Findings and observations

## Windows security events
The lab screenshots show Windows security event ingestion and review. Event IDs visible/relevant to the investigation include successful logon (4624), failed logon (4625), account lockout (4740), and process creation (4688). Confirm event IDs and fields against the source logs before reuse.

## Suspicious process search
A search for `mhta.exe` returned three matching events in the screenshot. A process name by itself is not proof of malicious activity; investigate command line, parent process, user, timestamp, and destination/context.

## Failed login analysis
The screenshot shows 24 failed-login events grouped as Alice: 14 and Charlie: 10. Treat these as observations from the lab data, not proof of a real attack.

## Alerts
The triggered-alert view shows eight brute-force-related alert records. Other alert configuration pages show no fired events for a separate alert/view. Keep these observations separate and do not describe all configured alerts as successfully triggered.

## Universal Forwarder
The screenshot shows forwarding configuration, but the forwarder status shown is inactive. Describe this as configuration exploration, not verified successful forwarding.

## Limitations
This was a controlled learning lab using available log data. No production deployment or confirmed real-world incident response is claimed.

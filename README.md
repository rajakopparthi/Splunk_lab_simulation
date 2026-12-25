# Collaborative Splunk-Based Security Log Analysis and Brute-Force Investigation

## Project overview
A two-member collaborative hands-on lab using Splunk Enterprise to explore log ingestion, Windows security events, SPL searches, dashboards, alert configuration, and Universal Forwarder setup.

Both members worked on separate laptops and contributed equally to the project activities, investigation, testing, and documentation.

## Repository structure
- `screenshots/`: selected screenshots exported from the original 48-page lab PDF and organized by topic.
- `queries/`: SPL examples to validate against the exact searches used in the lab.
- `documentation/`: findings, observations, and limitations.
- `sample-logs/`: instructions for adding sanitized sample data only.

## Main activities evidenced
1. Splunk setup and data onboarding.
2. Windows security event ingestion and review.
3. SOC dashboard creation and visualization.
4. Search for `mhta.exe` (three matching events shown in the lab screenshot; this alone does not prove malicious activity).
5. Failed-login analysis (the screenshot shows 24 events grouped as Alice: 14 and Charlie: 10).
6. Brute-force-related alert configuration and triggered-alert review (one screenshot shows eight triggered records; these are alert records, not necessarily eight confirmed attacks).
7. Universal Forwarder configuration exploration.

## Team
Two student collaborators; equal contribution (50% each). Add both names and GitHub profile links here.

## Evidence notes
Screenshots are selected from the original 48-page PDF. Some pages show setup or configuration rather than successful end-to-end operation. In particular, do not claim the Universal Forwarder was successfully forwarding: the configuration screenshot shows it as inactive. Some alert configurations also show no fired events in their respective views.

## Reproduction
Review the screenshots and document the actual Splunk version, Windows version, indexes, sourcetypes, and SPL searches used. SPL examples must be verified against the source data before describing them as exact commands.

## Privacy
Before publishing, inspect screenshots and remove private usernames, IP addresses, hostnames, email addresses, tokens, and any other identifying or sensitive data.

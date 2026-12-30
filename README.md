# Incident Management Template

A starter, sample-only template for IT incident management: logging unplanned interruptions, setting priority from impact and urgency, tracking workarounds, and closing incidents only after service is restored and checked.

![Sample / Demo diagram](docs/diagram.png)

## What is inside
- `incident-management-template.csv` — sample incident register with fictional example records.
- `docs/incident-management-guide.md` — how to use the register and adapt it to your team.
- `scripts/incident-summary.py` — starter learning template (Python) that reads the CSV and prints a summary by category, priority and status.

## How to use
1. Copy the CSV and replace the sample records with your own incidents.
2. Set priority from impact (who is affected) and urgency (how fast it must be fixed).
3. Record the workaround that restored service, even if the root cause is still unknown.
4. Close an incident only after the user confirms service is working again.
5. Link recurring incidents to a problem record for root-cause work.

## Notes
Sample / demo content only. No real company data, no invented metrics, and no claim of production use. Scripts are starter learning templates — test before any real use.

## License
MIT — see LICENSE.

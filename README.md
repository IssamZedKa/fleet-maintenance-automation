# Fleet Maintenance Automation

Live demo: https://issamzedka.github.io/fleet-maintenance-automation/

A workflow automation demo for transport and logistics companies. Enter a vehicle's current kilometres, last service, service interval, inspection and insurance dates — the tool flags **Overdue / Due soon / Healthy**, estimates the service cost and due date, and prepares a ready-to-send driver + workshop alert.

## Features
- Vehicle form: plate, type, driver, route/depot, current km, last service km, interval, average km/day
- Inspection + insurance expiry checks
- Service package cost estimate (Basic / Standard / Full)
- Animated 4-step workflow with mobile vibration
- Fleet dashboard: total, overdue, due soon, healthy, upcoming budget
- Sample fleet, copy alert, CSV export (`fleet-maintenance.csv`)
- Dark-green responsive theme, single file, no dependencies

## How it works
`next service km = last service km + interval` · `km remaining = next service − current km` · `due in days = km remaining ÷ average km/day`. Overdue at ≤ 0 km, due soon within 1,500 km / 5 days, or when inspection/insurance is close.

In production this connects to telematics/GPS, Google Sheets/ERP, WhatsApp and email alerts.

Portfolio: https://issamzedka.github.io/issam-services/

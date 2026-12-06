# Mazraa · مزرعة — smart farm & irrigation desk

**Live site:** https://omnyaatef22.github.io/OMNA-Mazraa/
Part of [OMNA Automation Studio](https://omnyaatef22.github.io/OMNA-Automation-Projects/).

Mazraa is an n8n desk for a farm on reclaimed desert land. It covers irrigation and plant health:

- **Soil sensors.** Real probes or a LoRaWAN gateway post readings to a keyed webhook. Until probes are installed, each field follows a weather-driven model: the crop uses real ET0 × crop coefficient from Open-Meteo, and rain adds water. Alerts go out for dry soil near the wilting point, salinity above the crop's limit and weak batteries.
- **Morning irrigation plan (05:15).** Mazraa runs an FAO-56 water balance for each field using the live 4-day forecast. For each field it decides whether to irrigate (mm, m³, minutes and start time), skip because rain is coming, or wait. When salinity is high, it adds a leaching fraction. On hot days it starts irrigation earlier. Gemini adds one tip per field in English and Egyptian Arabic but never changes the numbers.
- **Approvals and valves.** The manager taps Approve or Skip in the email or on Telegram. A confirm page appears first, so a link scanner can't start a pump. Approving logs the valve command and refills the field's soil column. Links from an older plan are closed when the plan is re-run.
- **Leaf doctor.** A scout photographs a plant from a phone form. Gemini names the likely problem, and its suggestions use active ingredients only, never brand names. Code turns that into a triage level, and serious cases are emailed to the manager.
- **Weekly water report (Sunday 08:00).** It compares water applied with a fixed daily schedule, field by field, and shows what was saved on pumping and how healthy the plants are.

All data lives in one Google Sheet with these tabs: Fields, Readings, Decisions, Diagnoses, Settings and Errors. Messages go out by email and Telegram. Mazraa does not use SMS.

## Workflows (7 · 134 nodes)

| File | What it does |
|---|---|
| `mazraa-0-setup.json` | Run it once. It creates the sheet with 6 sample fields (wheat, potato, greenhouse tomato, navel orange, onion, berseem) and 36 h of readings. |
| `mazraa-1-field-sensors.json` | Runs every 2 hours on the weather model and takes device readings at `POST /webhook/mazraa-reading` (header `x-device-key`). It also sends alerts. |
| `mazraa-2-irrigation-planner.json` | Runs at 05:15 and from form `/form/mazraa-plan`. It plans irrigation, adds AI tips and emails the approve links. |
| `mazraa-3-approvals-valves.json` | `GET/POST /webhook/mazraa-decision`: confirm page, valve command and field refill. |
| `mazraa-4-leaf-doctor.json` | Sub-workflow: Gemini plant diagnosis and triage. |
| `mazraa-5-scout-reports-errors.json` | Scout form `/form/mazraa-leaf`, the weekly water report and the error workflow. |
| `mazraa-6-website-live-api.json` | `mazraa-farm`, `mazraa-whatif`, `mazraa-leaf-check` (15/h), `mazraa-ask` (20/h). |

### Device reading example
```bash
curl -X POST https://YOUR-N8N/webhook/mazraa-reading \
  -H "x-device-key: <device_key from Settings>" -H "Content-Type: application/json" \
  -d '{"field_id":"F3","moisture":14.2,"ec":2.1,"soil_temp":19.5,"battery":88}'
```
While a probe keeps reporting, the model leaves that field alone. If the probe is silent for 6 hours, the model takes over again.

## Setup
1. Import every file into n8n. Connect these credentials: Google Sheets OAuth2, Gmail OAuth2, Google Gemini (PaLM) API and Telegram (optional).
2. Run **Mazraa 0** and copy the spreadsheet ID it returns. Replace `YOUR_SPREADSHEET_ID` in workflows 1–6 with that ID.
3. Replace `YOUR_LEAF_WORKFLOW_ID` with the ID of Mazraa 4.
4. Set **Mazraa 5** as the error workflow of the others.
5. In the **Settings** tab, check these values:
   - `farm_lat` and `farm_lng`
   - `manager_email`
   - `telegram_chat_id`
   - `n8n_base`
   - `site_url`
   - `water_cost_egp_m3`
   - `baseline_mm_day`
6. Publish workflows 1–6.

The farm is a fictional sample in Wadi El Natrun, and its probes are simulated. The weather is real. When n8n is offline, the website shows recorded results from `recorded.json`.

Built with n8n by Omneya.

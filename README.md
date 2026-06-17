# AssureVoice Control Plane

Static MVP demo for an enterprise voice-agent assurance product.

## What It Shows

- Readiness dashboard with launch gates and risk metrics
- Agent registry for connected voice agents
- Scenario builder for synthetic call templates
- Run reports with transcripts, scorecards, and violations
- Production monitor for transcript/event ingestion
- Monetization screen with pilot and ARR pricing
- Evidence bundle export as JSON

## Open Locally

Open `index.html` directly in a browser, or serve the folder with any static server.

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Demo Actions

- Click **Run 50 Calls** to simulate a test sweep and update readiness gates.
- Click **Ingest Event** to add a production transcript review item.
- Use **Export Evidence** in Run Reports to download a JSON audit bundle.
- Add a sandbox agent or scenario template from the Registry and Scenario screens.

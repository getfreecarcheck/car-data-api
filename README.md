# GetFreeCarCheck car data API and AI-assistant connector

Free UK car data for developers and AI assistants: how reliable each model is (first-time MOT fail rate against the
average car of the same age), the faults it fails on most, typical mileage by age, safety recalls, CO2, ULEZ and car
tax, for over 500 UK car and van models from over 92 million DVSA MOT tests, each counted once. Check any car by its
number plate too, in your own code or right in your assistant's chat.

**One free key opens all of it:** 100 registration lookups a month and 100 model-data calls a day, by email, with no card.
[Get your free key](https://developers.getfreecarcheck.co.uk/#key) and send it with every call.

- **Free key:** https://developers.getfreecarcheck.co.uk/#key
- **Docs, every field:** https://developers.getfreecarcheck.co.uk/docs
- **REST base:** `https://api.getfreecarcheck.co.uk/v1` (your key in the `X-Api-Key` header, CORS on) · [OpenAPI 3.1](https://api.getfreecarcheck.co.uk/v1/openapi.json)
- **AI-assistant connector (MCP, Streamable HTTP):** `https://api.getfreecarcheck.co.uk/mcp` · registry name `uk.co.getfreecarcheck/car-data`

## Use it in your assistant

[Get your free key](https://developers.getfreecarcheck.co.uk/#key), put it in place of `YOUR_API_KEY`, paste your line and ask.

**Claude app:** Settings, Connectors, Add custom connector, then paste this address.\
**ChatGPT:** Settings, Apps and connectors, turn on developer mode, Create, then paste the same address.

```text
https://api.getfreecarcheck.co.uk/mcp?key=YOUR_API_KEY
```

**Claude Code:**

```sh
claude mcp add --transport http getfreecarcheck https://api.getfreecarcheck.co.uk/mcp --header "X-Api-Key: YOUR_API_KEY"
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "getfreecarcheck": { "url": "https://api.getfreecarcheck.co.uk/mcp", "headers": { "X-Api-Key": "YOUR_API_KEY" } } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "getfreecarcheck": { "type": "http", "url": "https://api.getfreecarcheck.co.uk/mcp", "headers": { "X-Api-Key": "YOUR_API_KEY" } } } }
```

Tools: `car_reliability`, `compare_cars`, `most_reliable_cars`, `mileage_check`, `car_safety_recalls`, `ulez_check`,
`road_tax`, `check_vehicle` (any car by its number plate), `search` and `fetch`. Ask in plain English, and the answer
comes back in the chat with its source and a link to the full figures. [More on the connector](https://developers.getfreecarcheck.co.uk/mcp).

## Use it in code

```sh
curl -H "X-Api-Key: YOUR_API_KEY" https://api.getfreecarcheck.co.uk/v1/reliability/ford/fiesta
curl -H "X-Api-Key: YOUR_API_KEY" https://api.getfreecarcheck.co.uk/v1/vehicles/AB12CDE/check
npm install getfreecarcheck      # JavaScript and TypeScript: ./npm
pip install getfreecarcheck      # Python: ./pypi
```

## Add a free car check to your website

Paste a box into any page: [build yours](https://developers.getfreecarcheck.co.uk/widget). On WordPress, install the
plugin in [`wordpress/getfreecarcheck`](wordpress/getfreecarcheck) and use `[getfreecarcheck]` or
`[getfreecarcheck_reliability make="ford" model="fiesta"]`.

## Browser extension
GetFreeCarCheck for Autotrader puts the same data on every Autotrader advert: reliability for the model and year, the faults worth checking, mileage for its age and the car's own MOT history. Free on [Chrome](https://chromewebstore.google.com/detail/iahmdhbnekgofbjjfblhminibekopepe). More: https://getfreecarcheck.co.uk/autotrader-extension

## Plans

Start free: 100 registration lookups a month and 100 model-data calls a day, with no card. Grow into a paid plan for more
lookups and unmetered model data ([see the plans](https://developers.getfreecarcheck.co.uk/pricing)). Free plans show a
[GetFreeCarCheck.co.uk](https://getfreecarcheck.co.uk) link wherever the data appears.

## Licence

Code in this repository: MIT. Our figures in the API: the [API terms](https://getfreecarcheck.co.uk/developers/terms).
Contains public sector information licensed under the Open Government Licence v3.0, from the DVSA and the VCA.

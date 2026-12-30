# GetFreeCarCheck: UK car data API for Python

Car reliability, common MOT faults, mileage norms, safety recalls and CO2 for over 500 UK car and van models, from over
92 million DVSA MOT tests, each counted once. Any car by its number plate too: every MOT test, defects, the mileage record
with rollback warnings, ULEZ, car tax and recalls.

**Start with a free key:** 100 registration lookups a month and 100 model-data calls a day, by email, with no card.
[Get your free key](https://developers.getfreecarcheck.co.uk/#key) and every method below is yours.

```sh
pip install getfreecarcheck
```

```python
import os

from getfreecarcheck import GetFreeCarCheck

gfc = GetFreeCarCheck(key=os.environ["GFC_KEY"])  # your free key
r = gfc.reliability("Ford", "Fiesta")
print(f"{r['data']['name']}: {r['data']['failRate']}% first-time MOT fails")
print(r["meta"]["attribution"])  # credit line to show with the data

car = gfc.check("AB12 CDE")  # vehicle, MOT history, mileage, ULEZ, tax, recalls
```

Every answer carries `meta`: the sources, licence, a dated citation and the matching page on getfreecarcheck.co.uk.
Free plans show a [GetFreeCarCheck.co.uk](https://getfreecarcheck.co.uk) link wherever the data appears.

- Docs and every field: https://developers.getfreecarcheck.co.uk/docs
- OpenAPI: https://api.getfreecarcheck.co.uk/v1/openapi.json
- AI assistants (MCP), on the same key: https://developers.getfreecarcheck.co.uk/mcp
- Plans: https://developers.getfreecarcheck.co.uk/pricing

## Browser extension
GetFreeCarCheck for Autotrader puts the same data on every Autotrader advert: reliability for the model and year, the faults worth checking, mileage for its age and the car's own MOT history. Free on [Chrome](https://chromewebstore.google.com/detail/iahmdhbnekgofbjjfblhminibekopepe). More: https://getfreecarcheck.co.uk/autotrader-extension

Contains public sector information licensed under the Open Government Licence v3.0, from the DVSA and the VCA.

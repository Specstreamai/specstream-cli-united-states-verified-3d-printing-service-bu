# United States Verified 3D Printing Service Bureaus CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Local Service Businesses v2 Directory** (36,106,322 total rows across global verified local service business lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "United States Verified 3D Printing Service Bureaus"
```

## Sample Schema

Columns: `name`, `category`, `website`, `city`, `region`, `country`, `web_label`, `conf_label`, `status`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-local-service-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.

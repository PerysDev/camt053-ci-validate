# camt053-ci-validate

Free GitHub Action that validates bank statements and e-invoices in CI with the EuroDoc Worker: CAMT.053, MT940, XRechnung, and ZUGFeRD.

```yaml
- uses: actions/checkout@v4
- uses: PerysDev/camt053-ci-validate@v1
  with:
    files: "fixtures/**/*.xml invoices/*.pdf"
```

Each file is posted to `https://eurodoc-camt053-api.perysdev.workers.dev/v1/convert`. The step prints `PASS` or `FAIL` per file, with the validation error (for example, a balance checksum mismatch), and fails the job when any file is invalid.

Inputs:

- `files` (required): space-separated glob patterns; `**` is supported.
- `format` (optional): `camt053`, `mt940`, `xrechnung`, or `zugferd`. Empty means auto-detect.

Files leave the runner and are sent to the Worker for validation. Do not use this Action on documents you may not share with a third-party service.

Batch validation and API keys: https://eurodoc-camt053-api.perysdev.workers.dev/sales. Stripe stays on TEST checkout.

OFAC-blocked jurisdictions receive HTTP 403. RapidAPI is excluded.

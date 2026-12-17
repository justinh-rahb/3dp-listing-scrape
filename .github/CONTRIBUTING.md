# Contributing to 3D Printer Listing Tracker

Open an issue for a bug or proposed feature, then submit a focused pull request against `main`. Describe the problem, the resulting behavior, and the checks you performed. Support and review depend on maintainer availability.

## Local checks

Follow the README for the supported Python environment and reuse an existing `.venv` or `venv`.
Before running Python or installing dependencies, check the repository and nearby task directories for `.venv`, `venv`, or a documented environment and reuse it when available.

```sh
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

Use fixtures or mocked responses for routine checks. For scraper changes, validate parsing, currency and price handling without modifying live listing data. Verify the Compose build for deployment changes and preserve the data volume.

Keep dependency manifests and lockfiles in sync. Update the relevant documentation when behavior or configuration changes.

## Data and security

Use synthetic data in examples, tests, screenshots, and reports. Do not commit secrets, tokens, `.env` files, personal information, live data exports, databases, backups, or generated reports. Report vulnerabilities privately using the [security policy](SECURITY.md).

## Community and license

Follow the [code of conduct](CODE_OF_CONDUCT.md). Contributions are provided under the repository's [MIT license](../LICENSE).

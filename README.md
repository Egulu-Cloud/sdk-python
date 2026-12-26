<img src="./logo.png" width="104" alt="Egulu Cloud">

# Egulu Cloud SDK for Python

[![Release v0.1.0](docs/release.svg)](https://github.com/Egulu-Cloud/sdk-python/releases/tag/v0.1.0) [![Python · 3.10+](docs/runtime.svg)](#install) [![Apache License 2.0](docs/license.svg)](LICENSE)

List locations from a Python script, then handle API errors by status and code. The SDK uses the Python standard library.

[**Install**](#install) &nbsp; · &nbsp; [First request](#list-available-locations) &nbsp; · &nbsp; [Documentation](https://egulu.cloud/developers) &nbsp; · &nbsp; [API reference](https://docs.egulu.cloud/api/) &nbsp; · &nbsp; [Issues](https://github.com/Egulu-Cloud/sdk-python/issues)

[![PYTHON example — from egulu_sdk import Client Client().locations_list()](docs/example.png)](#list-available-locations)

## Install

In a Python 3.10+ virtual environment, install the wheel from the GitHub release.

```sh
python -m pip install https://github.com/Egulu-Cloud/sdk-python/releases/download/v0.1.0/egulu_sdk-0.1.0-py3-none-any.whl
```

A [source distribution](https://github.com/Egulu-Cloud/sdk-python/releases/download/v0.1.0/egulu_sdk-0.1.0.tar.gz) is also available. Check which environment contains the SDK with `python -m pip show egulu-sdk`.

## List available locations

Supply a short-lived Egulu access token through the `PLAT_ACCESS_TOKEN` environment variable in the process running the example. Keep the token out of source files and logs.

Save this example as `locations.py` and run `python locations.py`.

```python
from egulu_sdk import Client

client = Client()
for location in client.locations_list()["locations"]:
    print(location["locationId"])
```

The script prints one location ID per line. It reads `GET /v1/locations` without creating any resources.

## Handle an API error

An API problem includes an HTTP status and a code you can use in your script. To handle authentication failures separately, replace the loop above with the following.

```python
from egulu_sdk import ProblemError

try:
    result = client.locations_list()
except ProblemError as error:
    if error.status == 401:
        raise SystemExit("Supply a fresh access token.") from None
    raise
else:
    print(len(result["locations"]))
```

If Python cannot find `egulu_sdk`, run the install command and the script with the same interpreter. The package name uses a hyphen and the Python import uses an underscore.

## Releases and support

The [v0.1.0 release](https://github.com/Egulu-Cloud/sdk-python/releases/tag/v0.1.0) includes [SHA-256 checksums](SHA256SUMS) and software bills of materials in SPDX format. This project uses the [Apache License 2.0](LICENSE).

- [Report a client issue](https://github.com/Egulu-Cloud/sdk-python/issues) with your SDK version and Python version. Include a minimal example using sample data.
- For help with your account or project, email [support@egulu.cloud](mailto:support@egulu.cloud).
- Report vulnerabilities privately to [security@egulu.cloud](mailto:security@egulu.cloud). Keep tokens, personal information and project details out of public issues.

[Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Egulu Cloud](https://egulu.cloud/)

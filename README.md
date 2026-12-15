# egulu-sdk (Python)

Use the Egulu API from Python 3.10 or later. The SDK has no runtime dependencies. With a credential configured, list available locations without creating resources.

## Install

```sh
python -m pip install https://github.com/Egulu-Cloud/sdk-python/releases/download/v0.1.0/egulu_sdk-0.1.0-py3-none-any.whl
```

```python
from egulu_sdk import Client

client = Client()
for location in client.locations_list()["locations"]:
    print(location["locationId"])
```

Errors are `ProblemError` (RFC 9457) with `.code`. Transient failures are retried with the same `requestId`, so a repeated call is deduplicated by the server.

## Downloads and support

[Version 0.1.0](https://github.com/Egulu-Cloud/sdk-python/releases/tag/v0.1.0) includes SHA-256 checksums and a software bill of materials. Download the assets and SHA256SUMS into one directory and run `sha256sum -c SHA256SUMS` on Linux to check the files.

[Developer guide](https://egulu.cloud/developers) · [API reference](https://docs.egulu.cloud/api/) · [Report a problem](https://github.com/Egulu-Cloud/sdk-python/issues) · [Private support](https://egulu.cloud/contact)

Keep tokens, personal information and project data out of public issues.

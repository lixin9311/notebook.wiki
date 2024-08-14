# Local test config

```bash
export GITHUB_COM_TOKEN=
export RENOVATE_TOKEN=
export RENOVATE_CONFIG_FILE=./renovate.json
export LOG_LEVEL=debug

renovate --schedule="" --require-config=ignored --onboarding=false --dry-run=full lixin9311/testground

# or locally local
renovate --platform=local --onboarding=false
```

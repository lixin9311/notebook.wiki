## Local test config

```bash
export GITHUB_COM_TOKEN=
export RENOVATE_TOKEN=
export RENOVATE_CONFIG_FILE=./renovate.json
export LOG_LEVEL=debug

renovate --schedule="" --require-config=ignored --onboarding=false --dry-run=full lixin9311/testground

# or locally local
renovate --platform=local --onboarding=false
```

## Testing with real repo

```bash
#!/bin/bash

set -euo pipefail

GITLAB_TOKEN=glpat-QKJvW9f3FggcMzfGWs4r
GITHUB_TOKEN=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

GITLAB_TOKEN=${GITLAB_TOKEN:?Need to set GITLAB_TOKEN}
GITHUB_TOKEN=${GITHUB_TOKEN:?Need to set GITHUB_TOKEN}

RENOVATE_PLATFORM=${RENOVATE_PLATFORM:-gitlab}
RENOVATE_ONBOARDING=false
RENOVATE_REQUIRE_CONFIG=ignored
LOG_LEVEL=debug
RENOVATE_CONFIG_FILE=/renovate.json

# check if renovate.json exists
if [[ ! -f "renovate.json" ]]; then
    echo "renovate.json does not exist"
    exit 1
fi

if [[ -z "$1" ]]; then
    echo "Need to specify an argument, e.g. --dry-run=full org/repo"
    exit 1
fi

docker run -it --rm \
    -v "$(pwd)/renovate.json:/renovate.json" \
    -e RENOVATE_PLATFORM="$RENOVATE_PLATFORM" \
    -e RENOVATE_TOKEN="$GITHUB_TOKEN" \
    -e RENOVATE_ONBOARDING="$RENOVATE_ONBOARDING" \
    -e RENOVATE_REQUIRE_CONFIG="$RENOVATE_REQUIRE_CONFIG" \
    -e LOG_LEVEL="$LOG_LEVEL" \
    -e RENOVATE_CONFIG_FILE="$RENOVATE_CONFIG_FILE" \
    -e RENOVATE_GITHUB_COM_TOKEN="$GITHUB_TOKEN" \
    --name renovatebot renovate/renovate --schedule="" $@
```
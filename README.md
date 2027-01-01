# offline-logs-to-clickhouse
Offline Logs Processing for ClickHouse.

Build the local converter with `docker compose build`. The image uses Alpine 3.25.1 and Go 1.27.5. The separate lognormalizer recipe can be built with `docker build ./lognormalizer`.

# cnpg-teleport

CloudNativePG PostgreSQL container for Teleport's PostgreSQL backend: the CNPG
`standard` image (pgaudit, pgvector, pg-failover-slots) plus the `wal2json`
logical decoding plugin, which Teleport needs to read its change feed.

## Available Versions

<!-- VERSIONS_START -->

| Tag     | Base Version                                        |
| ------- | --------------------------------------------------- |
| `16.16` | `ghcr.io/cloudnative-pg/postgresql:16.16-standard-bookworm` |

<!-- VERSIONS_END -->

## Usage

```bash
docker pull ghcr.io/expnt/containers/cnpg-teleport:<tag>
```

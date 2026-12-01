<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-iso20022</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-iso20022/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-iso20022/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-iso20022/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-iso20022?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/iso20022/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-iso20022</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that parses **SWIFT MT** (MT103, MT202/COV,
MT940, MT942) and **ISO 20022 MX** (pacs.008, pacs.002, pain.001, camt.053,
camt.054) payment messages into typed, queryable rows. DuckDB ATTACHes the worker
over Apache Arrow IPC; you `SELECT` against table functions that take a glob of
message files (or an inline message) and emit one row per message plus child rows
per statement-line / transaction.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/iso20022/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'iso20022' AS iso20022 (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-iso20022'
);

-- Sniff the SWIFT MT message type of an inline FIN message.
SELECT iso20022.main.iso20022_mt_type('{1:F01X}{2:I103X}{4:
:20:R
-}') AS mt;

-- Read the exact :32A: interbank settled amount of an inline MT103 as a
-- fixed-scale decimal.
SELECT iso20022.main.iso20022_mt103_amount('{1:F01X}{2:I103X}{4:
:20:R
:32A:260101EUR1234,56
-}') AS amount;

-- List the message types that have a dedicated entry/line exploder
-- function, with their reader.
SELECT message_type, reader_function, exploder_function
FROM iso20022.main.supported_messages
WHERE exploder_function IS NOT NULL
ORDER BY message_type;
```

## Documentation

- **[Orchard: vgi-iso20022](https://query.farm/products/orchard/connectors/iso20022/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/iso20022/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

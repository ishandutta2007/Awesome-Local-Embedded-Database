<p align="center">
  <img src="assets/banner.svg" alt="Awesome Local Embedded Database" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Local-Embedded-Database/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Local-Embedded-Database?style=flat-square&logo=github&color=yellow" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Local-Embedded-Database/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Local-Embedded-Database?style=flat-square&logo=github&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Local-Embedded-Database/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Local-Embedded-Database?style=flat-square&logo=github&color=red" alt="GitHub Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Local-Embedded-Database/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Local-Embedded-Database?style=flat-square&color=green" alt="License"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Local-Embedded-Database/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Local-Embedded-Database?style=flat-square&logo=github&color=orange" alt="Last Commit"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github"/></a>
</p>

# 🗄️ Awesome-Local-Embedded-Database

## 🏆 Top Local & Embedded Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on In-Process Storage Engines, Embedded SQL & Self-Hosted Key-Value Stores*  

**Last updated: March 2026** 📅

This repository tracks notable **SaaS platforms** ☁️ and **open-source projects** 📦 for **Local & Embedded Databases** 💾. These engines run inside your application process—no separate server, no network round-trip—storing data on local disk 💿 or in memory 🧠. They power mobile apps 📱, desktop software 🖥️, edge devices 🌐, and high-performance backend components ⚡ where latency and operational simplicity matter more than multi-node scale.

**Examples** include SQLite, DuckDB, RocksDB, LevelDB, LMDB, H2 Database, Realm, Couchbase Lite, Berkeley DB, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis** 🔓: This category is **overwhelmingly open-source at the engine layer**. **SQLite** is public domain and the most deployed database in the world. **DuckDB** is MIT-licensed and has a foundation ensuring perpetual open-source status. **RocksDB** is dual-licensed GPLv2/Apache 2.0. **LMDB** is OpenLDAP (BSD-like). The "SaaS" section is minimal because embedded databases are **libraries you link into your application**, not hosted services—the closest analogues are managed cloud services built on these engines (e.g., MotherDuck on DuckDB, Couchbase Capella on Couchbase Lite).

Contributions welcome! 🙌 Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [📦 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The **embedded/local database market** 💰 is estimated at **$8–12B annually** (2024), driven by mobile/edge computing 📱, IoT 🌐, and serverless analytics ☁️. The sector is **moderately concentrated** at the top—SQLite (ubiquitous), DuckDB (analytics), and RocksDB (key-value) dominate mindshare and production usage—while a long tail of specialized engines (LMDB, Realm, UnQLite, etc.) serves niche workloads. No single vendor captures the entire market; instead, workload specialization (OLTP vs OLAP, mobile vs server, sync vs standalone) creates natural segmentation.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) |
|---------|-------------|------------------------|------------------|----------------------------------|
| **[Couchbase Capella](https://www.couchbase.com/)** 🏢 | **Managed Couchbase**—the same engine as Couchbase Lite, extended to a managed cloud service. Couchbase Lite provides embedded mobile storage with sync to Capella. **Best for**: mobile apps needing embedded local storage with cloud sync. | $0.30/hour per node (~$219/month for 3-node cluster minimum) 💵 | Free tier: 1 cluster, 2 nodes, 8 GB RAM, 50 GB storage, 30-day trial; thereafter pay-as-you-go | **Public (NASDAQ: BASE)** — ~$1.5B market cap, ~$200M+ ARR (2024) 📈 |
| **[MotherDuck](https://motherduck.com/)** 🦆 | **Hybrid cloud/local platform built on DuckDB**—runs DuckDB in the browser and in the cloud, enabling analytics on local files without uploading data. **Best for**: teams wanting DuckDB's analytical performance with cloud collaboration and persistence. | $0/month (Lite) \| $250/month (Business) \| Custom (Enterprise) 💵 | **Lite (Free Forever):** 10 GB storage/month, 10 Compute Unit (CU) hours/month, 3 active users, 2 service accounts, Pulse Duckling size only, 1-day backup | **Private** — ~$100M+ valuation (Series B, 2023), ~66 public repos, 225 GitHub followers 🌟 |

---

## 📦 Open-Source GitHub Projects

| GitHub_Stars | Project | Description |
|-------|---------|-------------|
| [![Redis Stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers) | **[Redis](https://github.com/redis/redis)** ⚡ | **In-memory data structure store**—used as database, cache, message broker. **License**: BSD-3 (core), RSALv2/SSPLv1 (modules). **Persistence**: RDB snapshots + AOF. **Data types**: strings, hashes, lists, sets, sorted sets, streams, geospatial, bitmaps, hyperloglog. **Replication**: async primary-replica, Redis Cluster for sharding. **Modules**: RediSearch, RedisJSON, RedisTimeSeries, RedisBloom. **Best for**: caching, session stores, real-time leaderboards, pub/sub, rate limiting. |
| [![etcd Stars](https://img.shields.io/github/stars/etcd-io/etcd?style=social&color=white)](https://github.com/etcd-io/etcd/stargazers) | **[etcd](https://github.com/etcd-io/etcd)** 🔑 | **Distributed reliable key-value store**—Raft consensus, used by Kubernetes for cluster state. **License**: Apache-2.0. **Features**: watches, leases, transactions, multi-version concurrency control (MVCC). **Performance**: ~10K writes/sec on SSD. **Best for**: service discovery, configuration management, leader election, distributed locking. |
| [![ClickHouse Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** 📊 | **Column-oriented OLAP DBMS**—real-time analytical queries on billions of rows. **License**: Apache-2.0. **Engine**: MergeTree family (replacing, summing, aggregating, collapsing). **SQL**: ClickHouse SQL dialect (MySQL-compatible). **Integrations**: Kafka, S3, HDFS, JDBC, ODBC. **Best for**: real-time analytics, log analysis, time-series, user-facing dashboards. |
| [![LevelDB Stars](https://img.shields.io/github/stars/google/leveldb?style=social&color=white)](https://github.com/google/leveldb/stargazers) | **[LevelDB](https://github.com/google/leveldb)** 📦 | **Fast key-value storage library**—ordered mapping from string keys to string values. **License**: BSD-3-Clause. **Critical status**: **maintenance-only since 2021**—Google's README explicitly states "receiving very limited maintenance". **RocksDB is strictly superior**: forked from LevelDB, with multi-threaded compaction, better performance on IO-bound workloads, and active development. **Best for**: legacy applications already using LevelDB—**not recommended for new projects** due to limited maintenance. |
| [![RocksDB Stars](https://img.shields.io/github/stars/facebook/rocksdb?style=social&color=white)](https://github.com/facebook/rocksdb/stargazers) | **[RocksDB](https://github.com/facebook/rocksdb)** 🗿 | **Embeddable persistent key-value store for fast storage**—LSM-tree design with multi-threaded compactions, suitable for terabytes of data. **Built on LevelDB**: RocksDB was forked from LevelDB to scale to many CPU cores and fast storage. **Performance**: **100–400K ops/s** write on local SSD; **20–50MB** memory overhead for 10–100MB data. **Production users**: Meta (social graph), CockroachDB, TiKV, LinkedIn, Kafka Streams. **Column families**: native support for table isolation. **Merge operators**: atomic increment. **Crash safety**: WAL-based. **License**: dual GPLv2/Apache 2.0. **Best for**: server-side storage engines, write-heavy workloads, and applications needing fast persistent key-value storage at scale. |
| [![MongoDB Stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers) | **[MongoDB](https://github.com/mongodb/mongo)** 🍃 | **Document database**—flexible schema, horizontal scaling via sharding. **License**: SSPLv1. **Storage engines**: WiredTiger (default), in-memory. **Features**: aggregation pipeline, change streams, transactions, Atlas Search, time-series collections. **Best for**: general-purpose applications needing flexible schema and horizontal scale. |
| [![DuckDB Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | **[DuckDB](https://github.com/duckdb/duckdb)** 🦆 | **Embeddable, in-process, column-oriented SQL OLAP RDBMS**—MIT licensed, with a foundation ensuring perpetual open-source status. **Not an in-memory database**: fully supports disk-based persistence and offloading larger-than-memory operations to disk. **Columnar storage**: compressed columnar representation for efficient bulk updates. **Data ingestion**: read CSV, Parquet, JSON directly—`duckdb.read_csv("example.csv")`, `duckdb.read_parquet("example.parquet")`, `duckdb.sql("SELECT * FROM 'example.parquet'")`. **Python API**: `duckdb.sql("SELECT 42").show()`; relations can be referenced in subsequent queries. **Connection options**: `duckdb.connect()` for in-memory; `duckdb.connect(dbname)` for persistent. **Output formats**: `.df()` (Pandas), `.pl()` (Polars), `.write_parquet()`, `.write_csv()`. **Concurrency**: single-node vertical scalability; avoid sharing a single connection across threads. **Best for**: analytical workloads on local files—Parquet, CSV, JSON—without a server. |
| [![TimescaleDB Stars](https://img.shields.io/github/stars/TimescaleDB/timescaledb?style=social&color=white)](https://github.com/TimescaleDB/timescaledb/stargazers) | **[TimescaleDB](https://github.com/TimescaleDB/timescaledb)** 📈 | **Time-series SQL database**—PostgreSQL extension with automatic partitioning (hypertables). **License**: Apache-2.0 (core), Timescale License (enterprise features). **Features**: continuous aggregates, compression (90%+), data retention policies, hyperfunctions. **Best for**: time-series data, IoT telemetry, financial tick data, monitoring. |
| [![QuestDB Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers) | **[QuestDB](https://github.com/questdb/questdb)** 🚀 | **High-performance time-series SQL database**—column-oriented, SIMD-optimized, SQL with time-series extensions. **License**: Apache-2.0. **Ingestion**: InfluxDB line protocol, PostgreSQL wire protocol, HTTP API. **Best for**: high-throughput time-series, financial market data, observability. |
| [![Apache Doris Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | **[Apache Doris](https://github.com/apache/doris)** 🏗️ | **Real-time analytical database**—MPP architecture, MySQL protocol compatible. **License**: Apache-2.0. **Features**: columnar storage, vectorized query engine, materialized views, bitmap indexes. **Best for**: real-time dashboards, ad-hoc analytics, federated queries. |
| [![Apache Druid Stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers) | **[Apache Druid](https://github.com/apache/druid)** 🏹 | **Real-time analytical database**—columnar storage, roll-up, approximate algorithms. **License**: Apache-2.0. **Ingestion**: native Kafka/Kinesis, batch from S3/HDFS. **Best for**: sub-second analytical queries on streaming data, clickstream, event analytics. |
| [![Apache Iceberg Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) | **[Apache Iceberg](https://github.com/apache/iceberg)** ❄️ | **Open table format for huge analytic datasets**—ACID transactions, time travel, schema evolution, partition evolution. **License**: Apache-2.0. **Engines**: Spark, Flink, Trino, Presto, Dremio, Snowflake, BigQuery. **Best for**: data lakehouses, large-scale analytics with schema evolution. |
| [![Apache DataFusion Stars](https://img.shields.io/github/stars/apache/arrow-datafusion?style=social&color=white)](https://github.com/apache/arrow-datafusion/stargazers) | **[Apache DataFusion](https://github.com/apache/arrow-datafusion)** ⚙️ | **Extensible query engine**—built on Apache Arrow, supports SQL, DataFrame API. **License**: Apache-2.0. **Features**: partitioning, predicate pushdown, UDFs/UDAFs, custom execution plans. **Best for**: building custom databases, embedded analytics, datafusion-based systems. |
| [![SQLite Stars](https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white)](https://github.com/sqlite/sqlite/stargazers) | **[SQLite](https://github.com/sqlite/sqlite)** 💾 | **Public domain, embeddable SQL database**—the most widely deployed database engine in the world. **Single file**: the entire database lives in one cross-platform file. **Zero configuration**: no server, no setup—just `sqlite3 app.db`. **SQL support**: CREATE, SELECT, UPDATE, INSERT, DELETE, JOINs, indexes, triggers, views, JSON functions. **Python integration**: `sqlite3` module ships with Python—`conn = sqlite3.connect('app.db')`. **Durability controls**: `PRAGMA synchronous` (EXTRA/FULL/NORMAL/OFF); `PRAGMA integrity_check`; `VACUUM` to rebuild. **Backup**: `.backup backup.db` or `VACUUM INTO 'snapshot.db'`. **Limitations**: no date type—store ISO-8601 text or Unix seconds. **Best for**: mobile apps, desktop software, embedded systems, and any application needing a proven, zero-config SQL database in a single file. |
| [![Apache IoTDB Stars](https://img.shields.io/github/stars/apache/iotdb?style=social&color=white)](https://github.com/apache/iotdb/stargazers) | **[Apache IoTDB](https://github.com/apache/iotdb)** 🌡️ | **Time-series database for IoT**—SQL-like query language, built-in compression, edge-cloud sync. **License**: Apache-2.0. **Features**: alignment, downsampling, continuous queries, TTL. **Best for**: industrial IoT, sensor data, edge computing. |
| [![H2 Database Stars](https://img.shields.io/github/stars/h2database/h2database?style=social&color=white)](https://github.com/h2database/h2database/stargazers) | **[H2 Database](https://github.com/h2database/h2database)** ☕ | **Embeddable Java SQL database**—free to use and distribute, source included. **JDBC URL**: `jdbc:h2:~/test` for user directory; `jdbc:h2:./test` for current working directory. **Driver**: `org.h2.Driver`. **Reliability caveats**: "still a quite new product"—some features are dangerous and only supported when performance matters more than reliability: disabling file protection (`FILE_LOCK=NO`), disabling referential integrity. **Less-tested areas**: cluster mode, 2-phase commit, savepoints, LOBs over 2GB, optimizer plan selection. **Best for**: Java applications needing an embedded SQL database—accepting the documented reliability caveats. |
| [![Realm Stars](https://img.shields.io/github/stars/realm/realm-core?style=social&color=white)](https://github.com/realm/realm-core/stargazers) | **[Realm](https://github.com/realm/realm-core)** 🏰 | **Mobile database—a replacement for SQLite & ORMs**—SDKs for Swift, Objective-C, Java, Kotlin, C#, and JavaScript. **Core**: C++ database component (Apache-2.0). **Best for**: mobile apps needing an object-oriented database with cross-platform SDKs—accepting the Realm SDK ecosystem. |
| [![LMDB Stars](https://img.shields.io/github/stars/jnwatson/py-lmdb?style=social&color=white)](https://github.com/jnwatson/py-lmdb/stargazers) | **[LMDB](https://github.com/jnwatson/py-lmdb)** ⚡ | **Lightning Memory-Mapped Database**—tiny, memory-mapped, ordered key-value store. **Zero-copy reads**: mmap allows lookup and iteration without system calls. **Reader/writer transactions**: readers don't block writers, writers don't block readers; one concurrent write transaction per environment. **Multi-process safe**: environments can be opened by multiple processes on the same host—ideal for working around Python's GIL. **Larger than RAM**: OS pages data in and out transparently. **No background threads**: maintenance requires no external process. **Crash safety**: copy-on-write. **Memory**: ~data size. **Best for**: read-heavy workloads, caches, lookup tables, message queues, ML feature stores, and multi-process Python applications. |
| [![Couchbase Lite Stars](https://img.shields.io/github/stars/couchbase/couchbase-lite-core?style=social&color=white)](https://github.com/couchbase/couchbase-lite-core/stargazers) | **[Couchbase Lite](https://github.com/couchbase/couchbase-lite-core)** 📱 | **Embedded mobile database with sync**—C++ core (LiteCore) powering Couchbase Lite SDKs. **Query**: SQLite-based storage (upgraded to SQLite 3.51.3). **Sync**: built-in replication to Couchbase Server/Capella. **Best for**: mobile apps needing offline-first local storage with cloud sync—the embedded counterpart to Couchbase Capella. |
| [![UnQLite Stars](https://img.shields.io/github/stars/UnQLite/UnQLite?style=social&color=white)](https://github.com/UnQLite/UnQLite/stargazers) | **[UnQLite](https://github.com/UnQLite/UnQLite)** 📄 | **Embedded document store (BSD-2)**—adequate performance, questionable crash safety. **Best for**: simple embedded document storage with minimal requirements. |
| [![Berkeley DB Stars](https://img.shields.io/github/stars/berkeleydb/berkeleydb?style=social&color=white)](https://github.com/berkeleydb/berkeleydb/stargazers) | **[Berkeley DB](https://github.com/berkeleydb/berkeleydb)** 🏛️ | **Embedded database library**—originally from Sleepycat Software, acquired by Oracle in 2006. **License**: AGPL-3.0 for current unversioned line; older Sleepycat license for version 5. **Versioned packages**: `berkeley-db@5` preserved for compatibility—embedded databases are ABI and file-format dependencies, so downstream software can need specific major versions. **Status**: last release 2020—legacy only. **Best for**: maintaining legacy applications already using Berkeley DB—**not recommended for new projects**. |

### 🔧 Additional Strong Open-Source Options

- **Speedb** — RocksDB-compatible storage engine (Apache 2.0)—**dead**: website down, no release since January 2024. **Best for**: historical reference only—do not adopt.

**Frameworks for building custom systems**: For **embedded SQL with zero configuration**, **SQLite** is the default—public domain, single file, Python built-in. For **analytical workloads on local files**, **DuckDB** reads Parquet/CSV/JSON directly with columnar performance—MIT licensed with foundation governance. For **high-throughput persistent key-value storage**, **RocksDB** delivers 100–400K ops/s write with production proof at Meta and CockroachDB. For **read-heavy zero-copy workloads**, **LMDB** provides mmap-based reads and multi-process safety. For **Java embedded SQL**, **H2** offers JDBC access—accepting documented reliability caveats. For **mobile with sync**, **Couchbase Lite** provides embedded storage with replication to Capella. **Avoid LevelDB and Berkeley DB for new projects**—both are maintenance-only or legacy.

---

## 🤝 How to Contribute

1. Fork the repo. 🍴
2. Add/edit entries in `README.md` (follow existing format). ✏️
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source. 📝
4. Submit PR with a short explanation. 🚀

Star the repo if you find it useful! ⭐

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement. 📋
- **LevelDB is maintenance-only since 2021**: Google's README explicitly states it is "receiving very limited maintenance". **RocksDB was forked from LevelDB** and is strictly superior—multi-threaded compaction, better IO-bound performance, active development. Do not adopt LevelDB for new projects.
- **Berkeley DB is legacy**: Last release was 2020; Oracle acquired Sleepycat in 2006. The unversioned line is AGPL-3.0; version 5 uses the older Sleepycat license—both are preserved for compatibility, not new development.
- **H2 Database has documented reliability caveats**: "Still a quite new product"—disabling file protection (`FILE_LOCK=NO`) or referential integrity is only for situations where performance matters more than reliability. Cluster mode, 2-phase commit, savepoints, and LOBs over 2GB are **not equally well tested**.
- **DuckDB is not an in-memory database**: It fully supports disk-based persistence and offloading larger-than-memory operations to disk. The Python module `duckdb.sql()` uses a **global in-memory database**—create connection objects for packages to avoid hard-to-debug issues.
- **SQLite has no date type**: Store ISO-8601 text or Unix seconds and use `datetime()` functions. Use `PRAGMA foreign_keys=ON` to enforce referential integrity.
- **RocksDB requires C++20 / GCC >= 11**: The build environment must support modern C++. Memory overhead is **20–50MB** for 10–100MB data—acceptable for head nodes but non-trivial for embedded devices.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Local-Embedded-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Local-Embedded-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Local-Embedded-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Local-Embedded-Database&type=date&legend=top-left)

---

## 💖 Support

If you find this project helpful, please consider supporting it! 🙏

- ⭐ **Star** this repository
- 🍴 **Fork** it for your own use
- 📢 **Share** it with your network
- 🐛 **Report issues** or suggest improvements
- 💡 **Contribute** new entries or fixes

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4%E2%80%8D%F0%9F%9A%80-pink?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

<a href="https://github.com/sponsors/ishandutta2007">
  <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-%E2%98%95-yellow?style=for-the-badge&logo=buy-me-a-coffee" alt="Buy Me a Coffee"/>
</a>

**Thank you for your support!** 💜

---

<p align="center">
  <strong>Made for application developers, mobile engineers, and platform teams evaluating embedded and local database infrastructure.</strong> 🎯
</p>

<p align="center">
  Let's make embedded database choices more open, workload-aware, and honestly scoped. 🌍
</p>

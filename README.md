# Awesome-Local-Embedded-Database

# Awesome-Local-Embedded-Database

# Top Local & Embedded Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on In-Process Storage Engines, Embedded SQL & Self-Hosted Key-Value Stores*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Local & Embedded Databases**. These engines run inside your application process—no separate server, no network round-trip—storing data on local disk or in memory. They power mobile apps, desktop software, edge devices, and high-performance backend components where latency and operational simplicity matter more than multi-node scale.

**Examples** include SQLite, DuckDB, RocksDB, LevelDB, LMDB, H2 Database, Realm, Couchbase Lite, Berkeley DB, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category is **overwhelmingly open-source at the engine layer**. **SQLite** is public domain and the most deployed database in the world . **DuckDB** is MIT-licensed and has a foundation ensuring perpetual open-source status . **RocksDB** is dual-licensed GPLv2/Apache 2.0 . **LMDB** is OpenLDAP (BSD-like) . The "SaaS" section is minimal because embedded databases are **libraries you link into your application**, not hosted services—the closest analogues are managed cloud services built on these engines (e.g., MotherDuck on DuckDB, Couchbase Capella on Couchbase Lite).

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MotherDuck](https://motherduck.com/)**  
  **Hybrid cloud/local platform built on DuckDB**—runs DuckDB in the browser and in the cloud, enabling analytics on local files without uploading data. **Best for**: teams wanting DuckDB's analytical performance with cloud collaboration and persistence.

- **[Couchbase Capella](https://www.couchbase.com/)**  
  **Managed Couchbase**—the same engine as Couchbase Lite, extended to a managed cloud service. Couchbase Lite provides embedded mobile storage with sync to Capella. **Best for**: mobile apps needing embedded local storage with cloud sync.

## Open-Source GitHub Projects

- **[SQLite](https://github.com/sqlite/sqlite)**  
  **Public domain, embeddable SQL database**—the most widely deployed database engine in the world . **Single file**: the entire database lives in one cross-platform file . **Zero configuration**: no server, no setup—just `sqlite3 app.db` . **SQL support**: CREATE, SELECT, UPDATE, INSERT, DELETE, JOINs, indexes, triggers, views, JSON functions . **Python integration**: `sqlite3` module ships with Python—`conn = sqlite3.connect('app.db')` . **Durability controls**: `PRAGMA synchronous` (EXTRA/FULL/NORMAL/OFF); `PRAGMA integrity_check`; `VACUUM` to rebuild . **Backup**: `.backup backup.db` or `VACUUM INTO 'snapshot.db'` . **Limitations**: no date type—store ISO-8601 text or Unix seconds . **Best for**: mobile apps, desktop software, embedded systems, and any application needing a proven, zero-config SQL database in a single file.

- **[DuckDB](https://github.com/duckdb/duckdb)**  
  **Embeddable, in-process, column-oriented SQL OLAP RDBMS**—MIT licensed, with a foundation ensuring perpetual open-source status . **Not an in-memory database**: fully supports disk-based persistence and offloading larger-than-memory operations to disk . **Columnar storage**: compressed columnar representation for efficient bulk updates . **Data ingestion**: read CSV, Parquet, JSON directly—`duckdb.read_csv("example.csv")`, `duckdb.read_parquet("example.parquet")`, `duckdb.sql("SELECT * FROM 'example.parquet'")` . **Python API**: `duckdb.sql("SELECT 42").show()`; relations can be referenced in subsequent queries . **Connection options**: `duckdb.connect()` for in-memory; `duckdb.connect(dbname)` for persistent . **Output formats**: `.df()` (Pandas), `.pl()` (Polars), `.write_parquet()`, `.write_csv()` . **Concurrency**: single-node vertical scalability; avoid sharing a single connection across threads . **Best for**: analytical workloads on local files—Parquet, CSV, JSON—without a server.

- **[RocksDB](https://github.com/facebook/rocksdb)**  
  **Embeddable persistent key-value store for fast storage**—LSM-tree design with multi-threaded compactions, suitable for terabytes of data . **Built on LevelDB**: RocksDB was forked from LevelDB to scale to many CPU cores and fast storage . **Performance**: **100–400K ops/s** write on local SSD; **20–50MB** memory overhead for 10–100MB data . **Production users**: Meta (social graph), CockroachDB, TiKV, LinkedIn, Kafka Streams . **Column families**: native support for table isolation . **Merge operators**: atomic increment . **Crash safety**: WAL-based . **License**: dual GPLv2/Apache 2.0 . **Best for**: server-side storage engines, write-heavy workloads, and applications needing fast persistent key-value storage at scale.

- **[LMDB](https://github.com/jnwatson/py-lmdb)**  
  **Lightning Memory-Mapped Database**—tiny, memory-mapped, ordered key-value store . **Zero-copy reads**: mmap allows lookup and iteration without system calls . **Reader/writer transactions**: readers don't block writers, writers don't block readers; one concurrent write transaction per environment . **Multi-process safe**: environments can be opened by multiple processes on the same host—ideal for working around Python's GIL . **Larger than RAM**: OS pages data in and out transparently . **No background threads**: maintenance requires no external process . **Crash safety**: copy-on-write . **Memory**: ~data size . **Best for**: read-heavy workloads, caches, lookup tables, message queues, ML feature stores, and multi-process Python applications .

- **[LevelDB](https://github.com/google/leveldb)**  
  **Fast key-value storage library**—ordered mapping from string keys to string values . **BSD-3-Clause** license . **Critical status**: **maintenance-only since 2021**—Google's README explicitly states "receiving very limited maintenance" . **RocksDB is strictly superior**: forked from LevelDB, with multi-threaded compaction, better performance on IO-bound workloads, and active development . **Best for**: legacy applications already using LevelDB—**not recommended for new projects** due to limited maintenance.

- **[H2 Database](https://github.com/h2database/h2database)**  
  **Embeddable Java SQL database**—free to use and distribute, source included . **JDBC URL**: `jdbc:h2:~/test` for user directory; `jdbc:h2:./test` for current working directory . **Driver**: `org.h2.Driver` . **Reliability caveats**: "still a quite new product"—some features are dangerous and only supported when performance matters more than reliability: disabling file protection (`FILE_LOCK=NO`), disabling referential integrity . **Less-tested areas**: cluster mode, 2-phase commit, savepoints, LOBs over 2GB, optimizer plan selection . **Best for**: Java applications needing an embedded SQL database—accepting the documented reliability caveats.

- **[Realm](https://github.com/realm/realm-core)**  
  **Mobile database—a replacement for SQLite & ORMs**—SDKs for Swift, Objective-C, Java, Kotlin, C#, and JavaScript . **Core**: C++ database component (Apache-2.0) . **Best for**: mobile apps needing an object-oriented database with cross-platform SDKs—accepting the Realm SDK ecosystem.

- **[Couchbase Lite](https://github.com/couchbase/couchbase-lite-core)**  
  **Embedded mobile database with sync**—C++ core (LiteCore) powering Couchbase Lite SDKs . **Query**: SQLite-based storage (upgraded to SQLite 3.51.3) . **Sync**: built-in replication to Couchbase Server/Capella . **Best for**: mobile apps needing offline-first local storage with cloud sync—the embedded counterpart to Couchbase Capella.

- **[Berkeley DB](https://github.com/berkeleydb/berkeleydb)**  
  **Embedded database library**—originally from Sleepycat Software, acquired by Oracle in 2006 . **License**: AGPL-3.0 for current unversioned line; older Sleepycat license for version 5 . **Versioned packages**: `berkeley-db@5` preserved for compatibility—embedded databases are ABI and file-format dependencies, so downstream software can need specific major versions . **Status**: last release 2020—legacy only . **Best for**: maintaining legacy applications already using Berkeley DB—**not recommended for new projects**.

### Additional Strong Open-Source Options

- **UnQLite** — Embedded document store (BSD-2)—adequate performance, questionable crash safety . **Best for**: simple embedded document storage with minimal requirements.
- **Speedb** — RocksDB-compatible storage engine (Apache 2.0)—**dead**: website down, no release since January 2024 . **Best for**: historical reference only—do not adopt.

**Frameworks for building custom systems**: For **embedded SQL with zero configuration**, **SQLite** is the default—public domain, single file, Python built-in . For **analytical workloads on local files**, **DuckDB** reads Parquet/CSV/JSON directly with columnar performance—MIT licensed with foundation governance . For **high-throughput persistent key-value storage**, **RocksDB** delivers 100–400K ops/s write with production proof at Meta and CockroachDB . For **read-heavy zero-copy workloads**, **LMDB** provides mmap-based reads and multi-process safety . For **Java embedded SQL**, **H2** offers JDBC access—accepting documented reliability caveats . For **mobile with sync**, **Couchbase Lite** provides embedded storage with replication to Capella . **Avoid LevelDB and Berkeley DB for new projects**—both are maintenance-only or legacy .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **LevelDB is maintenance-only since 2021**: Google's README explicitly states it is "receiving very limited maintenance" . **RocksDB was forked from LevelDB** and is strictly superior—multi-threaded compaction, better IO-bound performance, active development . Do not adopt LevelDB for new projects.
- **Berkeley DB is legacy**: Last release was 2020; Oracle acquired Sleepycat in 2006 . The unversioned line is AGPL-3.0; version 5 uses the older Sleepycat license—both are preserved for compatibility, not new development .
- **H2 Database has documented reliability caveats**: "Still a quite new product"—disabling file protection (`FILE_LOCK=NO`) or referential integrity is only for situations where performance matters more than reliability . Cluster mode, 2-phase commit, savepoints, and LOBs over 2GB are **not equally well tested** .
- **DuckDB is not an in-memory database**: It fully supports disk-based persistence and offloading larger-than-memory operations to disk . The Python module `duckdb.sql()` uses a **global in-memory database**—create connection objects for packages to avoid hard-to-debug issues .
- **SQLite has no date type**: Store ISO-8601 text or Unix seconds and use `datetime()` functions . Use `PRAGMA foreign_keys=ON` to enforce referential integrity .
- **RocksDB requires C++20 / GCC >= 11**: The build environment must support modern C++ . Memory overhead is **20–50MB** for 10–100MB data—acceptable for head nodes but non-trivial for embedded devices .

---

**Made for application developers, mobile engineers, and platform teams evaluating embedded and local database infrastructure.**  
Let's make embedded database choices more open, workload-aware, and honestly scoped.

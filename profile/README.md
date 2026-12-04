# KxSystems GitHub Organization

Welcome to the KxSystems GitHub, the home of official open-source repositories from KxSystems.

---

## 🧠 Core Database & Language

Foundational projects for kdb+/q.

* **[kdb](https://github.com/KxSystems/kdb)** - Companion files for kdb+ and q
* **[kdb-taq](https://github.com/KxSystems/kdb-taq)** - Tools and schemas for TAQ-style data in kdb+. Also see [KDB-X Taq](https://github.com/KxSystems/taq) module.
* **[kdb-tick](https://github.com/KxSystems/kdb-tick)** - Tickerplant, RDB and pub/sub scripts
---

## 🧩 Language Interfaces

Language bindings for interacting with kdb+.

* **[pykx](https://github.com/KxSystems/pykx)** - Python‑first interface to kdb+/q
* **[embedR](https://github.com/KxSystems/embedr)** - Embed R inside q
* **[javakdb](https://github.com/KxSystems/javakdb)** - kdb+ IPC interface for Java
* **[jdbc](https://github.com/KxSystems/jdbc)** - JDBC client for kdb+
* **[csharpkdb](https://github.com/KxSystems/csharpkdb)** - .NET client library for interfacing with kdb+
* **[ffi](https://github.com/KxSystems/ffi/)** - Foreign Function Interface for kdb+
* **[rkdb](https://github.com/KxSystems/ffi/)** - R client library for kdb+
* **[jupyterq](https://github.com/KxSystems/jupyterq)** - Jupyter kernel for kdb+
* **[kxkdb](https://github.com/KxSystems/kxkdb)** - kdb+ interface for Rust
* **[jskdb](https://github.com/KxSystems/jskdb)** - JavaScript IPC deserialization/serialization

---

## 🚀 KDB-X Modules

> **KDB‑X** introduced a module framework to `q`. Projects in this section are **incompatible with earlier versions of kdb+**.

* **[module-template](https://github.com/KxSystems/module-template)** - A template repository for creating a new KDB-X module
* **[logging](https://github.com/KxSystems/logging)** - Logging utilities for KDB-X
* **[printf](https://github.com/KxSystems/printf)** - Formatted printing mirroring `printf` C99 standard
* **[csv](https://github.com/KxSystems/csv)** - csv loader with type inference
* **[fusionx](https://github.com/KxSystems/fusionx)** - Portable native library wrappers for KDB-X
* **[datagen](https://github.com/KxSystems/datagen)** - Functions for generating synthetic data for various domains
* **[taq](https://github.com/KxSystems/taq)** - Parse NYSE TAQ psv files and persist results in kdb+ format.
* **[dbmaint](https://github.com/KxSystems/dbmaint)** - Functions for making changes to a persisted kdb+ database.
* **[ax](https://github.com/KxSystems/ax)** - Components from the ax-libraries .
* **[unit-test](https://github.com/KxSystems/unit-test)** - Unit testing module for KDB-X.
* **[aws-sdk](https://github.com/KxSystems/awssdk)** - A module which wraps the AWS C++ SDK for KDB-X
* **[skia](https://github.com/KxSystems/qskia)** - A graphics interface module via the Skia library for KDB-X.
* **[tbl](https://github.com/KxSystems/tbl)** - Table utility functions

---

## 🔗 Integrations

Connectivity with external formats and messaging platforms.

> **KDB-X** has a native parquet integration that is recommended over the parquet read capabilities provided via arrowkdb. [link](https://portal.dl.kx.com/assets/raw/kdb-x/modules/pq/)

* **[arrowkdb](https://github.com/KxSystems/arrowkdb)** - Apache Arrow & Parquet integration
* **[hdf5](https://github.com/KxSystems/hdf5)** - HDF5 file support for kdb+
* **[protobufkdb](https://github.com/KxSystems/protobufkdb)** - kdb+ integration with Google Protocol Buffers
* **[ldap](https://github.com/KxSystems/ldap)** - kdb+ integration with LDAP
* **[mqtt](https://github.com/KxSystems/mqtt)** - MQTT messaging protocol interface
* **[solace](https://github.com/KxSystems/solace)** - Solace middleware client for kdb+
* **[kafka](https://github.com/KxSystems/kafka)** - kdb+ to Apache Kafka adapter

---

## 🏗️ Blueprints & Reference Architectures

Reference Architectures highlight frequent system patterns for combining KDB-X components to support real-time, historical, and AI solutions at scale.
Blueprints take this infrastructure and apply a specific use case with ready-to-use code, data, and deployment guidance.

* **[kdbx-tick-reference-architecture](https://github.com/KxSystems/kdbx-tick-reference-architecture)** - Basic and scalable tickerplant system architectures under KDB-X
* **[kx-sdk-reference-architectures](https://github.com/KxSystems/kx-sdk-reference-architectures)** - Docker and helm based reference architecture and deployment instructions to deploy Insights SDK architectures for ingesting & persisting data
* **[gpu-accelerated-tca](https://github.com/KxSystems/blueprints-gpu-accelerated-tca)** - A KDB-X reference implementation that runs Transaction Cost Analysis (TCA) on GPU, comparing analytic execution times head-to-head against an identical CPU implementation

---

## 🧰 ML & NLP

Machine Learning and Natural Language Processing related repositories.

> **KDB-X** has an `ai` module that provides vector database capabilities to kdb+ data stores that is useful for Retrieval Augmented Generation. [link](https://portal.dl.kx.com/assets/raw/kdb-x/modules/ai/)

* **[ml](https://github.com/KxSystems/ml)** - Machine Learning Toolkit
* **[nlp](https://github.com/KxSystems/nlp)** - Natural Language Processing library
* **[automl](https://github.com/KxSystems/automl)** - Automated Machine Learning Framework for kdb+

---

## 📘 Tutorials & Documentation

Learning resources, example projects, and official documentation.

* **[docs](https://github.com/KxSystems/docs)** - Source repository for KX documentation
* **[cookbook](https://github.com/KxSystems/cookbook)** - Companion files to the kdb+ Knowledge Base
* **[tutorials](https://github.com/KxSystems/tutorials)** - Step‑by‑step tutorials and walkthroughs
* **[mlnotebooks](https://github.com/KxSystems/mlnotebooks)** - Demonstration notebooks for Machine Learning
* **[accelerators-samples](https://github.com/KxSystems/accelerators-samples)** - Demonstration of Accelerator APIs accessed via REST 

---

## 🛠️ Tooling & Benchmarks

Developer tools, performance benchmarks, and productivity extensions.

* **[kx-vscode](https://github.com/KxSystems/kx-vscode)** - Visual Studio Code extension for kdb+/q
* **[kx-vscode-auth](https://github.com/KxSystems/kx-vscode-auth)** - Authentication support for the VS Code extension
* **[nyse-taq-benchmarks](https://github.com/KxSystems/NYSETAQBenchmarks)** - NYSE TAQ Benchmarks
* **[nano](https://github.com/KxSystems/nano)** - Raw I/O benchmarking utilities
* **[tsbs](https://github.com/KxSystems/tsbs)** - Time Series Benchmark Suite
* **[compression-test-taq](https://github.com/KxSystems/compression-test-taq)** - Compression performance testing for TAQ data

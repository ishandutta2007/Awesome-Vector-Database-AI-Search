![Awesome Vector Database & AI Search Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Vector-Database-AI-Search/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Vector-Database-AI-Search?style=social" alt="GitHub stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Vector-Database-AI-Search/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Vector-Database-AI-Search

## 🧠 Top Vector Database & AI Search Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Vector Similarity Search, Hybrid Retrieval & RAG Infrastructure*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Vector Databases & AI Search**. These tools store high-dimensional embeddings and enable semantic similarity search, powering retrieval-augmented generation (RAG), recommendation systems, and AI agent memory.



**Examples** include MongoDB Atlas Vector Search, Pinecone, Qdrant Cloud, Weaviate Cloud, Milvus (Zilliz), Chroma Cloud, Turbopuffer, LanceDB, pgvector (Supabase/Neon), Elasticsearch, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This is one of the strongest categories for open-source alternatives. **Qdrant**, **Milvus**, **Weaviate**, and **pgvector** are all production-grade and widely deployed. Independent testing of 100,000 OpenAI embeddings showed Qdrant achieving 99.3% recall at 7.2ms latency with the lightest idle memory footprint, while pgvector delivered 95.4% recall (98.4% after tuning) at 6.6ms . The trade-off versus SaaS is operational ownership—you manage the cluster, backups, and scaling.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global vector database market is estimated at **\.1 billion to \.1 billion in 2026** (up from ~\.5B–\.2B in 2025, growing at ~23%–28% CAGR). The sector is **moderately fragmented** rather than winner-take-all: a large cohort of specialized pure-play startups (Pinecone, Qdrant, Weaviate, Milvus/Zilliz) competes alongside incumbent database giants (MongoDB, Elastic, PostgreSQL/pgvector) and cloud hyperscalers, though consolidation is accelerating.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Paid Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[MongoDB Atlas Vector Search](https://www.mongodb.com/products/platform/atlas-vector-search)** | Native vector search within MongoDB Atlas, allowing embeddings to be stored alongside operational data and queried with the same document model; eliminates the need for a separate vector database for teams already on MongoDB. | Dedicated clusters (M10+) start at ~\/mo; Flex/serverless options scale with usage. | **Free forever (M0):** 512 MB storage, max 3 search/vector indexes, up to 8,192 dimensions, 10 GB/7-day transfer. | ~\.7B market cap (~\.78B TTM revenue) |
| **[pgvector on Supabase/Neon](https://github.com/pgvector/pgvector)** | Managed Postgres with the pgvector extension; keeps vectors next to relational data with HNSW and IVFFlat indexes. The extension itself is open-source (PostgreSQL License), with managed Postgres providers adding operational convenience. | **Supabase Pro:** \/mo + overages. **Neon Launch:** ~\/mo est. (\.106/CU-hr + \.35/GB-mo). | **Supabase Free forever:** 500 MB DB, 50K MAUs, 5 GB egress (pauses after 7 days idle). **Neon Free forever:** 1 GB DB, 100 CU-hrs/mo, 100 projects, 5 GB egress. | Supabase: \.5B valuation; Neon: \ (acquired by Databricks) |
| **[Elasticsearch](https://www.elastic.co/)** | Distributed search engine with dense vector search and hybrid BM25 fusion; best suited for teams already running Elasticsearch for keyword search who want to add semantic retrieval without a new system. | **Elastic Cloud Hosted:** Standard starts at ~\/mo (120 GB across 2 zones); Serverless billed per VCU-hour. | **14-day free trial** on Elastic Cloud with full access to Search & vector capabilities (self-managed Basic license is free forever). | ~\.8B–\.9B market cap (~\.87B TTM revenue) |
| **[Pinecone](https://www.pinecone.io/)** | The serverless vector database standard; fully managed with no infrastructure to operate, instant scaling to zero, and a clean API. Positioned as the default choice for teams that want zero ops overhead and are willing to pay per-vector pricing. | **Standard / Builder:** ~\–\/mo base minimum + usage; Enterprise starts at ~\/mo. | **Free forever (Starter):** ~2 GB index storage (~100K 1536-dim vectors), 2M write units/mo, 1M read units/mo. | \ valuation (~\+ est. ARR) |
| **[Weaviate Cloud](https://console.weaviate.cloud/)** | Managed Weaviate with built-in vectorizer modules, BM25 hybrid search, and multi-tenancy; open-source core under BSD-3-Clause with some enterprise features (namespaces, shard self-recovery) gated behind paid tiers. | **Flex:** Starts at ~\/mo pay-as-you-go; scales to Premium & dedicated enterprise. | **Free forever (Sandbox):** 1 cluster, up to 100,000 objects, 1 GB RAM, 10 GB disk, 1 collection (3 tenants). | ~\ valuation (\.7M total funding) |
| **[Milvus (Zilliz Cloud)](https://zilliz.com/)** | Managed Milvus, the Kubernetes-native vector database designed for billion-scale workloads; Zilliz Cloud offers serverless and dedicated deployment options. The open-source Milvus is Apache-2.0. | **Serverless / Dedicated:** Starts at ~\.30/GB or ~\/mo for baseline dedicated clusters. | **Free forever:** Up to 5 GB storage (~1M vectors depending on dimensionality) on a serverless cluster. | \ total funding (Series B; valuation undisclosed) |
| **[LanceDB Cloud](https://lancedb.com/)** | Managed version of LanceDB, the embedded vector database on the Lance columnar format; supports disk-based indexes on local disk or S3, with multi-node serving in the paid Enterprise edition. | **Cloud:** Usage-based starting around ~\/mo depending on writes, queries, and S3 storage. | **Free trial credits** for Cloud development; core embedded OSS library (\pip install lancedb\) is free forever locally. | \.5M total funding (Series B; valuation undisclosed) |
| **[Qdrant Cloud](https://cloud.qdrant.io/)** | Managed version of the open-source Qdrant engine (Rust-based); offers high-performance filtering, hybrid search, and quantization. The self-hosted core is Apache-2.0, with cloud adding managed operations and support. | **Standard:** Hourly usage-based billing for CPU, memory, and disk (99.5% uptime SLA). | **Free forever:** 1 single-node cluster (0.5 vCPU, 1 GB RAM, 4 GB disk; ~1M 768-dim vectors); suspends after 1 week idle. | \+ total funding (\ Series B; valuation undisclosed) |
| **[Chroma Cloud](https://www.trychroma.com/)** | Managed version of Chroma, the developer-friendly embedded vector database popular for prototyping and small-to-mid scale RAG; cloud offering adds persistence and scaling beyond local file-based usage. | **Team:** \/mo (includes \ credits); usage at ~\.50/GiB write, ~\.33/GiB-mo storage *(Cloud wound down post-Replit acquisition)*. | **Starter (prior to wind-down):** \/mo with \ free usage credits; core OSS ChromaDB remains free forever. | \ seed valuation (acquired by Replit) |
| **[Turbopuffer](https://turbopuffer.com/)** | Serverless vector and full-text search engine built on object storage (S3); designed for cost-efficient large-scale retrieval with a focus on simplicity and predictable pricing. | **Launch:** \/mo minimum (usage-based); Scale starts at \/mo; Enterprise at \,096+/mo. | **No free tier or free trial:** Commercial-only model starting at the \/mo Launch minimum. | Seed-stage (valuation undisclosed; ~\ ARR trajectory reported) |

## 🛠️ Open-Source GitHub Projects

- **[Meilisearch](https://github.com/meilisearch/meilisearch)** [![GitHub stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  Lightning-fast, hyper-relevant search engine written in Rust (MIT) with built-in hybrid search combining full-text and vector similarity search.

- **[Milvus](https://github.com/milvus-io/milvus)** [![GitHub stars](https://img.shields.io/github/stars/milvus-io/milvus?style=social&color=white)](https://github.com/milvus-io/milvus/stargazers)  
  Cloud-native vector database (Apache-2.0) designed for massive scale; Kubernetes-native architecture with separate compute and storage, GPU acceleration options, and multiple index types (HNSW, IVF, DiskANN).

- **[Faiss](https://github.com/facebookresearch/faiss)** [![GitHub stars](https://img.shields.io/github/stars/facebookresearch/faiss?style=social&color=white)](https://github.com/facebookresearch/faiss/stargazers)  
  Meta's C++/Python library (MIT) for efficient similarity search and clustering of dense vectors, supporting GPU acceleration and billion-scale indexing.

- **[Qdrant](https://github.com/qdrant/qdrant)** [![GitHub stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance vector database written in Rust (Apache-2.0); excellent metadata filtering with pre-filtering HNSW traversal, quantization (scalar, product, binary), and hybrid search.

- **[Chroma](https://github.com/chroma-core/chroma)** [![GitHub stars](https://img.shields.io/github/stars/chroma-core/chroma?style=social&color=white)](https://github.com/chroma-core/chroma/stargazers)  
  Embedded vector database (Apache-2.0) optimized for developer experience; runs in-process or as a server, with automatic embedding support. Popular for RAG prototyping.

- **[Typesense](https://github.com/typesense/typesense)** [![GitHub stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  Fast, typo-tolerant open-source search engine (GPL-3.0) with native vector search, semantic search, and hybrid keyword + vector retrieval.

- **[pgvector](https://github.com/pgvector/pgvector)** [![GitHub stars](https://img.shields.io/github/stars/pgvector/pgvector?style=social&color=white)](https://github.com/pgvector/pgvector/stargazers)  
  PostgreSQL extension (PostgreSQL License) adding vector similarity search with HNSW and IVFFlat indexes. The pragmatic choice when vectors belong next to relational data.

- **[Weaviate](https://github.com/weaviate/weaviate)** [![GitHub stars](https://img.shields.io/github/stars/weaviate/weaviate?style=social&color=white)](https://github.com/weaviate/weaviate/stargazers)  
  Open-source vector database (BSD-3-Clause) with built-in vectorizer modules, GraphQL API, and native hybrid search (BM25 + vector fusion).

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Community-driven, Apache-2.0 licensed search and analytics suite with k-NN vector search, neural search plugins, and hybrid retrieval.

- **[LanceDB](https://github.com/lancedb/lancedb)** [![GitHub stars](https://img.shields.io/github/stars/lancedb/lancedb?style=social&color=white)](https://github.com/lancedb/lancedb/stargazers)  
  Embedded vector database (Apache-2.0) on the Lance columnar format; disk-based indexes on local disk or S3, BM25 full-text and hybrid search with rerankers.

- **[Vespa](https://github.com/vespa-engine/vespa)** [![GitHub stars](https://img.shields.io/github/stars/vespa-engine/vespa?style=social&color=white)](https://github.com/vespa-engine/vespa/stargazers)  
  Open-source search and AI engine (Apache-2.0) from Yahoo; combines vector search, lexical search, and structured filtering in a single query language.

- **[hnswlib](https://github.com/nmslib/hnswlib)** [![GitHub stars](https://img.shields.io/github/stars/nmslib/hnswlib?style=social&color=white)](https://github.com/nmslib/hnswlib/stargazers)  
  Header-only C++ library with Python bindings (Apache-2.0) implementing fast approximate nearest neighbor search using Hierarchical Navigable Small World graphs.

- **[Marqo](https://github.com/marqo-ai/marqo)** [![GitHub stars](https://img.shields.io/github/stars/marqo-ai/marqo?style=social&color=white)](https://github.com/marqo-ai/marqo/stargazers)  
  End-to-end multimodal vector search engine (Apache-2.0) that handles inference, indexing, and hybrid search for text and images.

## ⚠️ Notes & Disclaimers

- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Architecture varies**: Qdrant, Milvus, Weaviate, and Chroma are dedicated vector databases; pgvector is an extension to an existing database; Elasticsearch/OpenSearch are search engines with vector capabilities; LanceDB is embedded. These are not direct substitutes—evaluate whether you need a standalone database, an extension, or an embedded engine.

- **Open-core gating**: Weaviate requires an Enterprise key for namespaces and shard self-recovery; Chroma's hybrid search is cloud-paid; LanceDB's multi-node serving requires Enterprise . Qdrant, Milvus, and OpenSearch keep access control free.

- **Benchmark claims from vendors are workload-dependent**; independent testing on your own data and query patterns is essential. Memory sizing for HNSW indexes is often the primary cost driver—10M vectors at 1536 dimensions require ~80GB of RAM .

- **SaaS platforms** add managed operations and scaling but charge per-vector or per-query; verify pricing at your expected scale before committing.



---



**Made for ML engineers, AI application developers, and architects building retrieval-augmented generation and semantic search systems.**  

Let's make vector search more open, measurable, and user-controlled.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Vector-Database-AI-Search&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Vector-Database-AI-Search&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Vector-Database-AI-Search&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Vector-Database-AI-Search&type=date&legend=top-left)

## ☕ Support

Thank you for exploring **Awesome Vector Database & AI Search**! 🙌  
If you found this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 the repository with others.

If you'd like to support my open-source work, you can buy me a coffee via my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007) ❤️.

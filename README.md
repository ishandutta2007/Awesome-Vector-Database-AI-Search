# Awesome-Vector-Database-AI-Search

# Top Vector Database & AI Search Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Vector Similarity Search, Hybrid Retrieval & RAG Infrastructure*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Vector Databases & AI Search**. These tools store high-dimensional embeddings and enable semantic similarity search, powering retrieval-augmented generation (RAG), recommendation systems, and AI agent memory.

**Examples** include MongoDB Atlas Vector Search, Pinecone, Qdrant Cloud, Weaviate Cloud, Milvus (Zilliz), Chroma Cloud, Turbopuffer, LanceDB, pgvector (Supabase/Neon), Elasticsearch, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is one of the strongest categories for open-source alternatives. **Qdrant**, **Milvus**, **Weaviate**, and **pgvector** are all production-grade and widely deployed. Independent testing of 100,000 OpenAI embeddings showed Qdrant achieving 99.3% recall at 7.2ms latency with the lightest idle memory footprint, while pgvector delivered 95.4% recall (98.4% after tuning) at 6.6ms . The trade-off versus SaaS is operational ownership—you manage the cluster, backups, and scaling.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Vector Search](https://www.mongodb.com/products/platform/atlas-vector-search)**  
  Native vector search within MongoDB Atlas, allowing embeddings to be stored alongside operational data and queried with the same document model; eliminates the need for a separate vector database for teams already on MongoDB.

- **[Pinecone](https://www.pinecone.io/)**  
  The serverless vector database standard; fully managed with no infrastructure to operate, instant scaling to zero, and a clean API. Positioned as the default choice for teams that want zero ops overhead and are willing to pay per-vector pricing .

- **[Qdrant Cloud](https://cloud.qdrant.io/)**  
  Managed version of the open-source Qdrant engine (Rust-based); offers high-performance filtering, hybrid search, and quantization. The self-hosted core is Apache-2.0, with cloud adding managed operations and support.

- **[Weaviate Cloud](https://console.weaviate.cloud/)**  
  Managed Weaviate with built-in vectorizer modules, BM25 hybrid search, and multi-tenancy; open-source core under BSD-3-Clause with some enterprise features (namespaces, shard self-recovery) gated behind paid tiers .

- **[Milvus (Zilliz Cloud)](https://zilliz.com/)**  
  Managed Milvus, the Kubernetes-native vector database designed for billion-scale workloads; Zilliz Cloud offers serverless and dedicated deployment options. The open-source Milvus is Apache-2.0.

- **[Chroma Cloud](https://www.trychroma.com/)**  
  Managed version of Chroma, the developer-friendly embedded vector database popular for prototyping and small-to-mid scale RAG; cloud offering adds persistence and scaling beyond local file-based usage.

- **[Turbopuffer](https://turbopuffer.com/)**  
  Serverless vector and full-text search engine built on object storage (S3); designed for cost-efficient large-scale retrieval with a focus on simplicity and predictable pricing.

- **[LanceDB Cloud](https://lancedb.com/)**  
  Managed version of LanceDB, the embedded vector database on the Lance columnar format; supports disk-based indexes on local disk or S3, with multi-node serving in the paid Enterprise edition .

- **[pgvector on Supabase/Neon](https://github.com/pgvector/pgvector)**  
  Managed Postgres with the pgvector extension; keeps vectors next to relational data with HNSW and IVFFlat indexes. The extension itself is open-source (PostgreSQL License), with managed Postgres providers adding operational convenience .

- **[Elasticsearch](https://www.elastic.co/)**  
  Distributed search engine with dense vector search and hybrid BM25 fusion; best suited for teams already running Elasticsearch for keyword search who want to add semantic retrieval without a new system .

## Open-Source GitHub Projects

- **[Qdrant](https://github.com/qdrant/qdrant)**  
  High-performance vector database written in Rust (Apache-2.0); excellent metadata filtering with pre-filtering HNSW traversal, quantization (scalar, product, binary), and hybrid search. Independent testing showed 99.3% recall at 7.2ms latency with the lowest idle memory among dedicated vector databases . 20,000+ GitHub stars .

- **[Milvus](https://github.com/milvus-io/milvus)**  
  Cloud-native vector database (Apache-2.0) designed for massive scale; Kubernetes-native architecture with separate compute and storage, GPU acceleration options, and multiple index types (HNSW, IVF, DiskANN). 30,000+ GitHub stars . Testing showed higher memory usage during indexing (2.6GB peak for 100K vectors) compared to Qdrant .

- **[Weaviate](https://github.com/weaviate/weaviate)**  
  Open-source vector database (BSD-3-Clause) with built-in vectorizer modules, GraphQL API, and native hybrid search (BM25 + vector fusion). Strong for multi-modal and graph-like relationships; some enterprise features (namespaces, shard recovery) require a paid key . 11,000+ GitHub stars .

- **[pgvector](https://github.com/pgvector/pgvector)**  
  PostgreSQL extension (PostgreSQL License) adding vector similarity search with HNSW and IVFFlat indexes. The pragmatic choice when vectors belong next to relational data; testing showed 95.4% recall at default settings, rising to 98.4% with `hnsw.ef_search` tuning . 13,000+ GitHub stars .

- **[Chroma](https://github.com/chroma-core/chroma)**  
  Embedded vector database (Apache-2.0) optimized for developer experience; runs in-process or as a server, with automatic embedding support. Popular for RAG prototyping; hybrid search is a paid feature in the cloud offering .

- **[LanceDB](https://github.com/lancedb/lancedb)**  
  Embedded vector database (Apache-2.0) on the Lance columnar format; disk-based indexes on local disk or S3, BM25 full-text and hybrid search with rerankers in the free library. Multi-node serving requires the paid Enterprise edition .

- **[Vespa](https://github.com/vespa-engine/vespa)**  
  Open-source search and AI engine (Apache-2.0) from Yahoo; combines vector search, lexical search, and structured filtering in a single query language. Steeper learning curve than dedicated vector databases, but extremely capable for complex retrieval .

### Additional Strong Open-Source Options

- **OpenSearch** — Apache-2.0 search engine with k-NN vector search, hybrid queries, and free SSO/security features; a full JVM cluster to operate but no open-core gating on access control .
- **Redis Vector Sets** — In-memory data store (AGPLv3) with native vector similarity search; suitable for semantic caching and agent memory where data fits in RAM, not for large collections .
- **Infinity** — AI-native database (Apache-2.0) from InfiniFlow supporting dense, sparse, tensor (multi-vector), and full-text hybrid search; built for LLM applications .
- **USearch** — Fast open-source search and clustering engine (Apache-2.0) in C++ with bindings for Python, JavaScript, Rust, and more; a library rather than a database, useful for embedding similarity search directly into applications .

**Frameworks for building custom systems**: For a **production RAG backend**, **Qdrant** (best filtering and recall/memory balance) or **Milvus** (massive scale, Kubernetes-native) are the primary choices. If vectors belong **next to relational data**, **pgvector** keeps the stack simple. For **hybrid search with existing keyword infrastructure**, **Elasticsearch** or **OpenSearch** add vector capabilities without a new system . For **embedded/edge deployments**, **Chroma** or **LanceDB** run in-process. **Vespa** suits complex retrieval with multiple ranking signals. The market split is clear: start with a managed serverless option (Pinecone, Qdrant Cloud) unless you have >500M vectors or strict on-prem requirements .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Architecture varies**: Qdrant, Milvus, Weaviate, and Chroma are dedicated vector databases; pgvector is an extension to an existing database; Elasticsearch/OpenSearch are search engines with vector capabilities; LanceDB is embedded. These are not direct substitutes—evaluate whether you need a standalone database, an extension, or an embedded engine.
- **Open-core gating**: Weaviate requires an Enterprise key for namespaces and shard self-recovery; Chroma's hybrid search is cloud-paid; LanceDB's multi-node serving requires Enterprise . Qdrant, Milvus, and OpenSearch keep access control free.
- **Benchmark claims from vendors are workload-dependent**; independent testing on your own data and query patterns is essential. Memory sizing for HNSW indexes is often the primary cost driver—10M vectors at 1536 dimensions require ~80GB of RAM .
- **SaaS platforms** add managed operations and scaling but charge per-vector or per-query; verify pricing at your expected scale before committing.

---

**Made for ML engineers, AI application developers, and architects building retrieval-augmented generation and semantic search systems.**  
Let's make vector search more open, measurable, and user-controlled.

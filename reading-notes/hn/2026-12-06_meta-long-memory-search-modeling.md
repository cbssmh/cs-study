1. Title
Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads Recommendation Modeling

2. Source
Author / Organization: Matt Iannone / Engineering at Meta
Link: https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/
Date: December 4, 2026

3. One-line Summary
Meta replaces fixed short-window (`LastN`) user history truncation in real-time ads ranking with a retrieval-augmented generation (`RAG`) style search pipeline that indexes, diversifies, and asynchronously prepares long-term engagement history for both online inference and training replay.

4. Key Points
- Conventional ads ranking systems rely on fixed `LastN` lookback windows that drop older signals such as seasonal shopping cycles and slowly evolving interests while still admitting irrelevant recent noise.
- Linearly extending raw event sequences creates linear-to-quadratic storage, serving, and compute bottlenecks under strict real-time ranking latency budgets, while rolling-window training induces catastrophic forgetting of older patterns.
- Meta Long Memory Search Modeling adapts a four-stage `RAG` architecture—Query, Index, Retrieval, and Augmentation—to treat each user's eligible engagement history as a searchable corpus.
- Each ad request generates a query encoding recency, user cohort, ad category, and interest topics, allowing lookups to prioritize either topical relevance or recent engagement patterns.
- Pure nearest-neighbor retrieval over-selects repetitive recent behaviors, so Meta applies Maximal Marginal Relevance (`MMR`) to score candidates on both query relevance and diversity against already-selected items.
- To contain infrastructure overhead, Meta aggregates consecutive days into weekly units, quantizes learned representations, uses vector index search instead of full-history scans, and executes index preparation asynchronously off the critical path.
- The retrieved historical entries serve two reinforcing roles: supplying low-latency embedding features during online ranking and replaying older examples during model training to prevent catastrophic forgetting.
- Meta reports a 1% lift in click-through rate (`CTR`) on Facebook Feed and Reels, a 1.2% lift in conversion rate (`CVR`), better Normalized Entropy (`NE`), and 5–10x better compute efficiency than linear history scaling.

5. Deep Dive (Structured Understanding)
- Problem: Scaling model capacity in ads recommendation systems (including sequence models and Meta's Generative Ads Model, `GEM`) hits diminishing returns when input context is capped at short `LastN` windows. However, naively lengthening raw event histories violates real-time serving latency and storage budgets due to linear-to-quadratic scaling, dilutes signal with irrelevant events, and suffers from catastrophic forgetting when models train on rolling windows of recent data.
- Approach: Meta reframes long-term user history modeling as an information retrieval problem modeled on `RAG`. User engagement history is partitioned across time and topic into weekly summary units per data source, encoded into quantized vector representations, and indexed asynchronously before requests arrive. At request time, an ad request forms a structured query (combining recency, cohort, ad category, and topic signals) over the vector index, and a retrieval model applies Maximal Marginal Relevance (`MMR`) to extract a compact, non-redundant set of historical signals.
- Key Insight: Relevance alone is insufficient for behavioral retrieval because recent user actions heavily repeat themselves; top nearest neighbors tend to be near-duplicates of the same short-term interest, crowding out longer-horizon signals. Penalizing redundancy via `MMR` allows a single compact context budget to simultaneously capture an immediate interest, a recurring preference, and a multi-month consideration cycle. Furthermore, sharing the same retrieval infrastructure between offline training replay and online feature augmentation creates a feedback loop where training teaches the ranker when long-horizon signals matter and online serving supplies them on demand.
- Result / Impact: Deployed in production, the architecture improves offline Normalized Entropy (`NE`) for `CTR` and `CVR` models while delivering a 1% `CTR` lift and 1.2% `CVR` lift across Facebook Feed and Reels. Compared to linear history scaling, the system achieves 5–10x higher modeling ROI on compute with minimal end-to-end serving latency overhead.

6. Why It Matters
- AI Engineering & Large-Scale Recommendation Systems: Demonstrates how `RAG` patterns—originally popularized for unstructured text in LLMs—transfer directly to structured, high-throughput behavioral event streams when paired with diversity-aware ranking (`MMR`).
- Distributed Systems & Infrastructure: Illustrates practical latency-budget engineering at billion-user scale by decoupling heavy feature aggregation and quantization into asynchronous offline/nearline indexing pipelines, keeping the online critical path restricted to compact vector lookups.
- Machine Learning Operations (`MLOps`): Addresses catastrophic forgetting in continuously trained production models through targeted historical replay rather than brute-force window expansion, aligning training data distribution with online inference features.

7. Critical Analysis
- Missing Absolute Operational Metrics: While Meta reports relative improvements (+1% `CTR`, +1.2% `CVR`, 5–10x compute efficiency over linear scaling), the post omits concrete system numbers such as absolute p99 retrieval latency, index storage footprint per user, lookback horizon length in months or years, and index refresh staleness.
- Unquantified Component Attribution: The reported gains combine multiple architectural changes—weekly temporal chunking, vector quantization, `MMR` diversification, online embedding injection, and training-time replay—without ablation results showing how much lift stems from retrieval diversity versus training replay alone.
- Generalizability Constraints: The architecture assumes massive historical event density, mature per-user vector indexing infrastructure, and cross-model reuse across high-QPS ranking surfaces. Smaller platforms with sparse user histories or lower request volumes may find simpler feature stores or periodic user-profile summaries more cost-effective than maintaining per-user vector indexes.
- Privacy and Governance Surface: Retaining and indexing multi-month or multi-year behavioral units requires strict data-retention, consent, and deletion propagation guarantees ("eligible engagement history"), which the article notes only in passing without detailing compliance mechanics.

8. Connections
- Retrieval-Augmented Generation (`RAG`) in LLM Systems: Mirrors the standard `RAG` lifecycle (chunking, embedding, vector indexing, query formulation, and context injection), adapting document chunking into time-and-topic behavioral summaries to overcome fixed context-window limits.
- Maximal Marginal Relevance (`MMR`) in Information Retrieval: Applies Carbonell and Goldstein's classic search-diversification criterion to prevent recent-event domination, analogous to deduplicating top-k results in web search and enterprise document retrieval.
- Continual Learning and Experience Replay: Uses retrieved historical records during training passes to mitigate catastrophic forgetting on rolling data streams, paralleling experience replay buffers in reinforcement learning and continual pretraining.
- Nearline/Offline Feature Stores (`Lambda` / `Kappa` Patterns): Separates asynchronous index construction and quantization from synchronous online inference, reflecting standard high-throughput feature-platform design where precomputed embeddings trade storage for sub-millisecond serving speed.

9. Keywords
Long-Memory Modeling, Ads Recommendation Systems, Retrieval-Augmented Generation, Maximal Marginal Relevance, Vector Indexing, Catastrophic Forgetting, Feature Engineering, Sequence Modeling, Quantization, Low-Latency Serving

10. TL;DR
- Meta scales user history in ads ranking without blowing up latency or compute by indexing engagement history into weekly topic-based vector chunks and querying them like a `RAG` corpus.
- Applying Maximal Marginal Relevance (`MMR`) during retrieval prevents repetitive recent actions from crowding out older recurring interests and long consideration cycles.
- Sharing the retrieval pipeline across online inference and training replay mitigates catastrophic forgetting and yields a 1% `CTR` lift, 1.2% `CVR` lift, and 5–10x better compute efficiency than linear scaling.

1. Title
Spark is now the best engine for batch and real-time processing

2. Source
Author / Organization: Jerry Peng, Navneeth Nair, Jay Palaniappan, and Dattatraya Walake (Databricks)
Link: https://www.databricks.com/blog/spark-now-best-engine-batch-and-real-time-processing
Date: December 9, 2026

3. One-line Summary
Apache Spark 4.3 narrows the latency and feature gap with dedicated stream processors by adding background asynchronous progress tracking for stateless Real-Time Mode pipelines and introducing concurrent stage scheduling with pipelined shuffles to support stateful streaming operators.

4. Key Points
- **Asynchronous progress tracking (`SPARK-58131`)**: Spark 4.1's Real-Time Mode (RTM) paused event processing during synchronous checkpoint progress saves; Spark 4.3 moves progress tracking to the background by default for stateless RTM queries.
- **Stateless tail-latency reduction**: On a 100,000 events/second Kafka-to-Kafka pipeline running on Amazon EKS (7 CPU cores, 14 GB memory, 60-second checkpoints on Amazon S3), enabling asynchronous progress tracking cut P99 end-to-end latency from 849 ms to 61.3 ms.
- **Stateless parity with Apache Flink**: In Databricks' rerun of a third-party stateless benchmark against Flink 2.3 under identical resource limits, Spark 4.3 achieved 27.7 ms P99 pipeline latency (excluding Kafka reads/writes) and 6.3 ms median latency in Scala, matching Flink DataStream's 27.4 ms P99 and 6.1 ms median.
- **Python streaming performance**: For DataFrame-based Python pipelines in the same stateless benchmark, PySpark RTM measured 6.3 ms median and 30.1 ms P99 pipeline latency, compared with PyFlink's 8.6 ms median and 30.7 ms P99.
- **Stateful operators in RTM**: Spark 4.3 adds support for streaming aggregation, `dropDuplicates`, and Scala/Java `transformWithState` (`SPARK-58635`, `SPARK-58508`, `SPARK-57228`), keeping all three tested stateful workloads under 150 ms P99 end-to-end latency in release benchmarks.
- **Engine-level shuffle and scheduling changes**: Supporting stateful RTM required replacing traditional `BlockingShuffle` (which materializes producer output before consumers start) with `PipelinedShuffle` (`Streaming Shuffle`, `SPARK-57141`) and concurrent stage scheduling (`SPARK-58508`, `SPARK-58263`, `SPARK-58185`).
- **Preserved recovery semantics**: Stateful RTM operators continue to rely on Structured Streaming's existing state store and checkpointing mechanisms for fault tolerance.
- **Current operational constraints**: Asynchronous progress tracking is not yet supported for stateful queries (including `transformWithState`), and RTM currently runs only in `update` output mode with a defined subset of supported sources, sinks, and operators.

5. Deep Dive (Structured Understanding)
Problem
Spark Structured Streaming traditionally relied on micro-batch execution, which introduces scheduling and batching latency unsuitable for millisecond-scale workloads. When Spark 4.1 introduced continuous event-by-event Real-Time Mode, it was limited to stateless queries and suffered severe tail-latency spikes (702 ms P99 in a third-party Spark 4.1 vs. Flink 2.2 benchmark) because synchronous checkpoint progress saves halted record processing. Meanwhile, Spark's batch-oriented `BlockingShuffle` prevented stateful multi-stage streaming pipelines from running continuously because downstream stages had to wait for upstream stages to finish.

Approach
1. **Decouple checkpoint I/O from the hot path**: Spark 4.3 introduces asynchronous progress tracking (`SPARK-58131`) for stateless RTM queries so offset/progress metadata is persisted in the background while records continue flowing.
2. **Co-schedule streaming stages**: Spark 4.3 introduces concurrent stage scheduling as a general engine primitive, allowing producer and consumer stages connected by a pipelined shuffle to be scheduled together as a unified execution group.
3. **Stream records incrementally across stage boundaries**: Alongside `BlockingShuffle`, Spark formalizes `PipelinedShuffle` and implements `Streaming Shuffle` (`SPARK-57141`) to push records incrementally to downstream key-owning tasks without full shuffle materialization, while reusing Structured Streaming's state store for recovery.

Key Insight
Closing the latency gap with dedicated stream processors like Flink requires addressing both per-event execution overhead and engine-wide synchronization barriers: eliminating synchronous checkpoint stalls removes stateless tail-latency spikes, while replacing blocking stage boundaries with concurrent, pipelined execution unlocks stateful continuous processing under the same DataFrame and Spark SQL programming model.

Result / Impact
Teams already standardized on Spark for batch and micro-batch workloads can now run sub-second stateless pipelines at Flink-comparable P99 latency (~30 ms pipeline, ~61 ms end-to-end) and move initial stateful workloads (aggregations, deduplication, `transformWithState`) onto RTM using `trigger(realTime=...)`, without operating a separate Flink cluster, security model, or codebase.

6. Why It Matters
- **Distributed Systems**: Demonstrates how a batch-first execution engine can evolve its core scheduler and shuffle architecture (`BlockingShuffle` vs. `PipelinedShuffle`) to support continuous, low-latency dataflows without abandoning unified APIs.
- **Backend Engineering & Data Infrastructure**: Reduces architectural fragmentation (the "Lambda" or dual-engine Spark + Flink pattern) by letting teams tune freshness-versus-cost per query across `availableNow=True`, `processingTime`, and `realTime` triggers using the same governance, catalogs, and DataFrame/SQL code.
- **Platform Engineering & Cloud / DevOps**: Consolidating batch and sub-second streaming onto one engine reduces cluster operational overhead, though RTM's always-on compute model shifts cost trade-offs compared to ephemeral `availableNow=True` jobs.

7. Critical Analysis
- **Vendor framing vs. technical scope**: The title ("best engine for batch and real-time processing") is promotional framing from Databricks; the technical evidence supports parity with Flink on stateless Kafka pipelines and initial stateful capability, not universal superiority across all streaming patterns.
- **Stateful latency and checkpointing gap**: Asynchronous progress tracking is explicitly limited to stateless RTM queries. Stateful queries still pause to save state synchronously at checkpoints, and the post reports only a broad "<150 ms P99 end to end" figure without detailing state sizes, checkpoint intervals, or a head-to-head Flink stateful comparison.
- **Benchmark representativeness**: The headline ~30 ms P99 comparison comes from Databricks' own rerun of an external stateless benchmark on a single 7-core / 14 GB EKS setup at 100,000 events/sec. Real-world workloads with skew, large RocksDB/HDFS state, complex joins, or backpressure require independent validation.
- **API and mode restrictions**: RTM supports only `update` output mode and a restricted set of sources, sinks, and operators, and `transformWithState` in RTM is currently noted for Scala/Java, limiting immediate drop-in migration for arbitrary Structured Streaming jobs.

8. Connections
- **Apache Flink's Pipelined Dataflow and Chandy-Lamport Checkpointing**: Spark 4.3's move toward concurrent stage scheduling, `PipelinedShuffle`, and asynchronous progress tracking mirrors architectural patterns long used by Flink to avoid stop-the-world stalls during checkpoint barriers.
- **Unified Batch and Streaming Execution (Kappa / Unified Lakehouse Architecture)**: Reinforces the industry shift away from maintaining separate batch (Spark) and low-latency streaming (Flink) stacks, letting teams trade off latency and compute cost via trigger configuration rather than engine rewrites.
- **Tail-Latency Engineering in Distributed Systems**: Illustrates how P99 latency in streaming pipelines is often dominated by periodic control-plane or durability pauses (synchronous S3/object-store checkpoint writes) rather than per-record CPU cost, matching classic tail-latency findings in storage and RPC systems.
- **Spark Structured Streaming State Management**: Builds directly on Spark's existing `transformWithState` and state-store abstractions, showing how separating state durability from shuffle transport lets new execution modes reuse battle-tested recovery paths.

9. Keywords
Apache Spark 4.3, Real-Time Mode, Structured Streaming, Asynchronous Progress Tracking, Pipelined Shuffle, Concurrent Stage Scheduling, Apache Flink, Tail Latency, Stateful Streaming, Distributed Systems

10. TL;DR
Apache Spark 4.3 adds background asynchronous progress tracking to Real-Time Mode, cutting stateless Kafka pipeline P99 end-to-end latency from 849 ms to 61.3 ms and matching Apache Flink 2.3 at ~27–30 ms pipeline P99.
Concurrent stage scheduling and a new pipelined `Streaming Shuffle` allow stateful operators—streaming aggregation, `dropDuplicates`, and Scala/Java `transformWithState`—to run continuously in Real-Time Mode under 150 ms P99.
Stateless parity is well-evidenced, but stateful Real-Time Mode queries still checkpoint synchronously and remain constrained to `update` output mode and a subset of operators.

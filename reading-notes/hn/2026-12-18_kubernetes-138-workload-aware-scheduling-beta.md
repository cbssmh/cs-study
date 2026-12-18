1. Title
Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta

2. Source
Author / Organization: Antoni Zawodny (Google), Dominik Marciński (Google), Heba Elayoty (Microsoft), Maciej Wyrzuc (Google), and Matt Matejczyk (Google)
Link: https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/
Date: December 17, 2026

3. One-line Summary
Kubernetes v1.38 graduates the entire Workload-Aware Scheduling core—topology-aware scheduling, `CompositePodGroup`, controller integration APIs, and Job integration—to Beta alongside gang scheduling and workload-aware preemption, while tightening validation, preemption victim ranking, and large-cluster scheduling performance.

4. Key Points
- **Full WAS core now in Beta (disabled by default)**: `KEP-5732` (topology-aware scheduling), `KEP-6012` (`CompositePodGroup`), `KEP-6089` (controller integration APIs), and `KEP-5547` (Job integration) graduate to Beta, joining `KEP-4671` (gang scheduling, `Workload`, `PodGroup`) and `KEP-5710` (workload-aware preemption); `KEP-6276` (Deployment integration) enters Alpha.
- **GA slipped to v1.39**: `Workload`, `PodGroup`, gang scheduling, and workload-aware preemption stayed in Beta because preemption work is still ongoing; GA is now targeted for v1.39.
- **Configurable `PlacementFeasible` extension point**: `kube-scheduler` now exposes `placementFeasible` in `KubeSchedulerConfiguration` so out-of-tree plugins can evaluate `PodGroup` and `CompositePodGroup` feasibility after each Pod or child group; `GangScheduling` no longer uses `Permit`.
- **Victim-aware node ranking in preemption**: `DefaultPreemption` now implements `Reserve` to track condemned victims and ranks candidate nodes before filtering/scoring—preferring free or already-condemned nodes first, then fewer PDB violations, lower priority, fewer victims, and smaller/less disruptive victim types (`pod` before `all`-mode `PodGroup` before `CompositePodGroup`).
- **Bounded topology placement evaluation**: Topology-aware scheduling (`TopologyAwareWorkloadScheduling`) adds `percentageOfPlacementsToScore`, which defaults to an adaptive curve decreasing linearly from 100% on small clusters to 10% at 5,000 nodes (with a 5% floor) so large clusters avoid simulating every candidate domain.
- **Stricter `CompositePodGroup` hierarchies**: Graduated to `scheduling.k8s.io/v1beta1`, max hierarchy depth expands from 4 to 5 levels, `minGroupCount` becomes mutable for elastic scheduling, and `scheduling.k8s.io/compositepodgroup-protection` enforces bottom-up deletion; sibling groups are still evaluated greedily in a single pass without backtracking.
- **Controller building blocks move to `scheduling.k8s.io/v1`**: Reusable structs embedded in `Job`/`Deployment` specs jump straight to `v1` (with `v1alpha3` Go type aliases retained) so stable APIs avoid temporary `v1beta1` breakage; `workloadbuilder` adds ratcheting validation (`ValidationInput.OldRoot`) and UID-derived deterministic naming helpers.
- **Cross-controller delegation annotations**: Parent controllers (such as Kubeflow TrainJob or JobSet) pass `scheduling.k8s.io/workload-name`, `scheduling.k8s.io/group-template-name`, and `scheduling.k8s.io/parent-compositepodgroup` so lower-level controllers (`Job`, `Deployment`, `ReplicaSet`) instantiate runtime groups without recompiling the `Workload`.
- **Key v1.37-to-v1.38 breaking changes**: Operators must remove `GangScheduling` from `plugins.permit.enabled`, remove the retired `PodGroupPreemptionPolicy` feature gate, update metric dashboards from `type` to `entity` labels, and migrate `CompositePodGroup` objects from `v1alpha3` to `v1beta1`.

5. Deep Dive (Structured Understanding)
Problem
AI/ML training and distributed batch jobs need all-or-nothing placement, rack/zone network locality, and group-level preemption rather than Pod-by-Pod scheduling. Prior to Kubernetes' Workload-Aware Scheduling (WAS) core, external controllers and queueing systems had to re-implement gang scheduling, topology placement, and preemption separately, while early v1.37 WAS iterations treated all nodes as equally empty during preemption simulation, evaluated every topology placement exhaustively, and lacked unified failure reporting and parent-child validation.

Approach
1. **Unify core scheduler primitives around `PlacementFeasible` and `Reserve`**: Move gang-scheduling feasibility checks out of `Permit` into a configurable `PlacementFeasible` extension point, and have `DefaultPreemption` record condemned victims via `Reserve` so subsequent Pods in a preempting group pack onto free or already-disrupted nodes instead of scattering evictions across the cluster.
2. **Bound combinatorial cost explicitly**: Introduce `percentageOfPlacementsToScore` (mirroring `percentageOfNodesToScore`) to cap how many feasible topology placements are simulated on large clusters, and keep multi-level `CompositePodGroup` evaluation greedy without backtracking.
3. **Standardize controller composition without API churn**: Move embeddable scheduling structs directly to `k8s.io/api/scheduling/v1`, enforce consistent `priority`, `preemptionPolicy`, `schedulerName`, and `gang`/`all` parent-child rules in both `kube-apiserver` and `kube-scheduler`, and connect multi-layer controllers (`TrainJob -> JobSet -> Job`) via immutable delegation annotations and `workloadbuilder`.

Key Insight
Native group scheduling in Kubernetes hinges on aligning *three* layers at once: fast bounded search inside `kube-scheduler` (adaptive placement sampling and victim-aware preemption ranking), consistent invariant enforcement across `kube-apiserver` and `kube-scheduler` (preventing silent policy drift or stuck groups), and composable Go/API building blocks so ecosystem controllers share one contract rather than re-inventing schedulers.

Result / Impact
For the first time, the entire WAS core sits in Beta behind opt-in feature gates, with early `workloadbuilder` adoption already merged in `JobSet`, `LeaderWorkerSet`, and `Kubeflow Trainer` (and work in progress for the Spark Operator), paving the way for GA of the foundation APIs in v1.39.

6. Why It Matters
- **Kubernetes & Platform Engineering**: Signals a major consolidation of AI/batch scheduling primitives into upstream `kube-scheduler`, reducing the need to run divergent gang-scheduling forks or custom scheduler plugins across `Job`, `Deployment`, `JobSet`, and `Kubeflow`.
- **Distributed Systems & Infrastructure**: Directly addresses GPU/ML cluster efficiency by reducing unnecessary multi-node preemption churn, enforcing rack/zone locality, and allowing elastic `minCount` / `minGroupCount` adjustments without tearing down already-scheduled Pods.
- **Reliability / Observability**: Tightens Day 2 diagnosability with centralized failure reporting (`PodGroupInitiallyScheduled`, `PodGroupError`, `CompositePodGroupError`), separated `entity` and `victim` Prometheus metric labels, and the `SchedulingBlocked` condition on Jobs instead of silent stalls or premature failures.

7. Critical Analysis
- **Opt-in Beta and deferred GA**: Every WAS feature gate and `scheduling.k8s.io/v1beta1` remain disabled by default; delaying GA of `Workload`/`PodGroup` and preemption to v1.39 reflects that real-world preemption edge cases are not yet settled.
- **Silent field-drop hazard**: The post candidly notes that when a feature gate like `TopologyAwareWorkloadScheduling` is disabled, `kube-apiserver` silently drops `schedulingConstraints` without returning an error—meaning a successful API create call does not guarantee enforcement unless cluster gates are verified.
- **Greedy hierarchy trade-off**: Because multi-level `CompositePodGroup` placement is NP-hard, evaluating sibling groups greedily without backtracking risks false-negative placement failures when a flexible sibling consumes capacity needed by a stricter sibling; ordering and cluster headroom still matter.
- **Alpha/feature boundaries**: Each group still supports only a single topology constraint, `CompositePodGroup` does not yet support `ResourceClaims`, and gang scheduling on Deployments (Alpha) requires the `Recreate` strategy.
- **No quantitative benchmarks**: While the post explains the adaptive `percentageOfPlacementsToScore` curve and preemption cost ranking clearly, it provides no scheduling latency or throughput benchmark numbers comparing v1.37 vs. v1.38 on large GPU clusters.

8. Connections
- **Kueue, Volcano, and YuniKorn Ecosystem Convergence**: Upstream WAS explicitly aims to align queueing systems like Kueue with native `kube-scheduler` primitives so queueing systems focus on admission, quotas, and fair-sharing while `kube-scheduler` owns gang, topology, and preemption execution.
- **Kubernetes `percentageOfNodesToScore` Pattern**: `percentageOfPlacementsToScore` applies the same bounded-search heuristic that `kube-scheduler` has long used for single-Pod scheduling—trading guaranteed global optimality for predictable P99 scheduling latency at 5,000+ node scale.
- **Kubernetes API Evolution (`v1` Embedded Types + Ratcheting Validation)**: Moving embeddable building blocks directly to `scheduling.k8s.io/v1` and advising controllers to skip `Validate` on unchanged inputs reflects hard-won Kubernetes API-machinery lessons on avoiding breaking client code and persisted objects during upgrades.

9. Keywords
Kubernetes v1.38, Workload-Aware Scheduling, Gang Scheduling, Topology-Aware Scheduling, CompositePodGroup, Workload-Aware Preemption, kube-scheduler, PodGroup, workloadbuilder, AI/ML Scheduling

10. TL;DR
Kubernetes v1.38 moves the entire Workload-Aware Scheduling core—including topology-aware scheduling, `CompositePodGroup`, controller integration APIs, and Job integration—to Beta (disabled by default), while targeting v1.39 for foundational GA.
Key engineering upgrades include a configurable `PlacementFeasible` extension point, victim-aware preemption node ranking via `Reserve`, adaptive `percentageOfPlacementsToScore` sampling for large clusters, and `scheduling.k8s.io/v1` controller building blocks with cross-controller delegation annotations.
Key caveats remain: silent field dropping when feature gates are off, greedy non-backtracking sibling placement in `CompositePodGroup` trees, single topology constraints per group, and several breaking flag/metric/API changes for v1.37 testers.

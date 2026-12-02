1. Title
Leaving vSphere behind: Rebuilding a 2,500-VM test lab on KubeVirt with KubeVirtBMC

2. Source
Author / Organization: Anish Bista, Yan Zhu, and Zespre Chang / Cloud Native Computing Foundation (CNCF) Blog
Link: https://www.cncf.io/blog/2026/11/30/leaving-vsphere-behind-rebuilding-a-2500-vm-test-lab-on-kubevirt-with-kubevirtbmc/
Date: November 30, 2026

3. One-line Summary
An engineering organization migrated ~2,500 test VMs across ~300 hosts from vSphere to KubeVirt in place without rewriting its Metal3/IPMI test harness by pairing Forklift disk migration with KubeVirtBMC virtual BMCs.

4. Key Points
- **Trigger and scale**: Following vSphere's shift to subscription licensing, an unnamed engineering organization migrated ~10 team-owned vSphere clusters (~300 physical hosts and ~2,500 test VMs) onto Kubernetes (`v1.32+`) and KubeVirt (`v1.9.0` tested) without changing how Metal3 (Ironic) `BareMetalHost` (BMH) deployment tests control those machines over IPMI `lanplus`.
- **Decoupling workload transfer from out-of-band management**: Moving VMs and disks alone breaks every `BareMetalHost` BMC endpoint; the team paired Forklift (`virt-v2v` + `CDI` `DataVolume`s, using a `VDDK` image for faster transfers) to move workloads with `KubeVirtBMC` (`VirtualMachineBMC` CRDs) to expose a virtual BMC `virtbmc` pod and `NodePort` Service (`623/UDP` IPMI, `80/TCP` Redfish) per migrated VM.
- **Declarative BMC lifecycle**: Replacing `VirtualBMC` for vSphere with `KubeVirtBMC` turned imperative host-level BMC processes and local config files into declarative Kubernetes resources (`VirtualMachineBMC`, `Secret`, `Service`) governed by Kubernetes RBAC, `cert-manager` webhooks, and GitOps audit history—requiring only updating the BMC address and credentials on existing Metal3 `BareMetalHost` records.
- **In-place rolling cutover**: Rather than a big-bang migration or duplicate hardware purchase, the team freed an initial batch of physical servers from vSphere to bootstrap Kubernetes, then migrated VMs batch-by-batch; each accepted batch freed more vSphere hosts to join the Kubernetes cluster while powered-off source VMs served as the rollback path.
- **Cold-migration & VirtIO troubleshooting**: Using cold migration (`warm: false`) preserved VM names and MAC addresses while running `virt-v2v` guest conversion; common failures—missing `virtio_blk`/`virtio_scsi`/`virtio_net`/`virtio_pci` in Linux `initramfs`, `/dev/sda` references in `/etc/fstab` instead of UUIDs, or missing `virtio-win` drivers—were resolved via `dracut`/`update-initramfs` pre-migration or temporary `sata` disk-bus fallbacks.
- **BMC security and protocol nuances**: Because each BMC can power off or re-image a VM, the team isolated `NodePort` `623/UDP` traffic with `NetworkPolicy` (allowing only Ironic), enforced per-VM `Secret`s, noted that `KubeVirtBMC` may return retryable `Node Busy (0xC0)` during power transitions, and flagged that persistent boot-order overrides across in-guest reboots require `rebootPolicy: Terminate` (KubeVirt `1.8.0+` with the `RebootPolicy` feature gate).

5. Deep Dive (Structured Understanding)
**Problem**
Migrating a large VM-based test lab off vSphere is blocked less by hypervisor runtime differences than by control-plane coupling: existing CI/CD and end-to-end tests treat VMs as bare metal via Metal3 (Ironic) `BareMetalHost` resources speaking IPMI `lanplus` to `VirtualBMC` for vSphere. Breaking that interface would force rewriting test harnesses across ~10 teams, while buying 300 duplicate hosts for a parallel buildout was cost-prohibitive.

**Approach**
The team preserved the external IPMI/BMH contract while swapping the underlying virtualization and management stack:
1. **In-place capacity bootstrapping**: Shrunk vSphere first to seed a Kubernetes + KubeVirt + CDI + `cert-manager` + Forklift + `KubeVirtBMC` cluster on the same hardware, then iterated batch-by-batch.
2. **Batch VM migration**: Used declarative Forklift `Provider`, `NetworkMap`, `StorageMap`, `Plan`, and `Migration` manifests with `VDDK` acceleration and cold `virt-v2v` conversion, keeping VM names, MACs, and powered-off source VMs intact for instant rollback.
3. **Declarative BMC cutover**: Applied per-VM `Secret` and `VirtualMachineBMC` resources (`spec.ipmi.enabled: true`), exposed `623/UDP` via `NodePort` restricted to Ironic, repointed each `BareMetalHost`, and gated acceptance on full `ipmitool` power/bootdev checks (`pxe`, `disk options=persistent`, `bootparam get 5`) and green Metal3 `BareMetalHost` status.

**Key Insight**
Hypervisor migrations succeed with minimal organizational disruption when the *management abstraction boundary* (`BareMetalHost` + IPMI) stays invariant for upstream consumers—and replacing an imperative VM-management shim (`VirtualBMC`) with a Kubernetes operator (`KubeVirtBMC`) turns the migration into a governance upgrade (RBAC, Secrets, GitOps auditability) rather than a one-for-one lift-and-shift.

**Result / Impact**
All ~2,500 test VMs across ~300 hosts moved onto a single Kubernetes platform without modifying end-to-end test suites, eliminating vSphere subscription dependencies while unifying VM and cloud-native CI workloads on declarative Kubernetes operations.

6. Why It Matters
- **Kubernetes & Infrastructure**: Provides a complete, field-tested blueprint for post-Broadcom vSphere-to-KubeVirt migrations at multi-hundred-host scale—especially for labs and telco/infra teams using Metal3/Ironic.
- **Platform Engineering & Cloud / DevOps**: Demonstrates how "API-compatible control-plane shims" (`KubeVirtBMC`) decouple infrastructure re-platforming from consumer test pipelines, enabling incremental, reversible batch cutovers.
- **Security / DevSecOps**: Highlights the often-missed security equivalence of virtual BMCs: exposing `NodePort` IPMI endpoints without `NetworkPolicy` and per-VM `Secret` RBAC creates the same blast radius as an unsegmented physical BMC/iDRAC/iLO network.

7. Critical Analysis
- **Operational overhead of per-VM BMC pods**: `KubeVirtBMC` creates a dedicated `Deployment` (`virtbmc` pod) and `Service` for *every* `VirtualMachineBMC`—meaning 2,500 VMs introduce 2,500 extra pods, Services, and `NodePort` allocations on the cluster, yet the article provides no memory/control-plane overhead metrics or etcd/kube-proxy scaling observations at that count.
- **Missing migration telemetry and timeline**: While the post states all numbers come from a real environment, it omits total migration duration, average `Forklift` cold-transfer speeds with `VDDK`, batch sizes, failure rates during `virt-v2v` conversion, and how stateful or custom-networked test VMs were handled.
- **IPMI legacy vs. Redfish recommendation**: Although the adopter used `IPMI lanplus` via `NodePort` to avoid changing Metal3 configs, the authors themselves recommend Redfish for new production integrations—and note that `KubeVirtBMC` does not offer complete IPMI feature parity, requiring pre-cutover command-set validation.

8. Connections
- **Metal3 & Bare-Metal CI Labs**: Builds directly on the authors' earlier CNCF post (*Metal3 Meets KubeVirtBMC*), taking the virtual-bare-metal testing pattern from single-cluster proof-of-concept to 300-host production migration.
- **Strangler-Fig Pattern for Infrastructure**: Mirrors the classic strangler-fig migration strategy—preserving the external interface (`BareMetalHost` + IPMI) while incrementally draining capacity from the legacy platform (vSphere) onto the target platform (KubeVirt) on shared physical hardware.
- **Konveyor Forklift & `virt-v2v` Ecosystem**: Connects to the broader Kubernetes-native VM migration ecosystem (Red Hat OpenShift Virtualization / Konveyor Forklift), where `virt-v2v` + `CDI` handle guest-driver injection (`VirtIO`) and block import while operators manage post-migration day-2 lifecycles.

9. Keywords
KubeVirt, KubeVirtBMC, vSphere Migration, Metal3, BareMetalHost, IPMI, Konveyor Forklift, virt-v2v, Kubernetes Infrastructure, Out-of-Band Management

10. TL;DR
An engineering organization migrated ~2,500 test VMs across ~300 hosts from vSphere to KubeVirt in place by pairing Forklift (`virt-v2v` + `CDI`) for disk/VM conversion with `KubeVirtBMC` to recreate per-VM IPMI endpoints.
Because Metal3 `BareMetalHost` records only needed updated BMC addresses and credentials, end-to-end tests ran unchanged while BMC lifecycle and credentials moved into Kubernetes CRDs, Secrets, and RBAC.
Teams adopting this pattern must account for `VirtIO` `initramfs` preparation, `NodePort` `NetworkPolicy` isolation, and the control-plane footprint of running one `virtbmc` pod and Service per VM.

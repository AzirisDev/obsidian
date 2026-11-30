### 1. System node pool
- Name default node `system` so its role is clear.
- It runs AKS system pods (CoreDNS, metrics-server, CSI drivers).
- Use system node pools to ensure no other applications runs on the same nodes, which can cause resource scarcity and impact system nodes. 

### 2. Taint: CriticalAddonsOnly
- `CriticalAddonsOnly=true:NoSchedule`
- Only system pods can run on the system pool.
- This stops app pods from starving CoreDNS and other system pods.
- In Terraform: `only_critical_addons_enabled = true`

### 3. Separate user pool
- Apps run in a pool with `mode = User`.
- Isolates apps from system components.
- You can pick a different VM size per pool (GPU, spot, memory-heavy).
- A user pool can scale to 0; a system pool can't.

### 4. Upgrade channel: patch
- Auto-upgrades the Kubernetes version: `1.30.3 → 1.30.5`
- Gets security and bug fixes automatically.
- Minor version upgrades (1.30 → 1.31) stay manual, because they can remove APIs.
- Other channels:
	- `none`: you upgrade manually
	- `stable`: follows minor N-1
	- `rapid`: latest minor version

### 5. Node OS upgrades: NodeImage
- Separate from the Kubernetes version; this one patches the OS of the node VMs.
- AKS reimages nodes with a fresh image about once a week.
- Nodes are replaced, not patched in place, so they stay immutable.
- Other channels:
	- `None`
	- `Unmanaged`: the OS updates itself, and you handle reboots
	- `SecurityPatch`: security patches only

### 6. Maintenance window
- Without a window, upgrades can run at any time, even during peak traffic.
- Upgrades have two separate schedules:
	- `aksManagedAutoUpgradeSchedule`: Kubernetes version
	- `aksManagedNodeOSUpgradeSchedule`: node OS
- A weekly window must be at least 4 hours.
- Pick a low-traffic time.

### 7. Max surge: 33%
- The number of extra nodes AKS adds during an upgrade.
- A higher value means a faster upgrade but more temporary VMs, so more cost.
- The default is 10% or 1 node, which is slow on big pools.
- Check that your vCPU quota and subnet IPs can fit the extra nodes.
- Use **PodDisruptionBudgets** so a drain doesn't kill all replicas at once.

> [!tip] Summary
> Isolate system from user workloads → automate Kubernetes and OS patching → run upgrades only in a window → keep them fast but safe with surge + PDB.


Links:

202611301845


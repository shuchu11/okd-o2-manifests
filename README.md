# OKD Cluster Provisioning Manifests

This repository contains example manifests for OKD cluster provisioning via O-Cloud Manager (ORAN O2IMS). These templates support automated deployment of Single Node OpenShift (SNO) clusters optimized for edge computing and telco Distributed Unit (DU) workloads.

## Overview

This project provides a complete set of Kubernetes manifests for:
- **Cluster Provisioning**: Automated bare-metal cluster deployment using agent-based installation
- **Day-2 Configuration**: Policy-driven cluster configuration management via ACM PolicyGenerator
- **Zero Touch Provisioning (ZTP)**: GitOps-based lifecycle management for edge clusters
- **Telco Features**: SR-IOV, CPU pinning, real-time kernel, PTP, and other telco-specific configurations

## Project Structure

### `/clusterimagesets`
Defines OKD release images used for cluster installations.

**Example:**
- `4.19.0-okd-scos.19.yaml` - ClusterImageSet referencing OKD 4.19 release

### `/clustertemplates`
Reusable cluster templates defining installation patterns and configuration schemas.

**Structure:**
```
clustertemplates/
├── okd-4.19/
│   ├── sno-du/
│   │   ├── sno-du-okd-v4-19.yaml           # Main ClusterTemplate definition
│   │   ├── clusterinstance-defaults-v1.yaml # Default cluster installation settings
│   │   ├── policytemplate-defaults-v1.yaml  # Default policy parameters
│   │   ├── ns.yaml                          # Namespace definition
│   │   └── pull-secret.yaml                 # Pull secret template
│   └── extra-manifest/
│       └── 99-sync-time-once-*.yaml         # Time synchronization manifests
└── kustomization.yaml
```

**Key Components:**
- **ClusterTemplate**: Defines the cluster type (e.g., `sno-du.okd-v4-19`) with parameter schemas
- **clusterinstance-defaults**: Default values for cluster installation (network config, node settings, CPU partitioning)
- **policytemplate-defaults**: Default values for day-2 policies (SR-IOV, hugepages, CPU isolation)

### `/provisioningrequests`
Real-world examples of provisioning requests for different environments.

**Examples:**
- `sno-du-1.yaml` - Standard SNO DU cluster request
- `bmw-sno-du.yaml` - Dell hardware deployment example
- `kepler-sno-du.yaml` - Kepler monitoring lab environment
- `agentserviceconfig.yaml` - Agent service configuration for assisted installer
- `metal3-prov.yaml` / `metal3-svc.yaml` - Metal3 infrastructure setup

**Key Parameters:**
- `nodeClusterName`: Cluster identifier
- `oCloudSiteId`: Site/location identifier
- `policyTemplateParameters`: SR-IOV VLANs, CPU settings, hugepages
- `clusterInstanceParameters`: Network configuration, BMC details, node specifications

### `/policytemplates`
ACM PolicyGenerator configurations for day-2 cluster management.

**Structure:**
```
policytemplates/
├── common/
│   ├── copy-acm-route-observability-v1.yaml
│   ├── msc-binding-observability.yaml
│   └── source-cr-observability.yaml
├── okd-4.19/
│   ├── sno-du/
│   │   ├── sno-du-v1.yaml                   # Main PolicyGenerator
│   │   └── msc-binding.yaml
│   ├── source-crs/                           # 100+ pre-built CRs
│   │   ├── Sriov*.yaml                      # SR-IOV configurations
│   │   ├── Ptp*.yaml                        # PTP configurations
│   │   ├── Performance*.yaml                # Performance tuning
│   │   ├── Storage*.yaml                    # Storage configurations
│   │   └── ...
│   └── custom-crs/                           # Custom resource definitions
└── kustomization.yaml
```

**Policy Categories:**
1. **Subscriptions Policy**: Operator installations (SR-IOV, PTP, PAO, NMState, LVM, etc.)
2. **Performance Configuration**: CPU isolation, hugepages, real-time kernel
3. **SR-IOV Configuration**: Network policies, node policies, virtual functions
4. **Storage**: LVM, local storage, persistent volumes
5. **Observability**: Cluster logging, monitoring, alerting
6. **Advanced Features**: PTP, accelerators, lifecycle management

### `/patches`
Kustomize patches for environment-specific customizations.

**Contents:**
- `AgentServiceConfig.yaml` - Storage configuration for assisted installer
- `pv.yaml` - Persistent volume definitions
- `kepler/` - Kepler monitoring tool patches

### `/bmw-policies`
Example custom policies for specific deployment scenarios.

**Contents:**
- `bond0-policy.yaml` - Creates virtual bond0 interface for Multus networking
- `bond0-policy-ztp.yaml` - ZTP-specific bond0 configuration

## Quick Start

### 1. Deploy Cluster Template

```bash
kubectl apply -k clustertemplates/
```

### 2. Create a Provisioning Request

```bash
# Edit the provisioning request with your environment details
cp provisioningrequests/sno-du-1.yaml my-cluster.yaml
# Update parameters: cluster name, BMC details, network configuration
kubectl apply -f my-cluster.yaml
```

### 3. Apply Policy Templates

```bash
kubectl apply -k policytemplates/
```

## Configuration Guide

### Cluster Template Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `nodeClusterName` | Cluster identifier | `"sno-du-1"` |
| `oCloudSiteId` | Site/location identifier | `"oransc-example-lab"` |
| `clusterName` | OpenShift cluster name | `"sno-du-1"` |
| `baseDomain` | Base DNS domain | `"oran-sc.example.lab"` |
| `machineNetwork.cidr` | Node network CIDR | `"192.168.42.0/25"` |
| `serviceNetwork.cidr` | Service network CIDR | `"172.30.0.0/16"` |

### Policy Template Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `sriov-network-vlan-1` | VLAN ID for first SR-IOV network | `"110"` |
| `sriov-network-pfNames-1` | Physical function names | `'["ens1f0"]'` |
| `cpu-isolated` | CPUs to isolate for workloads | `"0-1,28-29"` |
| `cpu-reserved` | CPUs reserved for system | `"2-10"` |
| `hugepages-size` | Hugepage size | `"1G"` |
| `hugepages-count` | Number of hugepages | `32` |

### Hardware Requirements

Each provisioning request must specify:
- **BMC Address**: Redfish/IPMI endpoint for hardware management
- **BMC Credentials**: Base64-encoded username and password
- **Boot MAC Address**: MAC address for PXE boot
- **Network Configuration**: nmstate-compatible network config

## Use Cases

### Single Node OpenShift (SNO) for Edge
Deploy minimal footprint clusters for edge computing and telco DU workloads.

### Zero Touch Provisioning (ZTP)
Leverage GitOps patterns for declarative cluster lifecycle management:
1. Commit manifests to Git repository
2. ArgoCD/Flux syncs to hub cluster
3. O-Cloud Manager provisions clusters automatically
4. ACM policies enforce configuration compliance

### Multi-Site Deployment
Use templates to deploy consistent clusters across multiple edge sites:
- Single template definition
- Site-specific parameter overrides
- Centralized policy management

## Technology Stack

- **OKD 4.19**: Community distribution of OpenShift
- **O-Cloud Manager**: ORAN O2IMS provisioning framework
- **Red Hat ACM**: Multi-cluster management and policy engine
- **Metal3**: Bare-metal provisioning
- **Agent-Based Installer**: Streamlined installation for edge environments
- **nmstate**: Declarative network configuration

## Telco Features

### SR-IOV (Single Root I/O Virtualization)
- Hardware-accelerated networking
- Multiple virtual functions per physical NIC
- VLAN tagging and isolation

### CPU Management
- CPU pinning for deterministic performance
- Isolated CPUs for real-time workloads
- Reserved CPUs for system processes

### Real-Time Kernel
- Low-latency kernel configuration
- Required for telco workloads

### PTP (Precision Time Protocol)
- Sub-microsecond time synchronization
- Grandmaster, boundary, and slave clock configurations

### Hugepages
- Large memory pages for performance optimization
- Configurable page sizes (1G, 2M)

## Advanced Topics

### Custom Catalog Sources
The manifests reference custom operator catalogs (e.g., `okderators`) for OKD-compatible operators in disconnected environments.

### Ignition Config Override
ClusterInstance defaults include custom ignition config to point agents to the assisted service URL, enabling automated discovery and installation.

### Capability Baseline Customization
Templates use minimal capability sets to reduce resource footprint for edge deployments:
```yaml
capabilities:
  baselineCapabilitySet: "None"
  additionalEnabledCapabilities:
    - NodeTuning
    - OperatorLifecycleManager
    - Ingress
```

### Hardware Inspection
Use `ironicInspect: disabled` to skip hardware inspection loops when hardware details are known in advance.

## Troubleshooting

### Provisioning Failures
1. Verify BMC credentials are base64-encoded correctly
2. Check network connectivity to BMC address
3. Ensure boot MAC address matches physical hardware
4. Review agent logs in assisted-service namespace

### Policy Non-Compliance
1. Check ACM policy status: `oc get policies -A`
2. Review policy details: `oc describe policy <policy-name>`
3. Verify ConfigMap values match cluster requirements
4. Check operator installation status

### Network Issues
1. Validate nmstate configuration syntax
2. Ensure MAC addresses match hardware
3. Verify VLAN IDs and gateway addresses
4. Check DNS resolver configuration

## References

For detailed documentation, refer to the oran-o2ims user guide:

- [Cluster Provisioning Guide](https://github.com/openshift-kni/oran-o2ims/blob/main/docs/user-guide/cluster-provisioning.md)
- [Template Overview](https://github.com/openshift-kni/oran-o2ims/blob/main/docs/user-guide/template-overview.md)
- [Sample GitOps Setup](https://github.com/openshift-kni/oran-o2ims/tree/main/docs/samples/git-setup)
- [CNF Features Deploy](https://github.com/openshift-kni/cnf-features-deploy) - Additional source CRs and extra manifests

## Contributing

When adding new templates or examples:
1. Follow existing naming conventions
2. Include default values in ConfigMaps
3. Document all required parameters
4. Test in a lab environment before production use
5. Update this README with new use cases or features

## License

Refer to the parent project license for terms and conditions.
# GPU operator installation (RHOCP)

## Installing the NFD Operator
Before deploying the NVIDIA GPU Operator, install the Node Feature Discovery (NFD) Operator. The NFD Operator is necessary to discover nodes equipped with GPUs and assign node labels that the GPU Operator will use.

To install the NFD Operator, follow the CLI procedures described in the [NVIDIA OpenShift documentation](https://docs.nvidia.com/datacenter/cloud-native/openshift/latest/install-nfd.html) and [Red Hat OpenShift Container Platform documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/specialized_hardware_and_driver_enablement/psap-node-feature-discovery-operator#install-operator-cli_psap-node-feature-discovery-operator).


## Installing NVIDIA GPU Operator
Deploy the GPU Operator in the Control Plane by following the CLI procedures described in the [Installing the NVIDIA GPU Operator on OpenShift](https://docs.nvidia.com/datacenter/cloud-native/openshift/latest/install-gpu-ocp.html). For CoHDI, follow the same upstream procedure, but adjust the `ClusterPolicy` settings to match the CoHDI deployment requirements.

Make sure to apply the following component settings when creating the `ClusterPolicy`:

- driver.enabled: true
- toolkit.enabled: true
- gfd.enabled: true
- dcgm.enabled: false
- dcgmExporter.enabled: false
- devicePlugin.enabled: false

These settings are required when using the NVIDIA DRA Driver.

### Creating a ClusterPolicy.

```bash
$ oc get csv -n nvidia-gpu-operator $STARTING_CSV -o jsonpath='{.metadata.annotations.alm-examples}' | jq -r 'map(select(.kind == "ClusterPolicy")) | .[0]' > clusterpolicy.json
```
**Note**

$STARTING_CSV is the value obtained when creating the NVIDIA GPU Operator's subscription.startingCSV

Change the activation settings for each component as follows in clusterpolicy.json

- driver.enabled to be true
- toolkit.enabled to be true
- gfd.enabledto be true
- dcgm.enabled Changing to false
- dcgmExporter.enabled Changing to false
- devicePlugin.enabled Changing to false

Apply ClusterPolicy.

```bash
$ oc apply -f clusterpolicy.json
clusterpolicy.nvidia.com/gpu-cluster-policy created
```

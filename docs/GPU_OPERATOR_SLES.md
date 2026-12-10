# GPU operator installation (SLES only)
Deploy the GPU Operator in the Control Plane by referring to the [manual](https://docs.rke2.io/add-ons/gpu_operators?GPUoperator=v26.3.x+with+NRI#operator-installation) for GPU Operator installation in RKE2. For CoHDI, the default NVIDIA configuration must be adjusted with the values below so the environment works correctly.

1. Make sure to apply the following settings when installing gpu operator: 
    ```yaml
    # gpu_operator_values.yaml
    cdi:
      enabled: true
      nriPluginEnabled: true
    dcgmExporter:
      enabled: false
    devicePlugin:
      enabled: false
    driver:
      enabled: true
      repository: registry.suse.com/third-party/nvidia 
      usePrecompiled: true
      version: 595
    manager:
      repository: ghcr.io/nvidia
      image: k8s-driver-manager
      version: f7408238
    sandboxDevicePlugin:
      enabled: false
    ```
2. Install GPU-operator with the following command and specify gpu_operator_values.yaml.
    ```bash
    $ helm install gpu-operator nvidia/gpu-operator \
        -n gpu-operator --create-namespace \
        --version=v26.3.3 \
        -f gpu_operator_values.yaml
    ```

## GPU operator installation (Ubuntu/RHEL)
Deploy the GPU Operator in the Control Plane by referring to the ["Installing the NVIDIA GPU Operator".](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/getting-started.html). For CoHDI, the default NVIDIA configuration must be adjusted with the values below so the environment works correctly.

1. Create gpu_operator_values.yaml file with the following values. 
    ```yaml
    # gpu_operator_values.yaml
    cdi:
      enabled: true
    nriPluginEnabled: false
    dcgmExporter:
      enabled: false
    devicePlugin:
      enabled: false
    driver:
      enabled: true
    usePrecompiled: false
    manager:
      repository: ghcr.io/nvidia
      image: k8s-driver-manager
      version: f7408238
    sandboxDevicePlugin:
      enabled: false
    toolkit:
      enabled: true
      env:
      - name: CONTAINERD_CONFIG
        value: /etc/containerd/config.toml
      - name: CONTAINERD_SOCKET
        value: /run/containerd/containerd.sock
      - name: CONTAINERD_RUNTIME_CLASS
        value: nvidia
    ```
    If the cluster sits behind a proxy, add the relevant `HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` environment variables under `driver.env` and `toolkit.env`.

2. Install GPU-operator with the following command.
    ```bash
    $ helm install gpu-operator nvidia/gpu-operator \
        -n gpu-operator --create-namespace \
        --version=v26.3.3 \
        -f gpu_operator_values.yaml
    ```

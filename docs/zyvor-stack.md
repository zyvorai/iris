# Iris: Gateway option and the Zyvor stack

The optional Gateway API front door, and the other Zyvor tools around Iris.

[Back to the README](../README.md)

## Optional: Gateway API front door (Setura)

Besides the classic Ingress, the Helm chart can expose the service through a [Setura](https://github.com/zyvorai/zyvor-setura-gateway) Gateway API front door. It is off by default and the Ingress is unchanged.

```sh
# once per cluster: install the Setura controller
setura gateway install --image ghcr.io/zyvorai/zyvor-setura-gateway:0.10.0 --namespace setura-system | kubectl apply -f -

# then switch the chart from Ingress to Gateway (enable one, not both)
helm upgrade --install iris charts/iris --set gateway.enabled=true --set ingress.enabled=false
```

The Gateway and HTTPRoute mirror the Ingress hosts, paths and backends. Set `gateway.tls.enabled=true` for an HTTPS listener, and `gateway.backendTLS.enabled=true` (with a CA ConfigMap) to verify iris-server's HTTPS backend.

## Zyvor Platform Stack

| Product | Role |
|---------|------|
| **hypercluster** | Bare-metal Kubernetes bootstrap |
| **machina** | Physical hypervisor OS (libvirt/KVM) |
| **zeus-os** | Cloud / KubeVirt control plane |
| **iris** | Application layer for Kubernetes |
| **forge** | AI infrastructure on Kubernetes |
| **transiva / h2kvm** | Multi-cloud VM migration |
| **guestkit** | Offline VM migration assurance |
| **packetwolf** | Kernel-native network intelligence |
| **Axiom** | Universal runtime portability |
| **Veyron** | KubeVirt VM command center |
| **IronWolf** | Metal3 bare-metal automation |
| **zyvor-fabric** | systemd-native private cloud |

→ [zyvor.dev](https://zyvor.dev)

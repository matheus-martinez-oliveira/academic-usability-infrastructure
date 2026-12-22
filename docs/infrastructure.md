# Office infrastructure proposal

Section 2.2 considered workstation components and a star topology. The diagram is a simplified reconstruction.

```mermaid
flowchart TB
    S[Central switch] --- A[Department A VLAN]
    S --- B[Department B VLAN]
    A --- W[Workstations]
    B --- P[Office devices]
```

A central switch simplifies tracing a workstation connection. Its failure can interrupt all connected devices. Department VLANs separate broadcast domains. Shared services require explicit routing and access decisions.

Before replacing hardware, compare disk wait time, memory pressure and CPU use during representative work. Consider an SSD for storage bottlenecks and dedicated graphics only for graphics-intensive workloads. Validate proposed changes with the same workload before and after a pilot.

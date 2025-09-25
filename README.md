## Raspberry Pi Device Plugin Template

This template exposes four Raspberry Pi boards as node-local network resources with three logical slots each using the Kubernetes Device Plugin API.

### Resources
- `example.com/rpi-a`
- `example.com/rpi-b`
- `example.com/rpi-c`
- `example.com/rpi-d`

Each resource has capacity 3 (max three Pods concurrently per board).

### Build
```bash
cd device-plugin
docker build -t rpi-device-plugin:latest .
```

### Deploy
Label and optionally taint the node that can reach the Pis:
```bash
kubectl label node <node-name> boards=true
kubectl taint nodes <node-name> boards=present:NoSchedule
```

Update the IPs in `deploy/device-plugin-daemonset.yaml` to your Pi addresses, then:
```bash
kubectl apply -f deploy/device-plugin-daemonset.yaml
```

Verify resources on the node:
```bash
kubectl describe node <node-name> | grep -A2 example.com/
```

### Run example Jobs
```bash
kubectl apply -f deploy/jobs/job-rpi-a.yaml
kubectl apply -f deploy/jobs/job-rpi-b.yaml
kubectl apply -f deploy/jobs/job-rpi-c.yaml
kubectl apply -f deploy/jobs/job-rpi-d.yaml
```

Each Job requests one logical slot from its corresponding board type and prints the target address.

### Notes
- The plugin returns connection details via env vars: `BOARD_ADDR` and `BOARD_RESOURCE`.
- Pods use `hostNetwork: true` for simple reachability; switch to Multus if you need secondary interfaces.
- Adjust capacity per board by changing `Capacity` in `cmd/plugin/main.go`.
- Health checks: the plugin performs a TCP dial to each board address every 10s and marks the corresponding resource Healthy/Unhealthy, which drives scheduling.
- For per-slot admission control or more advanced health, extend `Allocate` and add board-specific probes.

Each Raspberry Pi address must be provided via env vars in the DaemonSet as `RPI_A_ADDR`, `RPI_B_ADDR`, `RPI_C_ADDR`, `RPI_D_ADDR` in the format `<ip>:<port>`.


# k8s-device-plugin

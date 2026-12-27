# `terraform-hetzner-load-balancer` Architecture

One call manages one Load Balancer and an optional private network attachment.
Services and targets each have their own map of stable Terraform keys. Every child takes its parent ID from the balancer.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource                       | Where | Purpose                                                           |
| ------------------------------ | ----- | ----------------------------------------------------------------- |
| `hcloud_load_balancer`         | Root  | Place the balancer and select its traffic distribution algorithm. |
| `hcloud_load_balancer_service` | Root  | Listen on a port, forward requests and check backend health.      |
| `hcloud_load_balancer_target`  | Root  | Select a server, a group of servers by label or an IP address.    |
| `hcloud_load_balancer_network` | Root  | Join a private network or subnet and control public access.       |

### Left out

- The deprecated inline `target` block would duplicate ownership. The dedicated target resource also supports private IP selection.
- Certificates have their own issuance and renewal lifecycle. HTTPS services reference existing certificate IDs.
- The module cannot join backend servers to a private network. Each server owner controls its network attachments.

## Private targets

Targets wait for the balancer's network attachment. A label selector does not create dependencies on the servers
it matches. The caller must ensure that private backends have also joined the network before adding targets.
Give each service, target and network attachment a single Terraform owner.

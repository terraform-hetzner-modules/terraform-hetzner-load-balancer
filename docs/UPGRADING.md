# Upgrading `terraform-hetzner-load-balancer`

This module requires Terraform or OpenTofu `>= 1.7` and `hetznercloud/hcloud ~> 1.70`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep service and target keys stable. To rename a key, use a `moved` block in the calling root or explicitly
move its state. Check for [service and target replacements](../README.md#services-and-targets).

No release has required a migration so far. The upgrade and import steps have not been tested in a live Hetzner project.

## Taking over existing resources

Match the existing configuration first. Import the balancer and its children separately.
For a module call named `lb`, use the addresses below in order. Substitute the actual map keys and IDs.

| Address                                                           | Import ID                             |
| ----------------------------------------------------------------- | ------------------------------------- |
| `module.lb.hcloud_load_balancer.current`                          | Balancer ID                           |
| `module.lb.hcloud_load_balancer_network.current[0]` if configured | `<balancer_id>-<network_id>`          |
| `module.lb.hcloud_load_balancer_service.current["<key>"]`         | `<balancer_id>__<listen_port>`        |
| `module.lb.hcloud_load_balancer_target.current["<key>"]`          | `<balancer_id>__<type>__<identifier>` |

For each target, use the server ID, label selector or IP address matching its type.
Check the plan and the `network` and `targets` outputs. The module cannot transfer ownership automatically.
Stop if the plan replaces services, loses targets or disconnects the network.

# `terraform-hetzner-ssh-key` Architecture

One call registers a set of SSH public keys in Hetzner Cloud. Each entry in `keys` has its own Terraform address.
The map key keeps that address stable when the display name changes. Changing the public key replaces the registration.

## Coverage

This section describes what the module owns, and the [generated schema report][schema] lists the provider fields.

### Managed resources

| Resource         | Where | Purpose                                                              |
| ---------------- | ----- | -------------------------------------------------------------------- |
| `hcloud_ssh_key` | Root  | Register one public key per map entry for use when creating servers. |

### Left out

The module exposes every configurable field of `hcloud_ssh_key`.

- Callers supply the public key. The module neither generates key pairs nor accepts private keys because Hetzner only needs the public key.
- Servers receive keys at creation, so changing a registration cannot update SSH access on an existing server.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[schema]: SCHEMA.md

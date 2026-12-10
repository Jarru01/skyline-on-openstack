# Skyline Dashboard on OpenStack (MAAS + Juju)

Guides, configuration and fixes for running the OpenStack **Skyline** dashboard
(2024.2) on a Charmed OpenStack cloud (Bobcat / 2023.2) managed with **MAAS** and
**Juju**: a manual source install, the Keystone/role changes Skyline needs on a
Juju-deployed cloud, and Prometheus-fed monitoring dashboards.

> **Deploying Skyline today:** use the Juju charm in
> [Jarru01/skyline-charm](https://github.com/Jarru01/skyline-charm). The manual
> deployment guide here documents how Skyline is built and configured and served
> as the basis for that charm. The OpenStack-side fixes below (role rename, Keystone
> policy override, noVNC console) are still required with the charm.
>
> Tested on a 2-node reference cloud deployed with MAAS + Juju.

## Documents in this repository

| Document | Description |
|---|---|
| [Skyline deployment guide](Skyline/skyline-2024_2-deployment-guide.md) | Full step-by-step install of Skyline 2024.2 |
| [Skyline configuration](Skyline/skyline.yaml) | Working `skyline.yaml` reference |
| [Admin role migration guide](OpenStack/admin-role-migration-guide.md) | Renaming the Keystone `Admin` role safely |
| [Fix scripts](OpenStack/) | `01-renameAdminRole.sh` · `02-overrideKeystonePolicy.sh` · `03-setConsoleProtocol.sh` |
| [Prometheus monitoring guide](Prometheus/monitoring-prometheus.md) | Prometheus-fed dashboards for Skyline |
| [Original Keystone policy](OpenStack/policy.json.old.json) | Pre-migration `policy.json` snapshot |

## Troubleshooting

### Issue 1: Instance console unavailable

After installing Skyline, opening an instance console failed with
`Unavailable console type novnc (400)`. The cloud was configured for SPICE
consoles, which Skyline does not support.

#### Fix: switch the console protocol to noVNC

```
juju config nova-cloud-controller console-access-protocol="novnc"
```

### Issue 2: Only the Skyline service user can log in

Logging in shows "401 Unauthorized". Underneath, Keystone answers the
`identity:list_user_projects` call with HTTP 403. The cloud still uses the
legacy `policy.json` format, which has no `system_scope` support, so Keystone
rejects Skyline's project-scoped request because of a `domain_id` mismatch.

#### Fix: relax the policy rule

Let any user with the admin role list projects for any user, which is the
normal behaviour for an administrator:

```
Original: "identity:list_user_projects": "rule:owner or rule:admin_and_matching_domain_id",
New:      "identity:list_user_projects": "rule:owner or rule:admin_required",
```

Apply it through the keystone charm's policy override rather than by editing
`/etc/keystone/policy.json` (a manual edit is lost on the next charm render):
[`02-overrideKeystonePolicy.sh`](OpenStack/02-overrideKeystonePolicy.sh), explained in the
[admin role migration guide](OpenStack/admin-role-migration-guide.md) Phase 3. Then test the
login as `admin@admin_domain`.

### Issue 3: Admin panels are read-only

This one took the longest. The administrator panels opened, but nothing in
them could be created or edited: the action buttons were greyed out or missing.

#### What didn't work

- Checked system-scoped token generation: after granting the Skyline user the
  admin role on `system:all`, tokens correctly carried `system: all` scope.
- Changed `identity:list_user_projects` in `policy.json` for the system-scoped
  Admin role: this helped with login, not with the admin panels.
- Set `enforce_new_defaults: true` in `skyline.yaml`: no effect.
- Set `enforce_new_defaults: false` in `skyline.yaml`: no effect.
- Added `Admin` to `system_admin_roles` in `skyline.yaml`: the admin panel
  appeared, but the action buttons stayed greyed out or missing.
- Tried several `system_scope: all` settings in `skyline.yaml`: no effect.
- Compared the Keystone policies of a working devstack with this Juju + MAAS
  cloud and patched several rules
  ([original policy file](OpenStack/policy.json.old.json)): no effect on the
  admin panels.

#### What fixed it

- Rename the role **A**dmin to **a**dmin (set the `immutable` flag of the
  `Admin` role to `false` first).
- Set the keystone charm's role names:
  `juju config keystone keystone-admin-role=admin` and
  `juju config keystone admin-role=admin`.
- Rename `Admin` to `admin` in the Keystone policy (through the charm's policy
  override).
- Rename `Admin` to `admin` in `nova.conf` and `neutron.conf` (this should
  happen automatically through the relations).
- Restart Neutron: `sudo systemctl restart neutron-server.service`.

The full procedure is scripted in [`OpenStack/`](OpenStack/) (run `01`, `02`, then `03`,
waiting for `juju status` to settle in between) and documented step by step in the
[admin role migration guide](OpenStack/admin-role-migration-guide.md).

#### Why the role name mattered

`system_admin_roles` in `skyline.yaml` only decides whether Skyline shows the
administrator panel switch. Whether an action is allowed is decided by the
service APIs (Nova, Neutron, Keystone, Cinder) that Skyline calls with the
user's token, using their own policies.

Those policies, both Bobcat's `oslo.policy` defaults and the rules inherited by
the Juju deployment, are written with lowercase `role:admin`. In Nova, for
example:

* `"context_is_admin": "is_admin:1 or role:admin"`
* `"os_compute_api:servers:index:get_all_tenants": "rule:context_is_admin"`

`oslo.policy` compares role names case-sensitively, so a token with `Admin`
failed every one of these checks, whatever `skyline.yaml` said.

Horizon worked with `Admin` because it uses project-scoped tokens, which set
the legacy `is_admin` flag and pass before the role name is checked. Skyline
uses system-scoped tokens, which never set that flag, so every check falls
through to the role name comparison.

After the rename, listing instances still failed with *"Networking client is
experiencing an unauthorized exception."* Nova fetches port and network data
from Neutron with its own service credentials from `nova.conf`, and both the
`[neutron]` section there and Neutron's `keystonemiddleware` config still named
the old `Admin` role. Neutron answered Nova with `401`. Fixing the role name in
both files and restarting `neutron-server` cleared it.

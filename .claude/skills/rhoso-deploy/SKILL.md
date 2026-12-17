---
name: rhoso-deploy
description: Deploy or update the RHOSO 18.0 control plane on the OpenShift cluster built by ocp-upi-baremetal, phase by phase via playbooks/rhoso.yml in the toolbox - operators (NMState check, MetalLB, cert-manager, OVN-K ipForwarding Global, openstack-operator pinned to an exact CSV + OpenStack CR), networks (NNCP per OCP node, macvlan/whereabouts NADs, MetalLB pools and L2Advertisements, NetConfig), flasharray (dedicated array user and token for Cinder), controlplane (osp-secret, Pure back end secret, OpenStackVersion with the certified Pure cinder-volume image, OpenStackControlPlane, the pure volume type). Use whenever the user wants to install or upgrade RHOSO operators, change isolated networks or IP ranges, change OpenStack services, Cinder/Glance on the FlashArray, rotate the Cinder array token, or asks why the control plane isn't Ready.
---

# RHOSO control plane (`playbooks/rhoso.yml`)

Read `CLAUDE.md` first. Run from the toolbox (prefix in `rhoso-jumpbox`), always `-e env=<name>` and the phase tag:
```bash
ansible-playbook playbooks/rhoso.yml -e env=<name> --tags <phase> [--check --diff]
```
The kubeconfig is the OCP repo's (`/ocp/.state/clusters/<ocp_cluster>/install/auth/kubeconfig`, read-only). Order:
`operators` → `networks` → `flasharray` → `controlplane` → `dataplane` (`rhoso-dataplane` skill). `--check --diff`
first; every phase must rerun with `changed=0`. Log long runs to `.state/rhoso-<phase>.log`.

Prerequisites from the OCP repo (`ocp-upi-*` skills): compact cluster on 4.20, masters schedulable, RHOSO port-group
NICs on the VMs, NMState operator + instance and the masters' iSCSI NICs + Pure multipath/udev MachineConfig from its
storage phase, a default RWO StorageClass (`rhoso.controlplane.storage_class`).

## Phases
| Tag | Does | Notes |
|---|---|---|
| `operators` | MetalLB, cert-manager, openstack-operator through the OCP repo's `olm_operator` (exact CSV, Manual approval), MetalLB and OpenStack CRs, namespace `openstack` (privileged PSA), `ipForwarding: Global` | pins in `roles/rhoso_operators/defaults`, overrides in `rhoso.operators.<key>`. Waits for speakers, cert-manager, OpenStack CR Ready, network CO not Progressing. Upgrade = bump the CSV (releases ≥ 2 weeks old) |
| `networks` | per node NNCP `rhoso-<node>` (address `<subnet>.<node host number>` on ctlplane/internalapi/tenant), NADs, MetalLB pools + L2Advertisements, NetConfig `openstacknetconfig` | every network a /24; ranges from `rhoso.ranges` (`nad`, `metallb`, `allocation`). Interface names come from the OCP cluster model MACs + NodeNetworkState, recorded in `.state/<env>/ocp-ifaces.json` (a NIC handed to OVN disappears from NNS). NNCP applied only when the spec differs |
| `flasharray` | array user `rhoso.cinder.flasharray.user`, member of the built-in policy (storage_admin), its own API token in `.state/<env>/flasharray-<user>.token`; the services of the storage interfaces: `iscsi` on the `flasharray.iscsi_portals` addresses (empty lists when every port is NVMe/TCP), `nvme-tcp` and their NVMe-subnet address on the `flasharray.nvme_portals` interfaces (Purity allows one service per interface) | **shared array**: `--check` and the user's go-ahead; `-e flasharray_interfaces=ct0.eth14` changes one interface first. Array-admin token (`vault_flasharray_api_token`) used only here. `-e flasharray_rotate_token=true` replaces the token (then rerun `controlplane`) |
| `controlplane` | `osp-secret` (passwords generated once into `.state/<env>/osp-secret/`), `cinder-volume-pure-secret`, OpenStackVersion `controlplane` (target = the operator's `OPENSTACK_RELEASE_VERSION`, Pure image via `customContainerImages`), OpenStackControlPlane rendered to `.state/<env>/openstackcontrolplane.yaml` then applied, waits Ready (up to 1 h), volume type `pure` | the Pure image tag must match the release (`rhoso.cinder.image`; checked). Cinder on `storage`: `rhoso.cinder.transport` iscsi (PureISCSIDriver, `pure_iscsi_cidr_list`) or nvme-tcp (PureNVMEDriver, `pure_nvme_cidr_list`), the storage networks either way; Glance on Cinder with multipath, OVN `datacentre` on `ovn_datacentre_portgroup`'s NIC |

## Rules and gotchas
- Never regenerate `osp-secret` files: they are the live service passwords. `.state/` is never synced or committed.
- `olm_operator` loops over `item` itself: loop it with another `loop_var`.
- The OpenStack CLI isn't in the toolbox: `kubernetes.core.k8s_exec` into pod `openstackclient` (read first, then
  create/set), as the docs do.
- Review the rendered `openstackcontrolplane.yaml` (no secrets in it) before a real run that changes it.
- Not Ready: `oc -n openstack get openstackcontrolplane controlplane -o yaml` conditions name the failing service;
  then that service's pods/events. A NAD/NNCP problem shows as pods stuck ContainerCreating on network attachment.

## Switching Cinder between iSCSI and NVMe/TCP
Existing attachments keep the transport they were made with, so a running cloud switches like this (docs/design.md §6).
NVMe/TCP runs on its own subnets on the storage VLANs (`rhoso.networks` with `san: nvme-tcp`, `edpm_nic`) and on array
ports taken from iSCSI (Purity allows one service per port). Every step: `--check --diff` first, then a yes.
1. `instances.yml -e instances_action=shelve` (the old driver disconnects every volume).
2. Array ports: name them in `flasharray.nvme_portals` (`{<fabric>: {<interface>: <address>/<prefix>}}`, at least
   one per controller per fabric) and drop their addresses from `iscsi_portals`; `--tags flasharray`,
   `-e flasharray_interfaces=<one>` first: the iSCSI paths through that port drop on every host still logged in
   (PX-CSI on the masters, vSphere hosts with a Pure datastore), so check they keep a path per controller.
3. Networks: netcheck free check of the new subnets; the OCP repo's storage networks (second address on the masters'
   storage vNICs) and `storage.nvme_host: true` (storage phase, rolling reboot, unique NQNs); then `--tags networks`
   (NetConfig, NADs). A dead iSCSI session on a master (a port moved under it) blocks its drain: log it out first.
4. Computes: `--tags dataplane -e dataplane_limit=<host>` (NVMe address on the storage NICs, nvme-tcp module, I/O
   policy), the first one, then the rest. netcheck: DF ping and TCP 4420 to the NVMe portals.
5. `rhoso.cinder.transport: nvme-tcp`, `--tags controlplane` (cinder-volume and Glance join the NVMe NADs).
6. `verify.yml -e verify_hosts=<first> --skip-tags migration`, then the full `verify.yml`, then a sample:
   `instances.yml -e instances_action=unshelve -e instances_host=all -e instances_per_host=1`; the rest per compute
   with `-e instances_host=<host>`. After a sample, shelve only those computes again:
   `instances.yml -e instances_action=shelve -e instances_host=<host>,...` (others' instances keep running).
7. PX-CSI, one master at a time (OCP repo `playbooks/px_protocol.yml -e px_node=<node>`, its `storage.portworx.
   node_san_types`). The drain moves the OpenStack control-plane pods; after each node check OVN NB/SB 3 members,
   the control plane Ready, PX-CSI pods, and a test PVC pinned to the moved node (it has no volumes after the drain).
8. The remaining ports, once nothing uses iSCSI: disconnect volumes connected outside OpenStack, log out every
   session and delete the target's records (computes and masters), vSphere hosts drop their Pure datastores; then
   move the ports into `nvme_portals` with `iscsi_portals` empty lists (free check of their new addresses first,
   one port, then the rest), and run `verify.yml` (new attaches: one path per port). The empty iSCSI hosts can then
   be deleted on the array (out of their host group first).
Back: with the instances shelved, transport iscsi, ports back in `iscsi_portals` (at least one per controller per
fabric), unshelve everything.

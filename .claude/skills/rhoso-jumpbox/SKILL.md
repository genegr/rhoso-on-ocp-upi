---
name: rhoso-jumpbox
description: The Docker jump box this RHOSO project runs from, from this repo's side - keeping both repositories in sync onto it with tools/sync.sh, running playbooks through the toolbox, SSH access, the vault password files, and which jump box envs/<env>.yaml uses (jumpbox.config). Creating, rebuilding or destroying the jump box itself belongs to the OCP repo (skill ocp-upi-jumpbox, tools/jumpbox.ps1 / tools/jumpbox.sh). Use whenever the user wants to push local edits to the jump box ("sync", "copy to the jumpbox", "run it on the jumpbox"), fix SSH access, set up the vaults, or a new or replacement jump box for RHOSO, even if they only say "the jumpbox".
---

# Jump box and sync

The jump box is created and described by the OCP repo: `../ocp-upi-baremetal-vms/jumpboxes/<name>.yaml`, skill
`ocp-upi-jumpbox` (`tools/jumpbox.ps1` on Windows, `tools/jumpbox.sh` on Linux; they also copy the OCP repo onto it
and build the toolbox). `envs/<env>.yaml` names it in `jumpbox.config`; `env_model` reads it from `/ocp` and adds
this repo's `jumpbox.test_nics`.

## Layout
- **Authoring machine** (Windows, Git Bash): two checkouts side by side, `ocp-upi-baremetal-vms` and `rhoso`. Edit
  there only. Each has a gitignored `.sync.env` (`SYNC_HOST`, `SYNC_DIR`, optional `SYNC_SSH_OPTS`).
- **Jump box**: `~/ocp-upi` and `~/rhoso` side by side. rhoso's `compose.yaml` mounts `../ocp-upi` read-only at
  `/ocp` (generic roles, modules, the cluster's kubeconfig and `oc` binary).
- **Jump-box-only files**: `.state/` in both repos (vault-pass, SSH keys, kubeconfig, osp-secret, tokens, reports,
  logs), `envs/vault.yml` here and `clusters/vault.yml` in the OCP repo. Never overwrite, sync or delete them.

## Sync
```bash
bash tools/sync.sh                                  # in rhoso
bash ../ocp-upi-baremetal-vms/tools/sync.sh         # the OCP repo
```
tar never deletes: after removing or renaming a file locally, `rm` it on the jump box too. Sync before every run that
uses changed files. Before a sync after a long break, diff the jump box copy against the local tree
(`ssh <host> 'tar cf - --exclude=./.state -C rhoso .'`): edits made directly on the jump box would be overwritten.

## Running things
Every tool runs in the toolbox (image `ocp-upi-toolbox:1`, built in the OCP repo):
```bash
ssh <SYNC_HOST> 'cd rhoso && docker compose run --rm -T toolbox ansible-playbook playbooks/<p>.yml -e env=<name> ...'
```
`ansible.cfg` points at `.state/vault-pass`. Long runs go in the background with output to `.state/<name>.log`, then
`grep -E "fatal|PLAY RECAP" -A8` the log.

## (Re)building the jump box
1. In the OCP repo: `jumpboxes/<name>.yaml` (static IP, MAC, `extra_ips` = HAProxy VIPs, the AD DC as DNS server,
   public keys, pins), then `ocp-upi-jumpbox`. Its script leaves `~/ocp-upi` on the box with the toolbox built.
2. Here: `jumpbox.config: <name>` in `envs/<env>.yaml`, then `bash tools/sync.sh` (this repo lands next to
   `~/ocp-upi`).
3. Recreate this repo's vault password file and `envs/vault.yml` (`ansible-vault encrypt`, values over stdin, never on
   a command line).
4. Check: `docker compose run --rm toolbox ansible-playbook playbooks/discover.yml -e env=<env> --tags jumpbox`.

## Access
- Workstation key: append the `.pub` to `~ocpadmin/.ssh/authorized_keys` (one-time password login if needed).
- Toolbox key (`.state/ssh/id_ed25519`, created by `env_model`): also in the jump box user's `authorized_keys`, and
  for root on the data-plane hosts through `edpm_ssh_key.yml` (`rhoso-edpm-prep` skill).
- The OCP cluster's HAProxy for this environment runs on the jump box (`~/containers/<cluster>/haproxy`, managed by
  the OCP repo's infra role: never edit it by hand).

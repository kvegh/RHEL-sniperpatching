# RHEL sniper patching (rhel9)

Version **1.1.0** (file [`VERSION`](VERSION)). Quick guide: [TLDR.md](TLDR.md).
Demo visualization: <https://kvegh.github.io/RHEL-sniperpatching-rhel9/> (source in [`demo/`](demo/README.md)).

## Purpose

Ansible Automation Platform (AAP) and Red Hat Satellite patch one security fix
("sniper" patch) instead of a full update: a CVE or advisory ID goes in, a minor
content view version with exactly the fixing advisories goes to Test, the Test
client is patched and checked, the tested version is promoted to Prod, Prod is
patched and checked. A later routine update moves the content view's erratum date
cutoff and updates everything up to that date.

## Topology

Three VMs on the test hypervisor, built by the AutoDeploy use case deployer's infra
node ([`playbooks/aap-infra.yml`](playbooks/aap-infra.yml)) on the internal network
with the shared AutoDeploy role `rhel_vm` (the deployer puts its `playbooks/roles`
into `ANSIBLE_ROLES_PATH`; a manual run needs the same), each with a DHCP reservation:
- Satellite (RHEL 9.9 image, registered to Red Hat and fully updated by the role when
  the VM is created; afterwards updated only through `satellite-maintain`);
- Test client and Prod client (RHEL 9.4 GA image, never registered to Red Hat nor
  updated by the role, `register: false`), registered to the Satellite with
  the certified `redhat.rhel_system_roles.rhc` role and the activation key of their
  lifecycle environment.

Content: lifecycle Library -> Test -> Prod, own content view on BaseOS/AppStream 9.4
with the filters "original packages without errata" (include) and an erratum date
cutoff at RHEL 9.4 GA, so both clients start at the GA level. Download policy
`on_demand`: the sync stores metadata, the Satellite fetches each package from the
Red Hat CDN at its first install (the patch job's timing includes it).

## Satellite lifecycle rule

A deployment never changes an existing Satellite (user decision 2026-12-06):
- no Satellite VM: the infra node creates the VMs and the workflow builds it;
- Satellite VM with the final snapshot: reused untouched, only the AAP objects are
  (re)created; "Prepare Satellite host" stops the build;
- Satellite VM without the final snapshot: a build is running or failed, the
  deployment stops with a message;
- destroying happens only with the job template "Destroy VMs". Failures: fix the
  cause, then destroy and deploy again.

One instance per hypervisor: two AAPs deploying this use case share the same VMs.

## Deploy

1. Run the AutoDeploy use case deployer with the catalog entry "RHEL sniper
   patching". It runs the infra playbook from this repository, then creates the AAP
   objects from the private configuration repository.
2. Launch the workflow **"RHEL sniper patching rhel9 - Deploy and test"**. It builds
   the Satellite (hours), runs the automated functional test and leaves the demo-ready
   state.

## Job templates

All named "RHEL sniper patching rhel9 - ...", one playbook each:

| Job template | Playbook | Purpose |
|---|---|---|
| Prepare Satellite host | `satellite-prepare.yml` | Swap; stops on a built Satellite |
| Install Satellite | `satellite-install.yml` | Certified installer role, firewall, subscription manifest |
| Snapshot post-install | `vm-snapshot.yml` | Cold snapshot of all three VMs before the content sync |
| Configure content foundation | `satellite-content.yml` | Enable the RHEL 9.4 repositories, download policy, sync |
| Prepare demo | `demo-prepare.yml` | Lifecycle, content view with the GA cutoff, version 1.0 in Test and Prod, activation keys |
| Register clients | `clients-register.yml` | rhc registration of the Test and Prod client |
| Snapshot final | `vm-snapshot.yml` | Cold snapshot of all three VMs: the demo-ready state |
| Create minor update | `demo-minor-update.yml` | Incremental update with the advisories of the requested IDs, promoted to Test |
| Patch host | `demo-patch.yml` | Patch the Test or Prod client (requested IDs, or full update), timed |
| Check patch | `demo-check.yml` | `dnf updateinfo`: fixes installed, none outstanding, no reboot pending |
| Promote to Prod | `demo-promote.yml` | Promote the version serving Test to Prod |
| Publish cutoff update | `demo-cutoff-update.yml` | Sync, move the erratum cutoff, publish, promote to Test |
| Revert to post-install snapshot | `vm-snapshot.yml` | Revert all three VMs; rerun the build from "Configure content foundation" |
| Revert to final snapshot | `vm-snapshot.yml` | Revert all three VMs to the demo-ready state |
| Destroy VMs | `vms-destroy.yml` | Unregister the Satellite, destroy the three VMs with snapshots and disks |

Survey inputs: CVE and/or advisory IDs (`sniper_patch_id`, any separators; empty in
"Patch host" and "Check patch" means full update / all catalog CVEs), the lifecycle
environment (`test` or `prod`), the cutoff date of the routine update.

## Demo flow

Start from the demo-ready state (both clients at RHEL 9.4 GA):
1. "Create minor update" with a CVE of the catalog (for example CVE-2024-2961, glibc).
2. "Patch host" Test with the same ID, then "Check patch" Test.
3. "Promote to Prod", "Patch host" Prod, "Check patch" Prod.
4. Routine update: "Publish cutoff update" with a later date, "Patch host" Test
   without IDs, "Check patch" Test without IDs; then promote and patch Prod.
5. "Revert to final snapshot" for the next audience.

The [process diagram](docs/process.md) shows the same sequence.

## Snapshots, revert and destroy

Both snapshots are cold (VM shut down) internal libvirt snapshots of all three VMs,
so a revert always gives a consistent set:
- post-install: Satellite installed, before the content sync (clients unregistered);
  reverting to it and rerunning the build from "Configure content foundation" is much
  faster than a new VM;
- final: build complete, the demo-ready state; its presence marks a built Satellite.

"Destroy VMs" removes the VMs with their snapshots and disks, keeps the base images
and the reservations; the next deployment recreates the VMs.

## Automated functional test

The workflow's test part runs the demo once through after the final snapshot, every
job showing its duration and the patch jobs dnf's download summary:
minor update for the first catalog CVE to Test -> patch and check Test -> promote ->
patch and check Prod -> cutoff update (survey default date) to Test -> full patch of
Test -> check of Test against the whole catalog -> revert to the final snapshot.

Expected: every node succeeds; the checks report the fixing advisories installed,
none outstanding, no reboot pending; the run ends in the demo-ready state. A failed
node stops the workflow and leaves the state for diagnosis.

## Configuration

All values (names, sizes, dates, repositories, the 10-CVE catalog, the manifest,
credentials) live in the private configuration repository read by the deployer:
`aap-infra/` for the infra playbook, `aap-content/` for the AAP objects (CoP
filetree), `env_variables.yml` for vaulted values. Values shared with other use
cases (activation key, automation account and its SSH key, internal network) come
from the AutoDeploy private repository. The playbooks carry no defaults for
configuration values. This repository holds no hostnames, addresses or secrets.

## Runtime and collections

AAP 2.7 standard execution environment; no own execution environments. The project's
[`collections/requirements.yml`](collections/requirements.yml) is installed by the
project sync from the target AAP's automation hub: `redhat.satellite`,
`redhat.satellite_operations`, `redhat.rhel_system_roles` (certified),
`community.libvirt`, `community.general` (no certified content for these modules).

## Raw steps and gaps

Steps without a module, each commented in the playbook:
- `virsh snapshot-create-as` / `snapshot-revert`: `community.libvirt` has no snapshot module;
- `virsh destroy` / `undefine --remove-all-storage` (destroy); the VM creation steps
  without a module (`qemu-img resize`, `virt-customize`, `growpart`) are in the shared
  role `rhel_vm` and documented there;
- `dnf upgrade-minimal --cve/--advisory`, `dnf updateinfo`, `dnf needs-restarting --reboothint`:
  `ansible.builtin.dnf` filters by type, not by ID, and reports neither downloads nor
  pending reboots;
- swap file (`fallocate`, `mkswap`, `swapon`);
- incremental content view update through the Katello API (`uri`): no module in
  `redhat.satellite` 6.0.0;
- the Satellite CA is read at run time from the Satellite's `/pub` over HTTP
  (first-use trust on the internal network).

## Limitations and untested

- Tested: first live build and the automated test passed on 2026-12-07 (workflow
  "RHEL sniper patching rhel9 - Deploy and test", all 17 steps; build about 37 min,
  test cycle about 21 min). Measured with `on_demand`: targeted CVE patch about 20 s
  (2 s of it download), full cutoff update about 4 min (20 s download).
- Tested: all 10 catalog CVEs in 9 chronological cycles with interim cutoffs on 2026-12-07
  (109 jobs, all successful, 19-29 min per cycle); details in the decision history.
- Tested on one test hypervisor only; a rebuild after "Revert to post-install
  snapshot" is affected by open review finding 1.
- Open review findings: [TODO.md](TODO.md).
- The demo visualization in `demo/` is unchanged and still maps its code excerpts to
  the previous implementation at a pinned commit.

## Related

- [TODO.md](TODO.md) - open review findings.
- [design_decisions_history.md](design_decisions_history.md) - decisions and commits.
- [kvegh/RHEL-sniperpatching-rhel7](https://github.com/kvegh/RHEL-sniperpatching-rhel7) -
  the remote workshop version (RHEL 7.9 clients on a provided Satellite), on hold;
  `playbooks/old/` here is its reference until then.

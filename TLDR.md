# RHEL sniper patching (rhel9): quick guide

Version 1.1.0. Full guide: [README.md](README.md). Visualization:
<https://kvegh.github.io/RHEL-sniperpatching-rhel9/>.

**What:** AAP + Satellite patch one CVE or advisory: minor content view version with
the fix to Test, patch and check Test, promote to Prod, patch and check Prod. Later a
routine update moves the erratum date cutoff.

**Where:** a Satellite and two RHEL 9.4 GA clients (Test, Prod) on the test
hypervisor, created by the AutoDeploy use case deployer with the shared role `rhel_vm`
(Satellite updated at creation, clients stay at 9.4 GA). A built Satellite (final
snapshot) is never changed by a deployment; only "Destroy VMs" removes it.

**Deploy:**
1. Deployer catalog entry "RHEL sniper patching" (VMs + AAP objects).
2. Workflow "RHEL sniper patching rhel9 - Deploy and test": builds the Satellite,
   runs the demo once timed, reverts to the demo-ready snapshot.

**Demo:** "Create minor update" (CVE) -> "Patch host" Test -> "Check patch" Test ->
"Promote to Prod" -> "Patch host" Prod -> "Check patch" Prod -> "Publish cutoff
update" -> full "Patch host"/"Check patch" -> "Revert to final snapshot".

**Configuration:** private repository only; this repository has code, no values.

**Status:** syntax-checked only; the first live build is pending. Open findings in
[TODO.md](TODO.md). Workshop version (RHEL 7.9): kvegh/RHEL-sniperpatching-rhel7,
on hold.

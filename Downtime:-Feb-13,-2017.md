The Exastack pilot machines currently have uptimes of about 230 days,
so they've been in constant service since last June. They are due for
roughly 400 package updates.

My understanding is that the current development sprint will conclude
on Friday, February 10 -- and that Monday the 13th may be as good a
day as any to schedule a cluster-wide downtime for patching.

## Summary

 * **What**: Exastack rolling downtime
 * **When**: Monday, February 13 from 12:30 to 4:30 pm
 * **Impact**: All virtual machines will need to be suspended or halted for at least a few minutes (and perhaps much longer)

## Goals

The downtime's main goal is to ensure viability of all nodes by keeping
them current with vendor-provided patches.

A secondary goal is to view the impact of a rolling downtime on the
cluster as a whole. My questions are outlined below.

## Downtime Questions 

*Can I suspend the VMs on a single hypervisor, patch and reboot the
underlying server, and resume the VMs without wider disruption?*

My past experience is that even slightly different versions of
virtualization software sometimes have difficulties communicating.
In this case, for instance, the libvirt packages will be updated
from version 1.2.17 to version 2.0.0. My suspicion is that the
control node running libvirt 1.2.17 will not be able to communicate
with a hypervisor running version 2.0.0 -- but it's something
I'd like to verify.

*Will ephemeral disk images survive the reboot of a hypervisor?*

The documentation is unclear about this. My guess is that they'll
behave just like any KVM-managed image and survive just fine, but
I'm not completely sure of that assessment. Resources include [this
Q/A](https://ask.openstack.org/en/question/66880/start-vms-after-reboot-compute-node/)
and the [compute node failures and maintenance
documentation](http://docs.openstack.org/ops-guide/ops-maintenance-compute.html).

*What happens to a mounted volume when its cinder storage node
becomes unavailable?*

There are currently four nodes providing cinder block-storage
services.  As far as I know, the standard RDO/Mitaka cinder
configuration does **not** provide replication services. A running
VM with a mounted cinder block device might experience significant
I/O problems when the underlying cinder node becomes unavailable.

*What happens to cluster operations when the network node becomes
unavailable?*

The neutron DHCP, L3, metadata, and metering agents currently live
on a single host, exastack-01 (aka "the network node"). I'm interested
to see how/if cluster operations are impacted when that node is
temporarily unavailable.

For testing, during the reboot of the network node, I'll note what
happens when I try to

1. keep an open SSH connection to an instance and verify ongoing operations, and
1. stop and restart a VM instance (which requires DHCP).

This admittedly is pretty lightweight testing, but patching is the
main goal of this downtime, not full-scale stress testing.

*What happens to cluster operations when the control node becomes
unavailable?*

Our pilot installation has no failover or redundancy for most
services running on exastack-00 (aka "the control node"): nova
certificate, console, and scheduler functions; identity (keystone);
image (glance); messaging (RabbitMQ). It's unclear how their
disappearance will impact running instances or network operations.

Since there's no way to stop or restart an instance while the control
node is unavailable, the only real testing I can do during its
downtime is to monitor ongoing operations of a running instance.

## Procedure

 * Send e-mail confirming downtime.
 * On exastack-04: suspend instances, disable nova service, patch, reboot, resume instances and test their operation.
 * Repeat previous procedure on exastack-05 through exastack-15.
 * Repeat previous procedure on exastack-02 and -03, adding cinder testing.
 * Reboot exastack-01 (network node) and monitor cluster operations throughout.
 * Reboot exastack-00 (control node) and monitor one or more instances throughout.
 * Send all-clear e-mail.
 * Codify and publish notes.

## Gory Details

The exact invocations for the steps below are still in flux because
I've had no chance to test them. In theory, they work...

### To restart compute nodes

```sh
#!/usr/bin/bash
#
# to be run from the control node

# define host undergoing maintenance
HOST="exastack-04.ohsu.edu"

# grab credentials
source /root/keystonerc_admin
nova disable-service --reason 'Feb 2017 maintenance' $HOST nova-compute

# suspend ACTIVE instances on $HOST
for GUID in $(openstack server list \
                --host $HOST --all-projects \
                -c ID -f value --status active)
do
  openstack server suspend $GUID
  if test 0 -ne $?; then
    echo "Failed to suspect server $GUID" 1>&2
    echo "Exiting now." 1>&2
    exit 1
  fi
done
```

Then log into `$HOST` to patch and reboot it. The `shutdown` step is
best done from a text console, not via SSH.

```sh
#!/usr/bin/bash
systemctl stop puppet.service
yum clean all
yum -y update
shutdown -r now
```

After a host has rebooted, log in and verify the `nova-compute` service
is running. Then, from control node, resume the VMs suspended above.

### Compute/Cinder Nodes

TBD

### Network Node

TBD

### Compute Node

TBD


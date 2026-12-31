.. Licensed to the Apache Software Foundation (ASF) under one
   or more contributor license agreements.  See the NOTICE file
   distributed with this work for additional information#
   regarding copyright ownership.  The ASF licenses this file
   to you under the Apache License, Version 2.0 (the
   "License"); you may not use this file except in compliance
   with the License.  You may obtain a copy of the License at
   http://www.apache.org/licenses/LICENSE-2.0
   Unless required by applicable law or agreed to in writing,
   software distributed under the License is distributed on an
   "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
   KIND, either express or implied.  See the License for the
   specific language governing permissions and limitations
   under the License.

From CloudStack 4.23 onwards, CloudStack supports two types for Clustered Logical Volume Manager (CLVM) primary storage:
- CLVM: LVM volumes with RAW format
- CLVM_NG (Next Generation): LVM volumes with QCOW2 format that supports advanced features.

Both use the same underlying infrastructure:
- `lvmlockd` daemon for lock management
- `sanlock` for distributed locking
- Shared volume groups across cluster hosts

The key difference is the disk image format used on top of the LVM volumes which enabled different feature sets.

CLVM (RAW format):
~~~~~~~~~~~~~~~~~~

- Logical volumes are formatted as RAW disk images
- Provides basic block storage functionality
- Suitable for workloads that do not require advanced features

Advantages:

- Slightly better performance (no QCOW2 overhead)
- Simpler storage stack

Disadvantages:

- No incremental snapshots - always full copy
- Larger snapshot storage requirements
- Slower snapshot operations
- Higher secondary storage bandwidth usage

.. note:: 
The original CLVM implementation used the clvmd (Clustered LVM daemon) along with corosync/pacemaker for cluster coordination. This technology has been deprecated in modern Linux distributions (RHEL 8+, Ubuntu 20.04+). CloudStack's current implementation uses the modern lvmlockd + sanlock stack, which is more reliable. This same modern infrastructure is shared with CLVM_NG - the only difference between CLVM and CLVM_NG is the disk image format (RAW vs QCOW2), not the locking mechanism.

CLVM_NG (QCOW2 format):
~~~~~~~~~~~~~~~~~~~~~~~

- Logical volumes are formatted as QCOW2 disk images
- QCOW2 layer provides advanced features like:
  - Incremental snapshots (only changes since last snapshot)
  - Linked clones
- Still benefits from LVM volume management

**Advantages:**

- **Incremental snapshots** with dirty bitmaps
- Reduction in snapshot storage
- Faster snapshot operations
- Reduced secondary storage bandwidth
- Persistent bitmap tracking

**Disadvantages:**

- Slight performance overhead from QCOW2 layer
- More complex storage stack
- After a VM migration with storage, the snapshot chain is ended: the next snapshot is a full snapshot and a new chain starts. Moving a volume to another volume group, even across clusters, keeps its bitmaps and the next snapshot stays incremental

Key features
~~~~~~~~~~~~

Incremental Snapshots with QCOW2 bitmaps (CLVM_NG only)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

CLVM_NG supports incremental snapshots using QCOW2's bitmap feature. When a snapshot is taken, a bitmap is created to track which blocks have changed since the last snapshot.

Snapshots of CLVM and CLVM_NG volumes are always backed up to secondary storage, as these pools have no place to keep snapshot files. This requires the ``snapshot.backup.to.secondary`` global setting to be ``true`` (the default). With it set to ``false``, taking a snapshot of a CLVM or CLVM_NG volume, or creating a snapshot policy for one, fails with ``Snapshots of volumes on CLVM_NG storage require [snapshot.backup.to.secondary] to be true.`` (``CLVM`` in the message for CLVM volumes), unlike NFS where the snapshot can stay on primary storage. Existing scheduled snapshots on such volumes fail the same way. The Events list shows a generic ``SNAPSHOT.CREATE`` error event, and the reason is only in the management server log. A failed scheduled run is retried at every snapshot scheduler poll interval, rather than once per policy interval.

CLVM (RAW format) always performs full snapshots, copying all data regardless of changes, which results in larger snapshot sizes and longer snapshot times.

Exclusive volume locking
^^^^^^^^^^^^^^^^^^^^^^^^^

CLVM/CLVM_NG use `lvmlockd` and `sanlock` to provide exclusive locking of logical volumes across cluster hosts. This ensures data integrity and prevents concurrent access issues.

- **Active Volumes**: Locked exclusively on the host running the VM
- **Inactive Volumes**: Can be in shared mode or deactivated
- **Lock Transfer**: Automatic during VM migration
- **Lock Tracking**: CloudStack records which host owns each volume lock as a hint and verifies it against the real state, see *Finding the lock holder*

Finding the lock holder
^^^^^^^^^^^^^^^^^^^^^^^

CloudStack records each volume's lock holder (the ``clvmLockHostId`` volume detail) only as a hint, and verifies it when an operation needs the holder:

#. It asks the recorded host whether the volume is active there.
#. If not, it reads the volume's sanlock lease from the hidden ``lvmlock`` volume of the volume group, which any host can read even when the holder is down. The lease names the owner's sanlock ``host_id``, which is mapped to a CloudStack host through the ``host.sanlock.id`` host detail and confirmed with that host.
#. If the lease is free, or its owner has restarted since it took the lock, the volume is activated exclusively on a chosen host, preferring the destination of the operation.
#. Only when the lease cannot be read, or the owner cannot be mapped to exactly one host, CloudStack asks every host in parallel (see ``clvm.lock.query.threads``).

Right after a host failure or restart, an activation can be refused temporarily: ``locked by other host`` until the old holder's lease expires (140 seconds by default), and ``lock start in progress`` while the lockspace starts (about two minutes). These are retried until ``clvm.lock.recovery.retry.timeout``.

Requirements:

- Each host needs a unique numeric ``host_id`` in ``/etc/lvm/lvmlocal.conf`` (1 to 2000), the same for all volume groups of the host, and must have joined the lockspace of every volume group of its pools.
- The KVM agent reports the ``host_id`` as ``host.sanlock.id`` each time it connects. After changing ``host_id``, make the host rejoin the lockspace (reboot it), then restart the agent.
- A host without ``host.sanlock.id`` raises an alert when it connects to a CLVM pool, and a duplicate id raises an alert too. In both cases lookups ask every host, and a host without an id cannot be fenced, see *High availability*.

High availability
^^^^^^^^^^^^^^^^^

On CLVM and CLVM_NG pools no heartbeat file is written. The sanlock lease of a host is its heartbeat: a host that has not renewed its lease for 140 seconds (8 x ``io_timeout`` + 60 with the default sanlock ``io_timeout`` of 10) is considered dead. The watchdog (``wdmd``) resets a host that stops renewing, so a host judged dead no longer writes to the volume group. In a cluster with several pools, a host is considered dead only when none of its pools shows a heartbeat, unless ``kvm.ha.fence.on.storage.heartbeat.failure`` is ``true``.

Requirements:

- ``wdmd``, ``sanlock`` and ``lvmlockd`` must start at boot on every host, and the host needs a watchdog device (a hardware watchdog in production), otherwise a host that loses its lease is not reset.
- Each host must report its ``host.sanlock.id``. Without it the leases of the host cannot be checked: the host is assumed to be alive, so it cannot be fenced and its HA VMs are not restarted. CloudStack raises an alert when such a host connects to a CLVM pool, and logs an error when fencing fails for this reason. Restart the agent and check that ``lvmlockd`` is running on the host.
- After upgrading from a release without CLVM HA, restart the agents after the management server, then check that every host reports an id: ``select host_id, value from host_details where name = 'host.sanlock.id';``

Timing:

- The management server investigates a host once, when its agent disconnects. Keep ``ping.interval`` x ``ping.timeout`` above the 140 seconds of the lease. The defaults (60 x 2.5 = 150 seconds) leave a small margin, so a higher ``ping.timeout``, for example 4, is safer.
- A host that is investigated while its lease is still valid is considered alive: it goes to the Alert state and its VMs are not restarted, and it is not investigated again. Host HA (out-of-band management) checks the host repeatedly and is recommended for hosts that use CLVM pools.

Lightweight Migration
^^^^^^^^^^^^^^^^^^^^^

When migrating VMs between pools on the same volume group:

- **No Data Copy**: Volume stays in same VG, only lock is transferred
- **Zero Network Traffic**: No data movement required
- **Same VG Required**: Source and destination pools must use same VG

Physical Extents (PEs) and Size Calculation for CLVM_NG
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

LVM divides physical volumes into **Physical Extents (PEs)** - the smallest allocatable unit of storage:

- **Default PE Size**: 4 MiB (4096 KiB)
- **Configurable Range**: 1 KiB to 16 GiB (power of 2)
- **Impact**: All LVM allocations are rounded up to PE boundaries

**Example:**

.. code-block:: text

   Requested: 10.5 GB volume
   PE Size: 4 MiB
   Calculation: ceil(10.5 GB / 4 MiB) = ceil(2688) = 2688 PEs
   Actual Size: 2688 × 4 MiB = 10.5 GB (exactly)

QCOW2 metadata overhead
^^^^^^^^^^^^^^^^^^^^^^^

CLVM_NG uses QCOW2 format on LVM volumes, which adds metadata overhead. The actual disk usage may be higher than the requested size due to QCOW2's internal structures, especially when snapshots are involved. This is important to consider when planning storage capacity for CLVM_NG pools.

**QCOW2 Metadata Components:**

1. **QCOW2 Header**: 72 bytes minimum (usually one cluster = 64 KiB)
2. **L1 Table**: References L2 tables (grows with volume size)
3. **L2 Tables**: Map clusters to physical storage
4. **Refcount Tables**: Track cluster reference counts
5. **Bitmaps**: For incremental snapshots (optional)

Size Calculation for CLVM_NG Volumes
"""""""""""""""""""""""""""""""""""""

When creating CLVM_NG volumes, CloudStack accounts for:

1. **Requested Virtual Size**: The size visible to the VM
2. **QCOW2 Metadata**: Overhead for QCOW2 structures
3. **PE Alignment**: Round up to PE boundaries

Checking Volume Sizes
""""""""""""""""""""""

.. code-block:: bash

   # Check LVM volume size (physical)
   lvs -o lv_name,lv_size /dev/vgname/volumename

   # Check QCOW2 virtual size
   qemu-img info /dev/vgname/volumename

Backing File Support in CLVM_NG
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

CLVM_NG supports **QCOW2 backing files** for template-based volume creation, enabling efficient template deployment and linked clones:

**How It Works:**
1. **Template Volume**: Created as QCOW2 on CLVM_NG pool
2. **Backing File**: Template volume becomes backing file (base image)
3. **Child Volume**: New VM volumes reference template, store only differences
4. **Copy-on-Write (CoW)**: Modified blocks stored in child volume, reads fall through to backing file

**Benefits:**
- **Space Savings**: Multiple VMs share single template image
- **Fast Deployment**: VM creation in seconds (no full copy needed)
- **Efficient Storage**: Only differences (deltas) consume space

When deploying a VM from a template on CLVM_NG:

.. code-block:: text

   1. Template registered in CloudStack
      ↓
   2. Template stored as QCOW2 in CLVM_NG pool
      /dev/vgname/template-uuid
      ↓
   3. User deploys VM from template
      ↓
   4. CloudStack creates child volume with backing file
      lvcreate -L <size> -n vm-volume-uuid vgname
      qemu-img create -f qcow2 -F qcow2 -b /dev/vgname/template-uuid /dev/vgname/vm-volume-uuid
      ↓
   5. VM starts using child volume
      (reads from template, writes to child)

Global Settings
~~~~~~~~~~~~~~~

clvm.secure.zero.fill
^^^^^^^^^^^^^^^^^^^^^

- **Type:** Boolean
- **Default:** `false`
- **Scope:** Storage Pool
- **Category:** Advanced
- **Description:** When enabled, CLVM volumes are zero-filled at deletion time to prevent data recovery by VMs reusing the space, as thick LVM volumes write data linearly
- **Impact:** 
  - Enabled: Volumes are securely wiped on deletion (slower deletion, more secure)
  - Disabled: Fast deletion, but data may be recoverable
- **Propagation:** Setting is propagated to hosts when they connect to the storage pool. Changing requires disconnecting/reconnecting hosts or restarting KVM agent
- **Recommendation:** Enable for environments with strict security/compliance requirements (PCI-DSS, HIPAA). Disable for performance-critical environments where deletion speed matters more than data security
- **Use Case:** Production environments handling sensitive data, multi-tenant environments with strict data isolation requirements

clvm.lock.recovery.retry.timeout
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

- **Type:** Integer
- **Default:** `180`
- **Scope:** Global
- **Category:** Advanced
- **Description:** Maximum time in seconds, counted from the start of the lock holder lookup, to keep retrying the exclusive activation of a volume that is refused only temporarily: the previous holder's lease has not expired yet, or the lockspace of the volume group is still starting on the host. `0` disables the retry.
- **Recommendation:** The lease expires 8 x `io_timeout` + 60 seconds after the holder stops renewing it (140 seconds with the default lvmlockd sanlock `io_timeout` of 10). If lvmlockd runs with a different `--sanlock-timeout`, set this to at least that value plus about 40 seconds.

clvm.lock.recovery.retry.interval
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

- **Type:** Integer
- **Default:** `10`
- **Scope:** Global
- **Category:** Advanced
- **Description:** Time in seconds between retries of an activation that is refused only temporarily.

clvm.lock.query.threads
^^^^^^^^^^^^^^^^^^^^^^^

- **Type:** Integer
- **Default:** `5`
- **Scope:** Global
- **Category:** Advanced
- **Description:** Number of threads a management server uses to send CLVM lock commands to several hosts in parallel: the fallback lookup that asks every host, and the deactivation of a template volume on all hosts before it is removed.
- **Propagation:** Requires a management server restart.

For incremental snapshots to work with CLVM_NG enabled the `kvm.incremental.snapshot` global setting must also be set to `true`, and `snapshot.backup.to.secondary` must be `true` (the default), as CLVM and CLVM_NG snapshots are always backed up to secondary storage.

VM snapshots are supported for CLVM_NG volumes, but not for CLVM volumes.

- Disk-only snapshots work on running and stopped VMs, including VMs that also have volumes on NFS, local or shared mountpoint storage.
- Disk and memory snapshots need a running VM with all volumes on CLVM_NG, and the zone setting ``kvm.clvmng.vmsnapshot.memory.enabled`` set to ``true``.
- VM snapshots cannot be taken while a volume of the VM has volume snapshots.

Setting up Clustered LVM on CloudStack KVM hosts
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Configure shared storage using iSCSI, Fibre Channel, or shared SAS/NVMe devices.

Install `lvm2` and `sanlock` packages on all cluster hosts that will access the CLVM storage pool.

```
# Example for OL9
dnf install lvm2-lockd sanlock -y
systemctl enable sanlock --now
systemctl enable lvmlockd --now

# Update /etc/lvm/lvm.conf to set use_lvmlockd = 1
# Update /etc/lvm/lvmlocal.conf set host_id to a unique number (1 to 2000) for each host (e.g. 1, 2, 3...); it must be numeric and is used for every volume group of the host
```

Just on one of the hosts, initialize the shared physical volume (PV) that will be used for CLVM storage pools and start the VG in shared mode:

```
pvcreate /dev/sdb # Initialize the shared physical volume (replace with actual device)
vgcreate --shared --lock-type sanlock sharedvg /dev/sdb
```

On all other hosts, perform the following:
```
lvmdevices --adddev /dev/sdb # adds the disk to /etc/lvm/devices/system.devices
vgchange lockstart sharedvg # Start the VG in shared mode
```


.. note::
   It is reccommended to add CLVM / CLVM_NG storage pools as a Cluster scoped resource, so as to limited number of hosts that can access the pool for optimal performance and reliability.
   `lvm` has no centralized way to query which host has the lock for a given volume, so CloudStack tracks it in the database and verifies it against the sanlock lease of the volume (see *Finding the lock holder*). Only when the lease cannot be read or mapped to a single host does CloudStack query each host of the pool, which is slower with a large number of hosts. This is another reason to add the pool as a cluster scoped resource.
   
   VM snapshots are supported for CLVM_NG volumes, but not for CLVM volumes. Incremental volume snapshots are supported on CLVM_NG only, and need the ``kvm.incremental.snapshot`` and ``snapshot.backup.to.secondary`` global settings set to ``true``.

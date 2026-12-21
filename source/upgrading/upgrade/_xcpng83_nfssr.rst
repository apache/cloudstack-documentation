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

.. sub-section included in the XenServer part of the upgrade instructions.

XCP-ng 8.3 NFS storage driver
"""""""""""""""""""""""""""""

CloudStack 4.20.1 up to 4.22.2 replaced the NFS storage driver
``/opt/xensource/sm/NFSSR.py`` on XCP-ng 8.3 hosts with its own copy. From
4.22.3 onwards CloudStack no longer installs that copy, and XCP-ng 8.3 hosts use
the NFS driver from the XCP-ng ``sm`` package, as XenServer 8.4 hosts already
do. CloudStack creates its NFS storage pools with ``nosubdir=true``, so the
stock driver uses the same mount point and directory layout. Existing storage
pools need no migration.

The upgrade does not remove the CloudStack copy from hosts that have it. A host
keeps using it until the next ``sm`` update, or until you reinstall the package
and restart the toolstack on that host:

.. parsed-literal::

   yum reinstall sm
   xe-toolstack-restart

The stock driver differs from the CloudStack copy in two ways:

- It writes a small ``sm-hardlink.conf`` file at the root of the storage pool.
- It refuses to attach an NFS export that is not writable. Before you upgrade,
  check that every NFS export used as primary storage is writable from the
  XCP-ng hosts.

If you held XCP-ng 8.3 hosts at an older ``sm`` version (for example
3.2.12-17.1) because system VMs or Volume snapshots failed with a newer one,
upgrade the Management Servers first and update ``sm`` on the hosts afterwards.

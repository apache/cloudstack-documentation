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


General Upgrade Notes
=====================

VLAN filtering on KVM guest bridges
-----------------------------------

A KVM host whose guest bridge has ``vlan_filtering=1`` is detected as
VLAN-filtering ready after the upgrade to Apache CloudStack 24.0 or later,
whether or not multi-VLAN trunk NICs are used. Detection alone changes no
network behaviour: ordinary VLAN NICs keep their per-VLAN bridges until the
zone setting ``multi.network.nic.enabled`` is turned on. Before turning it on,
check that ``/sys/class/net/<guest bridge>/bridge/vlan_filtering`` is ``0`` on
every KVM host where you do not want the shared bridge, as a NIC on a bridge
with filtering then uses it. If a host with ``vlan_filtering=1`` is already
running Instances or virtual routers when you turn the setting on, first
reboot those virtual routers, then stop and start those Instances, else they
may lose connectivity with Instances started or migrated afterwards. See
:doc:`/adminguide/networking/multi_vlan_trunk_nics`.

Java version upgraded to Java 17
---------------------------------

As of Apache CloudStack 4.20, support for running with Java 17 has been added.
In later versions, support for Java 11 will be removed.

If you are running CloudStack with Java 17, for CloudStack versions 4.20 and later:
  * Verify /etc/default/cloudstack-management is consistent with https://github.com/apache/cloudstack/blob/main/packaging/systemd/cloudstack-management.default; Specifically, ensure that the following is present in the JAVA_OPTS:

  .. code-block:: bash

   --add-opens=java.base/java.lang=ALL-UNNAMED --add-exports=java.base/sun.security.x509=ALL-UNNAMED

  * Verify /etc/default/cloudstack-usage is also consistent with the same file in the repository.
  * Perform the same check for /etc/default/cloudstack-agent on the hypervisor hosts.

.. include:: _java_version.rst


Java version upgraded to Java 11
---------------------------------

As of Apache CloudStack 4.14, Java version required is 11 for the
management-server, cloudstack-usage, KVM agent and system-VMs.


.. include:: _java_version.rst

UI Deprecation and Removal Notice
---------------------------------

The current jQuery-based CloudStack UI is `deprecated
<http://markmail.org/message/vxnskmwhfaagnm4r/>`_ in this release of CloudStack
and will be removed in the next release of Apache CloudStack.

Migrating to dynamic roles feature
----------------------------------

As of Apache CloudStack 4.9, dynamic roles feature can be enabled after an
upgrade. Dynamic roles feature is enabled by default on new installations.

Please read more about :ref:`using-dynamics-roles`
feature and process of migrating to using this after an upgrade.

Agent and KVM Host Security
---------------------------

Starting 4.11, a new CA framework has been introduced that is used to secure
agent and management server connections. Starting 4.11.1, KVM hosts in UP
state that are not secured (i.e. the KVM host agent and libvirtd don't have
CA framework provisioned X509 certificates) will show up as 'Unsecure'. A new
button in the UI is available as well as an API to secure and onboard such
hosts.

Please read more about :ref:`host-security` and the process of migrating existing KVM hosts and agents to use the new security
feature.

OVS plug-in
-----------

OVS plug-in functionality is disrupted if ovsdaemon crashes

A critical functionality issue came out with `CLOUDSTACK-6779 <https://issues.apache.org/jira/browse/CLOUDSTACK-6779>`_. On XenServer it
is observed that on VIF unplug Ovs-Vswitchd is crashing resulting in loosing all
the openflow rules added to the bridge. Ovs daemon gets started and creates a
bridge but configure openflow rules are lost resulting in the disruption of
connectivity for the Instances on the host.


Active-Directory Authentication (LDAP)
--------------------------------------

If using Active-Directory (LDAP/LDAPs) as User authentication; Upgrading to
4.3 and later require changes in Global Settings. After upgrading CloudStack
to 4.3 or latest, following Global Settings must be change:

.. cssclass:: table-striped table-bordered table-hover

======================= ============== ==============
Global Settings         Default        New
======================= ============== ==============
ldap.user.object        inetOrgPerson  user
ldap.username.attribute uid            sAMAccountName
======================= ============== ==============


SystemVM 32bit deprecated
-------------------------

32bit versions of System VM Templates are in the process of being deprecated. Upgrade instructions from this Release Notes use 64bit Templates.

.. include:: mysql.rst

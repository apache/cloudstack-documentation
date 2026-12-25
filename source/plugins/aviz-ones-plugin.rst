.. Licensed to the Apache Software Foundation (ASF) under one
   or more contributor license agreements.  See the NOTICE file
   distributed with this work for additional information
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

The Aviz ONES Plugin
====================

Introduction
------------

The Aviz ONES plugin introduces Aviz ONES as a network service provider in
CloudStack. Aviz ONES is the fabric manager of leaf-spine fabrics for GPU
clusters built on the NVIDIA Spectrum-X reference architecture. With the
plugin, an isolated guest network in CloudStack is one ONES **tenant**: ONES
isolates the tenant on the fabric with its own VRF, VXLAN VNIs and north-south
VLAN, and chooses its subnet; CloudStack runs the instances and the virtual
router on it.

The plugin orchestrates:

- Tenant isolation on the fabric for each isolated guest network
- The membership of hypervisor hosts in a tenant, as instances are placed on
  them, including the tenant's VF on a host's DPU where the hosts sit behind
  DPUs
- The network's subnet and gateway, as ONES assigns them
- Optionally, the network's edge on the Aviz Gateway the tenant leaves the
  fabric through: source NAT, port forwarding, load balancing and ingress
  firewall rules
- CloudStack Virtual Router services (DHCP, DNS, UserData)


Supported Versions
------------------

+--------------+----------------------+---------------+-------------------+
| Hypervisor   | CloudStack Version   | ONES Version  | Aviz Gateway      |
+==============+======================+===============+===================+
| KVM          | >= 24.0              | 4.4.0         | 0.1.0 (optional)  |
+--------------+----------------------+---------------+-------------------+

Table: Supported Versions


How a network maps onto a tenant
--------------------------------

ONES, not CloudStack, chooses everything about a tenant: its VLAN, VNIs,
subnet, compute IP pool and gateway. The plugin creates the tenant when the
network is created, and the network takes its addressing from ONES:

+-------------------------+-------------------------------------------------------+
| Network                 | From ONES                                             |
+=========================+=======================================================+
| Broadcast URI           | ``vlan://<tenant VLAN>``: the VLAN ONES trunks to the |
|                         | hypervisors' leaf ports and maps into the tenant VRF  |
+-------------------------+-------------------------------------------------------+
| Network CIDR            | The tenant subnet; instance netmasks come from it     |
+-------------------------+-------------------------------------------------------+
| CIDR                    | The tenant's compute IP pool, a part of the subnet.   |
|                         | Every address CloudStack gives out comes from it; the |
|                         | rest of the subnet belongs to the fabric              |
+-------------------------+-------------------------------------------------------+
| Gateway                 | The gateway ONES reports for the tenant               |
+-------------------------+-------------------------------------------------------+

Throughout the network's life:

- **Create**: the tenant is created in ONES. If anything fails afterwards, the
  tenant is deleted again.
- **Instance placed on a host**: the host is added to the tenant (once per
  host) as a shared server, since one hypervisor carries many tenants. On a
  host behind a DPU, the tenant also gets one free VF of that DPU.
- **Shutdown**: the network's hosts are taken out of the tenant, releasing
  their VFs.
- **Delete**: the tenant is deleted.

Every address of the compute pool is CloudStack's, from the first one. An
instance can ask for a specific address in the pool, but not for one outside
it; the same holds for secondary addresses.


Configuration
-------------

Prerequisites
~~~~~~~~~~~~~

- A fabric managed by Aviz ONES, with **tenant IPAM off**: CloudStack, not
  ONES, configures the hypervisors.
- The ONES tenant gateway reported by ONES is the address the fabric routes
  the tenant on.
- KVM hosts cabled to the fabric's leaves, with the guest traffic label of the
  physical network on the interfaces ONES trunks the tenant VLANs to.
- **Each KVM host is named in CloudStack as its server is named in ONES**: the
  plugin adds hosts to tenants by name.
- **Hosts behind a DPU** need the tenant's VLAN wired to the tenant's VF on
  the hypervisor. The plugin gives each tenant its own VF on the host's DPU,
  but the KVM agent still puts an instance's NIC on the bridge of the tenant
  VLAN; connecting that bridge to the VF is up to the host (for example a host
  service that reads the VF assignments from the DPU, or SR-IOV). Without it,
  instances on those hosts have no connectivity. On a fabric ONES controls
  with DPUs, ONES assigns and releases the VFs itself and the plugin leaves
  them to it.
- The management server reaches the ONES Fabric Manager API over HTTPS (the
  provider refuses ``http://`` URLs for ONES, its login and the gateway), and
  trusts its certificate (or is given a CA bundle for it). The host name in
  the URL must match the certificate; the default ONES certificate is issued
  for ``ones-fm``.


Physical network
~~~~~~~~~~~~~~~~

Use the isolation method ``ONES`` for the physical network that carries the
guest traffic, then add and enable the ``AvizOnes`` network service provider
on it:

.. parsed-literal::

   cmk create physicalnetwork zoneid=<zone id> name=pnet-ones isolationmethods=ONES
   cmk add networkserviceprovider name=AvizOnes physicalnetworkid=<physical network id>
   cmk update networkserviceprovider id=<provider id> state=Enabled


Registering the ONES controller
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Register the ONES Fabric Manager of the fabric with the physical network:

.. parsed-literal::

   cmk add onesprovider physicalnetworkid=<physical network id> name=ones1 \\
       url=https://ones.example.com:8443 fabricname=<ONES fabric> \\
       username=<ONES user> password=<password> \\
       cacertpath=/etc/cloudstack/management/ones-ca.pem

+------------------------+-----------+----------------------------------------------------------+
| Parameter              | Required  | Description                                              |
+========================+===========+==========================================================+
| ``physicalnetworkid``  | yes       | The physical network                                     |
+------------------------+-----------+----------------------------------------------------------+
| ``name``               | yes       | Name of this provider                                    |
+------------------------+-----------+----------------------------------------------------------+
| ``url``                | yes       | Base URL of the ONES Fabric Manager API; the host name   |
|                        |           | must match the ONES server certificate                   |
+------------------------+-----------+----------------------------------------------------------+
| ``fabricname``         | yes       | The ONES fabric the provider manages tenants on          |
+------------------------+-----------+----------------------------------------------------------+
| ``username``,          | yes       | The ONES user the plugin logs in as. The password is     |
| ``password``           |           | stored encrypted                                         |
+------------------------+-----------+----------------------------------------------------------+
| ``loginurl``           | no        | The ONES login endpoint; by default                      |
|                        |           | ``https://<host of url>/api/user/login``, i.e. the       |
|                        |           | ONES UI on the default HTTPS port, not the Fabric        |
|                        |           | Manager port of ``url``                                  |
+------------------------+-----------+----------------------------------------------------------+
| ``cacertpath``         | no        | CA bundle on the management server that verifies ONES;   |
|                        |           | by default the JVM trust store                           |
+------------------------+-----------+----------------------------------------------------------+
| ``clientcertpath``,    | no        | A TLS client certificate and key on the management       |
| ``clientkeypath``      |           | server, for a ONES controller that requires one          |
+------------------------+-----------+----------------------------------------------------------+

The controller appears as a host of type ``L2Networking``. One ONES provider
can be registered per physical network.


Network offering
~~~~~~~~~~~~~~~~

An isolated network offering with ``Connectivity`` provided by ``AvizOnes``,
and ``Dhcp``, ``Dns`` and ``UserData`` by the virtual router. Do not set
``specifyvlan`` or ``specifyipranges``: ONES chooses the tenant VLAN and its
addresses, so such offerings are refused.
Every other service of the offering must be provided by ``AvizOnes``: a
virtual router's source NAT would take the fabric's gateway address, and its
firewall never sees the gateway's traffic, so such offerings are refused.

.. parsed-literal::

   cmk create networkoffering name="ONES Isolated" displaytext="One ONES tenant per network" \\
       guestiptype=Isolated traffictype=GUEST supportedservices=Connectivity,Dhcp,Dns,UserData \\
       serviceproviderlist[0].service=Connectivity serviceproviderlist[0].provider=AvizOnes \\
       serviceproviderlist[1].service=Dhcp serviceproviderlist[1].provider=VirtualRouter \\
       serviceproviderlist[2].service=Dns serviceproviderlist[2].provider=VirtualRouter \\
       serviceproviderlist[3].service=UserData serviceproviderlist[3].provider=VirtualRouter
   cmk update networkoffering id=<offering id> state=Enabled

For the edge services on the Aviz Gateway, also add ``SourceNat``,
``PortForwarding``, ``Lb`` and ``Firewall``, each provided by ``AvizOnes``
(see :ref:`aviz-ones-edge`).


Creating networks
~~~~~~~~~~~~~~~~~

ONES chooses the subnet of every network and the network takes it, with the
gateway ONES reports.

CloudStack asks for ``gateway`` and ``netmask`` when an isolated network is
created from an offering without SourceNat, before ONES has chosen anything.
For such an offering pass a placeholder: a gateway outside the subnet ONES
assigns (any RFC 1918 address, for example ``10.255.255.1`` with ``netmask``
``255.255.255.0``) is ignored, and the network takes ONES's subnet and gateway.
A gateway inside that subnet is used as given.

.. parsed-literal::

   cmk create network zoneid=<zone id> networkofferingid=<offering id> name=tenant-a displaytext=tenant-a \\
       gateway=10.255.255.1 netmask=255.255.255.0

With SourceNat in the offering (see :ref:`aviz-ones-edge`) leave ``gateway``
and ``netmask`` out.


.. _aviz-ones-edge:

Edge services on the Aviz Gateway
---------------------------------

.. note::
   The edge services are experimental in this version.

A ONES tenant reaches the outside through an Aviz Gateway: ONES puts each
tenant on the gateway once a server has joined the tenant. On top of that the
plugin provides, by the ``AvizOnes`` provider:

+-----------------+----------------------------------------------------------------------+
| Service         | On the Aviz Gateway                                                  |
+=================+======================================================================+
| SourceNat       | The tenant's internet access: outbound traffic is translated onto    |
|                 | the network's source NAT address                                     |
+-----------------+----------------------------------------------------------------------+
| PortForwarding  | One inbound mapping per port of each rule                            |
+-----------------+----------------------------------------------------------------------+
| Lb              | One VIP per load-balancer rule, with every member as a backend:      |
|                 | round robin, TCP or UDP, ``SourceBased`` stickiness                  |
+-----------------+----------------------------------------------------------------------+
| Firewall        | Ingress rules on the public addresses of port forwards and load      |
|                 | balancers                                                            |
+-----------------+----------------------------------------------------------------------+

Only ``Connectivity`` is required in a ONES network offering; each edge service
is optional:

+-----------------+----------------------------------------------------------------------+
| Service         | Needs                                                                |
+=================+======================================================================+
| SourceNat       | the Aviz Gateway configured on the provider                          |
+-----------------+----------------------------------------------------------------------+
| PortForwarding  | SourceNat (the gateway keeps port forwards in the tenant's internet  |
|                 | access)                                                              |
+-----------------+----------------------------------------------------------------------+
| Lb              | SourceNat (CloudStack gives an isolated network public addresses     |
|                 | only with SourceNat)                                                 |
+-----------------+----------------------------------------------------------------------+
| Firewall        | PortForwarding or Lb, to guard their ports. Without Firewall,        |
|                 | forwarded ports and load balancers are open to every source          |
+-----------------+----------------------------------------------------------------------+

All public addresses are CloudStack's own. Give the zone a public IP range
that the gateway's uplink announces.

The plugin works out the tenant's whole edge from CloudStack whenever a public
address, port forwarding, load-balancer or firewall rule changes, when the
network's first host joins the tenant, and when the network restarts
(``restartNetwork``, or an ``updateNetwork`` that restarts it, such as a new
``sourcenatip``), and puts it on the gateway in one step. A restart fails if
the edge cannot be put back.
Whatever the plugin made on the gateway and is no longer wanted is removed;
VIPs and firewall rules created on the gateway by an operator are left alone.
A change does not open more than it means to: permits that are no
longer wanted go before any new port forwarding or VIP is put in place, and
old denies go last. Shutting the network down takes its edge off the gateway;
a rule change made meanwhile is kept and sent when the network next starts.
While the gateway cannot be reached, shutting down or deleting the network
fails and can be retried. A gateway reply that is not what its API returns (an
error page instead of an apply report, for example) counts as a failure, not
as done. To give up on a gateway that is gone for good, clear
the provider's ``gatewayurl``; only that skips the cleanup (a ``gatewayurl``
without a ``gatewaytoken`` makes it fail). Changing ``gatewayurl`` to another gateway is
refused while a network has its edge on the current one, as the old gateway
would keep it. The change is checked and stored under a lock that every edge
update passes once its network is in use, so a network starting at the same
time does not put its edge on the old gateway unnoticed. Clearing
``gatewayurl`` and then setting a new one is allowed (that is how a lost
gateway is replaced); running networks get their edge on the new gateway with
their next rule change or a ``restartNetwork``.

A rule the gateway could not take is refused when it is created, even before
the network's first instance runs. The API reports a generic error; the
reason is in the management server log.


Configuring the gateway
~~~~~~~~~~~~~~~~~~~~~~~

Create an API token of role ``operator`` for CloudStack on the gateway
(``POST /api/v1/tokens``), and give it to the ONES provider:

.. parsed-literal::

   cmk update onesprovider id=<provider id> gatewayurl=https://gateway.example.com:8090 \\
       gatewaytoken=<token> gatewaycacertpath=/etc/cloudstack/management/gateway-ca.pem

+------------------------+----------------------------------------------------------+
| Parameter              | Description                                              |
+========================+==========================================================+
| ``gatewayurl``         | The Aviz Gateway REST API; the host name must match the  |
|                        | gateway certificate                                      |
+------------------------+----------------------------------------------------------+
| ``gatewaytoken``       | A gateway API token of role ``operator``; stored         |
|                        | encrypted                                                |
+------------------------+----------------------------------------------------------+
| ``gatewaycacertpath``  | The certificate on the management server that verifies   |
|                        | the gateway                                              |
+------------------------+----------------------------------------------------------+

An empty value clears a setting.


Firewall rules
~~~~~~~~~~~~~~

The gateway filters inbound traffic after address translation. For each
instance address and port reached through a port forward or a load balancer,
the plugin puts on the gateway a rule that denies every source, and a rule
that permits each source CIDR an ingress firewall rule allows on the public
address and port leading there. A port open to any source gets just the
permit. A port forward or load balancer that no ingress rule covers stays
closed, as on any CloudStack network.

Gateway rules are named after what they do. A change adds new rules first
(denies before permits) and removes rules no longer needed last, so the
instance's ports are never more open than before or after the change.

Egress firewall rules are not supported.


Edge limitations
~~~~~~~~~~~~~~~~

- Two port forwards to the same instance port must allow the same source
  CIDRs: after address translation the gateway cannot tell them apart.
- A load balancer cannot use the network's source NAT address: acquire another
  public IP for it. For the same reason the source NAT address cannot be moved
  (``sourcenatip``) onto an address that has a load balancer.
- An instance's private port can serve one load balancer only. It cannot also
  be the target of a port forward, or a member port of a second load balancer
  of the same protocol: give the second one its own private port. The gateway
  maps replies back by the member's address and port.
- At most 256 ports in one port forwarding rule.
- Load balancing is round robin only, over TCP or UDP (a rule created without
  a ``protocol``, or with an empty one, is TCP). ``SourceBased`` is the
  only stickiness method. Health check policies are not offered: the gateway
  checks members itself when ONES has given the tenant a loopback address on
  the gateway; otherwise members are not health-checked. Its check is TCP, so
  members of a UDP load balancer are never health-checked.
- A load balancer admits every source: a rule's ``cidrlist`` is refused. Limit
  sources with ingress firewall rules on its public address instead.


Failure model
-------------

ONES and the Aviz Gateway are separate systems, and no call to them is part
of CloudStack's database transaction, so a failure can leave the two sides
apart. The plugin handles that as follows:

- A change counts as done only when ONES or the gateway says so in its own
  reply format (for ONES, a reply that says it succeeded). Anything else (an
  error, an unexpected or empty reply, a timeout) is a failure, and the
  CloudStack operation fails so that it can be retried. Only a "not found"
  reply says a tenant does not exist: an unreadable reply never leads to
  creating or deleting one.
- A step that fails partway undoes what it did where it can. A host that
  cannot leave its tenant gets back the same DPU VFs it had, since its
  hypervisor is wired to them. When ONES's answer is lost, the change is
  treated as possibly made. An add or removal
  ONES finds already done counts as done, and so does removing a server or
  tenant ONES no longer has, so these steps can be repeated.
- A network keeps its tenant and host records until ONES confirms they are
  gone; CloudStack retries the cleanup.
- Not covered: an undo that fails too, or a command whose answer CloudStack
  never got (the command timed out, or the management server stopped while
  ONES was working), can leave a tenant, a host in a tenant, or gateway
  objects that CloudStack does not record. The error or the management server
  log names them; remove them in ONES or on the gateway.
- Commands to one ONES provider run one at a time, in order. A long ONES
  operation delays other networks' changes, and a command that waits past its
  timeout fails and can be retried.

Limitations
-----------

This first version of the plugin has the following limitations:

- The provider APIs are for root administrators only.
- **Live migration is not supported yet.** The destination host is not added to
  the tenant, so an instance migrated to a host with no other instance of its
  network loses connectivity. Host maintenance migrates instances too.
- **Deploy the instances of one network one at a time.** Instances deployed in
  parallel can be given the same address, and all but one deployment fail.
- The ONES login and controller settings cannot be changed after the provider
  is added; the provider has to be deleted and added again, which is refused
  while networks use it.
- Hosts leave a tenant only when the network shuts down, not when their last
  instance of the network goes. If ONES's answer to adding or removing a host
  is lost, the plugin treats the change as possibly made: a host being added
  is taken out again, a host being removed is put back, and the step fails so
  it can be retried.
- A network created while its ONES provider is being deleted fails. Its ONES
  tenant may then be left in ONES; the error names it. One short window stays
  open: CloudStack stores a new network in a transaction that ends after the
  plugin's part, so a deletion landing in between goes through and the network
  is stored without its provider. Add the provider again to use or delete that
  network.
- An egress default policy of "deny" is not offered: the gateway filters
  ingress only, so such offerings are refused.
- Updating a network cannot set an IP reservation (``guestvmcidr``) or change
  its CIDR (``changecidr``): its CIDR is already the ONES compute pool. Nor can
  it move the network to an offering that ONES cannot run: one without
  ``Connectivity`` by ``AvizOnes``, with ``specifyvlan`` or
  ``specifyipranges``, or with services from other providers beyond ``Dhcp``,
  ``Dns`` and ``UserData``.
- A network spans at most about 40 hosts.
- The ONES tenant is created before CloudStack stores the network. If storing
  it fails, the tenant stays in ONES and has to be deleted there; its name is
  in the management server log, and its description names the network.


API reference
-------------

+--------------------------+----------------------------------------------------------+
| API                      | Description                                              |
+==========================+==========================================================+
| ``addOnesProvider``      | Registers the ONES Fabric Manager of a physical network  |
+--------------------------+----------------------------------------------------------+
| ``updateOnesProvider``   | Sets or clears the provider's Aviz Gateway settings      |
+--------------------------+----------------------------------------------------------+
| ``listOnesProviders``    | Lists ONES providers, by physical network or ID          |
+--------------------------+----------------------------------------------------------+
| ``deleteOnesProvider``   | Removes a ONES provider and its controller host; refused |
|                          | while guest networks still use it, and the provider is   |
|                          | kept if its controller host cannot be deleted            |
+--------------------------+----------------------------------------------------------+

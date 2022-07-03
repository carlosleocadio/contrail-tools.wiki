### Introduction

`bum-tree-checker.py` checks Broadcast, Unknown-unicast and Multicast (BUM) tree graph connectivity by comparing the data structure formed/present on Contrail Controllers (3 instances) with the L2 forwarding tables programmed on all vRouters participating on a given VRF (Virtual Network).

In Contrail environments, BUM traffic is forwarded according to a tree data structure calculated and propagated by Controller nodes. 

In some corner cases, such data structure is propagated but bridge tables on vRouters are not updated accordingly, leading to isolation of some VRF participants and consequently inability to forward BUM traffic accross the Virtual Network. One symptom of such problematic scenario is the inability of one or more Virtual Machines (VMs) attached to a given Virtual Network (VN) to perform ARP resolution.

Network and Port objects information is retrieved from Openstack. Prior to execution, user must ensure Openstack API is reachable by setting environment variables needed for authorization. On TripleO environments that is accoplished by running `$ source overcloudrc`.


For a given Network ID [`-n/--netid` argument] script's execution goes according to the following logic:
1. BUM tree structure from Controllers introspect is retrieved. That information will be used to populate Graph C (NetworkX DiGraph object).
2. Port objects belonging to the Network are extracted from Openstack API
3. For each Port object, `binding_host` attribute is collected. The `binding_host` is the Compute node (vRouter) where the Port object (Virtual Machine Interface - VMI) is present.
4. An SSH session is established with each `binding_host` and bridge table information for the relevant VRF extracted using vRouter CLI utilities (rt/nh). This information is used to create Graph V.
5. Graph C and V isomorphism is verified and any differences (missing edges) reported.


### Usage instructions

```
(overcloud) [lab stack@undercloud:~]$ python bum-tree-checker.py -h
usage: bum-tree-checker.py [-h] (-n NETID | -a) -c CONTROLLERS [CONTROLLERS ...] [-d]

bum-tree-checker.py: script to check BUM tree graph connectivity

optional arguments:
  -h, --help            show this help message and exit
  -n NETID, --netid NETID
                        Virtual Network Object UUID
  -a, --all             Check all VN objects
  -c CONTROLLERS [CONTROLLERS ...], --controllers CONTROLLERS [CONTROLLERS ...]
                        List of Contrail Controller addresses
  -d, --debug           Enable debug logging
```

### Invocation example

```bash
$ python bum-tree-checker.py -c contrail-controller-0.ctlplane contrail-controller-1.ctlplane contrail-controller-2.ctlplane -n c08ce540-b58f-454e-9699-fe53844b1d0d
```

### Output example

```
(...)
INFO Are C (Controllers) and V (vRouter) graphs isomorphic (?) -> True
INFO Graph C is strongly connected
INFO Graph V is strongly connected
INFO OK BUM tree for Network: c08ce540-b58f-454e-9699-fe53844b1d0d
INFO ### END ###
INFO Total Networks detected 1
Total Networks verified 1
Total broken BUM trees detected 0
Networks with broken BUM tree []
```

| Log Message | Explanation |
|-------------|-------------|
|INFO OK BUM tree for Network | BUM tree on vRouters is matching BUM tree on Controllers - no issue detected|
|INFO NOK BUM tree for Network | BUM tree on vRouters participating on the VRF is NOT matching BUM tree on Controllers - issue detected |
|ERROR Unable to construct VRF name - Skipping | To query Controllers, we need to create the vrf_name string. That is being done by fetching network and project name for a given Network ID. Some networks won't have a project name specified, or network name, which will render us unable to build the vrd_name string.|
|ERROR Unable to create connections matrix from Controllers - Skipping | For a given network present on Openstack, if no ports are attached to it, there won't be any BUM tree constructed on Contrail Controllers - we will still query the controllers to confirm that is the case. This error will also be raised in case something goes wrong while parsing the ERMVPN.0 output from controllers.|
|ERROR There are no ports on Network - Skipping | For a given Network IU, code fetches all ACTIVE ports available on openstack. If there are no ports, then it is irrelevant to check BUM tree consistency.|
|ERROR Mismatch between number of VIFs found and Total of Port Objects - Skipping |	After fetching all ACTIVE ports for a given network ID, code queries binding_host (vrouter agent) introspect ItfReq entpoint. This is used to get Vif number for a given Port UUID, which is needed to query routing table. The total number of ports detected on Openstack need to match the Vifs detected from agent introspects - if not, this error is raised|


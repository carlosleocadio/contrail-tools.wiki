# bum-tree-checker.py - Usage Information


### Usage instructions

```bash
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
python bum-tree-checker.py -c contrail-controller-0.ctlplane contrail-controller-1.ctlplane contrail-controller-2.ctlplane -n c08ce540-b58f-454e-9699-fe53844b1d0d
```

### Output example

```bash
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


1. Execute `vif-report.py` on the Compute node with L2 reachability issues.

The output will show multiple tables. 

The first table shows all VRF IDs and the correspondent description. The description field is needed as an argument for bum-tree-checker.py.

The second table shows all Virtual Machines hosted on the Compute node and their details.

Then, for each Qemu Domain (VM), a separate table is present, showing the VIF and VRF IDs for all interfaces attached to the domain. The VIF and VRF numbers details are being retrieved from vRouter Agent.

Identify the relevant VM and the interface with L2 BUM traffic connectivity issues, and get the VRF Name in the format `<domain_name>:<project_name>:<network_name>:<subnet_name>` from the first table shown.


2. On the Undercloud VM, and after setting the environment variables to enable Openstack API access `source overcloudrc`, execute `bum-tree-checker.py` providing the arguments 


`python bum-tree-checker.py -n <domain_name>:<project_name>:<network_name>:<subnet_name> -c cc-0.ctlplane cc-1.ctlplane cc-2.ctlplane`

and usually `<network_name>` = `<subnet_name>`


P.S.: the code is being kept under bum-tree branch
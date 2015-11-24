Welcome to the salt-formula-neutron wiki!

This version adds support for Neutron DVR while keeping all Contrail states from TCPCloud. They are not tested, though.

Things done by hand:

1. Add br-ex to all network and compute nodes
https://ask.openstack.org/en/question/24853/ovs-br-ex-confusion-and-neutron-network/

2. Connect it to the external network

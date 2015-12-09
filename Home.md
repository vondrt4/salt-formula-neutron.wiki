Welcome to the salt-formula-neutron wiki!

This version adds support for Neutron DVR while keeping all Contrail states from TCPCloud. Contrail is not tested, though.

Things done by hand:

1. Add br-ex to all network and compute nodes
ovs-vsctl add-br br-ex

2. Connect it to the external network
ovs-vsctl add-port br-ex INTERFACE_NAME

3. Increase MTU on all physical nodes.
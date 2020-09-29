 **"what happens when an instance stops running?"**
 * status changes to stopping and then stopped.
 * status changes to stopping and then stopped.
 * The instance retains its private IPv4 addresses and any IPv6 addresses when stopped and started. We release the public IPv4 address and assign a new 
   one when you start it.
 * When you stop a ClassicLink instance, it's unlinked from the VPC to which it was linked. You must link the instance to the VPC again after starting 
   it.
 * Various system services will be stopped as a result of the button press event. systemd handles a graceful shutdown of the system. Graceful shutdown is 
   triggered by the ACPI shutdown button press event from the hypervisor.
~
~
~
~
~
~
~
-- INSERT --
1. * Fork (https://github.com/IBM/cloudland/fork)
1. * Install Cloudland, refer to [Build](build) and [Installation](installation)
1. * Create a feature branch
1. * Commit your changes
1. * Rebase your local changes against the master branch
1. * Create new Pull Request

Legal

We simply ask that when submitting a patch for review, the developer must include a sign-off statement in the commit message.

Here is an example Signed-off-by line, which indicates that the submitter accepts the DCO:

Signed-off-by: John Doe <john.doe@example.com>

You can include this automatically when you commit a change to your local git repository using the following command:

git commit -s

~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
~
-- INSERT --
1. * Fork (https://github.com/IBM/cloudland/fork)
1. * Fork (https://github.com/IBM/cloudland/fork)
1. * Fork (https://github.com/IBM/cloudland/fork)
3. The **cland.key.pub** from controller are added to the **/home/cland/.ssh/authorized_keys** on each compute node
    - use ssh-copy-id from controller
    - or, copy cland.key.pub from controller and paste the content to the /home/cland/.ssh/authorized_keys on each compute node directly
    - verify if ```ssh -i ~/.ssh/cland.key cland@compute-node-X``` from cland@control-node can work without password prompt
4. (Current release) Network requirement for KVM and KVM on Z:
   1. Refer to [Operation](Operation.md) to configure the network manually.
   2. When configure the [conf.json](#confjson), set the "network_external_vlan" and "network_internal_vlan" according to the network configuration, like bridge 5000 and 5010.

# [conf.json](#confjson)
- conf.json is the configuration file which describes the controller and compute nodes. There's an example: /opt/cloudland/deploy/conf.json.example . Copy the json part to conf.json and update it according to the real configuratons of the controller and each compute nodes.
- The conf.json is used to generate the cloudrc.local file which will be used by the compute node when doing the real jobs. After deployment, check /opt/cloudland/scripts/cloudrc.local for more information

## Important:
1. The controller IP is the entry point to access CloudLand after installation.
2. The sequence of the compute node id is mandatory: it start from 0, increases by 1.
3. There are three virt_types: **zvm, kvm-s390x and kvm-x86_64**:
   1. **zvm** is for z/VM hypervisor. In current release, this kind of hypervisor relies on [felong](https://github.com/openmainframeproject/feilong). It should be installed and be providing service from http://127.0.0.1:8080 (the default service point) on the compute node. The default guest name is ZCCXXXXX, you can find them from the cloudrc.local, which are not included in conf.json
   2. **kvm-s390x**, the KVM on Z, it's the KVM hypervisor running on Z. The settings are the same as the KVM, but it has one more entry called 'zlayer2_iface' which is used to configure the fdb entries.
   3. **kvm-x86_64**, the KVM on x86_64.
   4. **Note**: In current release, we only support the same architecture node, which means CloudLand can support zvm and kvm-s390x at the same time(s390x for all build server, controller and compute nodes), or kvm-x86_64 (x86_64 build server controller and compute nodes) only.
4. The zone_name should be pre-set according to the whole topology.

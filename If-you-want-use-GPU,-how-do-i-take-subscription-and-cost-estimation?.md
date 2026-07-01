If you want use GPU, how do i take subscription and cost estimation?

If you are planning to use GPUs—particularly for AI workloads, inference, or hardware acceleration in OpenShift or cloud environments—your approach to subscriptions, quotas, and cost estimation will depend on whether you are deploying in a public cloud or on bare-metal infrastructure.
Here is how you handle subscriptions and cost estimation for GPU usage based on the provided sources:
1. Managing Subscriptions and Quotas
Public Cloud (e.g., Microsoft Azure): By default, cloud subscriptions typically do not have an active quota for GPU-enabled instance types. You must explicitly submit a request to increase your quota for specific GPU instance families (such as the Standard_NC24s_v3 or ND A100 v4 which use NVIDIA A100 or T4 accelerators) before you can deploy them
.
OpenShift / Bare-Metal Subscriptions: If you are running OpenShift on your own physical hardware, the subscription model is based on physical sockets and cores, not the GPUs themselves. A standard bare-metal OpenShift subscription covers 1 to 2 sockets with up to 64 physical cores total
. If your high-performance GPU nodes feature CPUs that exceed 64 physical cores, you will be required to purchase additional subscriptions for that node
.
2. Calculating Infrastructure and Overhead Costs When estimating the cost of running GPU-enabled Virtual Machines (VMs) in OpenShift, you must factor in the strict resource overhead that GPUs introduce to your cluster:
GPU Memory Tax: For every GPU (or SR-IOV network device) passed through to a VM, you must allocate an additional 1 GiB of memory overhead to that VM's capacity plan
.
Total VM Memory Overhead Formula: You must estimate the total memory cost per VM using the following calculation: (0.002 × requested memory) + 218 MiB + 8 MiB × (number of vCPUs) + 16 MiB × (number of graphics devices) + 1 GiB (for the GPU)
. Failing to account for these overheads can lead to node oversubscription, performance degradation, and hidden infrastructure scaling costs
.
3. Cost Optimization Strategies for GPUs Because GPUs are expensive resources, you should apply Financial Operations (FinOps) and architectural strategies to keep costs under control:
Spot Instances for Batch Workloads: If your AI/GPU workloads are stateless or batch-oriented and can tolerate interruptions, you can use Spot Instances (or Spot VMs on Azure/GCP)
. These utilize spare cloud capacity at a fraction of the cost. Best practice: When configuring Spot VMs in your MachineSet, it is strongly recommended not to set a custom maximum price; leave it at the default On-Demand price so your GPU nodes are only evicted due to capacity restrictions, not minor price fluctuations
.
Reserved Capacity: For predictable, production-level GPU inference, leverage cloud Savings Plans or On-Demand Capacity Reservations (available in AWS and Azure). This allows you to reserve specific GPU instance types in a specific region, guaranteeing availability and reducing the hourly rate compared to standard on-demand pricing
.
TCO and Discovery Tools: Before migrating or scaling, use tools like the Google Cloud Migration Center or AWS Cloud Migration Factory to perform a Total Cost of Ownership (TCO) calculation. These tools help estimate the exact cost of migrating your workloads by modeling data gravity, necessary instance sizes, and cloud egress fees
.
4. Architectural Efficiency Finally, ensure your architecture isn't wasting GPU resources. Using tools like the Red Hat build of Kueue provides structured gang scheduling, which prevents AI jobs from claiming GPUs and idling them while waiting for other resources to become available, ultimately reducing running costs
. Furthermore, scaling your CPU appropriately to match your GPU ensures that your costly accelerators are not bottlenecked by a lack of host processing power
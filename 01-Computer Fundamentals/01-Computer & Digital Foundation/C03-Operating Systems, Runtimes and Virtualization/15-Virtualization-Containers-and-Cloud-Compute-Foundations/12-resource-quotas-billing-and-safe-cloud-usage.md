# Lesson 12 — Resource quotas, billing and safe cloud usage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `12-resource-quotas-billing-and-safe-cloud-usage.md`

## 1. Introduction

In Lesson 09, you learned that a cloud compute instance is a provisioned execution environment with processors, memory, storage and networking. Lesson 10 separated physical tenancy from virtualization. Lesson 11 explained how a learner can access an authorized remote machine securely. None of those capabilities automatically gives the learner permission to incur costs.

Imagine that an engineer rents a GPU instance to perform a two-hour experiment. The experiment completes, and the engineer closes the SSH terminal. The instance continues running, its disk remains allocated and an address remains reserved. The next morning, the engineer sees additional expenses. The application completed successfully, but the infrastructure lifecycle was not completed correctly.

This lesson teaches you how to avoid that class of mistake. Cloud usage is a technical, financial and operational responsibility. You must know which resources are allowed, which are actually available, how they are metered, what costs remain when computation stops, and how to verify the final state of each resource.

**Scope:** foundational quota and capacity reasoning, metered billing, cost estimation, alerts and enforcement, resource ownership, safe lifecycle planning and reconciliation. This lesson does not teach live cloud provisioning, billing-account administration, automated shutdown policies, production FinOps systems or advanced cloud governance. All practical work can be completed on paper. No account, payment method, GPU rental, software installation or configuration change is required.

## 2. Prerequisites and learning objectives

### 2.1 Recall before studying

| Prior knowledge | Readiness check |
|---|---|
| Lesson 03: virtual resources and capacity planning | Explain why 4 vCPUs do not necessarily mean four exclusive physical cores. |
| Lesson 09: cloud instances and lifecycle | Identify a compute instance, its disk, its network interface and its placement. |
| Lesson 10: bare metal and virtualized compute | Explain why a dedicated host may have its own billing model. |
| Lesson 11: remote access | Explain why closing SSH does not necessarily stop a remote program or VM. |
| Module 14: security, privacy and reliability | Explain ownership, authorization, least privilege and protection against accidental data loss. |
| Basic arithmetic and units | Calculate 5 × 2, 25% of 17, and 90 minutes in hours. |

Write two sentences in `learning-notes.md`: What determines whether a cloud resource may be created? What determines whether it costs money? Keep your initial answer so that you can correct it later. If you cannot explain a prerequisite, revisit the relevant lesson rather than trying to learn by launching a resource.

### 2.2 Learning objectives

By the end of this lesson, you should be able to:

- Distinguish service quotas, resource limits, configured capacity, consumption and available provider capacity.
- Identify independent cost meters for compute, GPU, storage, snapshots, networking, licenses, support and other services.
- Calculate itemized estimates using compatible measurement units and bounded durations, including setup and cleanup.
- Distinguish a financial authorization ceiling, a budget, an alert, a service-scoped spending control and an actual billed amount.
- Explain the difference between stopping, deallocating, suspending and deleting compute, without assuming uniform provider semantics.
- Inventory residual resources, rehearse a safe teardown and reconcile delayed billing records.
- Make an evidence-based admission decision, including refusing a plan with unknown liability or missing approval.

### 2.3 Evidence and safety contract

Use a private notebook or existing approved text editor and a calculator or paper. The actual spending authorization for this lesson is **zero new cloud expenditure**. All example rates use fictional currency units (CU), not INR, USD or prices quoted by a cloud provider. A hypothetical approved ceiling is a calculation input, not actual permission to spend.

Do not sign up for a cloud account, activate billing, enter payment details, launch or stop a live VM, change quotas, create budgets, modify permissions, access private billing records, generate access keys or delete any actual resource. Do not use an employer account or a free trial merely because a service appears inexpensive. Public documentation may be read without authentication where ordinary access is authorized; offline fixtures are sufficient for this lesson.

Use the evidence classes established in this module:

| Evidence class | Meaning in this lesson |
|---|---|
| Observed | Direct authorized observation; not supplied by the fictional scenarios. |
| Calculated | Arithmetic derived from stated inputs, retaining their units and assumptions. |
| Simulated | Invented rate, resource inventory, state transition, billing record or decision scenario. |
| Documented | Technical behavior or specification described by a provider, with context and date recorded in private notes. |
| Unknown/blocked | Information not verified, unavailable or outside authorization. |

A calculated estimate based on simulated inputs remains a hypothetical estimate. Do not label it actual spending. Do not retain real account IDs, billing statements, credentials, private hostnames or customer data in the learning notebook.

## 3. The six separate questions of cloud admission

A cloud resource request must be evaluated on multiple independent dimensions. Treat the following as six gates rather than six ways to describe the same thing.

```text
Proposed workload
       |
       v
[1. Authorization and ownership]   Who may do what, and for whom?
       |
       v
[2. Technical compatibility]       Will the OS, ISA and devices support it?
       |
       v
[3. Quota and resource limits]       Is the requested quantity permitted?
       |
       v
[4. Provider capacity]              Can the provider allocate it now?
       |
       v
[5. Financial exposure]             Are ALL relevant costs known and approved?
       |
       v
[6. Safe operation and exit]        Can access, runtime, data and cleanup be controlled?
       |
       v
Eligible plan for separate authorized execution
```

Any failed or unresolved mandatory gate means do not proceed. This is a conceptual decision workflow, not an exact description of the order in which a cloud API evaluates requests. Eligibility is not a guarantee that provisioning will succeed; capacity or policy can change between a check and an allocation attempt.

### 3.1 An everyday example

Suppose an organization can rent at most four study rooms at a time. Only two rooms are currently vacant. Each room costs money for each hour of reservation, even if nobody studies in it. The organization's manager has approved the cost of one room for one hour.

- Four rooms is the organization's quantity entitlement (analogous to quota).
- Two vacant rooms is current available capacity.
- The one-room approval represents the allowed purpose, quantity, duration and financial scope.
- The room's hourly rate determines the rental expense.
- An occupied but unused reservation can still be billable.

The analogy is deliberately simple. Actual cloud services have multiple simultaneous limits, pricing terms, security controls and lifecycle states. A room reservation is not a model of all cloud behavior.

### 3.2 Allocated, available, used and billed resources

| Term | Example (synthetic) |
|---|---|
| Configured capacity | A VM is specified with 4 vCPUs and 8 GiB RAM. |
| Allocated capacity | The provider has provisioned the requested virtual resources. |
| Measured consumption | Monitoring shows an average 25% CPU utilization over a defined interval. |
| Quota usage | Those 4 vCPUs count against an applicable regional quota under its rules. |
| Provider capacity | The underlying infrastructure has enough eligible resources to satisfy a new request. |
| Billable usage | The pricing meter records two hours of allocated VM time, where that is the billing basis. |

In this hypothetical time-based billing model, 25% average CPU utilization does not reduce the two-hour VM charge to half an hour. Resource utilization is an engineering metric; the tariff defines the billing quantity. Other services may charge by requests, actual execution time, processed data or other meters. Do not infer a pricing model from a utilization chart.

## 4. Resource quotas, limits and capacity

### 4.1 What is a service quota?

A quota is a provider-imposed or configured restriction on a quantity or rate of service usage within a particular scope. Quotas protect service stability, control resource consumption and help allocate capacity fairly. They are not necessarily security boundaries or financial controls.

A quota can apply to a billing account, subscription, project, region, zone, resource family, API or other documented scope. Several quotas can constrain one request simultaneously. Some are adjustable through an approved request; others represent fixed system limits. An approved quota increase does not create a resource and does not grant financial approval.

| Quota category | Example of a quantity | What it does not establish |
|---|---|---|
| Allocation quota | Regional vCPUs, number of GPUs or instances | Available physical hardware or total spend |
| Storage allocation quota | Provisioned disk capacity | Actual I/O performance or storage price |
| Address quota | Number of reserved addresses | Permission to expose a service to the internet |
| API rate quota | Requests per time window | An application's latency target or absence of charges |
| Concurrent operation limit | Number of simultaneous control-plane operations | Whether every operation will succeed |

A resource limit is a broader term. For example, a VM size can support a maximum number of attached disks, and a Linux cgroup can limit memory consumption inside an execution environment. These limits differ from the account's service quota. Remember Lesson 06: a cgroup CPU quota constrains scheduling time; a cloud vCPU quota may constrain how many vCPUs can be allocated. They are different mechanisms with different units.

### 4.2 Calculate quota headroom

For a simple allocation quota with consistent units and scope:

```text
Remaining quota = quota ceiling - currently counted usage
Projected usage = currently counted usage + requested addition
Quota arithmetic passes if projected usage <= quota ceiling.
```

These equations assume the counted usage is known, the request has no hidden overlapping quotas, and the snapshot is current. A pending request or simultaneous allocation can change the result.

**Worked example A — regional vCPU quota**

| Input | Synthetic value |
|---|---:|
| Regional quota | 24 vCPUs |
| Existing counted allocations | 14 vCPUs |
| Requested new instance | 8 vCPUs |

Remaining quota = 24 − 14 = 10 vCPUs. Projected usage = 14 + 8 = 22 vCPUs, so the regional arithmetic passes with 2 vCPUs of headroom.

Now suppose the instance family has an additional quota of 12 vCPUs, of which 8 are already counted. Its headroom is only 4 vCPUs. The new request would require 16 vCPUs in that family. It fails that gate. You cannot use unused regional entitlement to bypass the family restriction.

**Worked example B — GPU quota and availability**

A project has a hypothetical GPU quota of 2 devices and counted usage of 1. One additional device fits arithmetically. However, the requested accelerator is unavailable in the approved zone. The correct conclusion is that quota is sufficient but capacity is not confirmed (or is known unavailable in this fixture). Do not increase the quota in an attempt to fix physical supply. Do not switch regions without checking compatibility, data location rules, price and approval.

### 4.3 Rate limits and concurrency

Allocation is about resources held; rate limits concern operations over time. Consider a fictional fixed-window limit of 60 API requests per minute. A script intending to submit 80 requests in one such window exceeds it by 20. Real services may use rolling windows, token buckets or other enforcement models; behavior can include rejection, throttling or retries. A rate limit is not a bill ceiling: 60 permitted requests each minute can accumulate over hours or days. Retries can also create extra usage or repeated operations, depending on the service and request semantics.

At this stage, identify the applicable unit, scope and time period. Leave automated retries, quota changes and rate-limit tuning to later engineering modules.

### 4.4 Provider-specific quota awareness

- AWS EC2 has service quotas such as regional On-Demand vCPU allocations with applicable instance categories. Allocation can also fail when capacity is unavailable.
- Azure Virtual Machines uses both regional vCPU and applicable VM-family quota checks; sufficient quota does not guarantee allocation in the requested placement.
- Google Compute Engine distinguishes resource quotas, API quotas and system limits; the applicable quota scope and accounting rules must be checked for each resource.

Provider names do not imply identical accounting. Whether stopped resources continue to count toward a particular quota is a service-specific question separate from whether they remain billable. For a live decision, an authorized owner must confirm the actual account quota, counted resources, requested configuration, region and provider capacity. Do not attempt an allocation just to discover availability in this module.

## 5. How cloud billing works internally

### 5.1 Metering and rating

A meter is a way to quantify billable usage. A pricing rule converts those quantities into charges (often called rating). A billing system aggregates charges and applies the relevant commercial terms, adjustments and taxes. The account's invoice or statement reconciles the billed items for a period.

```text
Authorized control-plane request
              |
              v
Provisioned resource and lifecycle events
              |
              v
Usage measurement (time, bytes, requests, capacity ...)
              |
              v
Rating (SKU, location, tariff, pricing units, contract)
              |
              v
Cost aggregation and account attribution
              |
              +--> Cost report / budget evaluation / notification
              |
              v
Credits, adjustments, taxes and invoice reconciliation
```

This is a conceptual model. The order, data freshness and treatment of adjustments vary by provider and product. A budget system can use estimated gross costs rather than invoice-rated costs; not every dashboard reflects the same cost basis.

### 5.2 Common cost meters

| Resource or service | Possible billing basis | Planning question |
|---|---|---|
| VM or physical host | Provisioned instance/host time or commitment | Does the meter run while the workload is idle? |
| CPU and RAM | Bundled instance price or separately metered capacity | Are these already included in the base rate? |
| GPU or accelerator | Bundled instance rate or device-time charge | Is the accelerator a separate meter? How many devices? |
| Persistent block disk | Provisioned GB-time, performance tier, IOPS or throughput | Does the charge persist when detached or compute is stopped? |
| Snapshot or backup | Retained data, storage tier, operations or transfer | How much data is retained and for how long? |
| Object storage | Stored bytes over time, requests, retrieval and transfer | Will data, logs or outputs remain after the VM is removed? |
| Network transfer | Data volume, direction and route | Does the path cross zones, regions or the internet? |
| Public IP or reserved address | Address-time and allocation rules | Does an unused or retained address remain chargeable? |
| Load balancer, NAT or gateway | Provisioned time, processed data or other units | Is a dependency separately charged? |
| License or Marketplace software | Time, cores, subscription or contract | Is it bundled, metered or independently subscribed? |
| Support | Fixed or usage-dependent plan charges | Is the charge independent of this VM? |
| Monitoring and logs | Ingested or retained data, queries, metrics | Does telemetry keep accumulating? |

These are possible meter designs, not a universal price schedule. A service may include allowances, minimum charges, tiered rates, free usage, discounts or extra fees. Verify each relevant tariff and dependencies for a real plan. Never double-count a bundled GPU or software license; never omit an independent meter simply because it is not shown in the instance's headline price.

### 5.3 Time and data units

Keep units on every number. One hour = 60 minutes = 3,600 seconds. One GiB = 1,073,741,824 bytes; one decimal GB = 1,000,000,000 bytes. The billing definition of GB or GiB, and whether disk usage is prorated by seconds, hours or another time base, must follow the tariff.

For a fictional rate of 12 CU/hour, a 90-minute billable interval equals 1.5 hours. The charge is 12 × 1.5 = 18 CU. This assumes linear proration with no minimum or rounding effect.

Some VM offerings use per-second billing subject to a minimum duration (for example, a one-minute minimum for eligible EC2 instance starts and Compute Engine VM usage). That behavior is not universal across OS licenses, services or purchasing options. Under a synthetic per-second tariff with a 60-second minimum and a rate of 3.60 CU/hour:

```text
Rate per second = 3.60 / 3600 = 0.001 CU/s
20-second execution, assuming the whole billable interval is 20 seconds:
Billable duration = max(20, 60) = 60 seconds
Charge = 60 × 0.001 = 0.06 CU
```

Three separate 20-second starts would cost 3 × 0.06 = 0.18 CU under this fictional rule, not 0.06 CU. Boot and shutdown delays can increase actual billable intervals. The example is not a provider bill or a suggestion to repeatedly start VMs.

For a fictional storage rate of 0.20 CU per decimal GB-day, holding 10 GB for one day costs 2 CU. If a real catalog lists a monthly rate, you cannot automatically divide by 30 without confirming the tariff's proration convention. A 10 GiB disk is also not exactly 10 decimal GB: it represents 10.73741824 decimal GB.

## 6. Purchasing models and cost interpretation

### 6.1 Common commercial options

| Model | Basic idea | Principal trade-off |
|---|---|---|
| On-demand / pay as you go | Pay for usage under applicable meter rules without a long-term purchase commitment | Flexible, but idle allocated resources may cost money. |
| Term or usage commitment | Commit to defined usage or payment in return for eligible discounts | Potential lower rates; unused commitments can still create liability. |
| Spot or interruptible capacity | Use available capacity under an interruption-tolerant commercial model | May cost less, but workload may be interrupted and must tolerate recovery. |
| Capacity reservation | Arrange capacity under specific provider terms | Capacity assurance and financial discounts are not necessarily the same; unused reservations may cost money. |
| Dedicated host or physical server | Obtain an allocated physical host under specified tenancy and billing rules | May pay for the host even when only part of it is utilized. |
| Free tier, promotional credit or trial | Eligible usage is covered by allowances or credits under account-specific terms | Limited scope, eligibility, expiration and overage conditions must be understood. |

AWS, Azure and Google Cloud offer different combinations of these concepts. Names and eligibility differ. Do not purchase a commitment, reserve capacity, request Spot instances or activate a trial for this lesson. You cannot assume a commitment is beneficial merely because its advertised unit price is lower. You must compare the committed total, expected utilization, interruption risk, and separate charges. This module establishes the mental model, not a purchasing recommendation.

### 6.2 Gross cost, net cost and credits

Gross cost is the amount before specified discounts or credits on the chosen reporting basis. Net cost reflects applicable adjustments on that same basis. In a simplified fictional example, 30 CU in eligible charges less an 8 CU discount and a 5 CU applicable credit yields 17 CU before any additional taxes or adjustments. That credit is not a guarantee that every other charge is covered.

If the credit expires, does not apply to the service or is exhausted by a different workload, the net liability may be higher. Report the gross estimate, known reductions, uncertain reductions and any mandatory extras separately. Do not use a hypothetical promotional credit as financial authorization.

### 6.3 Estimated, forecasted, reported and invoiced costs

| Cost term | Meaning |
|---|---|
| Estimate | A planned cost calculated from assumed quantities and rates. |
| Forecast | A prediction of future costs using a model or extrapolation. |
| Reported accrued cost | A billing-system view of charges processed so far for a period; can change. |
| Invoiced cost | Amount billed on a particular statement under its accounting terms. |
| Reconciled cost | An amount checked against the relevant records, usage scope, adjustments and retained resources. |

A provider may use different meanings for cost categories (such as amortized or effective cost). Keep report scope, time range, currency and cost basis consistent. A graph of estimated usage is not an invoice. An invoice can include late-reported charges, commitments, credits, refunds and taxes, not simply the list of currently running resources.

## 7. Budgets, alerts and spending restrictions

### 7.1 The budget is a target, not a permission slip

Suppose an owner sets a monthly target of 100 CU and alerts at 50%, 80% and 100%. The threshold amounts are 50, 80 and 100 CU. These alerts tell an operator that spending has reached or is expected to reach a level. An ordinary alert does not automatically stop the underlying services.

There are at least four separate layers:

| Layer | Example | Limitation |
|---|---|---|
| Financial authorization | Owner permits one workload, one duration and at most a defined exposure | An internal decision; not necessarily enforced by a cloud provider. |
| Budget | Monthly cost target for a defined account or project | Scope and cost basis may exclude other charges. |
| Alert | Notify when actual or forecasted cost crosses a threshold | May be delayed or undelivered; no inherent stop behavior. |
| Enforcement | Supported policy, budget action or service-scoped spend cap | Only affects covered operations, services and time periods; may fail or be delayed. |

A quota may limit how many devices are provisioned, but one device can still run for a long time. A spending policy may restrict creation, yet leave existing services active. A provider cap may apply only to selected usage and may leave fixed charges untouched. None should be interpreted as permission to spend without an approved plan.

### 7.2 Why reporting and enforcement can lag

```text
Time passes  --------------------------------------------------->
Actual resource usage:  +++++ +++++ +++++ +++++ +++++
Meter records:               [batch]      [batch]
Cost report:                        [updated]       [updated]
Alert evaluation:                          [threshold detected]
Notification/action:                                  [response]
```

The timeline is illustrative, not a latency promise. Meter processing, aggregation, threshold evaluation, notification delivery and any configured action take time. The action can require permissions or human approval. The covered resource can continue accruing charges before the action takes effect. Other resources may continue afterward.

**Worked example — delayed alert**

A fictional monitor reports 18 CU when actual accrued charges are already 24 CU. A budget threshold is 20 CU. Charges accrue at another 3 CU/hour for the next two hours before the authorized owner resolves the incident. Actual accrued cost in this simplified fixture becomes 24 + 3 × 2 = 30 CU, 10 CU above the threshold. The alert was never a 20 CU liability guarantee. The example assumes no other charges, credits or changes during the interval; actual exposure can be different.

### 7.3 Provider distinctions

| Provider | Ordinary monitoring | Enforcement awareness and limitations |
|---|---|---|
| AWS | AWS Budgets monitors cost or usage against configured thresholds. | Budget actions can apply supported policy restrictions or act on specified resources, subject to configuration, permissions and approval mode. Billing delays and uncovered resources can cause excess cost. |
| Azure | Cost Management budgets track a scoped cost target and notify at actual or forecasted thresholds. | Some credit-based subscription types have a distinct spending-limit mechanism; it is not an arbitrary configurable cap for all subscriptions. Separate external charges can remain. |
| Google Cloud | Alerts-only Cloud Billing budgets monitor costs and send notifications. | Spend cap budgets support specific eligible services and scopes; they are not a universal Compute Engine VM cap. Enforcement can lag and ongoing fixed resources or in-flight work may still incur costs. |

As of the documentation available for this lesson, Google Cloud's spend-cap eligibility list includes specific API-based services such as Gemini API, Gemini Enterprise Agent Platform, Cloud Run and Cloud Run functions. Ordinary Compute Engine VM usage is not listed as an eligible service for those spend-cap budgets. These controls apply to a particular project and eligible service within their documented scope, with estimated gross-cost tracking; the final invoice can differ. Service-specific enforcement behavior varies, including for workloads that are already active. Do not generalize to every Cloud Run resource, API service or cloud account. Recheck eligibility, behavior, exclusions and overage liability before any real decision.

Budget and spending features change over time. No budget creation, limit change, policy change, trial activation or automated response is required or authorized here. Never test whether a cap works by deliberately spending past it.

## 8. Resource lifecycle and residual costs

### 8.1 Separate the process from the infrastructure

```text
Application process          start --> execute --> exit
Remote session              connect --> interact --> disconnect
VM resource                 create --> run --> stop --> delete
Persistent disk             allocate -----------------> release
Snapshot                    create ---------------------------> expire/delete
Commitment or support plan  begin -----------------------------> contract end
```

The lifecycles overlap but are not identical. Exiting a program releases its process resources within the OS, but does not necessarily release the provider's compute allocation. Closing SSH is not the same as stopping the VM. Stopping the VM may retain disks, snapshots, reserved addresses and contracts. Deleting a VM may also leave independent resources, depending on their deletion policies.

### 8.2 Compare lifecycle semantics

| Provider / configuration | Compute state awareness | Residual costs and cautions |
|---|---|---|
| AWS EC2, ordinary EBS-backed instance | A stopped instance ordinarily ceases its instance usage charges; restarting re-enters billable operation. Hibernation has transition-specific treatment. | EBS volumes remain chargeable; check independently retained snapshots, addresses, dedicated allocations and commitments. Termination is distinct from stop. |
| Azure Virtual Machines | Stopped (Allocated) retains the allocation and is billed for VM compute. Stopped (Deallocated) releases the compute lease and generally ceases VM compute charges. | Disks and networking resources can continue charging. A guest OS shutdown alone may leave the VM allocated. Check the provider-reported power state. |
| Google Compute Engine | A normally stopped VM reaches `TERMINATED`, which is a stopped, restartable resource state, not deletion. Suspended instances retain saved execution state; the CPU usage charge ceases according to the documented transitions. | Attached disks and retained static IPs can remain billable. Suspension can incur saved memory storage and applicable license charges; GPU/TPU and Local SSD behavior have configuration restrictions. |

Do not equate the word `TERMINATED` across providers. In EC2, a terminated instance cannot simply be restarted as the same instance; in Compute Engine, `TERMINATED` is the state of a stopped instance that still exists. Always distinguish the control-plane state from application state and the actual chargeable meters. Special configurations, reservations, subscriptions, operating systems and contracts can alter costs. A VM state table is not a complete billing table.

### 8.3 The data-preservation gate

Stopping, suspending and deleting can affect data differently. Persistent disks may survive a stop; temporary storage and in-memory state may be lost, depending on the operation. A snapshot retains a representation of data and may incur its own storage costs. Automatic deletion settings differ. Do not assume that a backup exists, that it is restorable or that it belongs solely to your workload.

Before any future authorized cleanup, establish the resource's owner, dependencies, data retention requirements, deletion policy, approved final state and recovery plan. Protect data and other workloads. Never delete a shared disk, snapshot, network or project merely to reduce a bill. If ownership is uncertain, escalate to the responsible owner and record the unresolved liability rather than guessing.

### 8.4 Worked example — idle time and retained resources

Synthetic tariff: a VM costs 4 CU per hour while running, a persistent disk costs 1 CU per day, and a reserved address costs 0.5 CU per day. The experiment uses two hours. The VM then remains running idle for six additional hours before being stopped. Disk and address remain for three days total.

| Meter | Quantity × rate | Estimated charge |
|---|---|---:|
| Compute | (2 + 6) h × 4 CU/h | 32 CU |
| Disk | 3 days × 1 CU/day | 3 CU |
| Address | 3 days × 0.5 CU/day | 1.5 CU |
| Total | | 36.5 CU |

If the same fictional VM were stopped immediately after two hours while the disk and address still remained for three days, the total would be 8 + 3 + 1.5 = 12.5 CU. Difference = 24 CU of idle compute expense. The retained-resource charge is still 4.5 CU. Both cases assume no other charges and no change in tariff. This is a planning demonstration, not a measured saving or an authorization to manipulate resources.

## 9. Workload cost estimation and financial admission

### 9.1 Start from the work, not the price

A cloud calculator is useful only after you understand what you are estimating. A CPU-only data utility, an inference endpoint and a model training job can have different runtime, storage, network, concurrency and accelerator needs. Reuse the workload specification from Lesson 09.

For every proposed workload, record the following:

| Field | Required information |
|---|---|
| Purpose and owner | Why the job exists, who approves it and who pays. |
| Compatibility | Operating system, ISA, libraries, CPU/GPU and device memory needs. |
| Resource inventory | All compute, storage, network, accelerator and dependent resources. |
| Quantity and duration | Maximum planned instances, devices, disk capacity, transfer and time, including preparation and cleanup. |
| Price context | Provider, exact SKU, region, date, tariff, OS/license, purchasing model, currency and applicable taxes. |
| Controls | Approval ceiling, permissions, bounded runtime, monitoring, alert receiver and stop conditions. |
| Exit | Data retention, approved final state of each resource and verification responsibility. |
| Unknowns | Any unverified rates, capacity, quotas, billing basis, dependencies or obligations. |

The price context of a real plan must come from current authoritative price documentation and applicable contract terms. A pricing calculator is an estimate, not proof of availability, an invoice or a contractual maximum. For this module, use the fictional rates supplied below. If a real tariff is not verified, mark it unknown rather than inventing a provider rate.

### 9.2 Basic cost equations

For a fixed-rate, linearly metered example:

```text
Meter cost = quantity × unit rate
Compute cost = number of instances × billable hours × rate per instance-hour
Accelerator cost = number of devices × billable hours × separate device-hour rate
Storage cost = capacity × retention duration × compatible capacity-time rate
Transfer cost = billable data volume × applicable transfer rate
Base estimate = sum of all applicable meter costs + fixed charges
Contingency = base estimate × uncertainty allowance fraction
Planning exposure = base estimate + contingency
```

When an instance rate already includes accelerators, RAM, licenses or another resource, do not charge them again in the worksheet. Real tariffs can be nonlinear, involve multiple tiers, minimum periods or commitments, or use different units. Use the applicable meter rules rather than forcing every tariff into a linear formula.

A contingency is a planning allowance for uncertainty, not a mathematical upper bound on all real charges. A finite financial ceiling is meaningful only if you can reasonably bound the quantities and durations, identify all meters, understand exclusions, and apply approved controls. If exposure cannot be bounded adequately, reject the plan. A nominal cost estimate plus 25% is not a provider-enforced maximum.

### 9.3 Required worked example — the module's 17 CU rate card

An imaginary remote VM experiment needs two billable compute hours, 10 decimal GB of storage for one day and 3 decimal GB of billable egress. Assume a fixed ancillary charge of 2 CU. The following rates are invented exclusively for learning. Assume linear pricing, all other meters already included or inapplicable, and no additional taxes or discounts in this fixture.

| Cost component | Fictional rate | Quantity | Calculation | Cost |
|---|---:|---:|---|---:|
| Compute | 5 CU/hour | 2 hours | 5 × 2 | 10 CU |
| Storage | 0.20 CU/GB-day | 10 GB × 1 day | 0.20 × 10 × 1 | 2 CU |
| Egress | 1 CU/GB | 3 GB | 1 × 3 | 3 CU |
| Ancillary | 2 CU fixed | 1 charge | 2 × 1 | 2 CU |
| **Base estimate** | | | 10 + 2 + 3 + 2 | **17 CU** |

The hypothetical owner asks for a 25% uncertainty allowance:

```text
Allowance fraction = 25 / 100 = 0.25
Contingency = 17 × 0.25 = 4.25 CU
Planning exposure = 17 + 4.25 = 21.25 CU
Hypothetical approved ceiling = 20 CU
Exposure above ceiling = 21.25 - 20 = 1.25 CU
Decision: DENY
```

Why deny when the base estimate is only 17 CU? The applicable planning criterion includes the allowance. You cannot ignore the extra 4.25 CU to make the plan appear affordable. The 20 CU threshold is not an automatic shutdown feature. In this scenario, even a hypothetical ceiling of 25 CU only passes the arithmetic gate; ownership, quota, price evidence, compatibility, capacity, bounded liability and exit readiness still need verification.

Actual lesson authorization is zero. Every real paid option remains denied, independently of this imaginary calculation.

### 9.4 Extend the calculation — bound setup, execution and cleanup

An experiment takes two hours of useful computation, but starting the environment, transferring data and cleaning up also consume time. For a new fictional plan:

| Phase | Conservative assumed duration |
|---|---:|
| Startup and preparation | 0.5 hour |
| Useful execution | 2 hours |
| Output verification and cleanup | 0.5 hour |
| Planned maximum billable compute interval | 3 hours |

Using the previous rate card and the same non-compute costs:

```text
Compute = 3 × 5 = 15 CU
Other charges = 2 + 3 + 2 = 7 CU
Base = 15 + 7 = 22 CU
Contingency = 22 × 0.25 = 5.5 CU
Planning exposure = 27.5 CU
```

A hypothetical ceiling of 25 CU now fails by 2.5 CU. This is why planning from algorithm runtime alone can be misleading. The 3-hour interval must be justified and controlled in a real plan; if a stuck job or failed cleanup could extend it without an acceptable bound, do not approve the plan.

### 9.5 Work backward from a financial ceiling

A learner wants to know the maximum compute duration that the previous fictional tariff can support under a 20 CU ceiling and 25% contingency, assuming the 7 CU non-compute amount is fixed and known.

Let `h` be the billable compute duration in hours.

```text
(5h + 7) × 1.25 <= 20
5h + 7 <= 20 / 1.25 = 16
5h <= 9
h <= 1.8 hours = 108 minutes
```

At exactly 108 minutes, compute = 9 CU, base = 16 CU, allowance = 4 CU, exposure = 20 CU. This is a mathematical boundary, not a runtime recommendation. It does not accommodate an unmodeled meter or failure of a control. A real plan should not operate at an unverified boundary; a task requiring two hours plus preparation cannot meet the bound in this scenario. Do not shorten the task arbitrarily or sacrifice output integrity to force a pass.

### 9.6 AI engineering example — GPU memory and cost are separate gates

A synthetic ML experiment requires 12 GiB of model weights, 4 GiB of extra activations and working memory, and 2 GiB of runtime overhead. Assume these quantities are additive for this teaching fixture. Estimated device-memory requirement = 18 GiB. A 16 GiB GPU candidate is insufficient even if it is the cheapest; a 24 GiB candidate satisfies the stated memory arithmetic with 6 GiB nominal headroom, but actual framework usage and compatibility remain unknown.

Now suppose a candidate's base VM rate is 3 CU/hour and its accelerator is a separate 9 CU/device-hour meter. One device for 2.5 billable hours costs:

```text
Base VM = 3 × 2.5 = 7.5 CU
Accelerator = 1 × 9 × 2.5 = 22.5 CU
Storage + network + other = 5 CU (synthetic fixed total)
Base estimate = 35 CU
20% contingency = 7 CU
Planning exposure = 42 CU
```

If hypothetical approval is 40 CU, deny. If a GPU quota permits one device but the device is unavailable, deny independently of the financial calculation. In actual AI workloads, model memory depends on precision, batch size, sequence length, training versus inference, optimizer state and other allocations. The memory arithmetic is illustrative, not a production sizing method. Module 16 and later AI infrastructure lessons cover those mechanisms in depth.

## 10. Safe lifecycle planning, cleanup and reconciliation

### 10.1 A paper-first operational plan

Before any future separately authorized live exercise, the responsible owner must define the workload, data classification, exact account scope, allowed resources, maximum spend, duration and stop conditions. Permissions should be limited to the minimum operations needed. Prefer an isolated approved environment; protect credentials and prevent unintended network exposure. Monitor resource state and billing indicators but never assume they are complete or instantaneous.

A safe conceptual workflow is:

```text
Plan -> verify eligibility and price -> get explicit authorization
     -> create ONLY authorized resources (future live exercise only)
     -> monitor time, usage, state and stop conditions
     -> preserve required outputs under retention policy
     -> stop workload and reconcile dependent resource lifecycles
     -> verify desired end states and retained obligations
     -> reconcile delayed costs with provider records
     -> close or escalate remaining liability
```

For this lesson, execute only the planning and mock verification steps on paper. Do not run provider commands, use administrative privileges, change a budget or delete a resource. A future live exercise must separately establish the correct target, ownership, least privilege, data retention and financial approval before any action.

### 10.2 Teardown ledger — what to account for

Consider this fictitious lab inventory. The intended final states below are a rehearsal, not instructions to delete resources in an actual account.

| Fictional resource | Owner / dependency | Desired final state after an approved experiment | Verification evidence in a future authorized exercise |
|---|---|---|---|
| LAB-VM | Lab owner; executes data utility | Compute allocation released, or explicit approved retention | Provider lifecycle state and time; verify compute meter behavior |
| LAB-DISK | Lab owner; contains synthetic outputs | Preserve approved output, then release disk only if no retention obligation | Disk inventory, ownership, approved retention and release status |
| LAB-SNAPSHOT | Lab owner; separately retained backup | Retain until approved expiry or release if permitted | Snapshot inventory, retention reason, expected future meter |
| LAB-IP | Lab owner; address reservation | Release if no dependency or retention approval | Address inventory, allocation and dependency state |
| LAB-NET | Shared dependency, owner uncertain | No change; escalate to owner | Ownership clarification and documented decision |
| LAB-LOGS | Lab owner; telemetry | Retain only approved data for approved duration | Log storage and retention state, applicable pricing |
| LAB-LICENSE | External contract | Check whether independent billing continues | Applicable subscription/contract and cancellation authority |

The ledger must contain one row for every dependent resource, including anything discovered after the initial plan. Some providers can recreate resources automatically through a management service. Confirm the controlling service and the authorized desired state instead of repeatedly deleting a replacement. A zero-running-VM inventory does not show that all costs have ended.

If you cannot verify a resource's identity or ownership, mark it unknown/blocked. Do not remove it. If an unexpected expense is occurring, notify the responsible authorized owner with the scope, observed evidence, possible continuing charges and proposed safe response. Do not bypass permissions, cancel a shared subscription or disable billing for an entire project as a beginner troubleshooting experiment. Such actions can disrupt services and cause loss of access or data.

### 10.3 Reconcile billing after the lifecycle ends

A cost report can lag real resource usage. New charges may appear after compute is stopped because usage was recorded earlier or independent resources are still billed. Distinguish these two possibilities before concluding that cleanup failed.

| Reconciliation step | Reason |
|---|---|
| Record workload and resource identifiers privately under authorization | Attribute costs to the correct workload, not another user's resources. |
| Record start, stop, release and retention times in a consistent time zone | Compare billable duration against the correct interval. |
| Check each relevant meter and documented state | Distinguish new continuing usage from delayed reporting. |
| Compare same scope, currency, pricing basis and period | Avoid mixing gross, net, forecasted and invoice amounts. |
| Account for credits, taxes, licenses, commitments and adjustments | Explain differences outside the compute meter. |
| Recheck after applicable processing and billing intervals | Late-reported costs may appear; do not invent a universal delay. |
| Document unresolved variance and assign a responsible owner | Close only when evidence supports closure; escalate unknown costs. |

A reconciled record is not necessarily zero. It can correctly report a retained disk with an approved ongoing cost. Conversely, a report showing zero shortly after a job does not prove zero liability. Use the provider's reporting guidance and authorized billing records for a real reconciliation.

### 10.4 Worked mock reconciliation

The following records are simulated. They refer to the same workload, currency, scope and reporting basis. Assume no taxes, credits or other adjustments.

Initial estimate from Section 9.3: 17 CU before contingency. The fictional billable compute interval is eventually found to be 2.5 hours, not 2. The disk remains for two days instead of one. Egress and ancillary costs match the estimate.

| Meter | Estimate | Reconciled fictional record | Variance (record − estimate) |
|---|---:|---:|---:|
| Compute | 10 CU | 2.5 × 5 = 12.5 CU | +2.5 CU |
| Storage | 2 CU | 10 × 2 × 0.20 = 4 CU | +2 CU |
| Egress | 3 CU | 3 CU | 0 CU |
| Ancillary | 2 CU | 2 CU | 0 CU |
| Total | 17 CU | 21.5 CU | +4.5 CU |

The fictional first cost report shows only 14.5 CU (compute 12.5 and ancillary 2), before the storage and transfer meters are processed. Later, 4 + 3 = 7 CU appears. The reconciled amount is 14.5 + 7 = 21.5 CU. It exceeds the earlier planning exposure of 21.25 CU by 0.25 CU and a hypothetical 20 CU ceiling by 1.5 CU. That is a variance to investigate, not a real bill. The original plan would have been denied in Section 9.3; this is a counterfactual reconciliation exercise, not a permitted experiment.

Ask whether the 4 CU storage cost reflects a known two-day retention period or a disk still accruing charges. In a live situation, verify timestamps and retained state instead of assuming that the additional amount is entirely historical. The fixture provides the final two-day interval; it does not demonstrate how an actual provider processes charges.

## 11. Engineering applications and common diagnostic mistakes

### 11.1 Why FinOps matters to engineers

Cloud financial operations (FinOps) connects engineering decisions to business value, cost accountability and resource efficiency. At this stage, learn to identify a workload's owner, resource requirements, metered dependencies and cost-to-result. Production forecasting, automated policies, detailed cost attribution, chargeback and continuous optimization are later topics.

| Engineering discipline | Foundational application |
|---|---|
| Software and backend engineering | Avoid leaving development instances, temporary services or gateways running unnecessarily. |
| Data engineering | Account for pipeline compute, staging storage, retained data, cross-region transfers and failed-job retries. |
| DevOps and SRE | Balance operational cost with reliability; do not shut down a critical service solely because it is underutilized. |
| ML and AI engineering | Match accelerator memory and performance to workload needs; account for startup, checkpoints and repeated experiments. |
| Platform engineering | Separate user quota, tenant permissions, resource policy, capacity and financial approval. |

**Illustrative unit economics:** suppose two fictional configurations both process the same 1,000 validated records. Option A costs 12 CU and option B costs 10 CU; costs per valid record are 0.012 and 0.010 CU, respectively. If B actually produces only 700 valid records, its cost per valid record becomes 10 / 700 ≈ 0.01429 CU. It is not cheaper on that quality-adjusted metric. The correct comparison requires identical workload, output quality, measurement boundaries and relevant costs. These are simulated values, not performance results. Never sacrifice correctness or reliability merely to reduce the nominal hourly rate.

### 11.2 Evidence-based troubleshooting

| Symptom | Plausible explanation (hypothesis) | Evidence needed / safe response |
|---|---|---|
| Allocation request exceeds a quota | Counted allocations exceed the regional or family limit | Verify exact quota scope and units; do not request increases without approval. |
| Allocation fails with quota headroom | Physical capacity, placement, policy or compatibility constraint | Inspect authorized error details and provider documentation; do not retry blindly or switch to an unapproved region. |
| Cost rises after SSH disconnect | VM or another resource is still allocated | Check workload and resource lifecycle independently under authorization. |
| Cost appears after VM stop | Late meter reporting, retained disk, IP or other independent charge | Compare timestamps, meters, state and retention ledger. |
| Budget alert has not arrived | Threshold not evaluated, cost delay, delivery issue or incorrect scope | Check report basis, alert configuration and receiver via authorized owner; never treat silence as permission. |
| Compute cost is unexpectedly high | Longer duration, additional replicas, purchase terms or rate mismatch | Compare expected and recorded billable quantities and SKU; stop new unapproved work. |
| Invoice exceeds a discounted estimate | Credits not applicable, exhausted, expired or additional meters/tax | Reconcile gross and net amounts with applicable contract. |
| A retained disk is still charged | Disk may remain independently allocated | Check ownership and retention; do not delete until separately authorized. |

A symptom does not prove its cause. Use the logic from previous lessons: identify which layer owns the observed state, form a hypothesis, gather authorized evidence, compare alternatives and verify the resolution. When a problem cannot be investigated safely, record the blocker and escalate. Never expose billing statements, payment information or credentials in a troubleshooting request.

### 11.3 Correct common misconceptions

| Incorrect claim | Correct explanation |
|---|---|
| My quota is 4 vCPUs, so my maximum bill is low. | The quota is a quantity constraint, not a bound on duration, rate or other meters. |
| I have quota, so capacity is guaranteed. | Actual allocation depends on eligible supply and policy. |
| My CPU was idle, so the VM was free. | Allocation-time billing may continue independently of utilization. |
| My VM price includes every resource. | Verify bundles, separately charged resources and commercial terms. |
| I closed SSH, so billing stopped. | A remote session and the VM's resource lifecycle are separate. |
| A budget alert stops all cloud spending. | An ordinary alert notifies; scoped actions or caps are separate and incomplete. |
| Free tier means unlimited use at no risk. | Eligibility, allowances, expiration, exclusions and billing rules vary. |
| A stopped VM has no billable dependencies. | Disks, snapshots, addresses and other resources may remain. |
| Deleting an instance deletes everything related to it. | Deletion behavior depends on resource type, ownership, dependencies and policy. |
| A zero dashboard means no actual cost. | Billing data can be delayed and may omit other scopes or charges. |
| A 25% contingency guarantees my maximum bill. | It is an assumption-based allowance; uncontrolled or unknown quantities can exceed it. |

## 12. Guided practical activity — cost admission and mock teardown

**Purpose:** demonstrate that you can model a cloud workload, distinguish quota and capacity from financial approval, calculate costs and rehearse safe resource cleanup. This lesson-level activity prepares you for, but does not replace, the later guided lab and project.

**Materials:** paper or private editor, calculator, `learning-notes.md`, and optionally already available public provider documentation. Allow about 35–60 minutes as a suggested study duration. No live account, credential, payment method, cloud CLI, SSH connection or cloud resource is necessary. All resource identifiers and records below are simulated. The actual authorization remains zero new expenditure.

### 12.1 Read the workload card

| Field | Fictional scenario |
|---|---|
| Workload | A CPU-only data utility processing a synthetic dataset |
| Owner | Example learner team (fictional) |
| Candidate | Same-ISA VM, 2 vCPUs and 4 GiB RAM |
| Runtime | 2 billable hours, assumed inclusive of startup and cleanup for this card |
| Persistent disk | 10 GB for one day |
| Egress | 3 GB |
| Fixed ancillary amount | 2 CU |
| Quota | 8 vCPUs total, 4 vCPUs counted; applicable family quota 4, with 2 counted |
| Capacity | Unknown |
| Pricing | Use Section 9.3 fictional rates, not provider quotes |
| Hypothetical ceiling | 20 CU; 25% uncertainty allowance |
| Actual authorization | 0 CU |

### 12.2 Perform the admission checks

1. Copy the six gates from Section 3. Record the known inputs and unknowns. Do not assume the stated VM can actually run the utility; OS/library compatibility and measured RAM needs would need additional evidence.
2. Compute regional and family quota headroom and projected usage.
3. Calculate the four meter charges, base estimate, contingency and exposure. Write all units.
4. Compare against the hypothetical ceiling. State the reason for denial independently of the actual no-spend rule.
5. Explain why increasing the quota, setting a 20 CU alert or selecting another region cannot by itself make this plan admissible.

**Expected calculated result:** regional usage 4 + 2 = 6 of 8, family usage 2 + 2 = 4 of 4. Both quota arithmetic checks pass; capacity is unknown. Compute 10, disk 2, egress 3, ancillary 2; base 17 CU, contingency 4.25 CU, exposure 21.25 CU. Financial arithmetic fails the 20 CU ceiling. The real no-spend rule independently prohibits a launch.

### 12.3 Rehearse the exit and delayed-cost case

Assume the following *counterfactual*, purely simulated state list for an already completed exercise. No actual resources exist in this activity.

```text
LAB-VM        : stopped (provider semantics not yet specified)
LAB-DISK      : allocated, output retention needed
LAB-SNAPSHOT  : retained, owner confirmed
LAB-IP        : reserved, dependency unknown
LAB-NET       : shared, ownership not confirmed
Cost report   : 14.5 CU (partial fictional report)
```

6. For each resource, copy the state, owner, dependency, retention reason and verification needed. If the VM provider/state is unspecified, write unknown rather than concluding compute charges have ceased.
7. Describe how the same VM stop could be interpreted in AWS EC2, Azure and Google Compute Engine. Identify at least two retained cost meters in the simulated list.
8. Explain why neither the retained disk nor the shared network should be deleted blindly. Record the correct stop/escalation decision for the unknown address dependency.
9. Use the Section 10.4 late-report example. Calculate the final simulated amount, its variance from base and planning exposure, and the difference from the hypothetical ceiling. Record that the example is counterfactual and not an actual bill.
10. Prepare a mock exit statement: no live resources were created or altered by this activity; no actual provider account was inspected; the simulated record has identified retained resources and unresolved ownership/price evidence. The mock ledger is not an audit of any actual account.

### 12.4 Evidence template and completion check

```text
Workload / date / evidence class:
Approved owner and scope:
Requested configuration / compatibility unknowns:
Quota arithmetic (each scope):
Capacity status:
Meter inventory, rates and units:
Base estimate / contingency / exposure / ceiling:
Decision and reasons:
Resource lifecycle and retention ledger:
Reported cost / later record / variance:
Outstanding risks / owner / safe next step:
Corrections after comparing with the answer guide:
```

Complete the activity before reading the answer guide again. Record mistakes rather than copying correct answers into the original attempt. A quota pass is never a financial pass. A simulated cleanup is never evidence of an actual deletion. A simulated cost is never an actual invoice.

## 13. Independent practice

Work without the guided answer. The following rate cards and configurations are synthetic. All monetary units are fictional CU and the actual cloud spending authorization remains zero.

### Exercise 1 — overlapping quotas and supply

Regional quota: 32 vCPUs, 20 currently counted. Family quota: 16 vCPUs, 12 counted. A proposed workload needs 8 additional vCPUs from that family. The desired zone has no confirmed supply. Calculate each projected usage and headroom. State which gates fail and whether an increase in the regional quota alone resolves them.

### Exercise 2 — itemized estimate and denial

Compute 4 CU/hour for 3 billable hours; storage 2 CU; network 1.5 CU; ancillary 1 CU. Allow 20% contingency; hypothetical approved ceiling 18 CU. Calculate each component, base, contingency, exposure and difference from the ceiling. Explain how an unknown licensing cost would affect the decision. This scenario is aligned with the later independent lab; complete the full later lab separately.

### Exercise 3 — minimum billing and idle exposure

Under a fictional linear per-second tariff of 7.20 CU/hour with a 60-second minimum per start, compare four separate starts of 15 billable seconds each with one continuous 60-second run. Add a separately billed fixed disk charge of 0.40 CU to each whole scenario. Compute both totals and state why the result does not justify combining jobs that need isolation or incompatible environments.

### Exercise 4 — delayed charges and retained resources

A simulated partial report is 13 CU. A later meter record adds 4 CU for earlier transfer. A retained disk costs 2 CU/day and remains for two more days after the earlier report. Assume the earlier disk charges were already included in the 13 CU, and that these later quantities do not overlap. Compute the new cumulative amount. Explain how to distinguish historic delayed usage from newly accrued usage and why a retained disk needs an owner-approved decision.

### Exercise 5 — workload selection under multiple gates

A fictional inference workload needs 20 GiB device memory including runtime overhead. Candidate A has 16 GiB VRAM and estimated exposure 18 CU. Candidate B has 24 GiB VRAM and exposure 32 CU, but the owner authorizes only a hypothetical 30 CU and the provider has no confirmed capacity. Candidate C claims 24 GiB VRAM and 25 CU exposure, but its license cost is unknown. Classify all three and state whether a candidate can be approved. Identify a safe next step without purchasing hardware or changing the workload's requirements.

### Independent practice answer guide

1. Regional projected usage = 20 + 8 = 28 of 32; remaining headroom after request = 4. Family projected usage = 12 + 8 = 20 of 16; exceeds by 4. Capacity remains unknown. Increasing the regional quota alone does not fix the family quota or establish supply or approval.
2. Compute = 12 CU. Base = 12 + 2 + 1.5 + 1 = 16.5 CU. Contingency = 3.3 CU. Exposure = 19.8 CU; exceeds the ceiling by 1.8 CU. Deny. An unknown license cost introduces an additional unresolved exposure and cannot be treated as zero.
3. Rate = 7.20 / 3,600 = 0.002 CU/s. Separate runs: 4 × 60 × 0.002 = 0.48 CU compute; total = 0.88 CU. Combined run: 60 × 0.002 = 0.12 CU compute; total = 0.52 CU. Difference = 0.36 CU. The comparison assumes identical useful work and no other charges; compatibility, safety, isolation and output integrity are separate requirements.
4. Historic transfer = 4 CU; new retained disk = 2 × 2 = 4 CU. Cumulative amount = 13 + 4 + 4 = 21 CU. Compare meter event time, billing report time and resource state. An owner must verify retention and safe release; never delete a disk solely on the basis of a charge.
5. A fails device memory; B fails the financial ceiling and lacks confirmed capacity; C has unknown liability even though its stated estimate appears below the ceiling. No candidate is admissible. Record the failed gates, seek authorized evidence or revisit workload planning with the owner. Do not launch or spend. The actual lesson authorization is zero.

## 14. Knowledge assessment

Answer closed-book in your own words. For calculation questions, show the units, formula and result. The questions assess foundational understanding; they do not demonstrate live cloud administration.

### 14.1 Questions

1. Distinguish a cloud service quota from available provider capacity.
2. A project has a 16-vCPU quota and 12 counted vCPUs. Can it request 8 more within that quota? Calculate the projected usage.
3. Why can a regional quota check pass while a family quota check fails?
4. How does a cloud allocation quota differ from a Linux cgroup CPU quota?
5. Why can an idle instance still incur a compute charge?
6. Name five distinct cost meters that might be relevant to a cloud VM experiment besides the base VM rate.
7. Under an explicitly linear fictional tariff of 8 CU/hour, calculate the charge for 45 billable minutes.
8. At 0.10 CU/GB-day, calculate the fictional storage charge for 20 decimal GB retained for three days.
9. What is the difference between an ordinary budget alert and an enforceable spending restriction?
10. Why must a learner not rely on a spending cap as a guarantee against all expenses?
11. What is the difference between a stopped EBS-backed EC2 instance's compute charge and its EBS storage charge?
12. Compare Azure Stopped (Allocated) and Stopped (Deallocated) for VM compute billing. What can remain chargeable?
13. Why does Google Compute Engine's `TERMINATED` state not necessarily mean that the VM has been deleted?
14. Explain why closing an SSH session does not prove that compute billing has stopped.
15. Calculate base estimate and planning exposure for compute 5 CU/hour × 2 hours, storage 0.20 CU/GB-day × 10 GB × 1 day, egress 1 CU/GB × 3 GB, ancillary 2 CU and 25% contingency. Decide against a hypothetical 20 CU ceiling.
16. A billing dashboard shows zero immediately after a workload. What evidence would be needed before declaring no financial liability remains?
17. Why can a promotional credit or free trial fail to cover a planned workload's complete cost?
18. What should a teardown ledger record for a disk with unknown ownership?
19. A proposed workload has sufficient quota, compatible resources and a low estimated cost, but a required license price is unknown and no explicit owner approval exists. What is your decision and why?
20. What is the difference between a calculated synthetic estimate, a provider cost report and a reconciled actual invoice? Can the simulated lesson exercise prove actual cleanup?

### 14.2 Answer guide

1. Quota restricts permissible service usage in its scope; capacity is the available eligible infrastructure. One does not guarantee the other.
2. Projected usage is 12 + 8 = 20 vCPUs, exceeding 16 by 4. Deny under that quota.
3. Family and regional restrictions have independent scopes. Each applicable constraint must pass.
4. Cloud allocation quotas can restrict the amount of provisioned virtual capacity. A cgroup CPU quota controls CPU execution bandwidth within a Linux environment. Their units and enforcement mechanisms differ.
5. A time-based meter can charge for allocated instance time even if utilization or useful work is low.
6. Any five relevant examples: separately priced GPU, disk, snapshot, transfer, public address, gateway, license, monitoring/logs or support. Whether they are separately billable must be checked for the actual tariff.
7. 45 / 60 = 0.75 hour; 8 × 0.75 = 6 CU.
8. 0.10 × 20 × 3 = 6 CU.
9. An ordinary alert reports a threshold crossing. Enforcement can restrict specified operations or usage, subject to its documented scope and timing.
10. Limits can cover only selected resources or services, enforcement can lag, and in-flight work, existing resources or contractual fees can remain billable. Authorization remains separate.
11. Ordinary stopped EBS-backed compute ceases the applicable instance usage charges; EBS volumes can continue to accrue storage charges. Other meters must be checked independently.
12. Stopped (Allocated) retains compute allocation and VM compute charges; Stopped (Deallocated) releases that allocation and generally ends the corresponding compute charge. Disks and networking can remain chargeable.
13. In Compute Engine, `TERMINATED` is the stopped resource state and the instance can remain available for restart. Attached disks and addresses can remain. It is not the same state model as EC2 termination.
14. SSH manages a connection. The remote program and cloud instance each have their own lifecycle; they may continue after disconnect.
15. Compute 10 CU, storage 2 CU, egress 3 CU, ancillary 2 CU; base 17 CU. Contingency 17 × 0.25 = 4.25 CU; exposure 21.25 CU. Deny because exposure exceeds 20 CU by 1.25 CU. Actual lesson authorization is zero.
16. Verify authorized resource inventory, state transitions and timestamps, retained resources, all applicable meters and cost scope, relevant billing processing intervals and adjustments; reconcile final available records. Zero immediately is insufficient evidence.
17. Credits can be scoped, limited, exhausted, expired or inapplicable to separate services, licenses or other fees. Eligibility is not authorization.
18. Mark owner and dependency as unknown/blocked, identify the possible continuing meter, preserve the resource and escalate for an owner-approved decision. Do not delete it blindly.
19. Deny. Missing authorization and unknown liability each independently fail a mandatory gate, regardless of quota or apparent affordability.
20. A synthetic estimate is arithmetic using fictional assumptions; a provider report is processed cost information for a defined scope and may change; a reconciled invoice has been compared with relevant actual records and adjustments. The lesson proves only conceptual reasoning when completed correctly, not actual resource cleanup or a real bill.

## 15. Mastery verification and transition

### 15.1 Demonstrate your understanding

- [ ] I can explain resource quotas, system limits, allocation, utilization and available capacity without conflating them.
- [ ] I can compute overlapping quota headroom and reject a request that fails any applicable quota.
- [ ] I can trace the billing process from resource usage to rated cost, reporting and invoice reconciliation.
- [ ] I can identify compute, storage, network, accelerator, address, snapshot, license and support meters and avoid double-counting bundles.
- [ ] I can use compatible billing units, include startup and cleanup time, and calculate a base estimate plus contingency.
- [ ] I can reproduce the 17 CU and 21.25 CU example without notes and deny the 20 CU scenario.
- [ ] I can explain why budget alerts and service-specific caps do not guarantee universal cost limits.
- [ ] I can distinguish the relevant EC2, Azure and Compute Engine lifecycle states and retained meters.
- [ ] I can prepare a mock teardown ledger that respects ownership, data retention and authorization.
- [ ] I can distinguish delayed cost reporting from ongoing residual expense and describe how to reconcile them.
- [ ] I can refuse any plan with unknown liability or missing approval, even if the financial arithmetic appears to pass.
- [ ] I can classify all evidence correctly and never claim an actual cloud operation from a simulated exercise.

### 15.2 Suggested practice gate

Award up to 40 points: one point for the correct conclusion and one for its explanation or calculation for each of the 20 questions. A suggested practice pass is at least 34/40. Questions 9–12, 15–20 must receive both points because they test essential cost, lifecycle, evidence and authorization distinctions. All practical denial decisions must be correct. Complete the guided activity and independent exercises, correcting errors and retesting with changed inputs. A safety-critical failure overrides the numerical score.

This lesson-level gate is an instructional suggestion, not a replacement for the module's later project acceptance criteria or final mastery assessment. No live resource creation, billing configuration, teardown, invoice audit or operational competence is demonstrated by paper exercises. Record any missing authorized evidence as deferred rather than manufacturing a result.

### 15.3 Revisit your initial explanation

Compare your opening two sentences with a correct explanation: a cloud resource requires independent technical, quota, capacity, ownership, financial and safety approval; its cost depends on the provider's billable meters, lifecycle and applicable commercial terms. Stopping an application or VM is not automatically the end of all costs. Ordinary alerts do not authorize spending and a cap does not eliminate all residual risk. Explain which parts of your original answer changed and why.

You have reached the end of the twelve theoretical lessons in Module 15. The next learning phase integrates virtualization, containerization and remote compute selection in a guided laboratory. It remains paper-first and zero-spend, with optional authorized observations only where the laboratory permits them. Record your conceptual readiness in the learning notebook and revisit weak areas before beginning the laboratory.

**Next scheduled file:** `Labs/README.md`.

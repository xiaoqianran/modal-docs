# Modal Pricing

Pay only for the compute you use, billed by the second, with nothing charged for idle time. Start with $30/month in free compute. All prices are in USD. Compute is billed per second of actual usage; hourly rates are shown for comparison. The interactive version of this page lives at https://modal.com/pricing.

## Plans

|  | Starter | Team | Enterprise |
| --- | --- | --- | --- |
| Monthly price | $0 + $30/m compute credits | $250 + $100/m compute credits | Custom compute |
| Number of seats | Up to 3 | Unlimited | Unlimited |
| Included compute | $30 / month | $100 / month | Custom |
| Included network egress | 1 TiB / month | 10 TiB / month | 100 TiB / month |
| Containers | 250 | 10,000 | Custom |
| GPU concurrency | 10 | 50 | Custom |
| Deployed apps | 200 | 1,000 | 1,000 |
| Log retention | 1 day | 30 days | Custom |
| Custom domains | No | Yes | Yes |
| Real-time metrics | Yes | Yes | Yes |
| Sharing and collaboration | Yes | Yes | Yes |
| Secrets | Unlimited | Unlimited | Unlimited |
| Custom images | Unlimited | Unlimited | Unlimited |
| Instant deploys | Unlimited | Unlimited | Unlimited |
| Cron jobs | 5 deployed crons | Unlimited | Unlimited |
| Deployment rollbacks | No | 3 versions | Custom |
| Environment-level budgets | No | Yes | Yes |
| Distributed queue | Unlimited | Unlimited | Unlimited |
| Distributed dict | Unlimited | Unlimited | Unlimited |
| Region selection | 1.15 - 1.75x base prices | 1.15 - 1.75x base prices | 1.15 - 1.75x base prices |
| Non-preemptible execution | 3x base prices | 3x base prices | 3x base prices |
| Cloud Marketplaces | No | No | Use committed spend on AWS and GCP |
| Support | Access to Modal Community Slack | Access to Modal Community Slack | + Support via private Slack<br>+ Embedded ML engineering services |
| SOC 2 compliance | Yes | Yes | Yes |
| HIPAA compatibility | No | No | Yes |
| Audit logs | Yes | Yes | Yes |
| Static IP proxy | No | Yes | Yes |
| RBAC | Yes | Yes | Yes |
| SSO | No | Yes | Yes |

## GPU

| GPU | Per hour | Per second |
| --- | --- | --- |
| Nvidia B300 | $8.99 | $0.002497 |
| Nvidia B200 | $7.49 | $0.002081 |
| Nvidia H200 SXM | $4.99 | $0.001386 |
| Nvidia H100 SXM5 | $4.29 | $0.001192 |
| Nvidia RTX PRO 6000 | $3.39 | $0.000942 |
| Nvidia A100, 80 GB | $2.69 | $0.000747 |
| Nvidia A100, 40 GB | $2.19 | $0.000608 |
| Nvidia L40S | $1.99 | $0.000553 |
| Nvidia A10 | $0.99 | $0.000275 |
| Nvidia L4 | $0.74 | $0.000206 |
| Nvidia T4 | $0.54 | $0.000150 |

## Functions

| Resource | Unit | Per hour | Per second | Notes |
| --- | --- | --- | --- | --- |
| CPU | physical core (2 vCPU equivalent) | $0.0473 | $0.0000131 | Minimum of 0.125 cores per container |
| Memory | GiB | $0.0080 | $0.00000222 | Minimum of 128 MiB per container |

- Volumes: $0.09 / GiB / month, with 1 TiB / month free.
- Network egress: $0.04 / GiB beyond the amount included in the plan.

## Sandboxes

Sandboxes are billed on active CPU and memory and can burst above their reservation.

| Resource | Unit | Per hour | Per second | Fixed-billing equivalent per hour | Notes |
| --- | --- | --- | --- | --- | --- |
| CPU | physical core | $0.1419 | $0.00003942 | $0.05 | Minimum of 0.125 cores per Sandbox |
| Memory | GiB | $0.024 | $0.00000667 | $0.018 | Minimum of 128 MiB per Sandbox |

A default-sized Sandbox costs $0.0207/hour on average and can burst to 4 cores and 8 GiB reliably.

## Model APIs

Billed per million tokens, from the first request; included compute credits do not apply.

| Model | Prompt | Cached prompt | Completion |
| --- | --- | --- | --- |
| [DeepSeek V4.1 Flash](https://modal.com/library/deepseek/deepseek-v4-1-flash) | $0.30 | $0.03 | $1.20 |
| [DeepSeek V4.1 Flash 1017](https://modal.com/library/deepseek/deepseek-v4-1-flash-1017) | $0.25 | $0.005 | $1.00 |
| [DeepSeek V4.1 Flash 1017 EU](https://modal.com/library/deepseek/deepseek-v4-1-flash-1017-eu) | $0.375 | $0.0075 | $1.50 |
| [DeepSeek V4.1 Flash 1017 Fast](https://modal.com/library/deepseek/deepseek-v4-1-flash-1017-fast) | $0.50 | $0.01 | $2.00 |
| [DeepSeek V4.1 Flash 1214](https://modal.com/library/deepseek/deepseek-v4-1-flash-1214) | $0.25 | $0.005 | $1.00 |
| [DeepSeek V4.1 Flash 1214 EU](https://modal.com/library/deepseek/deepseek-v4-1-flash-1214-eu) | $0.375 | $0.0075 | $1.50 |
| [DeepSeek V4.1 Flash 1214 Fast](https://modal.com/library/deepseek/deepseek-v4-1-flash-1214-fast) | $0.50 | $0.01 | $2.00 |
| [GLM 5.3](https://modal.com/library/zai/glm-5-3) | $1.40 | $0.26 | $4.40 |
| [GLM 5.3 Flash](https://modal.com/library/zai/glm-5-3-flash) | $0.45 | $0.09 | $1.50 |
| [GLM 5.3 Flash NVFP4](https://modal.com/library/zai/glm-5-3-flash-nvfp4) | $0.15 | $0.03 | $0.50 |
| [GLM 5.4](https://modal.com/library/zai/glm-5-4) | $1.40 | $0.26 | $4.40 |
| [Inkling 2 Small](https://modal.com/library/thinking-machines/inkling-2-small) | $0.30 | $0.03 | $1.00 |
| [Inkling NVFP4](https://modal.com/library/thinking-machines/inkling) | $1.20 | $0.27 | $5.00 |
| [Kimi K3](https://modal.com/library/moonshot/kimi-k3) | $3.00 | $0.30 | $15.00 |
| [Kimi K3.1 Pro](https://modal.com/library/moonshot/kimi-k3-1-pro) | $2.00 | $0.20 | $10.00 |
| [Kimi K3.2 Flash](https://modal.com/library/moonshot/kimi-k3-2-flash) | $0.30 | $0.006 | $1.20 |
| [MiniMax M4](https://modal.com/library/minimax/minimax-m4) | $0.80 | $0.05 | $3.10 |
| [Muse Spark Open](https://modal.com/library/meta/muse-spark-open) | $1.25 | $0.15 | $4.25 |
| [Qwen3.8-Max](https://modal.com/library/qwen/qwen3-8-max) | $2.00 | $0.25 | $6.00 |
| [Qwen3.8-Max VL](https://modal.com/library/qwen/qwen3-8-max-vl) | $2.00 | $0.25 | $6.00 |
| [Qwen4 35B A3B](https://modal.com/library/qwen/qwen4-35b-a3b) | $0.06 | $0.003 | $0.36 |

## Why serverless?

Modal is serverless, which means that we instantly autoscale up and down for you based on request volume. For spiky or unpredictable workloads, we are more cost-effective than fixed on-demand/reserved compute.

|  | Cost per day | Calculation | Difference |
| --- | --- | --- | --- |
| Traditional cloud | $5,400 | 75 GPUs × 24 hrs × $3 / GPU-hr |  |
| Modal serverless cloud | $4,740 | Avg 50 GPUs × 24 hrs × $3.95 / GPU-hr | 12% lower cost |

## Credit programs

- [Credit grants for startups](https://modal.com/startups): Early-stage startups can get free compute credits on Modal.
- [Credit grants for academics](https://modal.com/academics): Graduate students, labs, and researchers can get up to $10k free compute credits on Modal.
- [Use committed spend on Modal](https://portal.usepylon.com/modal/forms/contact-us): Transact through the AWS and GCP marketplace to use committed spend on Modal.

## Frequently asked questions

### What counts as billable time?

Modal bills you during application load time and during the time your container is processing inputs. By default, we keep containers alive for 60 seconds after the last inputs before we shut them down, which we also bill for. However, this timeout length is configurable. Once your application has scaled down to zero containers you no longer get charged.

### How are CPU and memory usage metered?

Modal offers active CPU billing and active memory billing. Modal continuously records CPU and memory consumption, tracking CPU usage in terms of fractional physical cores, allowing for higher utilization compared to providers that set minimum thresholds for core charges. Note that each physical core is equivalent to 2 vCPUs as offered by AWS or GCP.

You'll be charged based on whichever is higher: the amount you [request](https://modal.com/docs/guide/resources) or the amount you actually use. Each container has a minimum request of 128 MiB of memory and 0.125 CPU cores, which you can increase if you need more resources.

### Why are Sandboxes and Functions billed at different CPU and memory rates?

Modal Sandboxes are priced at the rate of [non-preemptible Functions](https://modal.com/docs/guide/preemption#non-preemptible-functions).

Modal Functions are subject to preemption by default; while interruptions are rare, they can happen. CPU Sandboxes, on the other hand, are not subject to preemption. On Modal, a 3x multiplier is applied to the CPU and Memory list price for non-preemptible resources.

### How does serverless pricing differ from traditional on-demand pricing?

Modal's serverless pricing can't be directly compared to traditional on-demand or spot instance pricing.

Traditional cloud compute doesn't have instant spin-up times. You might spend 10+ minutes provisioning an instance and another 5 terminating it. You also have to commit to a minimum usage time per instance, usually between 1 minute and 1 hour. All this time is billable. In contrast, **Modal spins containers** up and down in 1-2 seconds. You don't commit to any minimum usage time per instance.

Even though our per-hour prices may sometimes appear higher, your overall costs are lower if your request volumes are spiky or unpredictable. Modal autoscales fast, so you pay for significantly less non-execution time versus traditional compute. You also save on cost by not having to over-provision compute to handle peak loads.

### What's an example of real-world CPU billing?

You schedule a job to run once a day for an hour. The job uses 50% of one CPU core and 256 MiB of memory.

This job will cost $0.02365/day for the CPU, and $0.00200/day for the memory, adding up to **$0.02565/day**, or **$0.77 over 30 days**.

### What's an example of real-world GPU billing?

You run stable diffusion on an A10G GPU. This will run for about 1.5 seconds to generate each image, while using 4 GiB RAM and 1 CPU.

This will cost approximately $0.000412/image in GPU charges, $0.000020/image in CPU charges, and $0.000013/image in memory charges, adding up to **$0.000446/image** in total charges, i.e., **$0.446 per 1,000 images**.

### How should I estimate the total cost of Modal Sandboxes?

Because Modal Sandboxes are billed based on active resources, you should estimate total cost differently than you would with other Sandbox providers who charge based on fixed reservations. For CPU, you can estimate by calculating: Sandbox duration × rate × average CPU cores used. For memory, you can estimate by calculating: Sandbox duration × rate × average GiB used.

It's important to use the average resource consumption instead of the peak because Modal Sandboxes are charged based on the max(request, usage). For most Modal Sandboxes, the guidance is to not request any resources, defaulting to a small reservation of 0.125 cores and 128 MiB of memory. Modal Sandboxes are designed to burst above their reservation as needed. Since Sandboxes typically have bursty resource consumption, the difference between peak usage and average usage can be significant. Calculating the price of Modal Sandboxes by using peak resource consumption will usually significantly overestimate the total cost.

### How are the Sandbox equivalent fixed billing rates calculated?

We aggregated peak-to-average ratios across our Sandbox customer base to understand how provisioned billing providers would have to price 4 CPU cores and 8 GiB of memory to provide an equivalent service to Modal. In a 31-hour sample of 39,220 Sandboxes, fixed capacity sized to each Sandbox's observed peak needed 14.3x the CPU-hours and 4.4x the RAM-hours actually used.

### Do I need to purchase credits?

Workspaces receive a free allotment of compute per month, but usage on the Starter and Team plans is pay-as-you-go and does not require pre-purchasing compute or tokens. If you want to limit your monthly spend, you can [set a Workspace budget](https://modal.com/docs/guide/budgets#workspace-budgets).

### Can I add more than 3 team members on the starter plan?

The starter plan allows up to 3 users in a workspace. Upgrading to the team plan unlocks an unlimited number of seats.

### What kinds of applications can I deploy using Modal?

You can deploy any application that can be containerized, using Python. Modal is especially well-suited for compute-intensive workloads that benefit from horizontal scaling. This includes ML inference at scale, model training & fine-tuning, data pipelines, numerical & scientific computing, compute-heavy job queues, and much more.

### Can I use my AWS, GCP, or Azure credits on Modal?

At the moment, credits from AWS, GCP, or Azure cannot be applied towards your Modal usage.

### What does my included usage cover?

Included usage applies to compute: Functions and Sandboxes, billed by the second for CPU, memory, and GPU time. Volumes include up to 1 TiB free.

It does not apply to Model APIs, which are billed per token rather than per second. Token usage is always billed, starting from your first request. To cap out-of-pocket charges, see [spend limits](https://modal.com/docs/guide/budgets#spend-limits).

### I'm on the Starter plan. Why am I being charged?

Starter has no monthly fee and includes $30 of compute (GPUs, CPUs, Memory) per month. You're billed when you exceed that, or when you use something the included compute doesn't cover.

Free usage of Model APIs is not part of the Starter plan. Tokens are billed from your first request, so they will appear on your invoice even if you haven't used your full $30 of included compute. This took effect September 1, 2026.

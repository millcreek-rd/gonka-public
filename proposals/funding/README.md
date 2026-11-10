## Summary

This proposal is to cover two months of work on the Gonka network by MillCreek R\&D, Inc., a company founded by Gonka contributors Gleb Morgachev and Anastasia Matveeva. The work includes engineering, technical review, technical marketing, and network support. The fee is 866,000 USDT, paid from the community pool to MillCreek in a single transfer. The full scope of work and the terms are in the proposal metadata.

## Overview

This proposal requests a one-time transfer of 866,000 USDT from the Gonka community pool to MillCreek R\&D, Inc., a Delaware corporation (“MillCreek”), as a fixed fee for two months of engineering, technical review, technical marketing, and network support services for the Gonka network, as described under “Scope of Work” below. The services cover the period from November 9, 2026 through January 8, 2027 (the “Service Period”).

- **Recipient**: MillCreek R\&D, Inc., a Delaware corporation  
- **Recipient address**: gonka18vmr86x9pjmldpckswsfc6lpvapm6u7zm47cn2 — an address controlled solely by MillCreek  
- **Amount**: 866,000 USDT  
- **Payment**: a single transfer of the full amount when this proposal is executed  
- **Service Period**: November 9, 2026 – January 8, 2027

### Scope of work

*Items below marked as depending on “additional engineering resources” depend on contributors and resources beyond those funded by this proposal (for example, bounty teams and other community-funded teams). MillCreek will work toward those items but does not commit to completing them within the Service Period.*

### **Inference Quality**

The long-term goal is to achieve 90%+ performance compared to direct vLLM deployment on the same hardware. Metrics are TTFT and throughput. The main focus during the Service Period is to remove limitations to achieve that by:

* Decode-based PoC rollout (mainnet). This change makes PoC benchmark both prefill and decode phases of inference, which leads to more direct alignment between a host's weight and the amount of inference it can serve. It also addresses issues with relative weights between different hardware generations.  
* Full enforcement of devshard settlement and counting full statistics of unfinished or invalid inferences for host rewards, aiming for 100% devshard coverage and \<5% false positive rate *(the timeline to reach full coverage and the achieved false positive rate depend on additional engineering resources).*  
* Increase KV / prefix cache usage by routing requests to the host with the highest probability of having the prefix in cache (estimated 30%+ growth in average cache usage),  with protocol enforcement of maintaining cache size planned for a later period *(release timeline and achieved cache utilization depend on additional engineering resources).*

In addition to utilization work:

* Extending LLM support to the image-to-text domain *(rollout depends on additional engineering resources).*  
* Continuous rollout of new open-source models as they appear, along with deprecating outdated or low-demand models to balance network capacity.

### **Training**

Rollout of mainnet primitives for GPU allocation to enable external R\&D teams to run training experiments. The Service Period covers only resource allocation via explicit governance-approved quotas and basic onboarding cases, not the training protocol or training itself.

*Host deployment automation, scaling to larger experiments, and real runs with R\&D teams depend on additional engineering resources.*

### **Mainnet Security**

* Reputation-gated weight for consensus, governance, and BLS. New hosts do not receive weight immediately in their first epoch, requiring proven history before participating in network consensus.  
* Security improvements for the core protocol and bridges.

### **Maintenance & Incident Response**

* Responding to network attacks and critical incidents by investigating them, developing and proposing fixes, and coordinating with hosts.  
* Investigating and fixing discovered vulnerabilities and HackerOne reports.  
* Technical support for hosts on node issues.  
* Ongoing bug fixes and maintenance across core protocol services.

Responding to live attacks or critical vulnerabilities takes immediate priority and can delay other planned work by consuming available engineering resources.

### **Collaboration & Delivery**

External teams working on bounties collaborate on the tracks outlined above, but MillCreek recommends priorities, reviews technical decisions when asked to do so, and keeps quality control and delivery in its own priorities.

### **Technical Review of External Tracks**

A distinct part of MillCreek’s scope during the Service Period is technical review and advice for external teams working on parallel initiatives across the network. MillCreek recommends priorities, technical direction, and architecture, participates in scoping and verification, and provides technical reviews and audits of code and proposals submitted to the chain.

Key tracks include:  
\- Devshard development covering protocol security, availability, and scalability  
\- Gateway development focused on client routing and user experience  
\- High-availability host infrastructure without single-node points of failure  
\- Hardware testing, updated vLLM versions, and MLNode benchmarks  
\- Observability across different node components  
\- Domain research and technical audits for major ML changes

### ---

### 

### **Marketing & Growth**

The goal is to support 30–50% month-over-month growth in inference token volume by increasing awareness and adoption of Gonka. This is a target, not a guaranteed result. The main focus during the Service Period is:

* Market research and demand analysis to identify suitable models for the Gonka model portfolio and recommend which to include based on confirmed external demand.  
* Research into comparable AI infrastructure projects and ecosystems, tracking new features and initiatives to identify ideas and best practices relevant to Gonka.  
* Research into target audiences, inference use cases, and adoption barriers to identify promising customer segments and inform marketing and business development priorities.  
* Social media and content highlighting model launches and practical use cases, positioning Gonka as a source of affordable inference on popular models.  
* Community engagement through regular updates, Q\&A sessions, and collection of feedback from Gonka ecosystem participants.

**Network, Host & Broker Support**

The goal is to reduce operational friction for hosts and brokers and prevent avoidable inference failures. 

* Onboarding and ongoing operational support for hosts and brokers, including deployment, configuration, upgrades, and migrations.  
* Monitoring network, host and broker issues, triaging support requests, and coordinating incident communication and escalation to engineering.  
* Reducing integration and compatibility issues across hosts, brokers, and inference clients through joint testing and validation with External Test Lab.  
* Working with External Test Lab to investigate feedback from Gonka ecosystem participants, identify and reproduce bugs and operational issues, create development tasks, and validate fixes.  
* Maintaining deployment guides, troubleshooting documentation, and support automation to reduce recurring issues and manual support load.

**Not Included**  
MillCreek will not operate or control the Gonka network, hold administrative keys or unilateral upgrade authority, take custody of user or host funds, manage any treasury, or sell, list, or support the price of GNK. Software changes developed by MillCreek take effect only if adopted through Gonka governance and run by hosts.

**Terms of This Funding Request**  
**1\. Nature of the payment.** The 866,000 USDT is a fixed fee for the services described in this proposal. It is not a grant, donation, loan, or investment, and it is not paid in exchange for GNK, equity, or any other interest in MillCreek or the Gonka network. MillCreek does not issue, sell, or distribute GNK, and nothing in this proposal gives any host or GNK holder a right to profits or returns from MillCreek’s work.

**2\. Source of funds and acceptance.** The fee is paid from the Gonka community pool, an on-chain treasury that can be spent only through a governance vote. If this proposal passes, the vote and the resulting on-chain transfer constitute the Gonka network’s approval of these terms, and MillCreek’s receipt of the transfer constitutes its agreement to provide the services on these terms. The transfer of the amount above to the recipient address above is payment in full for the Service Period.

**3\. No escrow or refund.** The fee is paid upfront in full and is not subject to escrow, vesting, or clawback. 

**4\. Use of funds.** MillCreek will use the fee to pay the costs of providing the services, including compensation of its employees and contractors, servers and infrastructure, software and third-party services, and administrative, legal, accounting, and tax costs. **5\. Independent service provider.** MillCreek is an independent service provider. It is not an employee, agent, or representative of the Gonka network, the Gonka Foundation, or any host or GNK holder, has no authority to act on their behalf, and owes them no fiduciary duties. MillCreek does not control the Gonka protocol or network.

**6\. Open source.** Code MillCreek develops under this proposal will be contributed to the public Gonka repositories under the open-source license that applies to those repositories.

**7\. No guarantees.** Timelines and targets in this proposal are good-faith plans, not guarantees. MillCreek may reprioritize work in response to security incidents, governance decisions, third-party dependencies, and network conditions. MillCreek will use commercially reasonable efforts to perform the services and, to the fullest extent permitted by law, is not liable for the operation of the network, the performance of any software, or the value of GNK or any other asset.

**8\. Compliance and taxes.** MillCreek will comply with applicable laws, including sanctions and anti-money-laundering laws, in receiving and using the fee, and is responsible for any taxes due on it.


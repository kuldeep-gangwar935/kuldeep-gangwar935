
👨‍💻 About Me

"I don't just deploy to the cloud. I design platforms that are secure, governed, cost-aware and self-healing from day one."

I'm Kuldeep, a DevSecOps & Cloud Engineer with 3 years of hands-on experience building Azure landing zones, automating infrastructure with Terraform, and wiring security into every stage of the delivery pipeline.

I think like an architect and execute like an engineer: I ask "what is the business problem?" before I ask "which tool?".

yaml
name:        Kuldeep Gangwar
role:        DevSecOps Engineer  →  Cloud / DevSecOps Architect (in progress)
experience:  3 years
cloud:       Microsoft Azure (primary)
superpower:  Turning messy, manual infrastructure into secure, automated, auditable code
currently:   Building AI agents that triage incidents and review IaC
open_to:     Senior DevSecOps / Cloud Platform / Azure Architect roles
🧰 Tech Arsenal

☁️ Cloud & Platform

Show Image Show Image Show Image Show Image

🏗️ Infrastructure as Code & CI/CD

Show Image Show Image Show Image Show Image Show Image

🔐 DevSecOps & Security

Show Image Show Image Show Image Show Image Show Image

📊 Observability & Scripting

Show Image Show Image Show Image Show Image Show Image Show Image

🏛️ How I Design Cloud Platforms

I build on the Microsoft Cloud Adoption Framework (CAF) and a defense-in-depth model:

Layer	What I implement
🪪 Identity	Entra ID, Conditional Access, MFA, PIM (just-in-time access), Managed Identities
🌐 Network	Hub-and-Spoke, Azure Firewall, UDRs, NSG/ASG micro-segmentation, Private Endpoints + Private DNS
📜 Governance	Management Group hierarchy, Azure Policy initiatives (CIS / MCSB), Defender secure score
💻 Compute	Defender for Servers, CMK disk encryption, automated patching, VMSS across zones
💾 Resilience	LRS / ZRS / GRS strategy, Azure Backup, Site Recovery, defined RTO / RPO
💰 FinOps	Rightsizing, Reservations / Savings Plans, auto start-stop, log-ingestion tuning
🌐 Reference architecture: Enterprise Hub-and-Spoke (click to expand)
🗂️ Reference architecture: Management Group & Subscription hierarchy
🔐 My DevSecOps Pipeline: Security Shifted Left

Every change to infrastructure goes through the same automated, auditable gate:

📝 Commit PR + 2 reviewers
🧹 Validate fmt · tflint
🔍 Secrets Scan Gitleaks
🛡️ IaC / Vuln Scan Checkov · Trivy
💲 Cost Check Infracost
📋 Plan Artifact
✅ Manual Approval UAT / Prod
🚀 Apply Locked remote state
🔁 Nightly Drift Detection

Principles I follow

🔒 Remote state in a private Storage Account with blob-lease locking, encrypted, accessed only via least-privilege Managed Identity
🧩 Reusable Terraform modules with strict semantic versioning
🌿 Trunk-based development with branch protection, CODEOWNERS, no direct push to main
🚨 Drift detection using scheduled terraform plan -detailed-exitcode
🔁 Rollback plans designed before deployment, not after the incident
🚚 Cloud Migration: My Playbook
🔎 Discovery Inventory & dependencies
📐 Assessment Compatibility & TCO
🏗️ Readiness Landing zone
⚡ Cutover Sync · DNS · Validate
🛟 Hypercare 2–4 week war room

Key habits: IP/CIDR overlap assessment up front · Azure Migrate discovery and dependency mapping · low DNS TTL before cutover · rollback criteria agreed in advance · structured hypercare with runbooks and handover.

🤖 Agentic AI: My Next Frontier

I'm applying AI agents to the day-to-day problems DevSecOps teams actually have. The goal is agents that assist engineers, with a human always approving risky actions.

approved
rejected
🚨 Alert / PR
🧠 LLM Agent (reasoning loop)
🔧 Tools Azure CLI · KQL · Terraform plan · Docs
👤 Human approval
✅ Remediate / Comment
📝 Feedback
🧪 Experiment	💡 Idea	📌 Status
IaC Review Agent	Reads a Terraform plan and Checkov output, then explains risk in plain English on the PR	🔨 Building
Incident Triage Agent	Takes an alert, runs KQL against Log Analytics, and proposes a probable root cause	🧭 Exploring
FinOps Agent	Finds idle disks, IPs and oversized VMs, then drafts a savings report	🧭 Exploring
MCP Tool Servers	Safe, scoped tools that let agents talk to cloud and DevOps systems	📚 Learning

🧠 Design rules I use for agents: least-privilege identity · read-only by default · human-in-the-loop for changes · every action logged and auditable.

<!-- Edit the Status column to match what is TRUE today. Link real repos once they exist. -->
🏆 Impact Snapshot
<!-- Replace [EDIT] with REAL numbers from your work. Delete rows you cannot defend in an interview. -->
📈 Metric	Result
☁️ Workloads migrated / onboarded to Azure	[EDIT]+
💰 Cloud cost reduced via FinOps	[EDIT]%
⏱️ Deployment time reduced with pipelines	[EDIT]%
🛡️ Security findings fixed or prevented pre-merge	[EDIT]+
🌍 Environments managed (Dev / UAT / Prod)	[EDIT]
📌 Featured Projects
<!-- Pin your best 6 repos on GitHub and describe them here -->
Project	What it does	Stack
🏗️ azure-landing-zone-terraform	Production-style landing zone: management groups, policies, hub-spoke network	Terraform Azure
🔐 devsecops-pipeline-templates	Reusable YAML pipelines with secrets, IaC and image scanning	Azure DevOps GitHub Actions Checkov Trivy
💸 finops-automation	Scripts that find waste and auto start/stop non-prod	Python Azure CLI
🤖 iac-review-agent	AI agent that reviews Terraform plans	Python LLM Agents
📖 architecture-decision-records	ADRs and reference architectures I have designed	Docs Mermaid
🎓 Certifications & Learning
<!-- Only list what you actually hold; mark the rest as "In progress" -->

Show Image Show Image Show Image Show Image Show Image

<!-- Change the status of each badge to match reality, or delete it -->
🧭 Beyond Code: How I Work
🤝 Leadership mindset: I run KT sessions, review IaC/PRs and mentor juniors
📝 Documentation first: SOPs, runbooks, ADRs and post-mortems are part of "done"
📊 Business-aware: I tie every technical decision to cost, risk and delivery speed
🧾 Vendor / delivery governance: comfortable with SOW, RACI and acceptance criteria
📊 GitHub Stats

Show Image Show Image

Show Image

Show Image

📫 Let's Build Something Secure

I'm open to Senior DevSecOps, Azure Cloud Platform and Cloud Architect roles and to collaborations on DevSecOps + Agentic AI.

LinkedIn Email

"Automate everything. Secure by default. Document the rest." 🚀
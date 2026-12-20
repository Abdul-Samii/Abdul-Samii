# Abdul Sami

**Cloud & DevOps Engineer** · Paris, France  
[LinkedIn](https://www.linkedin.com/in/absami/) · [Engineering blog](https://dev.to/sami-abd)

I’m finishing my master’s in Computer Science for Networks at Télécom SudParis. I’m looking for a **six-month internship in Cloud, DevOps or SRE starting in March 2027**.

## Experience

**Crossnode** · DevOps & Cloud Engineer (Contract)  
*Jul 2025 – Jul 2026 · Tallinn, Estonia (Remote)*  
I used Terraform to set up compute, storage and access controls across two AWS environments and helped developers troubleshoot Jenkins deployments.

**Upwork** · Freelance Cloud & DevOps Engineer (Top Rated Plus)  
*May 2024 – Dec 2025 · Remote*  
I helped 10+ clients build and deploy software, including a government licensing platform built with Go and hosted on AWS.

**JuiceMind** · DevOps Engineer  
*Aug 2024 – Apr 2025 · United States (Remote)*  
I managed AWS infrastructure for a quiz platform and integrated the OpenAI API into its Python backend to automate grading.

**Devsinc** · Software Engineer  
*Aug 2023 – May 2024 · Islamabad, Pakistan*  
I automated Kubernetes deployments with Jenkins and built Grafana dashboards to track performance and availability across 500+ services.

**Devsinc** · Associate Software Engineer  
*Aug 2022 – Aug 2023 · Islamabad, Pakistan*  
I diagnosed connectivity issues between backend services and replaced manual credential handling with AWS IAM roles and Secrets Manager.

## Selected work

**[Project Zero](https://github.com/Abdul-Samii/project-zero) · Ticket booking on 1 vCPU and 1 GiB of RAM**  
I wanted to see whether people could still browse tickets while everyone else was booking. In one local test, only 0.71% of reads completed during a booking spike. With a separate connection pool for reads, 99.30% completed.

**[Live quiz](https://dev.to/sami-abd/designing-a-live-quiz-for-5000-concurrent-websocket-connections-52nd) · 5,000 WebSocket connections**  
I simulated 100 classrooms answering at once. The server could tell a student “Submitted” before the database committed the answer. I wrote about how I’d fix that and handle retries after a disconnect.

**[CloudLeak](https://github.com/Abdul-Samii/cloudleak) · Read-only AWS cost scanner**  
I’m building a CLI that flags unattached EBS volumes and unassociated Elastic IP addresses. It estimates how much they could cost each month and shows why each resource was flagged, so you can review it before deciding what to keep.

## Writing

- [How we reduced AWS costs on a SaaS project](https://dev.to/sami-abd/we-cut-aws-costs-by-about-20-on-a-saas-project-2emo)
- [Cutting deployment failures with Jenkins and Kubernetes](https://dev.to/sami-abd/cutting-deployment-failures-with-jenkins-and-kubernetes-4ohl)
- [What it would cost to move six VMs to AWS](https://dev.to/sami-abd/from-six-on-premises-vms-to-aws-with-an-estimated-25-cut-in-infrastructure-costs-2mn7)

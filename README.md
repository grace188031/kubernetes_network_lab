# Two-site Kubernetes and BGP lab

This is my home lab for Kubernetes and networking: two sites with BGP routing between them, and a link into AWS. For now it all runs as virtual machines on one laptop. Later I want to move it onto a bare-metal Kubernetes cluster at home, and the repo is set up so the same code carries over.

Status: still planning (Phase 0). The aim behind it is an SRE or DevOps role that uses my network engineering background. Sections marked *pending* get filled in as I finish each phase. My working notes, written as I build, are in [Lab_notes.md](Lab_notes.md).

## Why I built this

Currently, I am running a site on AWS using the following:
- EC2 with NGINX  - served as reverse proxy for running my sites
- Docker for running NGINX
- PostgreSQL
- S3 for storage
- MongoDB - non-relational database for my content

I want to be able to host it on my own platform at home, with AWS still connected to it. That takes more than one Kubernetes node. The website needs an address that the rest of my network can reach, so the cluster advertises it to my router over BGP. It needs a second site to fail over to, a database that's replicated and backed up, monitoring that tells me when something breaks, and a private link back to AWS.

This lab is where I build that platform on virtual machines and test how it behaves when a node, a link or a whole site fails, before the live site depends on it. Once it works, the same setup moves onto physical machines at home.

## Use cases
 
This is what the platform has to do for that website. The lab is built around this list.
 
| # | Use case | What it looks like here | Phase |
|---|---|---|---|
| 1 | Host my website on my own cluster | The same stack it uses on AWS today, NGINX, PostgreSQL and MongoDB, running on k3s and deployed from Git | 1, 2 |
| 2 | Advertise a service to my own router over BGP | The cluster tells the edge router where the site's private address is, and the router filters what it accepts | 3 |
| 3 | Know when something is wrong | Dashboards and alerts for the website, databases, cluster and BGP sessions, plus a health check script | 3, 4 |
| 4 | Keep the data safe | A database replica, scheduled backups to S3, and a restore I have tested | 4 |
| 5 | Keep home and AWS connected | An AWS VPC reached over an IPsec tunnel, with routes exchanged by BGP, all created by Terraform | 5 |
| 6 | Survive losing a site | Two sites advertise the same address; when Site 1 goes away, traffic moves to Site 2 | 6 |
| 7 | Make changes without causing an outage | Every change runs in staging before it reaches production. Upgrades, router changes and rollbacks are rehearsed here first, with notes on what happened | 2, 7 |
| 8 | Filter attacks before they reach the site | Web application firewall rules at the ingress in the lab, and Akamai in front of a public test copy of the site | 5c |
 
## What the lab does and doesn't prove
 
It's worth being clear about the limits.
 
- BGP here is private. It runs between the cluster, my own routers and AWS over the VPN, using private addresses. It doesn't put the website on the internet, and it doesn't need a static IP.
- I don't have a static IP at home. The dynamic address from my provider rarely changes, but nothing here depends on it staying the same. Putting the website on the internet is a separate step (Phase 10) and uses a tunnel service that connects outward from home, so no static IP is needed for that either.
- Both sites are VMs on the same laptop. Failing a site here tests the routing and database steps, but if the laptop is off, everything is off. Two locations only become independent when one of them is somewhere else, and for me that's AWS.
- The website isn't published to the internet from the lab. Test clients inside the lab reach it through the WAN router.
- Akamai sits on the internet, so it protects things that are public. The Akamai test uses a small public copy of the site on EC2. The private lab sites are protected by firewall rules at their own ingress.
- Failover between my two sites uses BGP between my own routers. A home internet connection can't announce routes to the internet, so failover between home and AWS for the public site would be done with DNS or a CDN. That's Phase 10.
- The database at Site 2 is a copy of Site 1. Promoting it is a manual step, and the last few seconds of writes can be lost.
- Home has one internet line. A link failure in the lab is a link between my routers, not the line to the provider.
 
## How it's laid out
 
```mermaid
flowchart TB
    clients(["Test clients<br/>and browser"])
    users(["Internet users"])
    akamai["Akamai edge<br/>WAF and CDN<br/>optional"]
    repo["GitHub<br/>repos, Actions, image registry"]
 
    wan["WAN router - FRR<br/>AS 65000, simulated provider"]
 
    subgraph site1["Site 1 - primary - AS 65001"]
        edge1["Edge router - FRR<br/>IPsec and BGP"]
        subgraph k1["k3s cluster, 3 nodes, Calico"]
            ing1["Ingress, TLS and WAF rules<br/>service IP advertised by BGP"]
            app1["Website on NGINX<br/>production"]
            db1[("PostgreSQL<br/>primary")]
            mongo1[("MongoDB")]
            stg1["Staging<br/>website and small database"]
            ops1["Argo CD, monitoring,<br/>replicated storage"]
        end
    end
 
    subgraph site2["Site 2 - standby - AS 65002"]
        edge2["Edge router - FRR"]
        subgraph k2["k3s cluster, 3 nodes, Calico"]
            ing2["Ingress, TLS and WAF rules<br/>same service IP"]
            app2["Website on NGINX<br/>production"]
            db2[("PostgreSQL<br/>replica")]
            ops2["Metric and log agents<br/>no Argo CD or Prometheus here"]
        end
    end
 
    subgraph aws["AWS - built with Terraform - AS 64512"]
        vpngw["Virtual private gateway"]
        vnet["VPC<br/>test EC2 instance"]
        s3[("S3 bucket<br/>database backups")]
        pub["Public test copy of the site<br/>on EC2"]
    end
 
    gpu["GPU node on WSL2<br/>optional, later"]
 
    clients --> wan
    wan <-- "eBGP + BFD" --> edge1
    wan <-- "eBGP + BFD" --> edge2
    edge1 <-- "BGP: service routes" --> ing1
    edge2 <-- "BGP: service routes" --> ing2
    edge1 <-- "IPsec tunnel + BGP" --> vpngw
    vpngw --- vnet
    users --> akamai
    akamai -- "only Akamai may reach the origin" --> pub
    ing1 --> app1
    ing1 -. "staging hostname" .-> stg1
    app1 --> db1
    app1 --> mongo1
    ing2 --> app2
    app2 --> db2
    db1 -. "replication" .-> db2
    db1 -. "backups over HTTPS" .-> s3
    repo -- "GitOps" --> ops1
    ops1 -- "deploys to and monitors" --> ops2
    app1 -.-> gpu
 
    classDef planned stroke-dasharray: 5 5
    class gpu,akamai,pub planned
```
 
Site 1 is the primary and normally takes all the traffic. Site 2 is the standby. Both advertise the same service address to a WAN router that plays the part of the provider, and that router picks a site based on what each one advertises.
 
AWS is a third location. The lab's VPC and VPN only exist while I'm working on them, because Terraform creates them at the start of a session and destroys them at the end.
 
The dashed boxes are optional. The same diagram is in [ARCHITECTURE.md](ARCHITECTURE.md).
 
## What it runs on
 
| VMs | Count | Size each | Memory |
|---|---|---|---|
| Site 1 nodes (Ubuntu Server, k3s) | 3 | 4 vCPU, 8GB | 24GB |
| Site 2 nodes (Ubuntu Server, k3s) | 3 | 2 vCPU, 4GB (6GB if needed) | 12GB |
| Routers (FRR on Linux): WAN, Site 1 edge, Site 2 edge | 3 | 1 vCPU, 1GB | 3GB |
| Total | 9 | | 39GB |
 
The host is an ASUS ROG Zephyrus M16 with 64GB of RAM, running Windows. The VMs run under VMware Workstation Pro, which is free and works on any edition of Windows. I do the admin work from Ubuntu on WSL2: Ansible, Terraform, kubectl, Git and Python.
 
Site 2 doesn't exist until Phase 6, so for most of the project the lab uses less than half the laptop's memory. Site 2 is kept light: it runs the website, the database replica and the agents that send metrics and logs. Argo CD, Prometheus and Grafana run only at Site 1 and look after both sites.
 
Staging doesn't need its own machines. It is a second namespace on the Site 1 cluster with one website pod and one small database, about 1GB in all. Site 2 runs production only.
 
## IP and AS plan
 
Proposed for now. I'll confirm it in Phase 0.
 
| | Site 1 | Site 2 | AWS |
|---|---|---|---|
| Edge router AS number | 65001 | 65002 | 64512 (Amazon default) |
| Cluster AS number (Calico) | 65011 | 65012 | n/a |
| Node or workload subnet | 10.1.0.0/24 | 10.2.0.0/24 | 10.3.0.0/16 |
| Pod network | 10.11.0.0/16 | 10.12.0.0/16 | n/a |
| Link to WAN router (AS 65000) | 10.0.1.0/30 | 10.0.2.0/30 | n/a |
| Shared service prefix | 10.100.0.0/24 | 10.100.0.0/24 | n/a |
| Site-only service prefix | 10.101.0.0/24 | 10.102.0.0/24 | n/a |
 
The shared prefix is for the website, which both sites serve. Anything that belongs to one site, such as the database address that Site 2 replicates from, gets an address from that site's own prefix.
 
Calico defaults to AS 64512, which is also Amazon's default. If I left it, the clusters would drop the routes coming from AWS, so each cluster gets its own number.
 
## Tools
 
| For | Tool | Why I picked it |
|---|---|---|
| Kubernetes | k3s | Standard Kubernetes in a small package, and the same install will work on physical machines later |
| Cluster networking | Calico | It can peer with a router over BGP, so the cluster can advertise its own service addresses to my router |
| Routing | FRR | Free, widely used, and it speaks BGP and BFD |
| Configuring nodes and routers | Ansible | One tool for the Linux hosts, the clusters and the routers |
| Cloud infrastructure | Terraform on AWS | Builds the VPC and site-to-site VPN, and tears them down again |
| Cloud link | IPsec site-to-site VPN (strongSwan) with BGP (FRR) | The usual way to join an on-premises network to a cloud one |
| Code and pull requests | GitHub | Two repos: this one for the platform, and `website` for the site's code |
| Pipeline | GitHub Actions | Builds and tests the website image and the health check, and checks the docs. Images go to GitHub Container Registry. Jobs run on GitHub's own runners |
| Deployment | Argo CD with Kustomize | Whatever is in Git is what runs on the cluster. Staging and production are two folders on one branch |
| Scripting | Python | The health check for BGP sessions, routes and nodes |
| Tickets | Jira | Every change starts as a ticket, and failure drills are logged as incidents |
| Web server | NGINX | Hosts the website, and it's what most production sites already run |
| Ingress and TLS | Traefik (comes with k3s) and cert-manager | Sends traffic to NGINX, with certificates from a private CA |
| Web application firewall (optional) | Coraza with the OWASP Core Rule Set at the ingress, and Akamai App & API Protector at the edge | The same attack requests tested at both layers |
| Cache (optional) | Valkey or Redis | Sessions and cached pages, one small instance per environment |
| Volumes | Longhorn | Keeps copies of each database volume on more than one node |
| Backups and files | An S3 bucket, created with Terraform | Database backups go there over HTTPS, and restoring one into staging proves they work |
| Databases | PostgreSQL with the CloudNativePG operator, and MongoDB | PostgreSQL gets a primary, replica, failover and backups to S3. MongoDB is here because the live site uses it |
| Monitoring | Prometheus, Grafana, Loki | Metrics, dashboards, logs, alerts and SLOs |
| Load testing | k6 | Shows what gives out first |
| Edge firewall (stretch) | FortiGate VM | Swaps in for one FRR edge to add firewall policy |
| GPU (optional) | NVIDIA Container Toolkit and device plugin | Lets a pod ask for a GPU the same way it asks for memory |
 
I check each tool's current docs before I start the phase that uses it, and note the reason for the choice in `docs/decisions/`.
 
## Repo layout
 
```
.
├── README.md
├── ARCHITECTURE.md           # architecture diagram
├── Lab_notes.md              # my working notes from the build
├── docs/
│   ├── study/                # write-ups from the study weeks
│   ├── addressing.md         # subnets, AS numbers, prefixes
│   ├── decisions/            # one short note per significant choice
│   └── drills/               # one note per failure drill
├── ansible/                  # hosts, k3s install, FRR and IPsec config
├── terraform/                # AWS VPC and site-to-site VPN
├── clusters/
│   ├── site1/                # Argo CD applications for Site 1
│   └── site2/                # Argo CD applications for Site 2
├── apps/
│   └── website/
│       ├── base/             # manifests shared by both environments
│       └── overlays/
│           ├── staging/      # one replica, small database
│           └── prod/         # two replicas, database with a replica
├── labs/                     # small BGP practice labs
├── tools/                    # Python health check and its tests
└── .github/workflows/        # pipeline
```
 
## Rebuilding from scratch
 
*Pending (Phase 2).* The commands that take empty VMs to a running site with the website deployed, and how long it takes.
 
## Health check
 
*Pending (Phase 3).* What the script checks, how to run it, and sample output from a healthy lab and a broken one.
 
## Failure drills
 
For each drill I write down what I expected, what happened, how long it took to recover, and what I changed afterwards.
 
| Drill | What I expect | Result | Notes |
|---|---|---|---|
| Kill one NGINX pod | The other replica keeps serving and Kubernetes starts a new one | *Pending* | *Pending* |
| Power off one node | The site stays up and pods move to the other nodes | *Pending* | *Pending* |
| Power off two nodes in a site | The control plane stops, but pods that are running keep running | *Pending* | *Pending* |
| Drop all BGP sessions between cluster and edge | Service routes are withdrawn and traffic moves to the other site | *Pending* | *Pending* |
| Cut the link from Site 1 edge to the WAN router | BFD notices and the WAN router switches to Site 2 | *Pending* | *Pending* |
| Take down the AWS tunnel | Cloud routes are withdrawn, and the health check and an alert both report it | *Pending* | *Pending* |
| Power off all of Site 1 | Site 2 answers straight away, but its database is read-only until I promote it | *Pending* | *Pending* |
| Prefix filter too strict, then too loose | Routes go missing, then routes I didn't intend are accepted | *Pending* | *Pending* |
| Deploy a bad release to staging | Staging breaks, production keeps serving the previous version | *Pending* | *Pending* |
| Deploy a bad release to production | Rolled back through Git | *Pending* | *Pending* |
| Send a request that looks like SQL injection | The firewall blocks it and logs which rule matched | *Pending* | *Pending* |
| Restore the database from backup | The production backup restores into the staging database and the data checks out | *Pending* | *Pending* |
 
## How I work on it
 
- Everything about the platform is in this repo. Docs are Markdown and diagrams are Mermaid, so they change in the same commit as the thing they describe.
- `main` is the only long-lived branch, and it's protected. Work happens on short branches, one per ticket, merged through a pull request once the checks pass.
- There is no staging branch and no production branch. Both environments are folders on `main`. A change lands in staging first, and promoting it is a pull request that updates the production folder.
- Images are tagged with the commit hash they were built from. Production gets the exact image staging tested.
- The website's own code and Dockerfile live in a separate repo, `website`. This repo holds the platform and what gets deployed.
- Work is tracked in Jira: one epic per phase, a change ticket for anything that touches production, and an incident ticket for each failure drill. The ticket key is in the branch name and the pull request title.
- When a phase is finished I tag a release, such as `v0.3.0` for Phase 3, and write short release notes.
- Decisions and drills get written up when they happen, not afterwards.
- The pipeline checks the docs on every push: Markdown style, broken links, and whether each diagram still renders.
 
### What's in this repo and what isn't
 
Everything needed to rebuild the lab is here: code, config, diagrams, decisions and drill write-ups. Secrets, Terraform state, my home IP address and account numbers are kept out, and the pipeline scans every push for them.
 
### How a change reaches production
 
```mermaid
flowchart TB
    a["I merge a change into main<br/>in the website repo"]
    b["GitHub Actions builds the image<br/>and tags it with the commit hash"]
    c["A pull request in homelab puts that tag<br/>in the staging folder"]
    d["Argo CD deploys it to staging"]
    e{"Smoke test passes<br/>and it looks right?"}
    f["Fix it with a new ticket and branch<br/>Production is untouched"]
    g["Promotion pull request puts the same tag<br/>in the production folder"]
    h["Argo CD deploys it to production"]
    i{"Any problem<br/>in production?"}
    j["Revert the promotion pull request<br/>Argo CD puts the previous version back"]
    k["Done. Close the change ticket"]
 
    a --> b --> c --> d --> e
    e -- "No" --> f
    f --> a
    e -- "Yes" --> g
    g --> h --> i
    i -- "Yes" --> j
    i -- "No" --> k
```
 
Staging and production are two folders on `main`. Argo CD keeps each environment matching its folder, so promoting a release is a pull request and rolling back is reverting it.
 
## Roadmap
 
Core:
 
- [ ] Phase 0: Get the laptop, repo and IP plan ready
- [ ] Phase 1: Build the Site 1 cluster by hand and host the website
- [ ] Phase 2: Automate the build, add the pipeline, deploy from Git to staging and production
- [ ] Phase 3: BGP between the cluster and the edge router, and the health check
- [ ] Phase 4: Databases, monitoring, SLOs, load testing, TLS, storage
- [ ] Phase 5: AWS link with Terraform, IPsec and BGP
- [ ] Phase 6: Second site, WAN router and failover
- [ ] Phase 7: Failure drills
 
Alongside, on the live AWS site:

- [ ] Run the live site with monitoring, automated deploys and Terraform

Later:
 
- [ ] Phase 5b: Transit Gateway with two VPCs (optional)
- [ ] Phase 5c: Web application firewall, at the ingress and at Akamai (optional)
- [ ] Phase 8: Give a workload a GPU (optional)
- [ ] Phase 9: Build the bare-metal Kubernetes cluster at home and move the lab onto it
- [ ] Phase 10: Publish the live site from home, with AWS as the fallback
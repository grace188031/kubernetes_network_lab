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

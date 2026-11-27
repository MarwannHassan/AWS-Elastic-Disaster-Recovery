<p align="center">
  <img src="images/banner.png" alt="AWS Elastic Disaster Recovery" width="100%">
</p>

# AWS Elastic Disaster Recovery

Cross-region disaster recovery on AWS using **AWS Elastic Disaster Recovery (DRS)**. A Node.js + PostgreSQL application runs on EC2 in **London (eu-west-2)** while DRS continuously replicates its disks to **N. Virginia (us-east-1)**. When the primary region fails, a recovery instance is launched in Virginia, keeps serving users and accepts new data, then reverse replication and a failback bring everything, including the new records, back to London.

## Architecture

<p align="center">
  <img src="images/architecture.png" alt="Architecture diagram" width="100%">
</p>

- **Normal operation:** users reach the app through the primary EC2 public IP. Nginx (port 80) proxies to the Node.js app (port 3000), which reads and writes a local PostgreSQL database. The AWS Replication Agent on the server streams every disk change to the DRS staging area in Virginia.
- **Failover:** the primary is stopped to simulate a regional disaster (and to prevent split-brain writes), then DRS launches a recovery EC2 in Virginia from the latest recovery point. The same OS, app and database come up with all records intact.
- **Failback:** reversed replication sends the changes written in Virginia back to London, and a failback launch rebuilds the primary there. No data written during the outage is lost.

> Traffic switching is manual in this exercise (a different public IP per instance). A production setup would front the app with Route 53 health checks or a load balancer.

## Documentation

The full write-up, with every step, verification test, troubleshooting table and cleanup procedure, is in [`docs/`](docs/):

- [AWS DRS Report (PDF)](docs/AWS-DRS-Report.pdf)
- [AWS DRS Report (Word)](docs/AWS-DRS-Report.docx)

## Table of Contents

- [Documentation](#documentation)
- [Overview](#overview)
- [AWS Services](#aws-services)
- [Prerequisites](#prerequisites)
- [Cost](#cost)
- [Guide](#guide)
  - [Phase 1 - Primary environment in London](#phase-1---primary-environment-in-london)
  - [Phase 2 - Application and database](#phase-2---application-and-database)
  - [Phase 3 - AWS DRS setup](#phase-3---aws-drs-setup)
  - [Phase 4 - Recovery launch settings](#phase-4---recovery-launch-settings)
  - [Phase 5 - Failover to Virginia](#phase-5---failover-to-virginia)
  - [Phase 6 - Reverse replication and failback](#phase-6---reverse-replication-and-failback)
- [Verification and Testing](#verification-and-testing)
- [Troubleshooting](#troubleshooting)
- [Cleanup](#cleanup)
- [Final Checklist](#final-checklist)
- [References](#references)

## Overview

The goal is a working regional disaster recovery setup, not just copying an EC2 between regions:

1. A web application with a database runs in the primary region.
2. AWS DRS replicates the server's disks continuously to a second region.
3. On disaster, a recovery instance takes over in the DR region and keeps accepting writes.
4. When the primary region is healthy again, the changes made during the outage are replicated back and operations return to the primary region.

**The application** is `GroupA1-DR-App`: a small employee dashboard (add and list employees) served by Nginx, backed by Node.js/Express and a local PostgreSQL database, all on one EC2 instance. Keeping app and database on the same server is deliberate: DRS protects the whole machine, OS, files, app and database together, which makes the recovery behavior easy to observe.

**Key terms**

| Term | Meaning |
| --- | --- |
| Source server | The original server being protected |
| Replication | Continuous copying of disk changes to the DR region |
| Staging area | The AWS resources DRS uses to receive and store replicated data |
| Recovery instance | The EC2 launched in the DR region from replicated data |
| Failover | Moving operations to the recovery site during a disaster |
| Reverse replication | Reversing the copy direction, DR region back to primary |
| Failback | Returning operations to the primary site after it recovers |

Failover and failback here are real DRS operations, not a generic rollback.

## AWS Services

| Service | Purpose | Why it is needed |
| --- | --- | --- |
| Amazon EC2 | Runs the Linux server | Hosts the app and the database |
| Amazon EBS | Server storage | DRS replicates the disk contents |
| AWS Elastic Disaster Recovery | Replication, recovery, failback | The core DR service |
| Amazon VPC | Networking | Subnets and security groups in both regions |
| AWS IAM | Permissions and roles | Lets DRS and Systems Manager do their jobs |
| AWS Systems Manager | EC2 management and agent install | Adds the server to DRS without manual SSH work |

**Deliberately not used:** RDS (the point is recovering the server and its database together), S3 (DRS manages its own replication storage), Route 53 (manual public-IP switch is enough here), VPC peering (DRS handles replication connectivity) and load balancers (single server).

## Prerequisites

- AWS personal account (pay-as-you-go) with permission to create EC2, VPC and IAM roles, and to initialize AWS DRS in both regions. First-time DRS initialization needs admin-level permissions or `AWSElasticDisasterRecoveryConsoleFullAccess` plus the additional required permissions.
- Regions: **London `eu-west-2`** (primary) and **N. Virginia `us-east-1`** (DR). Two different regions, because the goal is regional DR, not a move between availability zones.
- Ubuntu Server 24.04 LTS (64-bit x86), `t3.micro`, 20 GiB gp3 root volume.
- Software on the server: Nginx, Node.js + npm, PostgreSQL, and the AWS Replication Agent.
- Linux only.

**Naming convention**

| Resource | Name |
| --- | --- |
| Primary EC2 | `group-a1-dr-primary` |
| Primary security group | `group-a1-dr-primary-sg` |
| Recovery security group | `group-a1-dr-recovery-sg` |
| IAM role for the server | `group-a1-dr-ec2-role` |
| Application | `GroupA1-DR-App` |
| Database | `groupa1drdb` |
| Tags | `Project=group-a1`, `Environment=Primary` / `Environment=DR` |

> Wherever the guide shows `REPLACE_WITH_DB_PASSWORD`, use your own strong database password.

## Cost

AWS DRS is not free. At published pricing, DRS itself costs **$0.028 per server per hour**, plus the resources used for replication:

| Resource | Billed? |
| --- | --- |
| Primary EC2 and its EBS volume | Yes |
| AWS DRS (per protected server) | Yes |
| Replication servers and staging EBS volumes | Yes |
| EBS snapshots | Yes |
| Recovery EC2 | Yes, while running |
| Cross-region data transfer | May apply |
| IAM / VPC | Usually no separate charge |

Rough numbers for one server: 8 hours of DRS alone is about $0.22; leaving DRS running for a full month is about $20.44 in service fees before EC2, EBS, snapshots and data transfer. To keep cost down: one small instance, a tiny database, little test data, run the DR tests the same day, and never leave the recovery instance or the replication running after the exercise ends.

## Guide

Six phases, 32 steps. Each phase ends when its checkpoint holds.

### Phase 1 - Primary environment in London

**Step 1 - Select the London region.** Set the console region to Europe (London) `eu-west-2` before creating anything; EC2 and VPC are regional.

**Step 2 - Create the primary security group** `group-a1-dr-primary-sg` in the default VPC. Inbound: SSH (22) from My IP, HTTP (80) from `0.0.0.0/0`. Outbound: default allow-all. PostgreSQL (5432) is never exposed; the database accepts local connections only.

**Step 3 - Launch the primary EC2** `group-a1-dr-primary`: Ubuntu Server 24.04 LTS, `t3.micro`, new key pair `group-a1-dr-key` (.pem, stored safely), default VPC and subnet, auto-assign public IP enabled, the security group from Step 2, 20 GiB gp3 root volume, tags `Project=group-a1` and `Environment=Primary`. Expected: instance Running with status checks passing. This is the source server DRS will protect.

**Step 4 - Connect to the server** with EC2 Instance Connect, or over SSH:

```bash
ssh -i "C:\keys\group-a1-dr-key.pem" ubuntu@YOUR_PUBLIC_IP
```

Use the `ubuntu` user, not `ec2-user`.

### Phase 2 - Application and database

**Step 5 - Update Ubuntu and install software:**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx postgresql postgresql-contrib nodejs npm
node --version && npm --version && nginx -v && psql --version
```

**Step 6 - Create the PostgreSQL database:**

```bash
sudo -u postgres psql
```

```sql
CREATE USER groupa1user WITH PASSWORD 'REPLACE_WITH_DB_PASSWORD';
CREATE DATABASE groupa1drdb OWNER groupa1user;
\q
```

```bash
psql -h 127.0.0.1 -U groupa1user -d groupa1drdb
```

Expected: the `groupa1drdb=>` prompt. The database lives on the same server, so DRS replicates its files with the rest of the disk.

**Step 7 - Create the Node.js application** in `/opt/group-a1-dr-app`:

```bash
sudo mkdir -p /opt/group-a1-dr-app
sudo chown ubuntu:ubuntu /opt/group-a1-dr-app
cd /opt/group-a1-dr-app
npm init -y
npm install express pg
```

`server.js` is an Express app on `127.0.0.1:3000` with two routes: `GET /` renders the dashboard (region banner from the `DR_REGION` environment variable, an add-employee form, and the employees table) and `POST /employees` inserts a row. The connection pool points at `127.0.0.1:5432`, database `groupa1drdb`, user `groupa1user`. The full source is in the report. Then create the table and seed it:

```bash
PGPASSWORD='REPLACE_WITH_DB_PASSWORD' psql -h 127.0.0.1 -U groupa1user -d groupa1drdb -c "CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  department VARCHAR(100) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);"

PGPASSWORD='REPLACE_WITH_DB_PASSWORD' psql -h 127.0.0.1 -U groupa1user -d groupa1drdb -c "INSERT INTO employees (name, department) VALUES
  ('Ahmed', 'IT'),
  ('Mohamed', 'DevOps'),
  ('Sara', 'Cloud');"
```

Expected: `CREATE TABLE` and `INSERT 0 3`.

**Step 8 - Run the app as a systemd service** `/etc/systemd/system/group-a1-dr-app.service`:

```ini
[Unit]
Description=GroupA1 DR Node.js Application
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/group-a1-dr-app
Environment=DR_REGION=London-Primary
ExecStart=/usr/bin/node /opt/group-a1-dr-app/server.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable group-a1-dr-app
sudo systemctl start group-a1-dr-app
sudo systemctl status group-a1-dr-app
```

Expected: `Active: active (running)`.

**Step 9 - Configure Nginx** as a reverse proxy in `/etc/nginx/sites-available/group-a1-dr-app`:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/group-a1-dr-app /etc/nginx/sites-enabled/group-a1-dr-app
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx && sudo systemctl enable nginx
```

**Step 10 - Test the app in London.** Open `http://PRIMARY_PUBLIC_IP`, confirm the dashboard loads, and add an employee (`London-Test` / `Primary`). The new row must appear in the table. The source server has to be genuinely working before it is worth protecting.

### Phase 3 - AWS DRS setup

**Step 11 - Create the IAM role** `group-a1-dr-ec2-role` (trusted entity: AWS service, use case EC2) with policies `AmazonSSMManagedInstanceCore` and `AWSElasticDisasterRecoveryEC2InstancePolicy`. Temporary, secure credentials for the server; no access keys stored on it.

**Step 12 - Attach the role to the EC2**: EC2 > Instances > `group-a1-dr-primary` > Actions > Security > Modify IAM role > select the role > Update.

**Step 13 - Verify Systems Manager connectivity**: Systems Manager > Fleet Manager > Managed nodes (in London). The server should appear as a managed node, ping Online. Allow 2-5 minutes after attaching the role.

**Step 14 - Initialize AWS DRS in Virginia.** Switch to `us-east-1`, open AWS Elastic Disaster Recovery, choose **Set default replication settings**: default VPC and subnet for the staging area, default replication server type, default DRS security group, review launch settings and the EC2 launch template, then **Configure and initialize**. The staging area is what receives and stores the replicated data.

**Step 15 - Create the recovery security group** `group-a1-dr-recovery-sg` in Virginia (default VPC): HTTP (80) from `0.0.0.0/0`, SSH (22) from My IP, outbound allow-all. Security groups are regional; the London one does not exist in Virginia.

**Step 16 - Initialize AWS DRS in London too.** Same default initialization in `eu-west-2`. Failback needs DRS ready in the original region, and AWS recommends initializing both regions before a cross-region failback.

**Step 17 - Add the primary EC2 to DRS.** In London: EC2 > select the instance > Actions > **Add to AWS DRS** (if shown), target DR region Virginia, confirm the instance profile, install the replication agent via Systems Manager when offered. If the option is not shown, use the alternative: DRS console in Virginia > Source servers > Add source server, and follow the Linux agent wizard using the install command AWS itself shows (never a command generated for another region). Expected: `group-a1-dr-primary` appears under Source servers in Virginia.

**Step 18 - Watch the replication.** In DRS (Virginia) > Source servers, track the server until **Data replication status: Healthy** and **Recovery readiness: Ready**. States progress through Initial Sync, Continuous Data Replication, Healthy. The initial sync moves all existing data; after that only changes stream.

**Checkpoint:** primary EC2 running in London, app working, PostgreSQL seeded, source server visible in DRS Virginia, initial replication complete, DRS Healthy.

### Phase 4 - Recovery launch settings

**Step 19 - Configure launch settings** for the source server in Virginia: instance type `t3.micro`, default VPC and subnet, security group `group-a1-dr-recovery-sg`, public IP enabled, keep the DRS-generated IAM instance profile. This tells DRS where and how to launch the recovery instance.

**Step 20 - Confirm DR readiness** before any test: replication status, recovery readiness, launch settings and the last recovery point. If the server is not Ready, do not start a failover; fix the cause first.

### Phase 5 - Failover to Virginia

This phase simulates a real disaster in London.

> Stop the primary EC2 **before** writing anything on the recovery instance. Two servers writing independently to the same logical dataset is split-brain, and the failback data would conflict.

**Step 21 - Record pre-disaster data.** In the London app, add employees `Before-DR` (London) and `DR-Original` (Primary). These rows prove the database traveled with the server.

**Step 22 - Simulate the regional outage.** EC2 (London) > `group-a1-dr-primary` > Instance state > **Stop instance**. Do not terminate; the original server is needed for comparison. Expected: state Stopped.

**Step 23 - Launch recovery in Virginia.** DRS > Source servers > select the server > **Initiate recovery job** > choose **Recovery** (not Drill) > pick the latest suitable recovery point > review > Launch. Track it under Recovery jobs / Recovery instances.

**Step 24 - Verify the recovery EC2** in Virginia: instance Running, status checks passing, copy its public IPv4.

**Step 25 - Test the app in Virginia.** Open `http://VIRGINIA_PUBLIC_IP`. The dashboard should list all London records: Before-DR, DR-Original, Ahmed, Mohamed, Sara. This is the core proof that DRS moved the OS, the app and the database contents. If the dashboard still shows `London-Primary`, that is expected: the environment variable was replicated with the server (fixed in Step 27). If the app does not load, check the services:

```bash
sudo systemctl status postgresql
sudo systemctl status group-a1-dr-app
sudo systemctl status nginx
```

**Step 26 - Write new data in DR.** Add employees `Virginia-DR` (Disaster-Recovery) and `Failback-Test` (New-Primary). Virginia now holds old and new records, and proving these new rows return to London is the whole point of the failback.

### Phase 6 - Reverse replication and failback

**Step 27 - Switch the app identity to Virginia.** On the recovery instance, edit `/etc/systemd/system/group-a1-dr-app.service`: `Environment=DR_REGION=Virginia-DR`, then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart group-a1-dr-app
```

Expected: the dashboard shows `Server: Virginia-DR`.

**Step 28 - Start reversed replication.** DRS (Virginia) > Recovery instances > select the instance > **Start reversed replication**. DRS begins streaming the server's data from Virginia back to London, and a new source server appears under DRS in London. After a failover, Virginia is the active environment, so the copy direction must be reversed before going back. Note: reversed replication can transfer the full server again, takes time, and carries transfer and resource costs.

**Step 29 - Wait for reversed replication.** DRS (London) > Source servers: track the reversed source server until **Ready** (or **Ready with lag**, after reviewing the lag). Launching the failback before the latest changes arrive would lose data written in Virginia.

**Step 30 - Launch the failback.** DRS (London) > Source servers > select the reversed source server > Initiate recovery job > **Launch for failback** (where offered) > latest suitable recovery point > review launch settings > Launch. DRS builds a new EC2 in London from the data that came back.

**Step 31 - Verify the restored server in London.** EC2 (London): the failback instance Running, checks passing, public IP copied. Open the app: it must show the original records **plus** `Virginia-DR` and `Failback-Test`. That is the final proof that data written during the disaster returned to the primary region.

**Step 32 - Return the app to primary mode.** On the new London server, set `Environment=DR_REGION=London-Primary` in the service file, `daemon-reload`, restart the app. Expected: `Server: London-Primary`.

**DR lifecycle, complete:** primary in London > continuous replication to Virginia > failover to a Virginia recovery instance > reverse replication back > failback, London is primary again.

> To keep DRS protection after the failback, configure replication for the failback instance in the new direction (London as source, Virginia as target). Not required for one full cycle, but needed if the DR setup stays in place.

## Verification and Testing

| # | Test | Expected result |
| --- | --- | --- |
| 1 | Primary application | Dashboard loads in London and lists employees |
| 2 | Database persistence | Rows survive a refresh (`SELECT * FROM employees;`) |
| 3 | DRS replication | Source server present, replication Healthy, readiness Ready |
| 4 | Failover | London stopped, recovery EC2 running, app opens on the new IP |
| 5 | Database recovery | All pre-disaster employees visible in Virginia |
| 6 | New DR data | Records added in Virginia are stored |
| 7 | Reverse replication | Appears in DRS and reaches Ready |
| 8 | Failback | New London EC2 running, app opens, old and new records present |
| 9 | Final database check | `SELECT id, name, department FROM employees ORDER BY id;` on the failback server shows the Virginia records |
| 10 | Region verification | Original EC2 stopped, failback EC2 running in London, app and PostgreSQL working, new records present |

Test 9 passing is the strongest practical evidence of a successful cross-region DR and failback.

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| EC2 SSH timeout | Security group | Check port 22 and My IP source |
| App not loading | Nginx stopped | Restart Nginx |
| 502 Bad Gateway | Node.js stopped | Restart the app service |
| Database connection failed | PostgreSQL stopped | Restart PostgreSQL |
| DRS agent install failed | IAM permissions | Review the instance role |
| EC2 not visible in DRS | Wrong region | Open DRS in Virginia |
| Replication stuck | Network | Check TCP 443 and 1500 |
| Recovery job failed | Launch settings | Review subnet, SG, instance type |
| Recovery EC2 not starting | Capacity | Try another available instance type |
| Data missing in DR | Replication incomplete | Check recovery point and lag |
| Reverse replication fails | IAM or networking | Review failback requirements |
| Failback unavailable | Reverse replication not ready | Wait for Ready / Ready with lag |
| App still shows London | Env var replicated | Set `DR_REGION=Virginia-DR` |
| App still shows Virginia | Env var replicated back | Set `DR_REGION=London-Primary` |

Useful diagnostics:

```bash
sudo systemctl status nginx
sudo systemctl status postgresql
sudo systemctl status group-a1-dr-app
sudo journalctl -u group-a1-dr-app -n 50
sudo tail -n 50 /var/log/nginx/error.log
```

## Cleanup

Everything runs on a personal pay-as-you-go account, so teardown matters. Delete in this order, and only after the verification tests pass:

| Order | Resource | Region |
| --- | --- | --- |
| 1 | DRS replication (Stop replication) | Virginia |
| 2 | DRS reverse replication | London |
| 3 | DRS recovery instances | Both |
| 4 | DRS source servers | Both |
| 5 | Primary / failback / recovery EC2 instances | Both |
| 6 | Security groups | Both |
| 7 | EBS volumes and snapshots | Both |
| 8 | IAM role `group-a1-dr-ec2-role` | Global |

Stopping replication deletes its recovery points, so only do it when the exercise is truly done. Do not delete the DRS service-linked roles by hand. Finally, check Billing and Cost Management (Bills, Cost Explorer, EC2, EBS, DRS and data transfer charges): zero EC2 instances on screen does not by itself prove the costs stopped, and billing can lag behind usage.

## Final Checklist

**Primary environment (London):** region selected, security group created, Ubuntu EC2 running, IAM role attached, Nginx/Node.js/PostgreSQL installed, database created and seeded, app deployed and reachable on its public IP.

**Disaster recovery (Virginia):** DRS initialized, recovery security group created, staging area configured, primary added to DRS, agent installed, initial replication complete, Healthy and Ready, launch settings configured.

**Failover:** primary stopped, recovery job launched, recovery EC2 running, app reachable in Virginia, original records recovered, new records inserted.

**Failback:** DRS initialized in London, reverse replication started and Ready, failback launched, new EC2 running in London, app reachable, old and new records present, app back in London-Primary mode.

**Cleanup:** replication stopped, recovery instances and source servers removed, EC2 terminated, unused volumes, snapshots and security groups deleted, billing reviewed.

## References

- [AWS DRS Quick Start Guide](https://docs.aws.amazon.com/drs/latest/userguide/quick-start-guide-gs.html)
- [Cross-Region Failback Documentation](https://docs.aws.amazon.com/drs/latest/userguide/failback-failover-region-region.html)
- [DRS Network Requirements](https://docs.aws.amazon.com/drs/latest/userguide/Network-Settings-Preparations.html)
- [AWS DRS Pricing](https://aws.amazon.com/disaster-recovery/pricing/)

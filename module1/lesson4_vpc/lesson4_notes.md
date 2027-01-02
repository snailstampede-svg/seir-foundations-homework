# Lesson 4 Notes

## How I put each EC2 in a differnt public subnet

When launching an ec2 instance, ( after namaing the instance and selecting the AMI, Instance type and Key pair), I had to click on Edit under Network settings. The first selection asks to select the VPC in which to launch your instance. I selected ernie-vpc which was created specifically for this exercise. Also, to ensure that the instance is launched where I need it, I had to select the subnet immediately after the VPC selection.
In order to ensure that the EC2 instance receives a public IP address, I had to enable Auto-assign public IP under Network Settings.
The security group needs to be set up beforehand so I can select it under Network settings. To select the security group, click on Select existing security group, and select the SG made specifically for this exercise. In my case it was named lab4-0-hw-sg.

## Be A Man (BAM)

### Jira items

| Key | Type | Summary | Story points |
| ----- | ------ | --------- | -------------- |
| NET-1 | Epic | Build us-east-1 VPC (10.171.0.0/16) | — |
| NET-2 | Story | As the public tier, I need 3 public subnets in 3 AZs so the load balancer can reach the internet | 3 |
| NET-3 | Story | As the application tier, I need 3 private subnets in 3 AZs so the app survives an AZ outage | 3 |
| NET-4 | Story | As the database tier, I need 3 private subnets in 3 AZs so the data survives an AZ outage | 3 |
| NET-5 | Task | [Shared] VPC balerica-vpc — 10.171.0.0/16 | 1 |
| NET-6 | Task | [Shared] Internet Gateway balerica-igw | 1 |
| NET-7 | Task | [Public] Route table balerica-public-rt | 1 |
| NET-8 | Task | [Private] Route table balerica-private-rt | 1 |
| NET-9 | Task | [Public] Subnet balerica-public-a — 10.171.1.0/24 — us-east-1a | 1 |
| NET-10 | Task | [Public] Subnet balerica-public-b — 10.171.2.0/24 — us-east-1b | 1 |
| NET-11 | Task | [Public] Subnet balerica-public-c — 10.171.3.0/24 — us-east-1c | 1 |
| NET-12 | Task | [Private1] Subnet balerica-private1-a — 10.171.11.0/24 — us-east-1a | 1 |
| NET-13 | Task | [Private1] Subnet balerica-private1-b — 10.171.12.0/24 — us-east-1b | 1 |
| NET-14 | Task | [Private1] Subnet balerica-private1-c — 10.171.13.0/24 — us-east-1c | 1 |
| NET-15 | Task | [Private2] Subnet balerica-private2-a — 10.171.21.0/24 — us-east-1a | 1 |
| NET-16 | Task | [Private2] Subnet balerica-private2-b — 10.171.22.0/24 — us-east-1b | 1 |
| NET-17 | Task | [Private2] Subnet balerica-private2-c — 10.171.23.0/24 — us-east-1c | 1 |

**Space name:** SEIR-Net_Ernie
**Space key:** SNE

### BAM_7.3: Change request

- **My CR key:** SNE-20
- **My reviewer:** Cassiem Davids

**The reviewer's question and my answer**

Cassiem asked five questions. The main one was: "What happens to your web
servers if one Availability Zone goes down?" I answered that the server in
that AZ would go down, while the other two would keep running because each is
in a different AZ. There is no load balancer in this lab, so traffic would not
fail over automatically, and I added that risk to my CR. He also asked about
the instance type and OS, public IPs on the private subnets, limiting web
access to my IP, and EBS cleanup, and I answered those in the CR comments.

**The CR I reviewed**

- **Classmate:** Cassiem Davids
- **CR key:** SNC-20
- **My question:** The CR gives the VPC CIDR but not the nine subnet CIDRs.
  What will you verify them against? Please add each subnet's CIDR and AZ.

### Jira items

| Key | Type | Summary | Story points |
|-----|------|---------|--------------|
| SNE-2 | Epic | Build the Network | — |
| SNE-3 | Story | <summary> | <points> |
| SNE-4 | Task | [Public] Subnet balerica-public-a — 10.171.1.0/24 — us-east-1a | <points> |
| SNE-5 | Task | [Public] Subnet balerica-public-b — 10.171.2.0/24 — us-east-1b | 1 |
| SNE-6 | Task | [Public] Subnet balerica-public-c — 10.171.3.0/24 — us-east-1c | 1 |
| SNE-7 | Story | Create Private Subnet 1 | 3 |
| SNE-8 | Story | Create Private Subnet 2 | 3 |
| SNE-9 | Task | [Private1] Subnet balerica-private1-a — 10.171.11.0/24 — us-east-1a | 1 |
| SNE-10 | Task | [Private1] Subnet balerica-private1-b — 10.171.12.0/24 — us-east-1b | 1 |
| SNE-11 | Task | [Private1] Subnet balerica-private1-c — 10.171.13.0/24 — us-east-1c | 1 |
| SNE-12 | Task | [Private2] Subnet balerica-private2-a — 10.171.21.0/24 — us-east-1a | 1 |
| SNE-13 | Task | [Private2] Subnet balerica-private2-b — 10.171.22.0/24 — us-east-1b | 1 |
| SNE-14 | Task | [Private2] Subnet balerica-private2-c — 10.171.23.0/24 — us-east-1c | 1 |
| SNE-15 | Task | [Shared] VPC ernie-vpc — 10.171.0.0/16 | 1 |
| SNE-16 | Task | [Shared] Internet Gateway balerica-igw | 1 |
| SNE-17 | Task | [Public] Route table balerica-public-rt | 1 |
| SNE-18 | Task | [Private] Route table balerica-private-rt | 1 |
| SNE-19 | Task | Teardown: no lab VPCs left in my AWS account | <points> |
| SNE-<number> | Task | CR: Build us-east-1 VPC 10.171.0.0/16 | <points> |

**Space name and key:** SEIR-Net_Ernie, SNE
### BAM_7.6: Plan as code
- **Instance ID:** i-0ec9b603142fe4787
**Which ticket is more accurate?** I compared <script key> with SNE-4.
The script's numbers are more reliable because Python calculates the mask,
totals and usable range from the CIDR, so there are no typing mistakes. Mine
is more complete because it names the AZ, while the script only says to pick
it from my architecture file. The script also planned separate route tables
for private1 and private2, but my design shares one.

**Where would I add AZs?** In `build_items()`, in the loop that creates the
subnet tasks. It could use the letter at the end of the subnet name, so
`public-a` in us-east-1 becomes `us-east-1a`.

**Why save after every ticket?** If the script crashes or loses its
connection partway through, the file still shows which tickets were created.
Saving only at the end would lose that record, and rerunning the script could
create duplicates.

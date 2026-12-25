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

# lesson4a_notes

## What Teffaform did

- Terraform downloaded the AWS provider plugin which allows Terraform to interact with AWS via API calls to create and manage resources on AWS.
- Terraform plan told me what resources terraform "planned" to create in my infrastructure. It compared what it had in its current state with what was in my code and decided what needed to occur (add , change or delete)in my infrastructure to the current state and real infra to match.
- aws_vpc.app1 is the unique resource address on AWS. aws_vpc is the resource type and app1 is the actual name I called the type of resource.
- My state currently lives on my computer. It's critical that I don't delete this state file because doing so will cause terraform to not know what the current state of my AWS infrastructure is. TF will not know what and how to manage my state. In my case the VPC will still exist on AWS but TF "forgets" that it owns/manages the VPC. On the next TF apply, TF will attempt to create a different copy of the same resource.
- I did not encounter any issues in this lab.

## Mistakes I made

I did not encounter any issues or make any mistakes in  the lab as the instructions were quite clear.

## Commands I now know by heart

- `terraform init`: downloads the provider
- `terraform plan`: previews changes
- `terraform apply`: builds after I type `yes`
- `terraform state list`: shows what Terraform manages
- `terraform fmt`: formats terraform code to meet terraform readability standards
- `terraform show <resource-name>`: shows the attributes of the resource-name selected



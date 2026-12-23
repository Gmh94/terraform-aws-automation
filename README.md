\# AWS Infrastructure Automation with Terraform



\## Project Overview



This project demonstrates Infrastructure as Code (IaC) using Terraform to provision and manage AWS networking infrastructure.



The goal was to automate the creation of an organized AWS network environment rather than manually configuring each resource through the AWS Management Console.



\## Technologies Used



\- Amazon Web Services (AWS)

\- Terraform

\- HashiCorp Configuration Language (HCL)

\- Git

\- GitHub

\- Windows PowerShell



\## Infrastructure Deployed



\- 1 Amazon VPC

\- 2 public subnets across two Availability Zones

\- 2 private subnets across two Availability Zones

\- Internet Gateway

\- Public route table with internet routing

\- Private route table without direct internet routing

\- Public and private subnet associations

\- Web Security Group allowing HTTP traffic

\- Terraform variables and outputs



\## Architecture



The infrastructure uses a VPC with separate public and private subnets.



Public subnets have a route to the Internet Gateway. Private subnets use a separate route table without a direct internet route.



\## Terraform Workflow



Commands used during deployment:



```powershell

terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

terraform output

```



\## Project Goals and Skills Demonstrated



\- Infrastructure as Code

\- AWS networking fundamentals

\- VPC and subnet configuration

\- Public and private network segmentation

\- Route table configuration

\- Security Group configuration

\- Terraform resource management

\- Variables and outputs

\- Git version control



\## Future Improvements



\- Add EC2 infrastructure

\- Implement AWS CloudWatch monitoring

\- Create monitoring dashboards and alarms

\- Introduce GitHub Actions for Terraform automation


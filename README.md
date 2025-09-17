AWS VPC with NAT, Windows Jumpbox, Webmin DNS, Apache Webserver & Route53

This repository contains an AWS CloudFormation template (infra_v3_route53.yaml) that provisions a secure and private network environment with the following components:

VPC with public and private subnets across multiple Availability Zones.

Internet Gateway + NAT Gateway for controlled internet access.

Windows Jumpbox (RDP) in the public subnet for administration.

Ubuntu Webmin Server in the private subnet, running:

Webmin for server management

BIND9 as a private DNS server for private.local

Ubuntu Webserver in the private subnet with Apache, HTTP (80), and HTTPS (443) support.

Route 53 Private Hosted Zone for internal DNS resolution (webmin.private.local, webserver.private.local).

Architecture Diagram
                    +----------------------+
                    |   Internet Gateway   |
                    +----------+-----------+
                               |
                        +------+------+
                        |  Public Subnet|
                        | (10.0.1.0/24) |
                        +------+------+
                               |
                     +---------+---------+
                     | Windows Jumpbox   |
                     | (RDP, Public IP)  |
                     +-------------------+
                               |
                  +-------------------------------+
                  |          NAT Gateway           |
                  +-------------------------------+
                               |
               +---------------+-------------------+
               |                                   |
   +-----------+-----------+           +-----------+-----------+
   |   Private Subnet 1    |           |   Private Subnet 2    |
   |   (10.0.2.0/24)       |           |   (10.0.3.0/24)       |
   | Webmin + BIND9 (DNS)  |           | Apache Webserver      |
   +-----------------------+           +-----------------------+

Prerequisites

An AWS account with permissions to create VPC, EC2, and Route53 resources.

An existing EC2 Key Pair in the region you deploy.

Update the AMI IDs in the template for:

Windows Server (WindowsAMI parameter)

Ubuntu 22.04 (UbuntuAMI parameter)

Deployment

Clone this repository:

git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>


Deploy using AWS CLI:

aws cloudformation create-stack \
  --stack-name vpc-route53-stack \
  --template-body file://infra_v3_route53.yaml \
  --parameters ParameterKey=KeyName,ParameterValue=<YourKeyPairName> \
  --capabilities CAPABILITY_NAMED_IAM


Wait for the stack to complete:

aws cloudformation wait stack-create-complete --stack-name vpc-route53-stack

Outputs

WindowsPublicIP → Public IP for RDP into Jumpbox

WebminPrivateDNS → webmin.private.local (internal DNS)

WebServerPrivateDNS → webserver.private.local (internal DNS)

PrivateZoneID → Route53 Hosted Zone ID

Accessing Resources

Windows Jumpbox

Connect via RDP using the public IP (from stack output).

Credentials depend on your Windows AMI default (typically set during AMI creation).

Webmin

Accessible only from within the VPC at https://webmin.private.local:10000.

Apache Webserver

Internal URLs:

http://webserver.private.local

https://webserver.private.local

Cleanup

To remove all resources:

aws cloudformation delete-stack --stack-name vpc-route53-stack

Notes

The Webmin server doubles as a DNS server (BIND9) for the private hosted zone.

Route53 private DNS ensures webmin.private.local and webserver.private.local resolve correctly inside the VPC.

Use the Windows jumpbox for secure access into private instances.

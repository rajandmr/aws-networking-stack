# AWS networking stack

A Serverless Framework v3 CloudFormation stack that creates a two-AZ VPC and private DNS environment.

## Architecture

```text
internet
  |
internet gateway
  |
public subnet (AZ 1) --> bastion host --> private hosts (AZ 1 and AZ 2)
  |                              |
NAT gateway ---------------------+
  |
private subnet default routes

Route 53 private zone: corp.com
  - bastion.corp.com
  - app-az1.corp.com
  - app-az2.corp.com
```

## Resources

- One `10.0.0.0/16` VPC spanning two Availability Zones.
- Public subnets: `10.0.1.0/24` and `10.0.2.0/24`.
- Private subnets: `10.0.11.0/24` and `10.0.12.0/24`.
- One internet gateway, one NAT gateway with an Elastic IP, and four route tables: one per subnet.
- Three Amazon Linux 2023 instances: a public bastion and one private host in each AZ.
- A Route 53 private hosted zone for `corp.com` with records for all three hosts.

## Prerequisites

- AWS credentials permitted to create CloudFormation, EC2, VPC, Elastic IP, NAT Gateway, Route 53, and SSM Parameter Store resources.
- Node.js and npm for Serverless Framework v3.

## Deploy

```bash
npx osls deploy
```

The stack defaults to `t3.micro`; change the `InstanceType` CloudFormation parameter default in `resources/parameters.yml` to use `t2.micro`.

## Access

The stack creates an RSA key pair named `aws-networking-keypair`. CloudFormation stores its generated private key as an encrypted SSM parameter. Retrieve it immediately after deployment:

```bash
export KEY_PAIR_ID=$(aws cloudformation describe-stacks \
  --stack-name aws-networking-dev \
  --query "Stacks[0].Outputs[?OutputKey=='KeyPairId'].OutputValue" \
  --output text)

aws ssm get-parameter \
  --name "/ec2/keypair/${KEY_PAIR_ID}" \
  --with-decryption \
  --query "Parameter.Value" \
  --output text > aws-networking-keypair.pem

chmod 400 aws-networking-keypair.pem
```

Get the bastion public IP from the deployment output, then connect using the generated local key file:

```bash
ssh -i aws-networking-keypair.pem ec2-user@BASTION_PUBLIC_IP
```

The private hosts only accept SSH from the bastion security group. From the bastion, use private DNS:

```bash
ssh ec2-user@app-az1.corp.com
ssh ec2-user@app-az2.corp.com
```

The bastion permits SSH from `0.0.0.0/0` as requested. Restrict this ingress rule to your public IP CIDR before using the stack outside a demonstration environment.

## Cleanup

```bash
npx osls remove
```

NAT gateways and Elastic IP addresses incur AWS charges while deployed.

CloudFormation may retain the generated key's SSM parameter after deletion. Remove it manually when the key is no longer needed:

```bash
aws ssm delete-parameter --name "/ec2/keypair/KEY_PAIR_ID"
```

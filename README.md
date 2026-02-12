# Steps to setup AWS EKS 
## Install and Configure AWS CLI
```
aws configure | login
# Verify caller Identity
aws sts get-caller-identity
```
## AWS Resources Creation
### Networking (VPC, Subnet, Internet Gateway)
```
# Create VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# Create subnets (public + private)
aws ec2 create-subnet --vpc-id <vpc-id> --cidr-block 10.0.1.0/24 --availability-zone us-east-1a
aws ec2 create-subnet --vpc-id <vpc-id> --cidr-block 10.0.2.0/24 --availability-zone us-east-1b

aws ec2 create-subnet --vpc-id <vpc-id> --cidr-block 10.0.3.0/24 --availability-zone us-east-1a
aws ec2 create-subnet --vpc-id <vpc-id> --cidr-block 10.0.4.0/24 --availability-zone us-east-1b
```
- VPC CIDR: 10.0.0.0/16
- Public Subnet A (us-east-1a): 10.0.1.0/24
- Public Subnet B (us-east-1b): 10.0.2.0/24
- Private Subnet A (us-east-1a): 10.0.3.0/24
- Private Subnet B (us-east-1b): 10.0.4.0/24

Get Subnet details
```
aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-<VPC_ID>"
```
```
# Create Internet Gateway
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --internet-gateway-id <igw-id> --vpc-id <vpc-id>

# Create route table and associate with subnets
aws ec2 create-route-table --vpc-id <vpc-id>
aws ec2 create-route --route-table-id <rtb-id> --destination-cidr-block 0.0.0.0/0 --gateway-id <igw-id>
aws ec2 associate-route-table --subnet-id <subnet-id> --route-table-id <rtb-id>

aws ec2 describe-vpcs
aws ec2 describe-subnets
```
## IAM Policy JSON
```
# eks-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "eks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
##################
# ec2-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
## IAM  
```
                +-------------------+
                |   IAM Role        |
                | eksClusterRole    |
                +-------------------+
                          |
                          | (AmazonEKSClusterPolicy attached)
                          v
                +-------------------+
                |   EKS Control     |
                |     Plane         |
                +-------------------+
                          |
                          | manages cluster resources
                          v
+-------------------+     +-------------------+
|   IAM Role        |     |   IAM Role        |
| eksNodeRole       |     |   IAM Role        |
+-------------------+     +-------------------+
      | (AmazonEKSWorkerNodePolicy, AmazonEKS_CNI_Policy,
      |  AmazonEC2ContainerRegistryReadOnly attached)
      v
+-------------------+
|   EC2 Worker      |
|   Nodes           |
+-------------------+

* eksClusterRole:
   Assumed by: EKS Control Plane
   Attached Policy: AmazonEKSClusterPolicy
   Purpose:
      EKS control plan to manage cluster's underlying resources
      VPC
         Create & manage Elastic Network Interfaces (ENIs)
         Configure SG and subnets for cluster networking
         Integration with Load Balancers (ELB, ALB, NLB)

* eksNodeRole:
   Assumed by: EC2 Worker Nodes
   Attached Policies:
      AmazonEKSWorkerNodePolicy,
      AmazonEKS_CNI_Policy,
      AmazonEC2ContainerRegisterReadonly,
   Purpose:
      Nodes to join the cluster
      Manage Networking
      Pull Container Images

*Note:*
   ** eksClusterRole is the IAM role that EKS service assumes to perform actions
   ** Roles are created with Trust Policy that allows the service eks.amazonaws.com to assume it
   ** AmazonEKSClusterPolicy - managed policy which grants necessary permission
*How it works*
   ** `aws eks create-cluster` pass this role's ARN. Which is used by EKS cluster in control plane to interact with AWS resources. 
```
```
* AmazonEKSClusterPolicy
** Cluster LifeCycle Management
*** eks:CreateCluster
*** eks:DescribeCluster
*** eks:UpdateClusterConfig
*** eks:DeleteCluster

** Cluster Updates & Monitoring
*** eks:DescribeUpdate
*** eks:ListUpdates
*** eks:ListClusters

** Networking & integration
*** Permission to configure VPC resources (VPCs, Subnets, Security Groups, Elastic Network Interfaces) for the cluster

** Service Role Assumption
*** Allows EKS service (eks.amazonaws.com) to assume the role & act on your behalf
https://andrewodendaal.com/essential-policies-for-administering-an-aws-eks-cluster/#google_vignette
```
```
## Create IAM Roles
```
aws iam create-role --role-name eksClusterRole --assume-role-policy-document file://eks-trust-policy.json
aws iam attach-role-policy --role-name eksClusterRole --policy-arn arn:aws:iam::aws:policy/AmazonEKSClusterPolicy
```


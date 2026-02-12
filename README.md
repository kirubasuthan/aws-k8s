# Steps to setup AWS EKS 
## Install and Configure AWS CLI
   ```
   aws configure | login
   ```
## AWS Resources Creation
   ### Networking (VPC, Subnet, Internet Gateway)
   ```
# Create VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16
   

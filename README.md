# AWS CloudFormation Modular Templates

## Structure

- `templates/vpc.yaml` - VPC, subnets, NAT gateway, IGW
- `templates/ec2.yaml` - EC2 instance (Amazon Linux)
- `templates/rds.yaml` - RDS MySQL (Free Tier)
- `templates/s3.yaml` - S3 bucket
- `templates/parameters.yaml` - Common parameters for all modules

## Best Practices
- Each resource is defined in a separate template for modularity and reusability.
- Parameters are centralized for easy management.
- Use nested stacks or AWS CLI to deploy modules in order.

## Deployment

1. **Create VPC and networking resources:**
   ```bash
   aws cloudformation create-stack --stack-name vpc-stack --template-body file://templates/vpc.yaml --region ap-south-1
   ```
2. **Create EC2 instance:**
   ```bash
   aws cloudformation create-stack --stack-name ec2-stack --template-body file://templates/ec2.yaml --region ap-south-1 --parameters ParameterKey=SubnetId,ParameterValue=<PublicSubnetId>
   ```
3. **Create RDS MySQL:**
   ```bash
   aws cloudformation create-stack --stack-name rds-stack --template-body file://templates/rds.yaml --region ap-south-1 --parameters ParameterKey=DBSubnetGroupName,ParameterValue=<DBSubnetGroupName>
   ```
4. **Create S3 bucket:**
   ```bash
   aws cloudformation create-stack --stack-name s3-stack --template-body file://templates/s3.yaml --region ap-south-1
   ```

## Notes
- Replace `<PublicSubnetId>` and `<DBSubnetGroupName>` with outputs from the VPC stack.
- You can use nested stacks for orchestration in production.
- Store secrets (like DB passwords) securely using AWS Secrets Manager.

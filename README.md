📦 AWS Resource Listing Script

A simple Bash script to list resources from an AWS account using the AWS CLI. This tool helps DevOps engineers and developers quickly inspect infrastructure across multiple AWS services.

🚀 Features
Lists resources for multiple AWS services
Easy-to-use CLI interface
Supports region-based queries
Lightweight and fast execution
Useful for auditing and debugging AWS environments

🛠️ Supported Services
EC2
RDS
S3
CloudFront
VPC
IAM
Route53
CloudWatch
CloudFormation
Lambda
SNS
SQS
DynamoDB
EBS

📋 Prerequisites
Before using this script, ensure you have:

AWS CLI installed
AWS CLI configured (aws configure)
Proper IAM permissions to list resources

To verify AWS CLI:

aws --version

To configure AWS:
aws configure
📌 Usage
./aws_resource_list.sh <aws_region> <aws_service>
Example:
./aws_resource_list.sh us-east-1 ec2
📖 Available Services (Arguments)
Service	Command Argument
EC2	ec2
RDS	rds
S3	s3
CloudFront	cloudfront
VPC	vpc
IAM	iam
Route53	route53
CloudWatch	cloudwatch
CloudFormation	cloudformation
Lambda	lambda
SNS	sns
SQS	sqs
DynamoDB	dynamodb
EBS	ebs

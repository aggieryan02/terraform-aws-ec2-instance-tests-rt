# terraform-aws-ec2-instance-tests-{your-initials}

A Terraform module for creating EC2 instances with integration tests.

## Usage 12

```hcl
module "ec2_instances" {
  source = "app.terraform.io/policy-as-code-training/ec2-instance-tests-rt/aws"
  
  instance_count = 2
  instance_type  = "t2.micro"
}
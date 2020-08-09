Terraform-IAC tool



***

How to Provision EC2 based HTTP Servers on AWS?
***

**step1#**

create a  terraform Project.

**step2#**

create a main.tf file --> create resources(EC2-instance) on a cloud Provider(we are using AWS).

**/main.tf**
```java
provider "aws" {
  region  = "us-east-1"
  version = "~> 2.46"
}

resource "aws_default_vpc" "default" {

}
#Pre-requisite for an EC2-instance
resource "aws_security_group" "http_server_sg" {
  name = "http_server_sg"
  vpc_id = vpc-62c5d318
  #vpc_id = aws_default_vpc.default.id  # get this VPC-ID from the region where you are creating EC2.

  ingress {
    from_port   = 80    #allow access on port 80, default port for an HTTPserver
    to_port     = 80
    protocol    = "tcp"    
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  #allow traffic from
  ingress {
    from_port   = 22
    to_port     = 22    #allow access on port 22, default port for doing SSH
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  #Range of IP  addresses
  }

  #allow traffic to , by default Terraform disabled the egress
  egress {
    from_port   = 0   #from anywhere
    to_port     = 0   #to anywhere
    protocol    = -1
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    name = "http_server_sg"
  }
}
```

**step3#**

```java
terraform  fmt
terraform validate //check for 

terraform apply  //this creates  resources on Cloud(AWS)
```
		
		
		
		
[refer ](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group   )
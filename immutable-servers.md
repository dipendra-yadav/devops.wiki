why do we require immutable servers?

**/main.tf**
```java
#provider
provider "aws" {
  region     = "us-east-1"
  version    = "~> 2.46"
  access_key = " "
  secret_key = " "

}

#VPC
resource "aws_default_vpc" "default" {

}
#security group
resource "aws_security_group" "http_server_sg" {
  name   = "http_server_sg"
  vpc_id = aws_default_vpc.default.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = -1
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    name = "http_server_sg"
  }
}

resource "aws_instance" "http_server" {
  ami                    = data.aws_ami.aws_linux_2_latest.id  
  key_name               = "default-ec2"
  instance_type          = "t2.micro"
  vpc_security_group_ids = [aws_security_group.http_server_sg.id]
  subnet_id = tolist(data.aws_subnet_ids.default_subnets.ids)[0]  



  connection {
    type        = "ssh"
    host        = self.public_ip
    user        = "ec2-user"
    private_key = file(var.aws_key_pair)
  }

  provisioner "remote-exec" {
    inline = [
      "sudo yum install httpd -y",
      "sudo service httpd start",
      "echo Welcome to Terraform  - Virtual Server is at ${self.public_dns} | sudo tee /var/www/html/index.html"
    ]

  }
}
```
**/variables.tf**
```java
variable "aws_key_pair" {
  default = "~/aws/aws_keys/default-ec2.pem"
}

```


**/dataproviders.tf**
```java

data "aws_subnet_ids" "default_subnets" {
  vpc_id = aws_default_vpc.default.id
}

data "aws_ami" "aws_linux_2_latest" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*"]
  }
}
data "aws_ami_ids" "aws_linux_2_latest_ids" {
  owners = ["amazon"]
}
````






terraform apply -target=data.aws_subnet_ids.default_subnets

terraform apply -target=data.aws_ami.aws_linux_2_latest



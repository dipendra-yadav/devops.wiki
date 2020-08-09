* You need a key pair whenever you wish to do SSH on an EC2-instance.

* creating a new  ec2 key pair and setting up(AWS console). //download .pem file and save in users folder

   Note:becarefull not to share this with anyone, better create permissions on this file.

* create ec2 instance using key pair.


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
  ami = "ami-02354e95b39ca8dec"
  #ami                   = data.aws_ami.aws_linux_2_latest.id  
  key_name               = "default-ec2"
  instance_type          = "t2.micro"
  vpc_security_group_ids = [aws_security_group.http_server_sg.id]
  subnet_id              = "subnet-2ecb5e63"
  #subnet_id = tolist(data.aws_subnet_ids.default_subnets.ids)[0]  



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
		
````

**/variables.tf**
```java
variable "aws_key_pair" {
  default = "~/aws/aws_keys/default-ec2.pem"
}
```

**/outputs.tf**

```java
output "aws_security_group_http_server_complete_details" {
  value = aws_security_group.http_server_sg
}


output "aws_instance_http_server_complete_details" {
  value = aws_instance.http_server.public_dns
}
```

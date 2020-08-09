* You need a key pair whenever you wish to do SSH on an EC2-instance.

* creating a new  ec2 key pair and setting up(AWS console). //download .pem file and save in users folder

   Note:becarefull not to share this with anyone, better create permissions on this file.

* create ec2 instance using key pair.


**/main.tf**

```java
provider "aws" {
  region  = "us-east-1"
  version = "~> 2.46"
}

resource "aws_instance" "http_server" {
  ami                    =  "ami-02354e95b39ca8dec " 
  #ami                   = data.aws_ami.aws_linux_2_latest.id  
  key_name               = "default-ec2"
  instance_type          = "t2.micro"
  vpc_security_group_ids = [aws_security_group.http_server_sg.id]  
  subnet_id              = "subnet-2ecb5e63"   
  #subnet_id = tolist(data.aws_subnet_ids.default_subnets.ids)[0]  

  }
		
		
````
Following the manual for creating the cloud infrastructure, this documentation focus on the next architecture:

<img src="https://github.com/Three-Points/world-aws/blob/development/project/assets/architecture.png" alt="architecture" height=560 />

>**Note.**
>This project is built with terraform HCL.

## Create infrastructure

### Create a VPC
First, We define the project VPC.

```hcl
resource "aws_vpc" "vpc" {
  cidr_block = "10.0.0.0/16"
  tags       = {
    Name = "ThreePoints-VPC"
  }
}
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/vpc.png)

### Create subnets (public and private)
Then, we create the subnets.

```hcl
resource "aws_subnet" "public_subnet" {
  vpc_id                  = aws_vpc.vpc.id
  cidr_block              = "10.0.0.0/24"
  map_public_ip_on_launch = true
  availability_zone       = "us-east-1a"

  tags = {
    Name = "Public-Subnet"
  }
}

resource "aws_subnet" "private_subnet" {
  vpc_id            = aws_vpc.vpc.id
  depends_on        = [aws_vpc.vpc]
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-east-1b"

  tags = {
    Name = "Private-Subnet"
  }
}
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/subnet.png)

### Create a Internet Gateway
Then, we create the Internet Gateway.

```hcl
resource "aws_internet_gateway" "gateway" {
  vpc_id = aws_vpc.vpc.id

  tags = {
    Name = "ThreePoints-InternetGateway"
  }
}
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/internet-gateway.png)

### Create a Route Table
Finally, we create the Route Table and associate it with subnet.

```hcl
resource "aws_route_table" "public_route_table" {
  vpc_id     = aws_vpc.vpc.id
  depends_on = [aws_vpc.vpc]
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gateway.id
  }

  tags = {
    Name = "Public-RouteTable"
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public_subnet.id
  route_table_id = aws_route_table.public_route_table.id
}
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/route-table.png)

## Create instances

### Create security group
For this section, We need to create SSH and HTTP security group.

```hcl
resource "aws_security_group" "security_group_application" {
  name        = "Public Security Group"
  description = "Allow HTTP inbound traffic"
  vpc_id      = var.vpc

  ingress {
    description = "Allow HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "Allow SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "Application Security Group"
  }
}
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/security-group-application.png)

### Launch instance
We can launch an instance with the following block.

```hcl
resource "aws_instance" "ubuntu_instance" {
  ami                         = "ami-0cff7528ff583bf9a"
  instance_type               = "t2.micro"
  subnet_id                   = var.network_application.subnet
  associate_public_ip_address = true
  security_groups             = [
    var.network_application.security_group,
  ]
  tags = {
    Name = "Application"
  }
  user_data = file("./modules/instances/init.sh")
}
```

Using a script bash file for starting a custom initialize server:

```SH
#!/bin/bash
sudo apt-get update
sudo apt-get install -y apache2
sudo systemctl status apache2
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/server.png)

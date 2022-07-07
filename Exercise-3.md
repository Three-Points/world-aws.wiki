<p align="center">
 <img src="https://github.com/Three-Points/world-aws/blob/development/project/assets/architecture.png" alt="architecture" width=780 />
</p>

## Introduction ✨

The **Exercise 3** is an activity iterative of Infrastructure as Code (IaC).

The main goal is generate a following with [CloudFormation](https://aws.amazon.com/cloudformation/) as file of Infrastructure Descriptor.

---

## CloudFormation 🛠

CloudFormation is understood as provision IaC. It's used in cases where we need:
- Manage infrastructure with DevOps, that is we need automate, test and deploy infrastructure templates around of Continuous Integration (CI) and Continuos Delivery (CD).
- Scale production stacks, that is run anything from a single EC2.
- Share templates of our infrastructure between the developer team.

---

## Getting Started 🚀

You can found the complete template in the next link:

[![CloudFormation](https://img.shields.io/badge/CloudFormation-ECEFF4?style=for-the-badge&logo=GitHub&logoColor=2E3440)](https://github.com/Three-Points/world-aws/blob/development/CloudFormation.yml)

### Generate Network 🚧

First, We will define the template base of code and update changes in CloudFormation service in AWS console.

> **Note.**
> You need to consider configure the AWS account a project as Cloud Stack.

#### Creating VPC

Create a new file with extension YAML, ex. `CloudFormation.yml`:

```YML
Metadata:
  License: Apache-2.0
AWSTemplateFormatVersion: "2010-09-09"
Description: "ThreePoints Application"

Resources:
  VPC:
    Type: "AWS::EC2::VPC"
    Properties:
      CidrBlock: 10.0.0.0/16
      Tags:
        - Key: Name
          Value: "ThreePoints-VPC"
```

To charge as ready template, CloudFormation service will detect the changes and it will deploy the changes need them.

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/vpn-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/vpn.png)

> **Note.**
> Depending of your preferences, You would decide to create an [Internet Gateway](#internet-gateway) or [Subnets](#subnets) since you decision don't affect the future changes.

#### Internet Gateway

To create an Internet Gateway, you need to attach it to VPC definition:

```YML
  Gateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: ThreePoints-InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId:
        Ref: VPC
      InternetGatewayId:
        Ref: Gateway
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/gateway-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/gateway.png)

#### Subnets

To create an Public Subnet, you need to attach it to VPC definition:

```YML
  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId:
        Ref: VPC
      CidrBlock: 10.0.0.0/24
      MapPublicIpOnLaunch: true
      AvailabilityZone: "us-east-1a"
      Tags:
        - Key: Name
          Value: Public-Subnet
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/subnet-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/subnet.png)

Also, It's necessary to create a Route Table to redirect the incoming request from internet to our public subnet. So, We will adding the next snippet:

```YML
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId:
        Ref: VPC

  PublicSubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId:
        Ref: PublicSubnet
      RouteTableId:
        Ref: PublicRouteTable

  PublicRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId:
        Ref: PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId:
        Ref: Gateway
```

> **Warning.**
> You don't forget relate the public Route Table to Internet Gateway service.

#### Generate Security

In this section, We will create a new Security Group shared to all instances in the same subnets.

For public subnets, We will adding HTTP and SSH connections:

```YML
  SecurityGroupApplication:
    Type: "AWS::EC2::SecurityGroup"
    Properties:
      GroupDescription: Allow SSH and HTTP as public security group
      Tags:
        - Key: Name
          Value: "Application Security Group"
      VpcId:
        Ref: VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/publicsecuritygroup-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/publicsecuritygroup.png)

#### Launching Ubuntu Instance

For testing our infrastructure, We will launch an Apache Server

```YML
  UbuntuInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: "ami-052efd3df9dad4825"
      InstanceType: t2.micro
      Tags:
        - Key: Name
          Value: "Application"
      NetworkInterfaces:
        - AssociatePublicIpAddress: "true"
          DeviceIndex: "0"
          GroupSet:
            - Ref: SecurityGroupApplication
          SubnetId:
            Ref: PublicSubnet
      UserData:
        Fn::Base64: |
          #!/bin/bash
          sudo apt-get update
          sudo apt-get install -y apache2
          sudo systemctl status apache2
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/instance-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/instance.png)

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/apache.png)

---

### Application Deploy 🚀

Taking the approach of deploy a real application, we will doing some changes.

#### Update Network

For our network, we add a private subnet:

```YML
  PrivateSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId:
        Ref: VPC
      CidrBlock: 10.0.2.0/24
      AvailabilityZone: "us-east-1b"
      Tags:
        - Key: Name
          Value: Private-Subnet
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/subnetprivate-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/subnetprivate.png)

Then, we updating the Security Group for allowing inbound request from public subnet instances:

```YML
  SecurityGroupMySQL:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow MySQL as private security group
      Tags:
        - Key: Name
          Value: "Database Security Group"
      VpcId:
        Ref: VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          SourceSecurityGroupId: !GetAtt SecurityGroupApplication.GroupId
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/privatesecuritygroup-cloudstack.png)

Then, We confirm the changes in the respective service:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/privatesecuritygroup.png)

#### Launching A Linux Instance

Thinking in minimal changes, We only need to change AMI image and User Data to:

```YML
  UbuntuInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: "ami-0cff7528ff583bf9a"
      InstanceType: t2.micro
      Tags:
        - Key: Name
          Value: "Application"
      NetworkInterfaces:
        - AssociatePublicIpAddress: "true"
          DeviceIndex: "0"
          GroupSet:
            - Ref: SecurityGroupApplication
          SubnetId:
            Ref: PublicSubnet
      UserData:
        Fn::Base64: |
          #!/bin/bash
          sudo yum -y install httpd php mysql php-mysql

          case $(ps -p 1 -o comm | tail -1) in
          systemd) systemctl enable --now httpd ;;
          init)
          chkconfig httpd on
          service httpd start
          ;;
          *) echo "Error starting httpd (OS not using init or systemd)." 2>&1 ;;
          esac

          if [ ! -f /var/www/html/bootcamp-app.tar.gz ]; then
          cd /var/www/html
          wget https://s3.amazonaws.com/immersionday-labs/bootcamp-app.tar
          tar xvf bootcamp-app.tar
          chown apache:root /var/www/html/rds.conf.php
          fi

          sudo yum -y update
```

Then, We confirm the changes in the browser:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/application.png)

#### Create MySQLInstance

Finally, We configure our database scope in 2 stpes:

1. Adding RDS and DB Group:

```YML
  RDSParameterGroup:
    Type: AWS::RDS::DBParameterGroup
    Properties:
      Description: "Default parameter group for mysql5.7"
      Family: mysql5.7
      Parameters:
        character_set_database: utf32

  DBSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Database Subnet Group
      SubnetIds:
        - Ref: PublicSubnet
        - Ref: PrivateSubnet
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/dbsubnetgroups.png)

2. Launching an db instance:

```YML
  MySQLInstance:
    Type: AWS::RDS::DBInstance
    Properties:
      Engine: mysql
      EngineVersion: 5.7.34
      DBInstanceIdentifier: 'phonebook-db'
      DBInstanceClass: db.t2.micro
      StorageType: 'gp2'
      AllocatedStorage: 20
      DBName: 'phonebook'
      MasterUsername: 'dbadmin'
      MasterUserPassword: 'u6QibHhani'
      DBParameterGroupName:
        Ref: RDSParameterGroup
      VPCSecurityGroups:
        - Fn::GetAtt: [ SecurityGroupMySQL, GroupId ]
      DBSubnetGroupName:
        Ref: DBSubnetGroup
```

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/database-cloudstack.png)

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/database.png)

---

### Application Complete 🤟

To enter again in application url, testing the database connection keys:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/cloudformation/application-complete.png)


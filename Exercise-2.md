### Security Group
For this section, We will add the complement for mysql database:

```hcl
resource "aws_security_group" "security_group_mysql" {
  name        = "Private Security Group"
  description = "Allow MySQL inbound traffic"
  vpc_id      = var.vpc

  ingress {
    description     = "MySQL from VPC"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.security_group_application.id]
  }

  tags = {
    Name = "Database Security Group"
  }
}
```
![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/security-group-db.png)

## Improve application layer
This time, We will change the application for serving our application:

```SH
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
![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/application.png)

### Connecting to instance through SSH
Creating a key pair from AWS console.

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/key.png)

And when connecting through our terminal:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/ssh.png)

### Raising a database instance

Limiting our security group to the database scope:

```HCL
resource "aws_security_group" "security_group_mysql" {
  name        = "Private Security Group"
  description = "Allow MySQL inbound traffic"
  vpc_id      = var.vpc

  ingress {
    description     = "MySQL from VPC"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.security_group_application.id]
  }

  tags = {
    Name = "Database Security Group"
  }
}
```
![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/security-group-db.png)

Finally, creating a subnet groups for our database:

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/subnet-groups-db.png)

Launching a instance of RDS:

```HCL
resource "aws_db_instance" "default" {
  engine                 = "mysql"
  engine_version         = "5.7.34"
  identifier             = "phonebook-db"
  username               = "dbadmin"
  password               = "u6QibHhani"
  instance_class         = "db.t2.micro"
  storage_type           = "gp2"
  allocated_storage      = 20
  db_subnet_group_name   = var.network_database.subnet
  vpc_security_group_ids = [
    var.network_database.security_group,
  ]
  db_name              = "phonebook"
  parameter_group_name = "default.mysql5.7"
  skip_final_snapshot  = true
}
```
![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/database.png)

### Connecting to databas from application UI

![image](https://github.com/Three-Points/world-aws/blob/development/project/assets/test.png)

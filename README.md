# Task 2: Secure Three-Tier AWS Architecture

## Overview

This task extends the VPC created in Task 1 into a secure three-tier architecture:

- **Web tier:** EC2 instance in a public subnet
- **Application tier:** EC2 instance in a private application subnet
- **Database tier:** RDS MySQL database in private database subnets

The application and database resources must not be accessible directly from the internet. Access is limited with tier-specific security groups.

## Architecture

```text
Internet
   |
   | HTTP: TCP 80
   v
Web Tier Security Group
   |
Public Subnet: Web EC2
   |
   | Application Port: TCP 8080
   v
Application Tier Security Group
   |
Private Application Subnet: Application EC2
   |
   | MySQL: TCP 3306
   v
Database Tier Security Group
   |
Private Database Subnets: RDS MySQL
```

> `TCP 8080` is used as the application port in this documentation because the task instructions did not provide a different port. Replace it if the approved application port is different.

## Task Objectives

1. Add a public web tier and private application/database tiers.
2. Launch a second EC2 instance in the private application subnet.
3. Create separate security groups for all three tiers.
4. Allow internet HTTP access only to the web tier.
5. Allow web-to-application traffic only on the application port.
6. Allow MySQL traffic only from the application security group to RDS.
7. Remove any unnecessary RDS access, especially access from the web tier.
8. Verify that permitted connections work and unauthorized connections are blocked.

## AWS Resources

| Resource                   | Tier        | Network placement          | Access                                                          |
| -------------------------- | ----------- | -------------------------- | --------------------------------------------------------------- |
| Web EC2                    | Web         | Public subnet              | HTTP from `0.0.0.0/0`; management by Session Manager or bastion |
| Application EC2            | Application | Private application subnet | Application port only from web security group                   |
| RDS MySQL                  | Database    | Private database subnets   | TCP 3306 only from application security group                   |
| Web Security Group         | Web         | VPC                        | Inbound TCP 80 from internet                                    |
| Application Security Group | Application | VPC                        | Inbound TCP 8080 from web security group only                   |
| Database Security Group    | Database    | VPC                        | Inbound TCP 3306 from application security group only           |

## Implementation Steps

### 1. Extend the Task 1 VPC

Open the Terraform configuration used for Task 1 and retain the existing VPC and route-table configuration. Add or verify:

- One public subnet for web-tier resources
- One private application subnet for application-tier resources
- At least two private database subnets in different Availability Zones for RDS
- A public route for the web subnet through the internet gateway
- Private routes for private subnets

A DB subnet group should include the private database subnets.

### 2. Create three security groups

#### Web security group

Allow:

| Direction | Protocol | Port | Source      |
| --------- | -------- | ---- | ----------- |
| Inbound   | TCP      | 80   | `0.0.0.0/0` |
| Outbound  | All      | All  | `0.0.0.0/0` |

Do not add SSH access from the internet. Use AWS Systems Manager Session Manager or a controlled bastion host for management.

#### Application security group

Allow:

| Direction | Protocol | Port | Source             |
| --------- | -------- | ---- | ------------------ |
| Inbound   | TCP      | 8080 | Web security group |
| Outbound  | All      | All  | `0.0.0.0/0`        |

Do not use `0.0.0.0/0` as an inbound source for the application tier.

#### Database security group

Allow:

| Direction | Protocol | Port | Source                     |
| --------- | -------- | ---- | -------------------------- |
| Inbound   | TCP      | 3306 | Application security group |
| Outbound  | All      | All  | `0.0.0.0/0`                |

Remove any inbound rule that permits HTTP or MySQL traffic from the web security group.

### 3. Launch the web EC2 instance

Launch or retain the web EC2 instance in the public subnet and assign:

- The web security group
- A public IP address
- A role with the required SSM permissions if Session Manager is used
- An approved web-server setup

Verify that the web server responds:

```bash
curl -I http://<WEB_PUBLIC_IP>
```

### 4. Launch the application EC2 instance

Launch a second EC2 instance in the private application subnet.

Configure the instance with:

- The application security group
- No public IPv4 address
- An IAM instance profile that allows Session Manager
- The approved application package or application service

The application service should listen on the approved application port, such as TCP 8080.

### 5. Configure RDS MySQL

Create or update RDS MySQL with:

- A private DB subnet group
- Public accessibility set to **No**
- The database security group
- An approved database name and master credentials

Do not add the web security group to the RDS security group.

### 6. Configure outbound access

If the private application instance needs internet access to install software, use one of the following approved arrangements:

- An instructor-approved NAT Gateway and private-route-table configuration
- Preconfigured software packages or AMI-based installation
- Software access through an approved private repository

Do not give the private instance a public IP address as an alternative.

## Terraform Deployment

Run these commands from the Task 2 Terraform directory:

```bash
terraform init
terraform validate
terraform fmt
terraform plan
terraform apply
```

Use `terraform destroy` only when the environment is no longer needed.

## Verify the Security Rules

### Verify web-to-application communication

Connect to the web instance using Session Manager or the approved bastion. From the web instance, test the application private IP:

```bash
curl -I http://<APPLICATION_PRIVATE_IP>:8080
```

A successful response confirms that traffic is permitted by the web and application security groups.

### Verify application-to-RDS communication

Connect to the application instance using Session Manager or the approved bastion.

If MySQL client tools are installed, test the database endpoint:

```bash
mysql -h <RDS_ENDPOINT> -P 3306 -u <DATABASE_USER> -p
```

A successful login confirms port 3306 access from the application security group.

Where allowed, verify port reachability:

```bash
nc -vz <RDS_ENDPOINT> 3306
```

### Verify direct and unauthorized access is blocked

Run the following tests:

1. Open `http://<APPLICATION_PRIVATE_IP>:8080` from a machine outside the VPC.
   - Expected: no successful connection

2. Open `http://<RDS_ENDPOINT>` or try an RDS HTTP connection.
   - Expected: no successful connection

3. Try to reach RDS on port 3306 from the web EC2 instance.
   - Expected: the connection should fail because the RDS security group allows only the application security group

4. Try SSH on port 22 to the private application EC2 instance from the internet.
   - Expected: no route or firewall match; the instance has no public IP

5. Try to connect to MySQL directly using an RDS public endpoint.
   - Expected: public access should be disabled

Use a port test for these checks:

```bash
nc -vz <TARGET_IP_OR_ENDPOINT> <PORT>
```

If `nc` is unavailable, use `telnet`, PowerShell Test-NetConnection, or an approved network testing tool.

### PowerShell test example

```powershell
Test-NetConnection <RDS_ENDPOINT> -Port 3306
Test-NetConnection <APPLICATION_PRIVATE_IP> -Port 8080
```

## AWS Console Verification

In the AWS Console, verify:

1. The application EC2 instance has no public IPv4 address.
2. RDS has public accessibility set to `No`.
3. The application security group contains no `0.0.0.0/0` inbound rule.
4. The database security group references the application security group for port 3306.
5. The database security group does not reference the web security group.
6. Private subnets do not have a default route to an internet gateway.

## Screenshots

![Application Security Group](./diagram.png)

Application-tier resources:  
![Application Tier](./Appl.png)

Application security group rules:  
![Application Security Group](./Application_SG.png)

Database and RDS configuration:  
![Database](./database.png)

Database security group rules:  
![Database Tier Security Group](./databasetier.png)

EC2 instances:  
![EC2 Instances](./instance.png)

Web-tier configuration:  
![Web Tier](./web.png)

![Web Tier](./Switching.png)

Terraform or verification output:  
![Terraform Output](./Output.png)

## Cleanup

To remove all Task 2 resources:

```bash
terraform destroy
```

Confirm the destroy plan before approving it. Retain the VPC resources if they are required for later tasks.

## Deliverables

The submission should include:

- Updated Terraform source files
- `terraform plan` and `terraform apply` evidence
- EC2 instances in public and private subnets
- Separate web, application, and database security groups
- RDS MySQL in private database subnets
- Screenshots showing permitted and blocked communication
- A short explanation of the NAT Gateway or preconfigured package arrangement

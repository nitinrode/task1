# AWS Custom VPC with EC2 and Private RDS MySQL

## Project Overview

This project demonstrates the creation of a custom AWS Virtual Private
Cloud (VPC) with one public subnet, two private subnets, an Ubuntu EC2
instance, and a private Amazon RDS MySQL database.

The EC2 instance hosts a customized HTML webpage using Apache Web Server
and securely connects to the private RDS MySQL database.

## AWS Services Used

-   Amazon VPC
-   Amazon EC2 (Ubuntu)
-   Amazon RDS (MySQL)
-   Internet Gateway (IGW)
-   Public and Private Subnets
-   Route Tables
-   Security Groups
-   Apache Web Server

## 1. VPC Configuration

  Resource           Configuration
  ------------------ --------------------------------
  VPC CIDR           `10.0.0.0/16`
  Public Subnet      `10.0.1.0/24`
  Private Subnet 1   `10.0.2.0/24`
  Private Subnet 2   `10.0.3.0/24`
  Internet Gateway   Attached
  Public Route       `0.0.0.0/0` → Internet Gateway

Both private subnets are deployed in different Availability Zones and
configured for the RDS DB Subnet Group.

## 2. EC2 Instance Configuration

-   **Operating System:** Ubuntu
-   **Instance Location:** Public Subnet
-   **Web Server:** Apache
-   **Access:** SSH
-   **Security Group:** HTTP and approved SSH access

## 3. Web Server Configuration

Apache Web Server was installed and configured on the Ubuntu EC2
instance.

A customized HTML webpage was hosted displaying:

-   **Participant Name:** Nitin Dnyaneshwar Rode
-   **Competition ID:** `YOUR_COMPETITION_ID`

Replace `YOUR_COMPETITION_ID` with the actual competition ID before
submitting the project.

## 4. RDS MySQL Configuration

-   **Database Engine:** MySQL
-   **Public Accessibility:** Disabled
-   **DB Subnet Group:** Two Private Subnets
-   **Database Port:** `3306`
-   **Security Group:** Allows MySQL traffic only from the EC2 Security
    Group

## 5. Database Configuration

The private RDS MySQL database was accessed from the EC2 instance.

### Create Database

``` sql
CREATE DATABASE company_db;
USE company_db;
```

### Create Table

``` sql
CREATE TABLE customers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

### Insert Records

``` sql
INSERT INTO customers (name, email)
VALUES
('Nitin', 'nitin@example.com'),
('Rahul', 'rahul@example.com');
```

### Retrieve Records

``` sql
SELECT * FROM customers;
```

## 6. AWS Architecture

``` text
                         INTERNET
                             |
                     Internet Gateway
                             |
                     Public Route Table
                             |
                       Public Subnet
                        10.0.1.0/24
                             |
                         EC2 Ubuntu
                        Apache Server
                             |
                       MySQL Port 3306
                             |
                         RDS MySQL
                             |
                      Private DB Subnets
                         /          \
                        /            \
              10.0.2.0/24        10.0.3.0/24
                 AZ - 1              AZ - 2
```

## 7. Project Screenshots

Create a `screenshots` folder in the project directory and add the
following images.

### 1. VPC Resource Map


![VPC Resource Map](screenshots/vpcresource.png)

### 2. EC2 Instance



![EC2 Instance](screenshots/instance.png)

### 3. RDS MySQL Database



![RDS MySQL Database](screenshots/database.png)
### 3. RDS MySQL Database



![RDS MySQL Database](screenshots/rds.png)
### 4. Web Application

![Web Application](screenshots/webpage.png)

## 8. Project Verification

-   [x] Custom VPC created.
-   [x] Public subnet created.
-   [x] Two private subnets created in different Availability Zones.
-   [x] Internet Gateway attached.
-   [x] Public route table configured.
-   [x] Ubuntu EC2 instance launched.
-   [x] Apache Web Server installed and configured.
-   [x] Customized HTML webpage published.
-   [x] RDS MySQL database created.
-   [x] RDS public accessibility disabled.
-   [x] RDS Security Group configured.
-   [x] EC2 connected to RDS MySQL.
-   [x] Database and customers table created.
-   [x] Two records inserted and retrieved successfully.

## 9. Project Folder Structure

``` text
AWS-Custom-VPC-EC2-RDS/
│
├── README.md
│
└── screenshots/
    ├── vpc-resource-map.png
    ├── ec2-instance.png
    ├── rds-database.png
    └── web-application.png
```

## 10. Conclusion

Successfully deployed an AWS infrastructure using a custom VPC, Amazon
EC2, Apache Web Server, and a private Amazon RDS MySQL database.

This project demonstrates practical knowledge of:

-   AWS VPC networking and subnet configuration.
-   Public and private cloud infrastructure.
-   EC2 instance deployment and Apache configuration.
-   Amazon RDS MySQL database setup.
-   Secure EC2-to-RDS database connectivity.
-   AWS Security Groups and cloud security.

------------------------------------------------------------------------

**Project By:** Nitin Dnyaneshwar Rode

**Technology:** AWS \| Ubuntu \| Apache \| MySQL

**Project Type:** Cloud Computing / AWS Infrastructure

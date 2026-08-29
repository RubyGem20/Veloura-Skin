# VELOURA SKIN — AWS CLOUD ARCHITECTURE & COST ESTIMATION

Simple Rituals. Radiant Skin.

## 📌 About Veloura Skin

**Veloura Skin** is a skincare and beauty brand focused on providing simple, effective, and premium skincare products for customers seeking healthy, radiant-looking skin.

The business operates through a digital storefront where customers can discover skincare products, learn about ingredients and skincare routines, and eventually purchase products online.

As the business grows, its website and e-commerce platform will need an infrastructure that is:

* Scalable
* Secure
* Highly available
* Cost-effective
* Fast and reliable
* Capable of supporting increasing customer traffic

To support these requirements, an AWS-based cloud architecture was designed for Veloura Skin.

---

# 🏗️ AWS ARCHITECTURAL DIAGRAM

The proposed architecture follows this flow:

```text
                         ┌──────────────────┐
                         │     Customer     │
                         │  Web / Mobile    │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   Amazon Route   │
                         │       53         │
                         │   DNS / Domain   │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   CloudFront     │
                         │       CDN        │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ Application Load │
                         │    Balancer      │
                         │      (ALB)       │
                         └────────┬─────────┘
                                  │
                     ┌────────────┴────────────┐
                     │                         │
                     ▼                         ▼
              ┌──────────────┐         ┌──────────────┐
              │    EC2       │         │    EC2       │
              │  Instance    │         │  Instance    │
              │ Application  │         │ Application  │
              └──────┬───────┘         └──────┬───────┘
                     │                         │
                     └────────────┬────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   Amazon RDS     │
                         │    Database      │
                         └──────────────────┘

                         ┌──────────────────┐
                         │    Amazon S3     │
                         │ Product Images & │
                         │ Static Assets    │
                         └──────────────────┘

                         ┌──────────────────┐
                         │ AWS Backup       │
                         │ Data Protection  │
                         └──────────────────┘
```

---

# ☁️ AWS RESOURCES SELECTED

## 1. Amazon Route 53 — DNS

**Purpose:** Domain name resolution.

Route 53 connects the Veloura Skin domain name to the AWS infrastructure.

### Why it was selected

Customers should be able to access the store using a simple domain name rather than an IP address.

Route 53 also provides a reliable way of directing customers to the application's infrastructure.

---

## 2. Amazon CloudFront — Content Delivery Network

**Purpose:** Deliver website content quickly to customers.

CloudFront caches and delivers content from locations closer to customers.

### Why it was selected

Veloura Skin is a customer-facing online store where page-load speed is important.

CloudFront can:

* Improve website loading speed
* Reduce latency
* Reduce the amount of traffic reaching the origin
* Improve the customer experience
* Provide an additional security layer

This becomes increasingly valuable as Veloura Skin attracts customers from different locations.

---

## 3. Application Load Balancer (ALB)

**Purpose:** Distribute incoming application traffic across EC2 instances.

### Why it was selected

Instead of sending all customer requests to a single EC2 instance, the ALB distributes traffic across multiple instances.

This provides:

* Better scalability
* Improved availability
* Traffic distribution
* Health checks
* Support for adding more EC2 instances as traffic increases

If one instance becomes unhealthy, traffic can be directed to a healthy instance.

---

## 4. Amazon EC2

**Purpose:** Host the Veloura Skin web application.

### Why it was selected

EC2 provides the computing environment required to run the application's backend and dynamic functionality.

Multiple EC2 instances can be used to support increasing traffic.

For a growing e-commerce business, this provides the flexibility to increase computing capacity when required.

---

## 5. Amazon RDS

**Purpose:** Store structured application and customer data.

Potential data stored in RDS includes:

* Product information
* Customer information
* Orders
* Inventory
* Prices
* Transaction-related records

### Why it was selected

RDS provides a managed relational database environment, reducing the administrative work required to maintain the database infrastructure.

It also supports backups, monitoring, and scalability options as the business grows.

---

## 6. Amazon S3

**Purpose:** Store static files and digital assets.

Veloura Skin can use S3 for:

* Product images
* Website assets
* Documents
* Static content
* Backup files

### Why it was selected

S3 provides highly durable object storage and is well suited for storing large numbers of images and other static assets.

For a skincare business with many product images, S3 provides a scalable and cost-effective storage solution.

---

 7. AWS Backup

**Purpose:** Protect important business data.

### Why it was selected

Veloura Skin's database and other critical resources contain valuable business information.

AWS Backup can be used to create and manage backups, helping the business recover from:

* Accidental deletion
* Data corruption
* System failures
* Operational mistakes

Data protection becomes increasingly important as the business grows and processes more customer and order information.

---

# AWS COST ESTIMATION

The AWS Pricing Calculator was used to estimate the potential monthly infrastructure cost for Veloura Skin.

The estimation is based on the expected workload and assumed usage rather than actual production traffic.

# Resources considered in the estimate

| AWS Resource              | Purpose                                           |
| ------------------------- | ------------------------------------------------- |
| Amazon Route 53           | DNS and domain routing                            |
| Amazon CloudFront         | Content delivery and caching                      |
| Application Load Balancer | Traffic distribution                              |
| Amazon EC2                | Application hosting                               |
| Amazon EBS                | EC2 storage                                       |
| Amazon RDS                | Database                                          |
| Amazon S3                 | Product images and static assets                  |
| AWS Backup                | Data protection                                   |
| Data Transfer             | Traffic moving between AWS services and customers |

### Cost Estimation Approach

The estimated cost is calculated by considering:

**Monthly Cost = Resource Usage × AWS Unit Price**

The major factors affecting the Veloura Skin estimate include:

* Number of EC2 instances
* EC2 instance type
* Hours of EC2 usage
* EBS storage
* RDS instance type
* RDS storage
* S3 storage
* CloudFront data transfer
* Application Load Balancer usage
* Data transfer
* Backup storage

> **Note:** The final AWS bill will vary depending on actual customer traffic, storage consumption, database usage, data transfer, and other workload characteristics.

---

# COST ESTIMATION OBJECTIVE

The purpose of the cost estimation is to determine whether the proposed AWS architecture is financially practical for Veloura Skin before deploying the full production environment.

It allows the business to:

* Forecast cloud expenditure
* Understand the cost of each AWS service
* Identify major cost drivers
* Plan an appropriate cloud budget
* Make informed infrastructure decisions
* Scale resources as the business grows

---

# WHY THIS ARCHITECTURE FOR VELOURA SKIN?

Veloura Skin is being designed as a growing digital skincare business. The architecture therefore focuses on balancing **performance, scalability, availability, security, and cost**.

The architecture allows Veloura Skin to start with a manageable infrastructure while providing room to scale as the number of customers, products, and transactions increases.

### Key benefits

**Scalability**
EC2 and the ALB allow additional computing resources to be introduced as traffic increases.

**Performance**
CloudFront improves the delivery of website content to customers.

**Reliability**
Using multiple application instances reduces dependence on a single server.

**Data Management**
RDS provides a managed relational database for business and customer data.

**Storage**
S3 provides scalable storage for product images and static assets.

**Data Protection**
AWS Backup provides a structured approach to protecting critical data.

**Cost Control**
AWS Pricing Calculator allows the business to estimate infrastructure costs before deployment.

---

# 🚀 FUTURE SCALING

As Veloura Skin grows, the architecture can be extended with additional AWS services and capabilities such as:

* Auto Scaling for EC2
* Multi-AZ deployment
* Amazon ElastiCache
* Amazon Cognito
* AWS WAF
* AWS Lambda
* Amazon API Gateway
* Amazon CloudWatch
* Amazon SNS
* Amazon SQS

These services can be introduced based on actual business requirements and workload growth rather than adding unnecessary infrastructure from the beginning.

---



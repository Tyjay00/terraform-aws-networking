# Terraform AWS Networking Module 🌐

> **Enterprise-grade VPC infrastructure with multi-tier architecture, security groups, and network optimization**

[![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A5%201.3-623CE4?logo=terraform)](https://terraform.io)
[![AWS Provider](https://img.shields.io/badge/AWS%20Provider-%E2%89%A5%205.0-FF9900?logo=amazon-aws)](https://registry.terraform.io/providers/hashicorp/aws/latest)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🎯 **Overview**

This Terraform module creates a complete AWS VPC networking infrastructure with public/private subnets, NAT gateways, security groups, and network ACLs. Designed for production workloads requiring secure, scalable, and highly available network architecture.

## 🚀 **Features**

### **Core Network Infrastructure**
- 🏗️ **Multi-AZ VPC** - High availability across availability zones
- 🌐 **Public/Private Subnets** - Secure network segmentation
- 🚪 **NAT Gateways** - Secure outbound internet access
- 🛡️ **Security Groups** - Application-level firewall rules
- 🔒 **Network ACLs** - Subnet-level network security
- 📡 **VPC Endpoints** - Private AWS service access

### **Advanced Features**
- 🎯 **Auto Subnet Calculation** - Intelligent CIDR block distribution
- 🔄 **Flow Logs** - Network traffic monitoring
- 🌍 **DNS Resolution** - Custom DNS configuration
- 📊 **CloudWatch Integration** - Network performance metrics
- 🛡️ **DDoS Protection** - AWS Shield integration
- 🔐 **VPN Gateway Support** - Hybrid cloud connectivity

## 📋 **Usage**

### **Basic Three-Tier Architecture**
```hcl
module "vpc_network" {
  source = "./terraform-aws-networking"

  # VPC Configuration
  vpc_cidr = "10.0.0.0/16"
  vpc_name = "production-vpc"
  
  # Availability Zones
  availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
  
  # Subnet Configuration
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  private_subnet_cidrs = ["10.0.11.0/24", "10.0.12.0/24", "10.0.13.0/24"]
  database_subnet_cidrs = ["10.0.21.0/24", "10.0.22.0/24", "10.0.23.0/24"]
  
  # NAT Gateway Configuration
  enable_nat_gateway = true
  single_nat_gateway = false  # One NAT per AZ for HA
  
  # DNS Configuration
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  project_name = "my-application"
  environment  = "production"
  
  tags = {
    Team        = "infrastructure"
    Application = "web-platform"
  }
}
```

### **Enterprise Multi-Environment Setup**
```hcl
module "enterprise_network" {
  source = "./terraform-aws-networking"

  # VPC Configuration
  vpc_cidr = "172.16.0.0/16"
  vpc_name = "enterprise-vpc"
  
  # Multi-AZ Setup
  availability_zones = data.aws_availability_zones.available.names
  
  # Comprehensive Subnet Strategy
  public_subnet_cidrs     = ["172.16.1.0/24", "172.16.2.0/24", "172.16.3.0/24"]
  private_subnet_cidrs    = ["172.16.11.0/24", "172.16.12.0/24", "172.16.13.0/24"]
  database_subnet_cidrs   = ["172.16.21.0/24", "172.16.22.0/24", "172.16.23.0/24"]
  elasticache_subnet_cidrs = ["172.16.31.0/24", "172.16.32.0/24", "172.16.33.0/24"]
  
  # High Availability NAT
  enable_nat_gateway     = true
  single_nat_gateway     = false
  one_nat_gateway_per_az = true
  
  # Security Features
  enable_flow_logs       = true
  flow_logs_destination  = "cloudwatch"
  
  # VPC Endpoints for Cost Optimization
  enable_s3_endpoint       = true
  enable_dynamodb_endpoint = true
  enable_ec2_endpoint      = true
  enable_ssm_endpoint      = true
  
  # Custom Security Groups
  security_groups = {
    web = {
      description = "Security group for web servers"
      ingress_rules = [
        {
          from_port   = 80
          to_port     = 80
          protocol    = "tcp"
          cidr_blocks = ["0.0.0.0/0"]
        },
        {
          from_port   = 443
          to_port     = 443
          protocol    = "tcp"
          cidr_blocks = ["0.0.0.0/0"]
        }
      ]
    }
    
    app = {
      description = "Security group for application servers"
      ingress_rules = [
        {
          from_port                = 8080
          to_port                  = 8080
          protocol                 = "tcp"
          source_security_group_id = "web"
        }
      ]
    }
    
    database = {
      description = "Security group for database servers"
      ingress_rules = [
        {
          from_port                = 3306
          to_port                  = 3306
          protocol                 = "tcp"
          source_security_group_id = "app"
        },
        {
          from_port                = 5432
          to_port                  = 5432
          protocol                 = "tcp"
          source_security_group_id = "app"
        }
      ]
    }
  }
  
  project_name = "enterprise-platform"
  environment  = "production"
  
  tags = {
    BusinessUnit = "technology"
    CostCenter   = "infrastructure"
    Compliance   = "required"
  }
}
```

### **Microservices Network with Service Mesh**
```hcl
module "microservices_network" {
  source = "./terraform-aws-networking"

  # VPC Configuration
  vpc_cidr = "10.100.0.0/16"
  vpc_name = "microservices-vpc"
  
  # Extensive Multi-AZ Setup
  availability_zones = ["us-west-2a", "us-west-2b", "us-west-2c"]
  
  # Service-Oriented Subnets
  public_subnet_cidrs      = ["10.100.1.0/24", "10.100.2.0/24", "10.100.3.0/24"]
  private_subnet_cidrs     = ["10.100.11.0/24", "10.100.12.0/24", "10.100.13.0/24"]
  database_subnet_cidrs    = ["10.100.21.0/24", "10.100.22.0/24", "10.100.23.0/24"]
  elasticache_subnet_cidrs = ["10.100.31.0/24", "10.100.32.0/24", "10.100.33.0/24"]
  
  # Container-Optimized Configuration
  enable_container_insights = true
  
  # Advanced Security
  enable_flow_logs = true
  flow_logs_retention_days = 30
  
  # VPC Endpoints for Container Services
  vpc_endpoints = {
    ecr_api = {
      service             = "ecr.api"
      vpc_endpoint_type   = "Interface"
      subnet_ids          = "private"
      security_group_ids  = ["container"]
    }
    ecr_dkr = {
      service             = "ecr.dkr"
      vpc_endpoint_type   = "Interface"
      subnet_ids          = "private"
      security_group_ids  = ["container"]
    }
    ecs = {
      service             = "ecs"
      vpc_endpoint_type   = "Interface"
      subnet_ids          = "private"
      security_group_ids  = ["container"]
    }
  }
  
  # Microservices Security Groups
  security_groups = {
    alb = {
      description = "Application Load Balancer"
      ingress_rules = [
        {
          from_port   = 80
          to_port     = 80
          protocol    = "tcp"
          cidr_blocks = ["0.0.0.0/0"]
        },
        {
          from_port   = 443
          to_port     = 443
          protocol    = "tcp"
          cidr_blocks = ["0.0.0.0/0"]
        }
      ]
    }
    
    container = {
      description = "ECS/EKS containers"
      ingress_rules = [
        {
          from_port                = 32768
          to_port                  = 65535
          protocol                 = "tcp"
          source_security_group_id = "alb"
        }
      ]
    }
    
    service_mesh = {
      description = "Service mesh communication"
      ingress_rules = [
        {
          from_port = 15000
          to_port   = 15999
          protocol  = "tcp"
          self      = true
        }
      ]
    }
  }
  
  project_name = "microservices"
  environment  = "production"
}
```

### **Hybrid Cloud with VPN Gateway**
```hcl
module "hybrid_network" {
  source = "./terraform-aws-networking"

  # VPC Configuration
  vpc_cidr = "192.168.0.0/16"
  vpc_name = "hybrid-cloud-vpc"
  
  # Network Configuration
  availability_zones   = ["us-east-1a", "us-east-1b"]
  public_subnet_cidrs  = ["192.168.1.0/24", "192.168.2.0/24"]
  private_subnet_cidrs = ["192.168.11.0/24", "192.168.12.0/24"]
  
  # VPN Gateway for On-Premises Connectivity
  enable_vpn_gateway = true
  vpn_gateway_amazon_side_asn = 65000
  
  # Customer Gateways
  customer_gateways = {
    main_office = {
      bgp_asn    = 65001
      ip_address = "203.0.113.12"
      type       = "ipsec.1"
    }
    dr_site = {
      bgp_asn    = 65002
      ip_address = "203.0.113.13"
      type       = "ipsec.1"
    }
  }
  
  # VPN Connections
  vpn_connections = {
    main_office = {
      customer_gateway_id = "main_office"
      type               = "ipsec.1"
      static_routes_only = false
    }
  }
  
  # Route Propagation
  enable_vpn_gateway_route_propagation = true
  
  project_name = "hybrid-infrastructure"
  environment  = "production"
}
```

## 📝 **Input Variables**

### **Required Variables**
| Name | Description | Type |
|------|-------------|------|
| `vpc_cidr` | CIDR block for VPC | `string` |
| `availability_zones` | List of availability zones | `list(string)` |

### **VPC Configuration**
| Name | Description | Type | Default |
|------|-------------|------|---------|
| `vpc_name` | Name of the VPC | `string` | `""` |
| `enable_dns_hostnames` | Enable DNS hostnames | `bool` | `true` |
| `enable_dns_support` | Enable DNS support | `bool` | `true` |
| `instance_tenancy` | VPC instance tenancy | `string` | `"default"` |

### **Subnet Configuration**
| Name | Description | Type | Default |
|------|-------------|------|---------|
| `public_subnet_cidrs` | Public subnet CIDR blocks | `list(string)` | `[]` |
| `private_subnet_cidrs` | Private subnet CIDR blocks | `list(string)` | `[]` |
| `database_subnet_cidrs` | Database subnet CIDR blocks | `list(string)` | `[]` |
| `elasticache_subnet_cidrs` | ElastiCache subnet CIDR blocks | `list(string)` | `[]` |

### **NAT Gateway Configuration**
| Name | Description | Type | Default |
|------|-------------|------|---------|
| `enable_nat_gateway` | Enable NAT Gateway | `bool` | `true` |
| `single_nat_gateway` | Use single NAT Gateway | `bool` | `false` |
| `one_nat_gateway_per_az` | One NAT Gateway per AZ | `bool` | `true` |

### **Security Configuration**
| Name | Description | Type | Default |
|------|-------------|------|---------|
| `security_groups` | Security group configurations | `map(object)` | `{}` |
| `enable_flow_logs` | Enable VPC Flow Logs | `bool` | `false` |
| `flow_logs_destination` | Flow logs destination | `string` | `"cloudwatch"` |

### **VPC Endpoints**
| Name | Description | Type | Default |
|------|-------------|------|---------|
| `enable_s3_endpoint` | Enable S3 VPC endpoint | `bool` | `false` |
| `enable_dynamodb_endpoint` | Enable DynamoDB endpoint | `bool` | `false` |
| `vpc_endpoints` | Custom VPC endpoints | `map(object)` | `{}` |

## 📤 **Outputs**

| Name | Description |
|------|-------------|
| `vpc_id` | ID of the VPC |
| `vpc_arn` | ARN of the VPC |
| `vpc_cidr_block` | CIDR block of the VPC |
| `public_subnet_ids` | IDs of public subnets |
| `private_subnet_ids` | IDs of private subnets |
| `database_subnet_ids` | IDs of database subnets |
| `database_subnet_group_name` | Name of database subnet group |
| `nat_gateway_ids` | IDs of NAT Gateways |
| `internet_gateway_id` | ID of Internet Gateway |
| `security_group_ids` | Map of security group IDs |
| `vpc_endpoint_ids` | IDs of VPC endpoints |

## 🏗️ **Architecture**

```
                    ┌─────────────────┐
                    │   Internet      │
                    │   Gateway       │
                    └─────────┬───────┘
                              │
    ┌─────────────────────────┼─────────────────────────┐
    │                    VPC  │                         │
    │  ┌─────────────────────┬┴─────────────────────┐   │
    │  │     Public Subnet   │   Public Subnet      │   │
    │  │    (AZ-1a)          │    (AZ-1b)           │   │
    │  │  ┌─────────────┐    │  ┌─────────────┐     │   │
    │  │  │NAT Gateway  │    │  │NAT Gateway  │     │   │
    │  │  │& ELB        │    │  │& ELB        │     │   │
    │  │  └─────────────┘    │  └─────────────┘     │   │
    │  └─────────────────────┼─────────────────────┘   │
    │           │             │             │          │
    │  ┌────────▼────────────┬▼────────────▼──────┐   │
    │  │    Private Subnet   │  Private Subnet    │   │
    │  │     (AZ-1a)         │   (AZ-1b)          │   │
    │  │  ┌─────────────┐    │ ┌─────────────┐    │   │
    │  │  │Application  │    │ │Application  │    │   │
    │  │  │Servers      │    │ │Servers      │    │   │
    │  │  └─────────────┘    │ └─────────────┘    │   │
    │  └─────────────────────┼─────────────────────┘   │
    │           │             │             │          │
    │  ┌────────▼────────────┬▼────────────▼──────┐   │
    │  │   Database Subnet   │ Database Subnet    │   │
    │  │     (AZ-1a)         │   (AZ-1b)          │   │
    │  │  ┌─────────────┐    │ ┌─────────────┐    │   │
    │  │  │   RDS       │    │ │   RDS       │    │   │
    │  │  │Multi-AZ     │    │ │Standby      │    │   │
    │  │  └─────────────┘    │ └─────────────┘    │   │
    │  └─────────────────────┴─────────────────────┘   │
    └───────────────────────────────────────────────────┘
```

## 🔒 **Security Best Practices**

### **Network Segmentation**
- 🏗️ **Multi-Tier Architecture** - Web, app, and database tiers
- 🛡️ **Security Groups** - Application-level firewall rules
- 🔒 **Network ACLs** - Subnet-level security controls
- 🎯 **Least Privilege** - Minimal required access

### **Access Control**
- 🚪 **Bastion Hosts** - Secure administrative access
- 🔐 **VPN Gateway** - Encrypted on-premises connectivity
- 📡 **VPC Endpoints** - Private AWS service access
- 🔄 **NAT Gateways** - Secure outbound internet access

### **Monitoring and Compliance**
- 📊 **VPC Flow Logs** - Network traffic analysis
- 🚨 **CloudWatch Alarms** - Anomaly detection
- 📝 **AWS Config** - Compliance monitoring
- 🔍 **GuardDuty Integration** - Threat detection

## 💰 **Cost Optimization**

### **Pricing Components**
- **NAT Gateway**: $0.045 per hour + $0.045 per GB processed
- **VPC Endpoints**: $0.01 per hour per endpoint + data transfer
- **Elastic IPs**: $0.005 per hour (when not attached)
- **VPN Gateway**: $0.05 per hour + data transfer

### **Cost-Saving Strategies**
- 🎯 **NAT Gateway Optimization** - Right-size based on traffic
- 📊 **VPC Endpoints** - Reduce data transfer costs
- 🔄 **Elastic IP Management** - Release unused addresses
- 📈 **Traffic Analysis** - Optimize data flow patterns

## 🧪 **Examples**

Check the [examples](examples/) directory for complete implementations:

- **[Three-Tier Web App](examples/three-tier-web-app/)** - Classic web application architecture
- **[Microservices Platform](examples/microservices-platform/)** - Container-based architecture
- **[Hybrid Cloud](examples/hybrid-cloud/)** - On-premises integration
- **[Multi-Environment](examples/multi-environment/)** - Dev/staging/prod networks

## 🔧 **Requirements**

| Name | Version |
|------|---------|
| terraform | >= 1.3.0 |
| aws | >= 5.0 |

## 🧪 **Testing**

```bash
# Validate Terraform configuration
terraform validate

# Test network connectivity
aws ec2 describe-vpcs --vpc-ids vpc-12345678

# Check route tables
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=vpc-12345678"

# Test internet connectivity from private subnet
# (from instance in private subnet)
curl -I http://www.google.com
```

## 📊 **Network Performance**

### **Bandwidth and Throughput**
- **Inter-AZ Traffic**: Up to 25 Gbps
- **Internet Gateway**: No bandwidth limit
- **NAT Gateway**: Up to 45 Gbps
- **VPC Peering**: Up to 100 Gbps

### **Latency Optimization**
```hcl
# Placement groups for low latency
resource "aws_placement_group" "cluster" {
  name     = "${var.project_name}-cluster-pg"
  strategy = "cluster"
}

# Enhanced networking
resource "aws_instance" "optimized" {
  instance_type = "c5n.large"
  sriv_net_support = "simple"
  
  placement_group = aws_placement_group.cluster.id
}
```

## 🤝 **Contributing**

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/network-enhancement`)
3. Commit your changes (`git commit -m 'Add network enhancement'`)
4. Push to the branch (`git push origin feature/network-enhancement`)
5. Open a Pull Request

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏆 **Related Modules**

- **[terraform-aws-s3](../terraform-aws-s3)** - Static website hosting
- **[terraform-aws-ecs](../terraform-aws-ecs)** - Container workloads
- **[terraform-aws-rds](../terraform-aws-rds)** - Database deployment
- **[terraform-aws-cloudwatch](../terraform-aws-cloudwatch)** - Network monitoring

---

**🌐 Built for enterprise-grade network infrastructure**

> *This module demonstrates advanced VPC architecture patterns and networking expertise suitable for production environments requiring secure, scalable, and highly available network infrastructure.*
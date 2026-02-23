# AWS VPC Peering Project

## Overview
Built two AWS VPCs and connected them using a VPC peering connection. Configured routing and security controls, launched EC2 instances in each VPC, and validated cross-VPC connectivity.

## What I Configured
- Two VPCs with non-overlapping CIDR blocks
- Public and private subnets
- VPC peering connection (created + accepted)
- Route table updates in both VPCs to enable cross-VPC routing
- Security group rules to allow required traffic between VPCs (SSH/ICMP as needed)
- Elastic IP for the public instance to enable access using EC2 Instance Connect

## Validation
- Connected to the public instance using EC2 Instance Connect
- Verified connectivity to the instance in the other VPC using private IP (ping / SSH depending on rules)

## Skills Demonstrated
AWS VPC, Subnets, Route Tables, Security Groups, Elastic IP, EC2, VPC Peering, Network Troubleshooting

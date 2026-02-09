# AWS Disaster Recovery (DR) Architecture

## 📌 Problem
Design a Disaster Recovery environment for on-prem workloads to ensure:
- High Availability  
- Data protection  
- Minimal downtime  
- Cost efficiency  

---

## 💡 Solution
Built a multi-AZ AWS DR architecture integrated with on-premises via Site-to-Site VPN.

Included:
- EC2 (Linux & Windows tiers)  
- RDS SQL Server  
- S3 + Lifecycle policies  
- EFS shared storage  
- Route53 DNS failover  
- CloudWatch monitoring  

---

## 🏗 Architecture
See full diagram:
diagram/aws-dr-diagram.png

---

## 🔁 DR Strategy
**Failover**
- Sync data from S3/EFS  
- Switch Route53 DNS  
- Redirect traffic to AWS  

**Failback**
- Replicate data to on-prem  
- Restore DNS routing  
- Shut down DR resources  

---

## 🔐 Security
- Least-privilege IAM  
- KMS encryption (S3/EBS/RDS)  
- Tier-based Security Groups  

---

## 📊 Sizing & Cost Awareness
Detailed sizing based on AWS Pricing Calculator:
docs/sizing-estimation.md

---

## 🎯 Outcome
A resilient and scalable DR setup capable of meeting RTO/RPO requirements while keeping costs optimized.

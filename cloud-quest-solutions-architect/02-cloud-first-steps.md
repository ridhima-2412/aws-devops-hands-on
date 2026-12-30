# 02 - Cloud First Steps

**Services used:** Amazon EC2, Amazon S3, VPC security groups

## Problem
The island's stabilization system ran on a single server whose hard drive was starting to fail. The team wanted better reliability and availability.

## Solution
Launched two EC2 instances in two different Availability Zones within the same region.

## Steps
1. Downloaded the user data file from S3 and reviewed it.
2. Launched an EC2 instance with the user data script.
3. Selected the VPC and a subnet.
4. Created a security group.
5. Opened the instance's public URL to see the page showing instance details.
6. Launched a second instance with the same settings in a different Availability Zone.

## Result

### Instance 1
<!-- paste first screenshot here -->

### Instance 2
<!-- paste second screenshot here -->

## What I learned
- User data runs a script automatically when an instance first launches.
- A security group controls what traffic can reach an instance.
- Running in two Availability Zones keeps one instance available if the other zone has a problem.

## Possible improvement
Add an Application Load Balancer for a single URL that sends traffic only to healthy instances, and an Auto Scaling group to replace failed ones.

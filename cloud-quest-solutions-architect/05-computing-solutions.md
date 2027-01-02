**Services used:** Amazon EC2, EC2 Instance Connect
**Region:** us-east-1

## Problem
A school's class scheduling system became slow and often timed out during registration week. The team needed a way to check their server and increase its capacity, ideally through scripts.

## Solution
Explored the instance, its user data and its metadata page, then changed the instance type from t3.micro to m4.large for more computing capacity.

## Steps
1. Reviewed different EC2 instance types.
2. Connected to the instance using EC2 Instance Connect.
3. Moved into the repository folder, looked through the files and checked the logs.
4. Reviewed the user data script in the instance settings.
5. Stopped and started the instance, and observed the public IP change.
6. DIY: changed the instance type from t3.micro to m4.large (the instance must be stopped first).

## Result

### Before: t3.micro
<img width="1243" height="895" alt="Screenshot 2027-01-02 120126" src="https://github.com/user-attachments/assets/5664cc7f-eff9-44f4-8715-917ba3e78246" />


### After: m4.large
<img width="1041" height="792" alt="Screenshot 2027-01-02 121220" src="https://github.com/user-attachments/assets/e05a3d0b-0771-4918-8997-bd9a24bab249" />


## What I learned
- Instance types offer different amounts of CPU and memory.
- Resizing keeps the same instance ID but causes downtime.
- An auto-assigned public IP changes after a stop and start.

## Possible improvement
Write an AWS CLI script that checks the instance status, stops it, changes its type and starts it again. Use an Elastic IP to keep the address fixed.

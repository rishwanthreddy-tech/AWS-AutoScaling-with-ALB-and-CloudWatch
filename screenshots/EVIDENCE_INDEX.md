# Execution Evidence

The screenshots in this folder document the AWS Console deployment.

- CloudWatch EC2 metrics: baseline instance metrics and per-instance CPU utilization.
- Target group: two registered EC2 targets are shown as Healthy.
- Auto Scaling group: desired capacity is 2 and instance health is 2/2 Healthy.
- Web application: the browser shows a successful response from an EC2 web server through the load balancer.
- CloudFormation Outputs: application URL, load balancer DNS, Auto Scaling group name, and target group ARN.
- CloudFormation Events: deployment completion evidence.
- Application Load Balancer: shown as Active and Internet-facing.

**Testing limitation:** The supplied CPU graphs show mostly low idle utilization. These screenshots verify deployment, application availability, healthy targets, and monitoring visibility, but do not prove a scale-out event. Capture the Auto Scaling group's Activity history showing a successful additional instance launch before claiming scale-out testing.

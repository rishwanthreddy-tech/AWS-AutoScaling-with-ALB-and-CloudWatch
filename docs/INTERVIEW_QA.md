# Viva and Interview Questions

1. **What is Amazon EC2?**  
   A virtual server service that provides resizable compute capacity in AWS.

2. **What is an Application Load Balancer?**  
   A Layer 7 load balancer that routes HTTP/HTTPS requests to registered targets using listener rules.

3. **What is a target group?**  
   A collection of registered targets, such as EC2 instances, that receive traffic from a load balancer.

4. **What is a health check?**  
   A periodic check used to determine whether a target is healthy and able to receive traffic.

5. **What is an Auto Scaling Group?**  
   A service configuration that maintains and adjusts a group of EC2 instances within configured capacity limits.

6. **What are minimum, desired, and maximum capacity?**  
   Minimum is the lower capacity boundary, desired is the target number of instances, and maximum is the upper boundary.

7. **What is target tracking scaling?**  
   A scaling policy that adjusts capacity to keep a selected metric near a target value, such as average CPU utilization.

8. **What is Amazon CloudWatch?**  
   AWS monitoring and observability service for metrics, logs, alarms, and dashboards.

9. **What is AWS CloudFormation?**  
   An infrastructure-as-code service that provisions and manages AWS resources from templates.

10. **Why use multiple Availability Zones?**  
    To improve resilience by distributing resources across separate Availability Zones.

11. **What does `Healthy` mean in the target group?**  
    The target has passed the configured health checks and is considered eligible to receive traffic.

12. **What did your screenshots verify?**  
    CloudFormation completed, the demo page responded, two target instances were healthy, the ASG was at desired capacity, and EC2 CloudWatch metrics were visible.

13. **Did the evidence prove scale-out?**  
    No. It proves the healthy two-instance deployment. A scaling activity-history record and capacity change are needed to prove scale-out.

14. **Why might scaling take time?**  
    Metrics need to be evaluated, an instance must launch, user data must finish, and the target must pass health checks.

15. **What would you improve for production?**  
    Use HTTPS, private subnets for application instances, least-privilege IAM, secure network controls, logging, patching, and alerting.

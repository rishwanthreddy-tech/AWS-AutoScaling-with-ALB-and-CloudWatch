# PROJECT REPORT
## AWS Auto Scaling with Application Load Balancer (ALB) and CloudWatch

**Student:** Peddireddy Rishwanth Reddy  
**Institution:** Nalla Narasimha Reddy Group of Institutions  
**Domain:** Cloud Computing / Amazon Web Services

## 1. Abstract
This project demonstrates a scalable web application infrastructure using Amazon Web Services. An Application Load Balancer distributes incoming HTTP requests across EC2 instances registered in a target group. An EC2 Auto Scaling Group maintains the required compute capacity, while Amazon CloudWatch provides performance metrics. AWS CloudFormation is used to provision the infrastructure as code.

## 2. Introduction
A web application hosted on a single server can become slow or unavailable when demand increases or a server fails. Load balancing and Auto Scaling help distribute traffic and maintain the required number of compute instances. This project implements these concepts using AWS managed services.

## 3. Objectives
1. Deploy a web application on Amazon EC2.
2. Distribute requests using an Application Load Balancer.
3. Maintain EC2 capacity with an Auto Scaling Group.
4. Monitor EC2 performance using CloudWatch.
5. Automate infrastructure creation using CloudFormation.
6. Verify application and target health through the AWS Console.

## 4. Technologies
| Service / Technology | Role |
|---|---|
| Amazon EC2 | Runs the web server |
| Application Load Balancer | Distributes HTTP traffic |
| EC2 Auto Scaling | Maintains and adjusts instance capacity |
| Amazon CloudWatch | Provides monitoring metrics |
| AWS CloudFormation | Provisions infrastructure |
| Amazon Linux 2023 | EC2 operating system |
| Apache HTTP Server | Serves the demo page |
| YAML | CloudFormation template format |

## 5. Architecture
Internet users connect to an internet-facing Application Load Balancer on HTTP port 80. The ALB forwards requests to a target group. The target group contains EC2 web instances managed by an Auto Scaling Group across two Availability Zones. CloudWatch metrics support the CPU target-tracking scaling policy.

## 6. Implementation Overview
1. **CloudFormation:** Created the stack `alb-autoscaling-demo`.
2. **Networking:** Configured a VPC, public subnets, an Internet Gateway, and routing.
3. **Load balancing:** Created an Application Load Balancer, HTTP listener, and target group.
4. **EC2 launch configuration:** Used a launch template to start Amazon Linux web instances and configure Apache.
5. **Auto Scaling:** Configured an Auto Scaling Group with minimum 2, desired 2, and maximum 4 instances in the project configuration.
6. **Monitoring:** Used CloudWatch EC2 metrics and an average CPU target-tracking policy.

## 7. Execution Evidence and Results
The supplied AWS Console screenshots show:
- CloudFormation stack `alb-autoscaling-demo` reaching `CREATE_COMPLETE`.
- The CloudFormation output values, including `ApplicationURL` and `AutoScalingGroupName`.
- The demo website successfully responding through the load balancer and displaying an instance ID and Availability Zone.
- Target group `alb-asg-demo-tg` with two registered targets, both marked `Healthy`.
- Auto Scaling Group `alb-autoscaling-demo-asg` at desired capacity, with 2 instances and 2/2 healthy.
- EC2 CloudWatch metric graphs for the selected time window.

**Result interpretation:** These screenshots verify successful deployment and healthy service at two instances. They do not demonstrate that the Auto Scaling Group actually increased or decreased capacity in response to load. A separate scaling activity-history screenshot is required to verify that behavior.

## 8. Testing
| Test | Observed evidence | Result |
|---|---|---|
| CloudFormation deployment | Stack event shows `CREATE_COMPLETE` | Passed |
| Website access | Demo page loaded through ALB URL | Passed |
| Target health | 2 targets show `Healthy` | Passed |
| Auto Scaling health | 2/2 healthy; at desired capacity | Passed |
| CloudWatch metrics | EC2 metric charts visible | Metrics view verified |
| Dynamic scale-out | No scaling activity evidence supplied | Not yet verified |

## 9. Advantages
- Distributes incoming requests across healthy instances.
- Maintains a configured minimum capacity.
- Can adjust compute capacity using a scaling policy.
- Provides visibility through CloudWatch.
- Makes infrastructure repeatable through CloudFormation.

## 10. Limitations and Security Considerations
This is a learning demonstration using public subnets and HTTP. It should not be treated as a production-ready design. A production deployment should consider HTTPS with ACM, private application subnets, least-privilege permissions, logging, patch management, and secure network rules. Scaling also takes time because new instances must launch and pass health checks.

## 11. Future Enhancements
- Configure HTTPS using AWS Certificate Manager.
- Place application instances in private subnets.
- Add CloudWatch alarms and notifications.
- Capture and document a controlled scaling test.
- Add application logging and a monitoring dashboard.
- Integrate a database if the application requires persistent data.

## 12. Conclusion
The project demonstrates how AWS services can work together to provide a load-balanced web application with managed EC2 capacity and monitoring. The supplied execution evidence confirms successful CloudFormation deployment, a working application endpoint, two healthy target instances, and CloudWatch metric visibility. A further load test and Auto Scaling activity-history check would complete verification of dynamic scaling.

## 13. References
- AWS CloudFormation: https://docs.aws.amazon.com/cloudformation/
- Amazon EC2: https://docs.aws.amazon.com/ec2/
- Elastic Load Balancing: https://docs.aws.amazon.com/elasticloadbalancing/
- EC2 Auto Scaling: https://docs.aws.amazon.com/autoscaling/ec2/
- Amazon CloudWatch: https://docs.aws.amazon.com/cloudwatch/

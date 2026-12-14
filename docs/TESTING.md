# Testing and Verification

## Verified from the submitted screenshots

| Area | What the screenshot shows | Status |
|---|---|---|
| CloudFormation | Stack `alb-autoscaling-demo` shows `CREATE_COMPLETE` in Events | Verified |
| Application endpoint | Browser displays `AWS Auto Scaling + ALB Demo` | Verified |
| Target group | `alb-asg-demo-tg`; two registered targets, both `Healthy` | Verified |
| Auto Scaling Group | `alb-autoscaling-demo-asg`; status `At desired capacity`; 2 instances; 2/2 healthy | Verified |
| CloudWatch | EC2 metric graphs are visible for selected instances/time range | Metrics view verified |
| Dynamic scaling | No Activity history showing a scale-out/scale-in action was supplied | Not yet verified |

## Additional test to complete dynamic scaling evidence

1. Open EC2 → Auto Scaling Groups → `alb-autoscaling-demo-asg`.
2. Open the **Activity** tab and capture the current instance count and recent activity.
3. If your lab policy permits, use a controlled workload on your own demo application only. Do not run load against any third-party system.
4. Monitor the ASG average CPU metric and the Activity history. Target tracking may take several minutes and scaling is not guaranteed from ordinary page refreshes.
5. Capture evidence of the capacity change and the reason shown in Activity history.
6. Stop the test workload and allow the group to return toward its target capacity.

Do not change minimum/maximum capacity or install load tools unless your AWS lab instructions permit it. If permissions are denied by an explicit service control policy, do not attempt to bypass the restriction; ask the lab administrator.

## Evidence filenames
- `screenshots/01-cloudwatch-ec2-metrics.png`
- `screenshots/02-target-group-two-healthy-targets.png`
- `screenshots/03-auto-scaling-group-two-healthy-instances.png`
- `screenshots/04-working-web-application.png`
- `screenshots/05-cloudformation-stack-outputs.png`
- `screenshots/06-cloudformation-events-stack-complete.png`
- `screenshots/07-cloudformation-events-resources.png`

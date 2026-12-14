# AWS Auto Scaling with Application Load Balancer (ALB) and CloudWatch

A beginner-friendly AWS cloud project that hosts a small web page on EC2 instances behind an Application Load Balancer. An EC2 Auto Scaling Group maintains capacity, and CloudWatch provides monitoring metrics. AWS CloudFormation automates infrastructure provisioning.

## Execution evidence supplied

The `screenshots/` directory contains 7 screenshots supplied by the project owner. They show:

- CloudFormation stack events with the stack reaching `CREATE_COMPLETE`.
- CloudFormation outputs, including the application URL and Auto Scaling Group name.
- The demo website responding and displaying an EC2 instance ID and Availability Zone.
- An Auto Scaling Group at desired capacity with **2/2 healthy** instances.
- A target group with **two Healthy registered targets**.
- EC2 CloudWatch metrics for two project instances (the metric screenshot also shows a separate instance name; do not attribute that third instance to this project without checking).

### Verified from screenshots

| Check | Evidence shown |
|---|---|
| CloudFormation stack | `CREATE_COMPLETE` |
| Web page | Page responds through ALB |
| Target group | 2 registered targets, both `Healthy` |
| Auto Scaling Group | At desired capacity; 2 instances; 2/2 healthy |
| Region | `eu-north-1` (Europe/Stockholm) |
| Group name | `alb-autoscaling-demo-asg` |
| Target group name | `alb-asg-demo-tg` |
| Stack name | `alb-autoscaling-demo` |

**Testing boundary:** The screenshots demonstrate a healthy deployment at a desired capacity of two. They do not show a scale-out/scale-in event. To claim that dynamic scaling was tested, capture Auto Scaling Group → Activity history showing a scaling action, and the instance count before and after.

## Architecture

```text
Internet users
     |
     v
Application Load Balancer (HTTP :80)
     |
     v
Target Group (HTTP :80; health check /)
     |
     +-----------------------+
     |                       |
     v                       v
EC2 web instance 1       EC2 web instance 2
     ^                       ^
     +---- Auto Scaling -----+
                 |
          CloudWatch metrics
                 |
      CPU target-tracking policy
```

## Repository structure

- `template.yaml` — CloudFormation template for a fresh learning deployment.
- `screenshots/` — user-provided execution screenshots.
- `architecture/architecture.svg` and `.png` — project architecture diagram.
- `docs/PROJECT_REPORT.md` — college-style project report.
- `docs/TESTING.md` — validation checklist and observed evidence.
- `docs/INTERVIEW_QA.md` — viva/interview questions.
- `docs/RESUME_LINKEDIN.md` — resume bullet and LinkedIn draft.
- `presentation.pptx` — project presentation.
- `project-report.pdf` — printable report.

## Important template note

The original CloudFormation template file from the running stack was not uploaded with the screenshots. `template.yaml` is a clean, illustrative reconstruction of the project architecture and settings discussed in the project work; it is **not verified as byte-for-byte identical** to the deployed stack. Compare it with CloudFormation → stack → Template before using it to update the existing stack.

## Deploy a new copy (optional)

1. Select the AWS region where you have permission (the supplied evidence is from `eu-north-1`).
2. Open CloudFormation → Create stack → With new resources.
3. Upload `template.yaml`.
4. Set a stack name, for example `alb-autoscaling-demo`.
5. Review parameters, permissions, and estimated charges.
6. Create the stack and wait for `CREATE_COMPLETE`.
7. Open the `ApplicationURL` output.
8. Verify EC2 → Target Groups → Targets and EC2 → Auto Scaling Groups.
9. Review CloudWatch metrics and Auto Scaling Activity history.

This learning template uses public subnets and an internet-facing HTTP load balancer. It is not a production security baseline. Production deployments should use HTTPS, private application subnets, least-privilege access, logging, patching, and appropriate network controls.

## Cleanup and cost

AWS resources can incur charges while running. When finished, delete the CloudFormation stack if you no longer need it. Wait for `DELETE_COMPLETE` and confirm resources are removed. Do not delete dependent resources manually while the stack is active.

## Publish to GitHub

Create an empty repository, then run these commands from the extracted project folder:

```bash
git init
git add .
git commit -m "Add AWS Auto Scaling ALB CloudWatch project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/aws-autoscaling-alb-cloudwatch.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Never commit AWS access keys, secret keys, passwords, private keys, or account credentials.

## Latest execution evidence

See [`screenshots/EVIDENCE_INDEX.md`](screenshots/EVIDENCE_INDEX.md) for the evidence index. The latest screenshots show the ALB as Active, two Healthy target instances, and CloudWatch CPU utilization metrics. The captured graphs show a low-utilization baseline, not a confirmed scale-out event.

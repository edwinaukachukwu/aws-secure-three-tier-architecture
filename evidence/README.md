## Implementation Evidence

### Evidence 01: Private EC2 Application Instance

This screenshot demonstrates the deployment of an Amazon EC2 application server within a private application subnet.

Security configurations demonstrated:
- No public IPv4 address
- Private application subnet placement
- No public DNS address
- IMDSv2 required

![Private EC2 Instance](./01-private-ec2-instance.webp)


### Evidence 02: Application Load Balancer Target Health

This screenshot demonstrates successful integration between the Application Load Balancer and the private EC2 application instance.

Validation results:
- One registered EC2 target
- Target health status: Healthy
- Application connectivity over HTTP port 80
- Successful load balancer health checks

![ALB Target Health](./02-alb-target-health.webp)

### Evidence 03: Web Application Deployment

This screenshot demonstrates successful browser access to the initial web application hosted on a private Amazon EC2 instance through an Application Load Balancer.

Validation results:
- Successful web application deployment
- Application accessibility through the ALB DNS endpoint
- Functional connectivity between the presentation and application tiers

The initial implementation used HTTP. HTTPS encryption using AWS Certificate Manager was identified as a future security enhancement.

![Web Application Deployment](./03-web-application-test.webp)



## Evidence Limitations

Screenshots represent selected implementation milestones.
Additional security controls were implemented and tested
during the lab and are documented in the main project README.

All deployed infrastructure was subsequently decommissioned
to prevent unnecessary AWS costs.



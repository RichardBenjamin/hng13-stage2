Blue/Green Deployment with Nginx — HNG13 Stage 2 (DevOps)

This project demonstrates the implementation of a Blue/Green deployment architecture using Nginx for intelligent traffic routing, automated failover, and controlled manual switching — all containerized within a Docker Compose environment.

The objective of this setup is to ensure high availability and zero downtime by automatically redirecting user traffic from the primary (Blue) environment to the secondary (Green) environment in the event of a service failure.

Overview of Features

Blue/Green deployment pattern using Nginx upstreams

Automated failover when the Blue service becomes unhealthy

Seamless recovery and traffic restoration upon Blue service stabilization

Dynamic Nginx configuration using environment variables and envsubst

Fully configurable via a .env file (compatible with local and CI environments)

Lightweight orchestration through Docker Compose with no rebuilds required

Structured logging and service isolation for production readiness

System Components
Component	Description
Nginx	Reverse proxy that routes traffic to Blue by default and automatically switches to Green when Blue becomes unhealthy.
Blue Service	The primary Node.js application that handles live traffic.
Green Service	The standby Node.js application, activated when the Blue service fails.
health_agent.sh	Custom shell script responsible for continuous health monitoring, failover management, and Nginx reloading.
Docker Compose	Orchestrates containerized services and injects environment variables into Nginx templates.
Prerequisites

Before running the stack, ensure the following dependencies are installed:

Docker and Docker Compose

Git (for cloning the repository)

Bash shell (Linux, macOS, or WSL recommended)

Internet connection (for downloading container images)

Setup Instructions
1. Clone the Repository
git clone https://github.com/CloudFay/hng13-stage2-devops.git
cd hng13-stage2-devops

2. Configure Environment Variables

Copy the example environment file and modify it as required:

cp .env.example .env


Example configuration:

BLUE_IMAGE=your-blue-image
GREEN_IMAGE=your-green-image
ACTIVE_POOL=blue
RELEASE_ID_BLUE=v1.0-blue
RELEASE_ID_GREEN=v1.0-green
PORT=8080

3. Deploy the Stack
docker-compose up -d

4. Verify Running Containers
docker ps


You should see three containers running: nginx-proxy, blue, and green.

Validation and Routing Tests
Verify Active Pool (Blue)
curl -i http://localhost:8080/version


Expected response:

HTTP/1.1 200 OK
X-App-Pool: blue
X-Release-Id: v1.0-blue


This confirms that Nginx is routing traffic to the Blue service.

Test Blue and Green Containers Individually
curl -i http://localhost:8081
curl -i http://localhost:8082

Simulating a Failure Scenario

To simulate a Blue service failure:

curl -X POST http://localhost:8081/chaos/start?mode=error


After a brief delay, verify the traffic redirection:

curl -i http://localhost:8080/version


Expected output:

X-App-Pool: green
X-Release-Id: v1.0-green


This confirms that the failover occurred automatically and without downtime.

Restoring the Blue Environment
curl -X POST http://localhost:8081/chaos/stop


Once Blue becomes healthy, the health agent detects the recovery and restores traffic to the Blue environment.

Project Structure
hng13-stage2-devops/
├── docker-compose.yml
├── .env.example
├── nginx/
│   └── nginx.conf.template
├── scripts/
│   └── health_agent.sh
├── README.md
└── DECISION.md

System Workflow

Nginx starts with a configuration dynamically generated from nginx.conf.template using environment variables.

health_agent.sh continuously monitors the /healthz endpoints of both Blue and Green services.

When Blue becomes unhealthy:

The script updates ACTIVE_POOL=green

Recreates the Nginx configuration using envsubst

Validates the configuration with nginx -t

Reloads Nginx dynamically (nginx -s reload)

Once Blue recovers, traffic is seamlessly redirected back.

This workflow ensures zero downtime and no client-side errors during service transitions.

Monitoring and Logs

To monitor Nginx and health agent activity:

docker logs nginx-proxy


Example log entries:

[health-agent] Blue unhealthy → switching to green
[health-agent] Blue recovered → switching back

Manual Environment Switching (Optional)

To manually change the active pool:

export ACTIVE_POOL=green
docker exec nginx-proxy nginx -s reload

Troubleshooting
Issue	Possible Cause	Recommended Action
Failover not detected	Health agent not running	Check logs: docker logs nginx-proxy
Nginx reload failure	Invalid configuration template	Validate using docker exec nginx-proxy nginx -t
Incorrect headers	Missing proxy forwarding	Review Nginx configuration
Chaos test fails	Application ports not exposed internally	Confirm internal port 8080 is accessible
File Reference
File	Description
.env.example	Template for environment variable configuration
docker-compose.yml	Defines all service containers and networking
nginx/nginx.conf.template	Base configuration template for Nginx
scripts/health_agent.sh	Implements health monitoring and failover logic
DECISION.md	Contains design rationale and technical decisions
Future Enhancements

Containerize health_agent.sh as a dedicated sidecar service

Integrate Prometheus and Grafana for monitoring and observability

Add Slack or webhook notifications for failover and recovery events

Implement rolling update support for controlled release transitions
DECISION.md
Overview

This document outlines the reasoning and design decisions behind the Stage 2 DevOps task: implementing an automated Blue/Green deployment setup using Nginx upstreams for seamless traffic switching and health-based failover.

Key Design Decisions
1. Use of Docker Compose

Docker Compose was chosen to orchestrate the Nginx, Blue, and Green containers due to the following benefits:

Simple YAML-based configuration

Convenient environment variable injection via the .env file

A portable setup that functions identically in both CI and local environments

2. Blue/Green Architecture

Blue serves as the active service.

Green acts as the standby (backup) service.

By default, Nginx routes traffic to the Blue service.

In the event of a failure, Nginx automatically retries and routes traffic to the Green service.

This configuration ensures zero downtime during application failures or deployment rollouts.

3. Dynamic Failover Agent (health_agent.sh)

A custom health monitoring script (health_agent.sh) runs within the Nginx container as part of the same service process, removing the need for an additional sidecar container.

The script performs the following tasks:

Continuously checks the /healthz endpoints of both Blue and Green services.

Detects when the active (Blue) service becomes unhealthy (due to timeout or a non-200 response).

Automatically updates the Nginx upstream target using envsubst and reloads Nginx (nginx -s reload).

Validates new configurations with nginx -t before applying changes.

Once the Blue service recovers, traffic is seamlessly switched back.

This approach removes dependency on external orchestrators such as Kubernetes or HAProxy while maintaining near real-time, zero-downtime failover using lightweight Docker and shell scripting.

4. Nginx Configuration Templating

The envsubst utility is used to dynamically render the Nginx configuration template, providing the following benefits:

Maintains a generic nginx.conf.template

Automatically adapts based on $ACTIVE_POOL and $RELEASE_ID variables

Eliminates manual configuration edits

5. Environment Parameterization

All configuration variables (images, release IDs, ports, and active pool identifiers) are defined in the .env file, enabling:

Seamless CI integration through variable injection

A unified Compose configuration for both local and automated environments

6. Exclusion of Third-Party Tools

External tools such as Consul, HAProxy, or Traefik were deliberately excluded to maintain simplicity and transparency.
Additionally, the task constraints disallow the use of service meshes or Kubernetes.

Trade-offs Considered

The solution prioritizes simplicity over full automation (manual toggling remains possible).

Nginx reloads are used instead of live upstream swaps, which is acceptable for a small-scale setup.

Health checks are performed every five seconds to balance responsiveness with stability.

Outcome

The final setup delivers:

A functional Blue/Green deployment

Automated failover with zero downtime

A CI-ready, clean, and maintainable design

Optional manual override capability

Future Improvements

Integration of a Prometheus exporter for health metrics

Utilization of Lua scripts or Nginx Plus for smoother live upstream rebalancing

Containerization of health_agent.sh as a lightweight sidecar service

Summary

This Blue/Green deployment demonstrates a lightweight, Docker-native failover architecture using Nginx and shell scripting. It effectively balances reliability, simplicity, and portability, adhering to DevOps best practices for CI-ready environments.
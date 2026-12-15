# Best Self-Hosted MCP Gateways [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> MCP gateways you can run on infrastructure you control: your own servers, Kubernetes cluster or cloud account.

**Disclosure:** maintained by a team whose clients include one of the companies listed here.

Every fact below, downsides included, was read on the project's own site or repository on 14 December 2026.

## Contents

- [Open Source](#open-source)
- [Commercial and Source-Available](#commercial-and-source-available)
- [At a glance](#at-a-glance)
- [How entries were picked](#how-entries-were-picked)

## Open Source

- [agentgateway](https://github.com/agentgateway/agentgateway) - Proxy for AI agents and MCP servers, with tool federation across stdio, HTTP and SSE transports and OAuth authentication. Downside: Tool access rules are [written as CEL expressions](https://agentgateway.dev/docs/standalone/latest/documentation/mcp/mcp-authz/), so someone on the team has to learn that syntax.
- [Bifrost](https://github.com/maximhq/bifrost) - Gateway for model calls that also connects to MCP servers and offers their tools to other MCP clients. Downside: [Role-based access control](https://docs.getbifrost.ai/enterprise/rbac) and [audit logs](https://docs.getbifrost.ai/enterprise/audit-logs) come with Bifrost Enterprise, not the open-source edition.
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway) - Docker CLI plugin that runs MCP servers in containers behind one endpoint, for one client or many. Downside: The standard setup needs Docker Desktop. On Docker Engine alone, you [install the gateway by hand](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/).
- [IBM ContextForge](https://github.com/IBM/mcp-context-forge) - Gateway, registry and proxy in front of MCP, A2A and REST or gRPC APIs, with an admin UI and plugins. Downside: Its README says [arm64 is not supported in production](https://github.com/IBM/mcp-context-forge#readme).
- [Kuadrant MCP Gateway](https://github.com/Kuadrant/mcp-gateway) - Envoy-based gateway that applies Istio and Gateway API policies for authentication, authorization and rate limits to MCP traffic. Downside: Clients on the 2025-11-25 MCP version need [a Redis session store](https://github.com/Kuadrant/mcp-gateway/blob/main/docs/guides/scaling.md) before you can run more than one replica.
- [LiteLLM](https://github.com/BerriAI/litellm) - Proxy that sends calls to many model providers and connects MCP servers to any of them. Downside: Single sign-on is free for up to 5 users. Past that, it [needs an Enterprise license](https://docs.litellm.ai/docs/enterprise).
- [MCPHub](https://github.com/samanhappy/mcphub) - Gateway and control plane that exposes connected MCP servers through stable endpoints for groups or single servers. Downside: Role-based control of admin permissions is in [the paid Enterprise edition](https://www.mcphub.app/pricing), not the open-source one.
- [Microsoft MCP Gateway](https://github.com/microsoft/mcp-gateway) - Reverse proxy and control plane that forwards MCP requests and deploys, updates and deletes MCP servers on Kubernetes. Downside: The current version works only with clients on [the 2026-07-28 MCP version](https://github.com/microsoft/mcp-gateway/blob/main/docs/mcp-2026-07-28.md).
- [Obot](https://github.com/obot-platform/obot) - MCP platform with a gateway, a server catalog and hosting for MCP servers as containers or Kubernetes workloads. Downside: The code is MIT, but it stops at [100 users](https://docs.obot.ai/enterprise/overview) unless you add an Enterprise license key.
- [Unla](https://github.com/AmoyLab/Unla) - Gateway that proxies MCP servers and turns REST APIs into MCP servers without code changes, with a management UI. Downside: Its [README](https://github.com/AmoyLab/Unla#readme) lists grouping MCP servers as not done yet, and says updates may break older setups.

## Commercial and Source-Available

These need a paid license for some or all production use.

- [mcpgate](https://github.com/Mcpgate-de/mcpgate) - Gateway that connects AI clients to 50+ enterprise tools, with PII pseudonymization, policy hooks and audit logging. Downside: It has [no official Helm chart](https://github.com/Mcpgate-de/mcpgate#readme) for Kubernetes, and production use past 5 users needs a paid plan.
- [Mintive](https://www.mintive.com/docs) - Managed gateway for agent tool calls and model calls that can also run on-premise. Downside: Self-hosting is only by contacting Mintive, and [pricing is by quote](https://www.mintive.com/pricing).
- [TrueFoundry](https://www.truefoundry.com/mcp-gateway) - MCP gateway in TrueFoundry's AI platform that registers internal APIs as MCP servers, with role-based access and audit logs. Downside: Running it in your own VPC or on-premise is part of [the Enterprise plan](https://www.truefoundry.com/pricing), so you have to contact sales.

## At a glance

| Gateway               | License                                       | How you run it                             |
| --------------------- | --------------------------------------------- | ------------------------------------------ |
| agentgateway          | Apache 2.0                                    | Kubernetes, or standalone from a YAML file |
| Bifrost               | Apache 2.0                                    | Docker, or one-click cloud templates       |
| Docker MCP Gateway    | MIT                                           | Docker                                     |
| IBM ContextForge      | Apache 2.0                                    | PyPI, Docker or Kubernetes                 |
| Kuadrant MCP Gateway  | Apache 2.0                                    | Kubernetes with Gateway API                |
| LiteLLM               | MIT, except the enterprise directory          | PyPI, Helm, or Terraform on AWS or GCP     |
| MCPHub                | Apache 2.0                                    | Docker                                     |
| Microsoft MCP Gateway | MIT                                           | Kubernetes                                 |
| Obot                  | MIT                                           | Docker or Kubernetes                       |
| Unla                  | MIT                                           | Bare metal, VMs, ECS or Kubernetes         |
| mcpgate               | BSL 1.1, free in production for up to 5 users | Docker Compose                             |
| Mintive               | Commercial                                    | Managed cloud, or self-hosted on request   |
| TrueFoundry           | Commercial                                    | Your VPC, on-premise or air-gapped         |

## How entries were picked

- The entry's own site or repository says that it sits between MCP clients and MCP servers, and that it runs on infrastructure you control.
- Open-source entries carry a license that GitHub detects or the repository states, and have a commit in the 90 days before the check date.
- Each entry names at least one downside, with a link to the page that states it.
- Archived projects are left out.
- Entries are in alphabetical order within each section, with no ranking.

## Contributing

Additions and corrections are welcome. Read the [contributing guide](contributing.md) first.

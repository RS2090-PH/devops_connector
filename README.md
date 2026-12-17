# Azure DevOps Connector

## Purpose

Develop a high-performance MCP connector that enables ChatGPT to manage Azure DevOps Git repositories with capabilities comparable to the existing GitHub connector, supporting collaborative software development, repository governance, and roadmap-driven development without manual file transfers.

## Objectives

1. **Functional parity:** Evaluate the GitHub connector's repository management capabilities and implement Azure DevOps equivalents for repository discovery and metadata, directory traversal, file retrieval and code search, file creation/modification/deletion, branch management, atomic multi-file commits, commit history and comparison, and pull request creation, review, and completion.
2. **Performance and efficiency:** Minimize repository operation latency through batching, bounded concurrency, connection reuse, efficient serialization, token caching, and fewer network round trips. Validate performance through measurable benchmarks.
3. **Security and authentication:** Secure ChatGPT-to-connector and connector-to-Azure DevOps authentication, respect repository permissions and branch policies, and prevent unauthorized operations and credential exposure.
4. **ChatGPT integration:** Provide a remotely accessible MCP server with reliable tool names, descriptions, input schemas, and response structures.
5. **Maintainability and reliability:** Follow established coding standards and roadmap methodology; favor simple, testable architecture, appropriate error handling, observability, and concurrency management.
6. **Deployment and operations:** Establish repeatable, cost-efficient Azure deployment, configuration, monitoring, versioning, and release management.

## Scope

The sole purpose of the connector is Azure DevOps Git repository management comparable to the GitHub connector. Azure Boards, Pipelines, Artifacts, Test Plans, and unrelated Azure DevOps services are outside scope.

## Proposed Technology Stack

C# and .NET 10, ASP.NET Core/Kestrel, official C# MCP SDK, Streamable HTTP, Azure DevOps REST API, Microsoft Entra ID, hosting to be selected during architecture research, minimal structured logging with Application Insights/OpenTelemetry where justified, and xUnit. No persistent database or external caching service initially. These selections remain subject to compatibility, authentication, and hosting verification during planning.

## Lightweight Architecture and Operating Targets

Use a single modular C# MCP service with direct Azure DevOps REST API calls. Avoid persistent repository storage, local clones where practical, databases, Redis, queues, background workers, and additional infrastructure unless a demonstrated requirement justifies them. Prefer in-memory caching where safe, standards-based authentication, and minimal structured logging.

Target monthly hosting costs of $0–$5, minimal maintenance, scale-to-zero where compatible, and connector processing overhead below 50 ms excluding external calls and cold starts. These are design targets, not guarantees. Develop locally first, evaluate secure ChatGPT connectivity, and select production hosting after measuring compatibility, cost, and latency.

## Project Governance

See [Agent Instructions](AGENTS.md), [Roadmap](ROADMAP.md), [Branch Management](Docs/BranchManagement.md), [Coding Standards](Docs/CodingStandards.md), and [Roadmap Management](Docs/RoadmapManagement.md).

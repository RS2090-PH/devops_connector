# Roadmap

Active and planned milestones, in sequential order. Follow each link for the authoritative specification, authorization, dependencies and evidence. Completed specifications reside in [Archive](Docs/Roadmap/Archive/README.md).

| ID | Milestone | Summary | Status | Dependencies |
| --- | --- | --- | --- | --- |
| [RM-001](Docs/Roadmap/Active/RM-001.md) | GitHub Connector Capability Analysis | Establish the functional baseline for connector parity by cataloging GitHub capabilities and limitations. | In progress | Available GitHub connector |
| [RM-002](Docs/Roadmap/Active/RM-002.md) | Azure DevOps API Analysis | Map baseline capabilities to Azure DevOps Git APIs and identify limitations. | Planned | RM-001 |
| [RM-003](Docs/Roadmap/Active/RM-003.md) | Technical Architecture | Define the connector architecture, technology stack, security boundaries and hosting strategy. | Planned | RM-001–002 |
| [RM-004](Docs/Roadmap/Active/RM-004.md) | Development Environment | Establish a reproducible development and testing environment for the connector. | Planned | RM-003 |
| [RM-005](Docs/Roadmap/Active/RM-005.md) | MCP Server Foundation | Establish the MCP server, transport, tool registration and response framework. | Planned | RM-004 |
| [RM-006](Docs/Roadmap/Active/RM-006.md) | Authentication and Authorization | Enable secure authentication and enforce authorization for ChatGPT and Azure DevOps requests. | Planned | RM-003–005 |
| [RM-007](Docs/Roadmap/Active/RM-007.md) | Repository Management | Provide authorized repository discovery, creation and metadata operations. | Planned | RM-002, RM-005–006 |
| [RM-008](Docs/Roadmap/Active/RM-008.md) | File and Directory Management | Enable reliable repository file retrieval, traversal, creation, modification and deletion. | Planned | RM-007 |
| [RM-009](Docs/Roadmap/Active/RM-009.md) | Branch and Reference Management | Enable branch discovery, creation, deletion and safe reference updates. | Planned | RM-007 |
| [RM-010](Docs/Roadmap/Active/RM-010.md) | Commit Management | Support atomic multi-file commits, commit history, comparisons and change retrieval. | Planned | RM-008–009 |
| [RM-011](Docs/Roadmap/Active/RM-011.md) | Pull Request Management | Support pull request creation, inspection, reviews, comments and policy-aware completion. | Planned | RM-007, RM-009–010 |
| [RM-012](Docs/Roadmap/Active/RM-012.md) | Repository Search | Provide supported repository and code search with documented limitations. | Planned | RM-002, RM-007–008 |
| [RM-013](Docs/Roadmap/Active/RM-013.md) | Performance Benchmarking and Optimization | Measure connector performance and optimize demonstrated bottlenecks against lightweight targets. | Planned | RM-005–012 |
| [RM-014](Docs/Roadmap/Active/RM-014.md) | Security and Reliability Validation | Validate security boundaries, concurrency, error handling and recovery behavior. | Planned | RM-006–013 |
| [RM-015](Docs/Roadmap/Active/RM-015.md) | Azure Deployment | Establish repeatable, minimal-cost Azure hosting, monitoring and deployment procedures. | Planned | RM-003, RM-013–014 |
| [RM-016](Docs/Roadmap/Active/RM-016.md) | ChatGPT Connector Integration | Validate connector discovery and authorized repository workflows through ChatGPT. | Planned | RM-005–006 |
| [RM-017](Docs/Roadmap/Active/RM-017.md) | Functional Parity Validation | Verify functional parity against the baseline and document any accepted capability gaps. | Planned | RM-001–002, RM-007–016 |
| [RM-018](Docs/Roadmap/Active/RM-018.md) | Production Release | Finalize release documentation, versioning, validation and operational handoff. | Planned | RM-017 |

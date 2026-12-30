# Jive Package Index

Public, machine-readable index of Jive packages (`jive-abstract-*`, `jive-connector-*`, `jive-resource-provider-*`, `jive-agentic-workflow-*`) maintained by [`@jive-sh/edge`](https://github.com/jive-sh/edge).

## Files

- `index.json`: Indexed public packages, latest versions, kinds, and validated connector/provider metadata.
- `blocklist.json`: Blocked packages/versions flagged as unsafe or malicious.
- `attestations.json`: Third-party package attestations and verification records.

Daemons and CLIs can poll `https://raw.githubusercontent.com/jive-sh/package-index/main/index.json` without hitting Jive's core Convex server.

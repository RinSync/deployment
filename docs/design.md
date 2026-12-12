# Build self-hosting templates

Status: draft / 0.1.0

Default single server plus PostgreSQL; optional Valkey, NATS and S3 when scale warrants. Explicit TLS and DNS configuration; no default secrets; pinned images at release, persistent volumes and backup/restore. Do not expose experimental endpoints publicly.

## Acceptance criteria

- Component follows the versioned protocol and fails closed on unsupported versions.
- Unit and integration tests cover invalid inputs and authorization failures.
- Cross-instance behavior is verified with independent authorities before claiming compatibility.
- No secrets in Git; document known limitations and deployment requirements.

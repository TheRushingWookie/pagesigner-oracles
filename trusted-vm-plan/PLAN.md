Trusted VM Historical Data Plan
================================

Purpose
-------
Create a discoverable fleet of trusted VMs that provide read-only access to
verifiable historical datasets for LLMs and other clients. The system should
prove (1) which image is running, (2) which dataset snapshot is mounted, and
(3) that responses are signed by a key bound to the VM boot process.

Scope
-----
- Build reproducible, immutable VM images.
- Store historical data in immutable snapshots.
- Provide a public verification bundle for each VM and dataset.
- Offer a discovery registry and a read-only query API for LLM access.

Out of Scope (initial)
----------------------
- Write access to datasets.
- Multi-cloud support (optional later).
- Interactive logins or SSH.

Existing Assets to Reuse
------------------------
- INSTALL.oracles: AMI creation flow and snapshot verification checks.
- notary/notaryserver.py: TLSNotary-style protocol for provenance.
- signing_server/signing_server.py: local signer.
- aws_query.py: signed AWS API URLs to prove instance state.

Architecture Overview (VM-based)
--------------------------------
1) Immutable base image
   - Build a minimal OS image with no SSH and no cloud-init user data.
   - Start notary and signing services at boot.
   - Generate a boot keypair and print the public key to console output.
2) Immutable dataset volumes
   - Each dataset release is an EBS snapshot (read-only).
3) Attestation bundle
   - Signed URLs for AWS APIs (DescribeInstances, DescribeVolumes, etc.).
   - Console output including boot public key.
   - Dataset manifest with hashes and metadata.
4) Discovery registry
   - Index of VMs/datasets with attestation bundle pointers.
5) Query API
   - Read-only endpoints that return signed responses.

Workstreams and Steps
---------------------

WS1: Image Build and Hardening
1. Choose a modern base OS (LTS) and pin package versions.
2. Create a reproducible build pipeline (Packer or equivalent).
3. Replace rc.local with systemd units for notary/signing services.
4. Disable SSH, cloud-init user data modules, and unnecessary services.
5. Print boot public key to console output for external attestation.
6. Document build hash and produce a signed build manifest.

Deliverables:
- Packer template (or equivalent).
- systemd unit files for notary/signing server.
- Build manifest with hashes and version identifiers.

WS2: Dataset Ingestion and Snapshotting
1. Define dataset schemas and naming conventions.
2. Ingest historical data via TLSNotary where provenance is required.
3. Normalize and store data on a dedicated volume.
4. Create an immutable snapshot for each dataset release.
5. Generate a dataset manifest:
   - File tree hash.
   - File content hash.
   - Snapshot ID, size, and timestamp.
6. Sign the dataset manifest with a release key.

Deliverables:
- Dataset schema docs.
- Snapshot and manifest generation scripts.
- Signed manifest format (JSON).

WS3: Attestation and Verification Tooling
1. Use aws_query.py to create signed API URLs for verifiers.
2. Bundle signed URLs, console output, and manifest in an attestation package.
3. Build a verifier CLI/SDK:
   - Validate API responses.
   - Extract and verify the boot public key.
   - Check instance launch/attach timing constraints.
   - Verify dataset snapshot and manifest signatures.

Deliverables:
- Attestation bundle schema.
- Verifier CLI/SDK (Python).

WS4: Discovery Registry
1. Define registry schema:
   - VM endpoint, region, dataset IDs, coverage, and attestation bundle URLs.
2. Implement as static JSON (initial) or a small service.
3. Sign registry entries with a registry key.

Deliverables:
- Registry schema and signed index.
- Simple hosting (S3 + CDN or a minimal API).

WS5: Query API for LLM Access
1. Define read-only endpoints by dataset:
   - Query by timestamp range, key, or doc ID.
2. Sign responses with the VM boot key.
3. Add rate limiting and basic abuse controls.

Deliverables:
- API spec (OpenAPI).
- Response signing and verification examples.

WS6: Operations, Security, and Monitoring
1. Key management:
   - Release signing key stored offline.
   - Boot keys are ephemeral and appear in console output.
2. Log immutability:
   - Append-only logs with periodic snapshotting.
3. Monitoring:
   - Health checks, availability, error rates.
4. Regular verification runs:
   - Automated attestation checks against live instances.

Deliverables:
- Ops runbook.
- Monitoring dashboards and alert thresholds.

Milestones and Sequencing
-------------------------
M0: Design and threat model
M1: Reproducible VM image and hardening baseline
M2: Dataset ingestion pipeline + snapshot creation
M3: Attestation bundle + verifier CLI
M4: Discovery registry + signed index
M5: Query API + LLM integration
M6: Security audit + operational readiness

Acceptance Criteria
-------------------
- A third party can verify a VM and dataset snapshot without trust in the
  operator beyond AWS and published manifests.
- Query responses are signed and verifiable against the boot public key.
- Dataset snapshots are immutable and hash-verified end-to-end.
- Registry entries are signed and tamper-evident.

Risk Register (Top Items)
-------------------------
1. Cloud account compromise -> mitigation: reproducible builds, offline keys,
   immutable snapshots, and external verification.
2. Image drift -> mitigation: build pipeline with checksums and pinned versions.
3. Data provenance gaps -> mitigation: TLSNotary proofs and signed manifests.
4. LLM abuse or overload -> mitigation: rate limits and caching.

Open Questions
--------------
1. Which datasets and update cadence are required?
2. Must we support multiple regions or clouds?
3. What query patterns will LLMs use most?
4. What verification level is required for external consumers?

# Blockchain-Based Enterprise Supply Chain Traceability Platform
## Technical Research Report & System Architecture Blueprint

**Document Version:** 1.0
<br/>
**Classification:** Internal Technical Whitepaper
<br/>
**Date:** March 2026

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Supply Chain Trust Problem Analysis](#2-supply-chain-trust-problem-analysis)
3. [End-to-End System Architecture](#3-end-to-end-system-architecture)
4. [Blockchain Anchoring Mechanism](#4-blockchain-anchoring-mechanism)
5. [Hyperledger Fabric Network Design](#5-hyperledger-fabric-network-design)
6. [Off-Chain Data Architecture](#6-off-chain-data-architecture)
7. [ERP Integration Strategy](#7-erp-integration-strategy)
8. [Supply Chain Event Data Model](#8-supply-chain-event-data-model)
9. [QR Verification System](#9-qr-verification-system)
10. [Regulatory Compliance](#10-regulatory-compliance)
11. [Target Enterprise Customers](#11-target-enterprise-customers)
12. [Competitive Landscape](#12-competitive-landscape)
13. [Risks and Challenges](#13-risks-and-challenges)
14. [Scalability Design](#14-scalability-design)
15. [Future Expansion Opportunities](#15-future-expansion-opportunities)
16. [Implementation Roadmap](#16-implementation-roadmap)
17. [Minimal Developer Blueprint](#17-minimal-developer-blueprint)

---

## 1. Executive Summary

### The Problem

Enterprise supply chains generate vast volumes of transactional data. This data recording everything from raw material harvest to retail delivery is captured inside ERP systems such as SAP, Oracle, and Tally. These systems are operationally excellent: they manage inventory, automate procurement, and generate financial records efficiently.

They share one structural limitation: all data lives inside a private, mutable database under the control of the enterprise that operates it. A database administrator can update a row. A privileged user can alter timestamps. A system integrator can backfill records. None of these changes leave cryptographically verifiable evidence.

This creates what this document calls the **trust gap** the inability of any external party (regulators, trade partners, consumers, auditors) to independently verify that supply chain records are authentic and unaltered.

### Why ERP Systems Cannot Solve This

ERP systems were not designed for external verifiability. They are internal operational tools. Their data integrity guarantees exist at the application layer (role-based access, audit logs, change history), but none of these mechanisms are independently tamper-evident. An audit log inside the same database it audits is not an independent witness.

When a company presents traceability records to a regulator or trade partner, the receiving party must either trust the presenting company or commission an expensive, time-consuming third-party audit. Neither option is scalable.

### The SUPE.AI Approach

SUPE.AI does not replace ERP systems. It wraps them with a cryptographic proof layer.

When a supply chain event occurs and is recorded in an ERP system, SUPE.AI:

1. Captures the critical event fields
2. Serializes the data into a canonical, deterministic format
3. Computes a SHA-256 hash of the serialized data
4. Anchors that hash onto a Hyperledger Fabric blockchain
5. Stores the raw event data in an off-chain PostgreSQL database

The result is a **Digital Chain-of-Custody Layer**: a cryptographic trail that anyone with authorization can use to verify that data has not been altered since the moment it was recorded.

### What This Delivers

| Stakeholder | Benefit |
|---|---|
| Enterprise | Immutable audit trail, reduced compliance overhead |
| Regulator | Independent verifiability without manual audit |
| Trade Partner | Verified provenance without relying on counterparty trust |
| Consumer | Scannable product history with cryptographic backing |
| Customs / Border Agencies | Machine-verifiable compliance documentation |

---

## 2. Supply Chain Trust Problem Analysis

### 2.1 Current Enterprise Traceability Limitations

Global supply chains involve multiple organizations, jurisdictions, and handoff points. A single food product may move through a farm, a processing facility, a cold storage warehouse, an export aggregator, a freight forwarder, a customs broker, an importer, a distribution center, and finally a retailer. Each of these entities operates a separate information system.

Current traceability relies on one of three mechanisms:

**1. Paper and PDF documentation**
Certificates of origin, phytosanitary certificates, and bills of lading are documents signed by humans. They can be forged. They cannot be automatically verified.

**2. ERP data exports**
When audited, companies export data from their ERP in spreadsheet or PDF format. This data has no provenance guarantee the export itself could be manipulated before it is shared.

**3. Third-party audits**
Certification bodies (SGS, Bureau Veritas, GLOBALG.A.P.) conduct physical inspections at intervals (annually, per shipment). These are expensive, slow, and point-in-time rather than continuous.

None of these mechanisms provide **continuous, automated, independently verifiable traceability**.

### 2.2 Tampering Risks in ERP Databases

ERP databases are relational systems (Oracle DB, HANA, SQL Server). The following attack surfaces exist:

**Privileged user manipulation**
Database administrators have direct write access. Audit logs stored in the same database can be modified or deleted by users with sufficient privilege. In SQL Server, a `sysadmin` can disable the transaction log reader. In SAP, basis administrators can execute direct RFC calls that bypass application-layer controls.

**Backdated record insertion**
Most ERP systems allow backdating of transactions. A "goods receipt" can be posted with a historical date, making a record appear to have been created earlier than it was. This is a legitimate business feature (posting-period corrections) that is also a traceability vulnerability.

**Integration-layer manipulation**
Data moving between ERP systems via middleware (MuleSoft, SAP PI/PO, Dell Boomi) passes through transformation layers where fields can be altered. Unless each transformation is logged cryptographically, there is no way to prove that data received by system B is identical to data sent by system A.

**Selective export manipulation**
When generating compliance reports, the extraction query can filter or transform data before export. The recipient of the report cannot know what the query was or whether the underlying data was altered.

### 2.3 Audit Challenges

Traditional audit processes face three structural problems:

**Volume**: A large food exporter may process tens of thousands of shipments per year. Human auditors cannot review every transaction.

**Latency**: Regulatory audits are typically annual or triggered by incidents. By the time an audit occurs, problematic records may have been altered and the original state is unrecoverable.

**Cross-organization gaps**: An audit covers one organization. Supply chain fraud often involves collusion across multiple entities. No single audit covers the full chain.

### 2.4 Compliance Requirements and Their Gaps

Current regulations are increasingly demanding continuous traceability:

- **FDA FSMA Section 204** requires food manufacturers to maintain Key Data Elements (KDEs) and Critical Tracking Events (CTEs) for defined food categories, with records producible within 24 hours of a request.
- **EU Deforestation Regulation (EUDR)** requires companies to demonstrate geographic origin of commodities (soy, palm, beef, coffee, cocoa, wood, rubber) with sufficient due diligence documentation.
- **FSSAI (India)** Food Safety and Standards Authority requires traceability systems for food businesses, particularly exporters.

The gap: these regulations require that records *exist*. They do not yet require that records be *cryptographically verifiable*. However, enforcement agencies increasingly cannot distinguish authentic records from manipulated ones, creating a market demand for systems that make this distinction automatic.

---

## 3. End-to-End System Architecture

### 3.1 Architectural Philosophy

SUPE.AI is built on three principles:

1. **Non-invasive integration**: ERP systems are not modified. SUPE.AI reads from them.
2. **Separation of data and proof**: Raw event data stays in a private database. Only cryptographic hashes go on-chain.
3. **Layered verification**: Multiple parties can independently verify the same event using only publicly available chain data and the hash function.

### 3.2 System Component Overview

<img width="5543" height="5330" alt="Untitled diagram-2026-03-11-133601" src="https://github.com/user-attachments/assets/1053a261-782a-4f94-ae47-40e3a81e4816" />

### 3.3 Event Flow — From ERP to Blockchain


### 3.4 Verification Flow

<img width="7160" height="4670" alt="Untitled diagram-2026-03-11-134203" src="https://github.com/user-attachments/assets/bfd6c17b-6090-46bf-9025-bd952cbb00ea" />

### 3.5 Component Responsibilities

| Component | Responsibility |
|---|---|
| ERP Watcher Service | Detect new events in ERP systems, extract and normalize data |
| API Gateway | Accept direct event submissions from ERP APIs, webhook endpoints |
| Message Queue | Decouple event ingestion from processing, guarantee delivery |
| Event Processor | Schema validation, orchestration, status management |
| Hashing Service | Canonical serialization and SHA-256 hash computation |
| Anchoring Service | Hyperledger Fabric client, chaincode invocation |
| PostgreSQL | Off-chain event storage with full event payloads |
| Hyperledger Fabric | Immutable distributed ledger for hash anchoring |
| Verification API | Hash recomputation, cross-referencing, result formatting |
| QR Generator | Encode batch_id into scannable verification links |

---

## 4. Blockchain Anchoring Mechanism

### 4.1 Why Hash Anchoring, Not Raw Data On-Chain

Storing raw supply chain records on a blockchain is operationally and commercially impractical:

**Performance**: Blockchain networks are not designed for high-throughput data storage. Hyperledger Fabric throughput is measured in hundreds to low thousands of transactions per second under optimal conditions. A single large food exporter can generate tens of thousands of events per day.

**Cost**: Even in a permissioned network, storage increases operational cost proportionally as the ledger grows. All peers must replicate all world state data.

**Privacy**: Supply chain event data contains commercially sensitive information pricing, volumes, supplier identities, routes. Putting raw data on a shared ledger (even permissioned) exposes this to all network participants.

**Regulatory constraints**: GDPR and India's DPDP Act create problems for storing personal or organizational data on append-only ledgers where deletion is impossible.

**The hash solves all of these**: A SHA-256 hash is 32 bytes. It reveals nothing about the underlying data. It can be stored on-chain for a fraction of the cost. It provides full tamper evidence any change to the original data produces a different hash.

### 4.2 Canonical Data Serialization

For hashes to be reproducible and verifiable, the serialization process must be deterministic. The same event data must always produce the same byte sequence before hashing.

**Serialization rules:**

1. Use JSON as the serialization format.
2. Sort all object keys alphabetically (recursive).
3. Remove all whitespace (compact format, no indentation).
4. Normalize string encoding to UTF-8.
5. Represent all timestamps as ISO 8601 UTC strings: `2026-03-11T14:30:00.000Z`.
6. Represent all numeric values without trailing zeros.
7. Exclude fields marked as non-canonical (e.g., internal database IDs, processing metadata).

**Canonical field set** — only these fields are included in the hash:

```
batch_id, event_type, location, operator_id, org_id, product_id,
quantity, timestamp, unit, [event-specific fields]
```

### 4.3 Hashing Pipeline (Pseudocode)

```python
def compute_event_hash(event: dict) -> str:
    """
    Compute a deterministic SHA-256 hash for a supply chain event.

    Args:
        event: Raw event dictionary from ERP or API

    Returns:
        Hex-encoded SHA-256 hash string
    """

    # Step 1: Extract canonical fields only
    canonical_fields = [
        "batch_id", "event_type", "location", "operator_id",
        "org_id", "product_id", "quantity", "timestamp", "unit"
    ]

    # Add event-type-specific canonical fields
    event_type_fields = get_event_type_fields(event["event_type"])
    canonical_fields.extend(event_type_fields)

    # Step 2: Build canonical object with only canonical fields
    canonical = {k: event[k] for k in canonical_fields if k in event}

    # Step 3: Normalize values
    canonical = normalize_values(canonical)
    # - Convert all datetimes to ISO 8601 UTC
    # - Strip string whitespace
    # - Normalize numeric precision

    # Step 4: Sort keys recursively
    canonical = recursive_sort_keys(canonical)

    # Step 5: Serialize to compact JSON (no whitespace)
    serialized = json.dumps(canonical, separators=(",", ":"), ensure_ascii=False)

    # Step 6: Encode to UTF-8 bytes
    encoded = serialized.encode("utf-8")

    # Step 7: Compute SHA-256
    hash_bytes = hashlib.sha256(encoded).digest()

    # Step 8: Return hex string
    return hash_bytes.hex()


def recursive_sort_keys(obj):
    if isinstance(obj, dict):
        return {k: recursive_sort_keys(v) for k in sorted(obj.keys())}
    elif isinstance(obj, list):
        return [recursive_sort_keys(item) for item in obj]
    else:
        return obj
```

### 4.4 Blockchain Anchoring (Pseudocode)

```python
def anchor_event_hash(
    event_id: str,
    event_hash: str,
    org_id: str,
    batch_id: str,
    event_type: str,
    timestamp: str
) -> dict:
    """
    Submit hash anchoring transaction to Hyperledger Fabric.

    Returns:
        dict with tx_id, block_number, anchor_timestamp
    """

    # Build chaincode invocation arguments
    args = {
        "event_id": event_id,
        "event_hash": event_hash,
        "org_id": org_id,
        "batch_id": batch_id,
        "event_type": event_type,
        "source_timestamp": timestamp,
        "anchor_timestamp": datetime.utcnow().isoformat() + "Z"
    }

    # Submit transaction to Fabric network
    # Uses Fabric SDK (fabric-sdk-py or fabric-gateway)
    response = fabric_client.submit_transaction(
        channel="supplychain-channel",
        chaincode="anchor-registry",
        function="RecordHash",
        args=[json.dumps(args)],
        endorsing_orgs=["Org1MSP", "Org2MSP"]  # per endorsement policy
    )

    return {
        "tx_id": response.transaction_id,
        "block_number": response.block_number,
        "anchor_timestamp": args["anchor_timestamp"]
    }
```

### 4.5 Verification (Pseudocode)

```python
def verify_event(event_id: str) -> VerificationResult:
    """
    Verify that an event stored in PostgreSQL matches its on-chain anchor.
    """

    # Step 1: Fetch event from off-chain database
    event = db.query("SELECT * FROM events WHERE event_id = $1", [event_id])
    if not event:
        return VerificationResult(status="NOT_FOUND")

    # Step 2: Recompute hash from stored event data
    recomputed_hash = compute_event_hash(event.data)

    # Step 3: Compare with stored hash in database
    if recomputed_hash != event.stored_hash:
        return VerificationResult(
            status="TAMPERED",
            detail="Off-chain data hash does not match stored hash"
        )

    # Step 4: Query on-chain anchor
    on_chain_record = fabric_client.evaluate_transaction(
        channel="supplychain-channel",
        chaincode="anchor-registry",
        function="GetHash",
        args=[event_id]
    )

    # Step 5: Compare recomputed hash with on-chain hash
    if recomputed_hash != on_chain_record["event_hash"]:
        return VerificationResult(
            status="TAMPERED",
            detail="Off-chain data hash does not match blockchain anchor"
        )

    return VerificationResult(
        status="VERIFIED",
        event_id=event_id,
        tx_id=on_chain_record["tx_id"],
        block_number=on_chain_record["block_number"],
        anchor_timestamp=on_chain_record["anchor_timestamp"],
        event_data=event.data
    )
```

### 4.6 Chaincode (Smart Contract) — AnchorRegistry

```go
// AnchorRegistry chaincode in Go (Hyperledger Fabric)

package main

import (
    "encoding/json"
    "fmt"
    "time"

    "github.com/hyperledger/fabric-contract-api-go/contractapi"
)

type AnchorRecord struct {
    EventID         string `json:"event_id"`
    EventHash       string `json:"event_hash"`
    OrgID           string `json:"org_id"`
    BatchID         string `json:"batch_id"`
    EventType       string `json:"event_type"`
    SourceTimestamp string `json:"source_timestamp"`
    AnchorTimestamp string `json:"anchor_timestamp"`
    TxID            string `json:"tx_id"`
}

type AnchorRegistry struct {
    contractapi.Contract
}

// RecordHash anchors an event hash on the ledger.
// Can only be called once per event_id (write-once semantics).
func (a *AnchorRegistry) RecordHash(
    ctx contractapi.TransactionContextInterface,
    argsJSON string,
) error {
    var args AnchorRecord
    if err := json.Unmarshal([]byte(argsJSON), &args); err != nil {
        return fmt.Errorf("invalid arguments: %w", err)
    }

    // Enforce write-once: check if event_id already anchored
    existing, err := ctx.GetStub().GetState(args.EventID)
    if err != nil {
        return fmt.Errorf("state read error: %w", err)
    }
    if existing != nil {
        return fmt.Errorf("event %s already anchored: immutable", args.EventID)
    }

    // Set the anchor timestamp and tx_id from fabric context
    args.AnchorTimestamp = time.Now().UTC().Format(time.RFC3339Nano)
    args.TxID = ctx.GetStub().GetTxID()

    // Validate hash format (must be 64-char hex = SHA-256)
    if len(args.EventHash) != 64 {
        return fmt.Errorf("invalid hash length: expected SHA-256 hex (64 chars)")
    }

    recordBytes, err := json.Marshal(args)
    if err != nil {
        return fmt.Errorf("serialization error: %w", err)
    }

    return ctx.GetStub().PutState(args.EventID, recordBytes)
}

// GetHash retrieves an anchored record by event_id.
func (a *AnchorRegistry) GetHash(
    ctx contractapi.TransactionContextInterface,
    eventID string,
) (*AnchorRecord, error) {
    recordBytes, err := ctx.GetStub().GetState(eventID)
    if err != nil {
        return nil, fmt.Errorf("state read error: %w", err)
    }
    if recordBytes == nil {
        return nil, fmt.Errorf("event %s not found on ledger", eventID)
    }

    var record AnchorRecord
    if err := json.Unmarshal(recordBytes, &record); err != nil {
        return nil, fmt.Errorf("deserialization error: %w", err)
    }

    return &record, nil
}

// GetBatchHistory returns all anchored events for a given batch_id.
// Uses CouchDB rich query (requires CouchDB state database).
func (a *AnchorRegistry) GetBatchHistory(
    ctx contractapi.TransactionContextInterface,
    batchID string,
) ([]*AnchorRecord, error) {
    query := fmt.Sprintf(`{"selector":{"batch_id":"%s"}}`, batchID)

    resultsIterator, err := ctx.GetStub().GetQueryResult(query)
    if err != nil {
        return nil, err
    }
    defer resultsIterator.Close()

    var records []*AnchorRecord
    for resultsIterator.HasNext() {
        result, err := resultsIterator.Next()
        if err != nil {
            return nil, err
        }
        var record AnchorRecord
        if err := json.Unmarshal(result.Value, &record); err != nil {
            return nil, err
        }
        records = append(records, &record)
    }

    return records, nil
}
```

---

## 5. Hyperledger Fabric Network Design

### 5.1 Why Hyperledger Fabric

SUPE.AI operates in an enterprise B2B context. A public blockchain (Ethereum, Solana) is inappropriate for the following reasons:

- Transaction costs are variable and unpredictable (gas fees)
- All data is globally public by default
- No native concept of organizational identity
- Throughput limitations under real-world conditions
- Regulatory uncertainty around cryptocurrency-adjacent infrastructure

Hyperledger Fabric is purpose-built for enterprise multi-organization scenarios:

- Permissioned: only credentialed organizations can participate
- No cryptocurrency: transactions have no cost beyond infrastructure
- Channel-based privacy: organizations can share subsets of data bilaterally
- MSP (Membership Service Provider): X.509 certificate-based identity
- Pluggable consensus: no proof-of-work overhead

### 5.2 Network Structure

<img width="8192" height="1297" alt="Untitled diagram-2026-03-11-134342" src="https://github.com/user-attachments/assets/ed061411-36d3-49a3-9b10-da8488af6491" />


### 5.3 Channel Design

Channels in Hyperledger Fabric are isolated communication pathways with separate ledgers. SUPE.AI uses a multi-channel architecture:

| Channel | Participants | Purpose |
|---|---|---|
| `supplychain-global` | All orgs | Public hash anchoring, cross-org verification |
| `org-bilateral-{orgA}-{orgB}` | Two specific orgs | Bilateral data sharing for commercial sensitivity |
| `regulatory-{jurisdiction}` | Orgs + regulatory body | Compliance reporting, audit access |

The global channel is where all hash anchors are recorded. Bilateral channels can optionally store additional context that only two parties share. Regulatory channels give auditors read access without exposing full commercial relationships.

### 5.4 Membership Service Provider (MSP)

Each organization has its own Certificate Authority (CA), typically run by Fabric CA. Identities are X.509 certificates signed by the organization's CA.

Identity hierarchy:
```
Root CA (SUPE.AI)
├── Intermediate CA (Org1)
│   ├── Peer certs (Org1 peers)
│   ├── Admin certs (Org1 admins)
│   └── Client certs (Org1 API clients)
├── Intermediate CA (Org2)
│   └── ...
└── Ordering Service Identity
```

Enrolling a new enterprise on SUPE.AI involves:
1. SUPE.AI issues an intermediate CA certificate to the enterprise
2. The enterprise generates peer and admin certificates under their CA
3. The enterprise's MSP definition is added to the channel configuration

### 5.5 Ordering Service

The ordering service uses **Raft consensus** (the recommended production ordering service for Hyperledger Fabric 2.x). Raft is a crash fault tolerant (CFT) consensus protocol. For five Raft nodes, the network tolerates two node failures.

SUPE.AI operates the ordering service in a multi-datacenter configuration for high availability. Enterprise customers do not operate orderers in the initial deployment model — SUPE.AI operates ordering as a managed service, similar to how cloud providers operate shared infrastructure.

### 5.6 Endorsement Policy

The endorsement policy for `AnchorRegistry.RecordHash` is:

```
AND('SUPE_AI.peer', OR('SubmittingOrg.peer'))
```

This means every anchoring transaction must be endorsed by at least one SUPE.AI peer and at least one peer from the organization submitting the event. This prevents SUPE.AI from forging records on behalf of enterprises, and prevents enterprises from submitting records that SUPE.AI has not validated.

For `GetHash` (query operations), no endorsement is required queries are read-only and do not modify world state.

### 5.7 Governance Model

| Decision | Authority |
|---|---|
| Add new organization to network | SUPE.AI + majority of existing orgs |
| Upgrade chaincode | SUPE.AI + 2/3 of organizations |
| Channel configuration changes | Affected channel members majority |
| Add new channel | Requesting organizations + SUPE.AI |
| Revoke organization access | SUPE.AI + majority vote |

Governance is encoded in Hyperledger Fabric channel policies. Network configuration changes require policy signatures before the ordering service accepts them.

---

## 6. Off-Chain Data Architecture

### 6.1 Why Off-Chain Storage Is Necessary

The blockchain stores only hashes. To present a meaningful traceability view to a user verifying a product, the system needs the actual event data. Off-chain storage serves this need.

Reasons for off-chain rather than on-chain data:

- **Privacy**: Supplier names, volumes, routes are commercially sensitive
- **Size**: A single shipment event may include document attachments, sensor readings, multi-field records far too large for efficient on-chain storage
- **Query flexibility**: Business queries (filter by date, by location, by product) require a relational query engine blockchain query capability is limited
- **GDPR compliance**: Data deletion requirements cannot be met on an append-only ledger

### 6.2 PostgreSQL Schema

```sql
-- Organizations registered on the platform
CREATE TABLE organizations (
    org_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_name        VARCHAR(255) NOT NULL,
    org_type        VARCHAR(50) NOT NULL,  -- exporter, processor, logistics, retailer, regulator
    fabric_msp_id   VARCHAR(128) UNIQUE NOT NULL,
    country         CHAR(2) NOT NULL,      -- ISO 3166-1 alpha-2
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    status          VARCHAR(20) NOT NULL DEFAULT 'active'
);

-- Product definitions
CREATE TABLE products (
    product_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organizations(org_id),
    product_name    VARCHAR(255) NOT NULL,
    product_code    VARCHAR(128) NOT NULL,
    product_type    VARCHAR(50) NOT NULL,  -- raw_material, processed, packaged
    hs_code         VARCHAR(10),           -- Harmonized System code for customs
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Batch definitions (groups of product units that move together)
CREATE TABLE batches (
    batch_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES products(product_id),
    org_id          UUID NOT NULL REFERENCES organizations(org_id),
    batch_code      VARCHAR(128) NOT NULL,  -- ERP-side lot/batch number
    quantity        NUMERIC(15, 4) NOT NULL,
    unit            VARCHAR(20) NOT NULL,   -- kg, MT, units, liters
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(org_id, batch_code)
);

-- Supply chain events (the core table)
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    batch_id        UUID NOT NULL REFERENCES batches(batch_id),
    org_id          UUID NOT NULL REFERENCES organizations(org_id),
    event_type      VARCHAR(50) NOT NULL,   -- harvest, processing, packaging, shipment, etc.
    event_data      JSONB NOT NULL,         -- Full event payload (canonical fields + extras)
    canonical_json  TEXT NOT NULL,          -- Exact string that was hashed
    event_hash      VARCHAR(64) NOT NULL,   -- SHA-256 hex of canonical_json
    source_timestamp TIMESTAMPTZ NOT NULL,  -- Timestamp from ERP source
    ingested_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    anchor_status   VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- anchor_status: pending | anchoring | anchored | failed
    tx_id           VARCHAR(128),           -- Fabric transaction ID (set after anchoring)
    block_number    BIGINT,                 -- Fabric block number
    anchor_timestamp TIMESTAMPTZ,          -- When anchoring tx was submitted
    erp_source      VARCHAR(50),           -- sap | oracle | tally | api | manual
    erp_event_id    VARCHAR(255),          -- Original ERP event/document ID
    UNIQUE(event_hash)
);

-- Verification audit log
CREATE TABLE verification_logs (
    log_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    batch_id        UUID REFERENCES batches(batch_id),
    event_id        UUID REFERENCES events(event_id),
    verifier_type   VARCHAR(50) NOT NULL,   -- consumer, regulator, partner, system
    verifier_id     VARCHAR(255),           -- optional identifier of verifier
    verification_result VARCHAR(20) NOT NULL, -- verified, tampered, not_found
    verified_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ip_address      INET,
    user_agent      TEXT
);

-- QR codes linking to batch verification
CREATE TABLE qr_codes (
    qr_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    batch_id        UUID NOT NULL REFERENCES batches(batch_id),
    qr_code_url     TEXT NOT NULL,
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    generated_by    UUID REFERENCES organizations(org_id)
);
```

### 6.3 Indexing Strategy

```sql
-- Core lookup indices
CREATE INDEX idx_events_batch_id ON events(batch_id);
CREATE INDEX idx_events_org_id ON events(org_id);
CREATE INDEX idx_events_event_type ON events(event_type);
CREATE INDEX idx_events_source_timestamp ON events(source_timestamp DESC);
CREATE INDEX idx_events_anchor_status ON events(anchor_status) WHERE anchor_status != 'anchored';
CREATE INDEX idx_events_event_hash ON events(event_hash);
CREATE INDEX idx_events_erp_event_id ON events(org_id, erp_event_id);

-- JSONB indices for common query patterns
CREATE INDEX idx_events_data_location ON events USING GIN((event_data -> 'location'));
CREATE INDEX idx_events_data_gin ON events USING GIN(event_data);

-- Verification log indices
CREATE INDEX idx_verification_logs_batch ON verification_logs(batch_id, verified_at DESC);
CREATE INDEX idx_verification_logs_event ON verification_logs(event_id, verified_at DESC);

-- Partitioning strategy for events table at scale
-- Partition by month on source_timestamp
-- Implement using declarative partitioning in PostgreSQL 12+
```

### 6.4 Storage Optimization

**Partitioning**: Partition the `events` table by month on `source_timestamp`. This keeps query performance high as data volumes grow by pruning partitions outside the query range.

**Archival**: Events older than 24 months with `anchor_status = 'anchored'` can have their `canonical_json` field cleared (the hash remains, and the hash is what matters for verification). Raw `event_data` JSONB is retained for traceability display.

**Canonical JSON storage**: The `canonical_json` field stores the exact string that was hashed. This is stored separately from `event_data` to guarantee that re-verification uses the exact byte sequence that was hashed, not a re-serialization that could introduce subtle differences.

### 6.5 Privacy Considerations

The off-chain database is not public. It is a private SUPE.AI-operated database. Access to event data is controlled by organization-level authorization.

Data isolation by organization: each query against the events table includes an `org_id` filter enforced at the API layer. An organization cannot query another organization's events unless a sharing agreement is recorded in the `data_sharing_agreements` table.

For cross-border data residency compliance (EU GDPR, India DPDP), the database can be deployed in region-specific instances with event data replicated only within the allowed region. Hashes, being non-personal by design, can flow freely across regions.

---

## 7. ERP Integration Strategy

### 7.1 Core Principle: Non-Invasive Integration

SUPE.AI does not modify ERP systems. It does not require ERP vendors to change their products. It does not require enterprises to upgrade or reconfigure their ERP. This is a hard design constraint enterprises will not accept platforms that modify production ERP configuration.

Integration is read-only from the ERP's perspective. SUPE.AI either listens to event streams produced by the ERP, polls for new records, or accepts API pushes.

### 7.2 Integration Methods

#### Method 1: ERP Watcher Service (Database Change Data Capture)

The most reliable integration for SAP and Oracle. A lightweight agent runs alongside the ERP, monitoring specific database tables for new or changed records.
<img width="5520" height="522" alt="Untitled diagram-2026-03-11-134444" src="https://github.com/user-attachments/assets/44c6c944-6a74-41b4-8b53-77d2c7779bcc" />


**Technology**: Debezium is the standard open-source CDC framework. It connects to database transaction logs (binlog for MySQL, WAL for PostgreSQL, LogMiner for Oracle, CDC tables for SQL Server/SAP HANA) and emits change events for each row modification.

**What is captured**: INSERT events on specific tables:
- SAP: LIKP/LIPS (deliveries), VBAK/VBAP (sales orders), MIGO (goods movements), WM tables
- Oracle SCM: WSH_DELIVERY_DETAILS, MTL_MATERIAL_TRANSACTIONS, INV_LOT_TRANSACTIONS

**Configuration per ERP type**:

| ERP | CDC Mechanism | Latency |
|---|---|---|
| SAP HANA | SAP HANA System Replication + Debezium HANA connector | <30 seconds |
| Oracle DB | LogMiner via Debezium Oracle connector | <60 seconds |
| PostgreSQL-backed ERP | Debezium PostgreSQL connector (WAL) | <5 seconds |
| SQL Server | CDC tables via Debezium SQL Server connector | <30 seconds |
| Tally | No native CDC; use polling or Tally XML API | 5-15 minutes |

#### Method 2: REST API / Webhook Push

For ERP systems with outbound API capability, enterprises configure their ERP to POST event data to the SUPE.AI API Gateway when specific events occur.

SAP supports this via:
- SAP Event Mesh (BTP)
- SAP Integration Suite / CPI
- Custom BAdI implementations that call external REST endpoints

Oracle EFT supports this via:
- Oracle Integration Cloud (OIC)
- BPEL process invocations

This method is lower latency than CDC but requires enterprise IT effort to configure.

#### Method 3: Message Queue Integration

Enterprises already running middleware (MuleSoft, IBM MQ, Azure Service Bus) can route supply chain events to a SUPE.AI Kafka topic or AMQP endpoint. This is integration at the middleware layer rather than the ERP layer.

#### Method 4: File-Based / Scheduled Batch

Lowest effort, highest latency. The ERP generates a periodic export file (CSV, XML, EDIFACT) that SUPE.AI ingests. Used for legacy systems where real-time integration is impractical.

This is not suitable for the real-time verification use case but is sufficient for compliance reporting workflows.

### 7.3 ERP Watcher Service Architecture

<img width="1509" height="4561" alt="Untitled diagram-2026-03-11-134529" src="https://github.com/user-attachments/assets/8fb94834-4020-4b9a-91f1-0c53f1a1981d" />


The Connector Agent is a lightweight process (deployed as a Docker container in the enterprise's network) that:

1. Consumes CDC events from the local message broker
2. Filters for relevant supply chain events (configurable per ERP schema)
3. Transforms ERP-specific field names to SUPE.AI canonical event schema
4. Forwards events to the SUPE.AI Ingestion API over TLS
5. Maintains a cursor/offset to resume from last position on restart
6. Provides a dead-letter queue for failed transformations

### 7.4 Field Mapping Configuration

Each ERP integration requires a field mapping configuration file. Example for SAP delivery events:

```yaml
# sap-delivery-mapping.yaml
source_table: LIPS  # SAP delivery item table
event_type_map:
  "601": shipment         # goods issue
  "101": warehouse_arrival  # goods receipt

field_mappings:
  batch_id: CHARG         # SAP batch/lot number
  product_id: MATNR       # Material number
  quantity: LFIMG         # Actual delivery quantity
  unit: VRKME             # Sales unit of measure
  timestamp: ERDAT + ERZET  # Creation date + time (combine to ISO8601)
  org_id: VKORG           # Sales organization
  location: WERKS         # Plant/site code
  operator_id: ERNAM      # Created by (user)

location_lookup:
  # Map SAP plant codes to standardized location format
  table: T001W
  key: WERKS
  fields: [NAME1, ORT01, LAND1]  # Name, City, Country
```

### 7.5 Real-World Integration Challenges

**Challenge 1: ERP field naming inconsistency**
SAP alone has thousands of table structures. Different SAP implementations (S/4HANA vs. ECC vs. industry-specific like SAP IS-Retail) use different table structures for the same business process. Field mapping configurations must be validated per customer implementation.

*Mitigation*: Maintain a library of pre-built mapping configurations for common SAP/Oracle modules. Offer a mapping configuration tool. Charge professional services for custom integrations.

**Challenge 2: Data quality from source**
ERP data is often inconsistent missing lot numbers, free-text location fields, non-standard UOM codes. Garbage in, garbage anchored.

*Mitigation*: Schema validation at the Event Processor layer. Events that fail validation are routed to a review queue with alerts to the enterprise. Never anchor invalid events.

**Challenge 3: Network connectivity and security**
Enterprises are reluctant to open firewall ports outbound from ERP environments. Security teams require detailed connector architecture reviews.

*Mitigation*: The Connector Agent only makes outbound HTTPS (port 443) connections to SUPE.AI no inbound ports required. Provide connector source code for enterprise security review. Offer on-premises deployment option for highly sensitive environments.

**Challenge 4: ERP system performance impact**
Poorly designed CDC can increase database load and impact ERP performance.

*Mitigation*: Use transaction log reading (Debezium) rather than polling queries. Log reading is a separate I/O path that does not impact the primary database engine. Tested under load before enterprise rollout.

---

## 8. Supply Chain Event Data Model

### 8.1 Universal Event Schema

All supply chain events share a common base schema. Event-type-specific fields are added as extensions.

```json
{
  "event_id": "uuid-v4",
  "schema_version": "1.0",
  "event_type": "shipment",
  "batch_id": "BATCH-2026-COFFEE-00423",
  "product_id": "uuid-v4",
  "org_id": "uuid-v4",
  "operator_id": "user-id-or-system-id",
  "quantity": 2400.00,
  "unit": "kg",
  "location": {
    "name": "Coorg Processing Unit 3",
    "coordinates": {
      "lat": 12.3375,
      "lon": 75.8069
    },
    "country": "IN",
    "state": "KA",
    "facility_code": "IN-KA-COORG-PU03"
  },
  "timestamp": "2026-03-11T08:30:00.000Z",
  "erp_event_id": "SAP-DELIVERY-0090045231",
  "erp_source": "sap",
  "event_data": {}
}
```

### 8.2 Event Types and Schemas

#### Harvest Event
```json
{
  "event_type": "harvest",
  "event_data": {
    "farm_id": "FARM-COORG-00112",
    "farm_area_ha": 4.2,
    "crop_variety": "Arabica S795",
    "harvest_method": "selective_picking",
    "weather_conditions": "sunny",
    "certifications": ["organic", "rainforest_alliance"]
  }
}
```

#### Processing Event
```json
{
  "event_type": "processing",
  "event_data": {
    "process_type": "wet_processing",
    "input_batch_ids": ["BATCH-2026-COFFEE-00420", "BATCH-2026-COFFEE-00421"],
    "output_batch_id": "BATCH-2026-COFFEE-00423",
    "process_duration_hours": 72,
    "certifications_applied": ["ISO_22000"],
    "qa_check_result": "pass",
    "qa_officer_id": "QA-OFFICER-0045"
  }
}
```

#### Packaging Event
```json
{
  "event_type": "packaging",
  "event_data": {
    "package_type": "jute_bag",
    "package_weight_kg": 60,
    "packages_count": 40,
    "label_id": "LABEL-BATCH-00423-V1",
    "expiry_date": "2027-03-11",
    "gtin": "12345678901234"
  }
}
```

#### Shipment Event
```json
{
  "event_type": "shipment",
  "event_data": {
    "shipment_id": "SHIP-EXP-2026-00891",
    "carrier": "DHL Supply Chain",
    "vehicle_id": "KA-09-AB-1234",
    "origin_facility": "IN-KA-COORG-PU03",
    "destination": "IN-MH-NHAVA-PORT01",
    "bill_of_lading": "BOL-2026-MH-00231",
    "temperature_range_celsius": {"min": 15, "max": 25},
    "estimated_arrival": "2026-03-13T14:00:00.000Z",
    "customs_declaration_id": null
  }
}
```

#### Warehouse Arrival Event
```json
{
  "event_type": "warehouse_arrival",
  "event_data": {
    "warehouse_id": "WH-NHAVA-COLD-03",
    "dock_door": "D7",
    "condition_on_arrival": "good",
    "inspection_result": "pass",
    "storage_location": "AISLE-B4-RACK-12",
    "temperature_at_arrival_celsius": 18
  }
}
```

#### Export / Customs Clearance Event
```json
{
  "event_type": "export",
  "event_data": {
    "port_of_export": "INNSA",
    "destination_country": "DE",
    "shipping_bill_number": "SB-2026-0045231",
    "hs_code": "0901.21",
    "container_id": "MSKU1234567",
    "vessel_name": "MV EVERGREEN PEARL",
    "voyage_number": "0234W",
    "phytosanitary_cert": "PHYTO-IN-2026-00341",
    "origin_certificate": "COO-CCI-2026-00891"
  }
}
```

#### Retail Distribution Event
```json
{
  "event_type": "retail_distribution",
  "event_data": {
    "distributor_id": "DIST-EU-DE-004",
    "retail_chain": "REWE Group",
    "distribution_center": "DC-REWE-COLOGNE-02",
    "ean_codes": ["4006381476546"],
    "units_shipped": 960,
    "purchase_order": "PO-REWE-2026-01234"
  }
}
```

### 8.3 Event Hash Derivation

For the shipment event above, the canonical field set used for hashing is:

```json
{
  "batch_id": "BATCH-2026-COFFEE-00423",
  "event_type": "shipment",
  "location": {
    "country": "IN",
    "facility_code": "IN-KA-COORG-PU03",
    "name": "Coorg Processing Unit 3",
    "state": "KA"
  },
  "operator_id": "user-id-or-system-id",
  "org_id": "uuid-v4",
  "product_id": "uuid-v4",
  "quantity": 2400.0,
  "shipment_id": "SHIP-EXP-2026-00891",
  "timestamp": "2026-03-11T08:30:00.000Z",
  "unit": "kg"
}
```

Serialized compact JSON (key-sorted, no whitespace), then SHA-256 applied:

```
Canonical: {"batch_id":"BATCH-2026-COFFEE-00423","event_type":"shipment",...}
SHA-256:   a3f2c891d4e5b6078a9c0d1e2f3g4h5i6j7k8l9m0n1o2p3q4r5s6t7u8v9w0x
```

---

## 9. QR Verification System

### 9.1 QR Code Generation

Each product batch gets a unique QR code generated at the packaging event stage. The QR code encodes a URL:

```
https://verify.supe.ai/batch/{batch_id}
```

The QR code is printed on packaging and/or attached to shipping documents.

### 9.2 Verification Portal Flow

<img width="3196" height="8192" alt="Untitled diagram-2026-03-11-134624" src="https://github.com/user-attachments/assets/5982e321-b8a8-4ec9-9743-178256adfcc6" />

### 9.3 Verification Response Format

```json
{
  "batch_id": "BATCH-2026-COFFEE-00423",
  "product_name": "Coorg Arabica Coffee",
  "verification_status": "FULLY_VERIFIED",
  "verified_at": "2026-03-11T15:42:30.000Z",
  "event_count": 6,
  "events": [
    {
      "event_id": "uuid-v4",
      "event_type": "harvest",
      "timestamp": "2026-01-15T06:00:00.000Z",
      "location": "Coorg, Karnataka, IN",
      "organization": "Sunrise Coffee Estates",
      "verification": {
        "status": "VERIFIED",
        "tx_id": "abc123...def456",
        "block_number": 12847,
        "anchor_timestamp": "2026-01-15T06:32:11.000Z"
      },
      "summary": "2400 kg Arabica S795 harvested by selective picking"
    }
  ],
  "certifications": ["Organic", "Rainforest Alliance"],
  "trust_level": "HIGH",
  "blockchain_network": "SUPE.AI Hyperledger Fabric - supplychain-global"
}
```

### 9.4 Trust Guarantees

The verification system provides the following provable guarantees:

| Guarantee | How it is proven |
|---|---|
| Event data not altered since recording | SHA-256 of current data matches stored hash |
| Stored hash not altered after anchoring | Stored hash matches on-chain hash |
| On-chain hash is immutable | Hyperledger Fabric ledger append-only property |
| Anchor was recorded by the claimed organization | Fabric MSP identity on anchoring transaction |
| Timestamp is authentic | Block timestamp in Fabric ledger (Raft ordering) |

What the system **cannot** guarantee without additional controls:

- That the original data entered into the ERP was truthful (garbage in = garbage anchored)
- That physical goods match the digital record (requires IoT sensors, weight checks, lab testing)

This is the "oracle problem" inherent to all blockchain-based systems. SUPE.AI's trust model is: once data is anchored, it cannot be silently altered. Whether the data was accurate at anchoring time is a separate assurance concern, addressed by IoT integration and third-party certification anchoring.

---

## 10. Regulatory Compliance

### 10.1 FSSAI (India)

The Food Safety and Standards Authority of India requires food businesses to maintain traceability systems capable of identifying the movement of food and food ingredients.

SUPE.AI supports FSSAI compliance by:

| FSSAI Requirement | SUPE.AI Implementation |
|---|---|
| One-step-forward, one-step-back traceability | Event graph linking batches through processing events (input_batch_ids → output_batch_id) |
| Unique lot/batch identification | batch_id system with GTIN and ERP batch code mapping |
| Records retention (minimum 2 years) | PostgreSQL with 7-year retention policy + blockchain ledger (permanent) |
| Recall capability within 24 hours | Batch lineage query: identify all downstream batches from a given input batch |
| Export documentation | Automated report generation from verified event chain |

### 10.2 EU Deforestation Regulation (EUDR)

The EUDR (effective December 2024 for large operators) requires companies importing soy, palm, beef, coffee, cocoa, wood, and rubber into the EU to demonstrate with "due diligence" that commodities are deforestation-free.

Key requirement: operators must collect and submit geolocation data for the land where the commodity was produced.

SUPE.AI supports EUDR by:

| EUDR Requirement | SUPE.AI Implementation |
|---|---|
| Geographic coordinates of production plot | Harvest event includes farm GPS coordinates (lat/lon) |
| Volume and date of production | Harvest event quantity, unit, timestamp |
| Country of production | Location schema includes ISO country code |
| Due diligence statements | EUDR compliance package generated from verified event chain |
| Supply chain actor identification | org_id with MSP-verified identity |
| Machine-readable format for customs | JSON export of verified event chain with blockchain proof |

The geolocation data in the harvest event, once anchored, becomes cryptographically tamper-evident. A customs authority or compliance auditor can independently verify that the coordinates were recorded at the time of harvest and have not been altered.

### 10.3 FDA FSMA Section 204

FSMA 204 requires food companies on the Food Traceability List to maintain records of Key Data Elements (KDEs) for Critical Tracking Events (CTEs).

CTEs defined by FDA:
- Harvesting
- Cooling (post-harvest)
- Initial packing
- First land-based receiving
- Shipping
- Receiving

| FSMA 204 Requirement | SUPE.AI Implementation |
|---|---|
| CTE records with KDEs | Structured event schema covers all FDA-defined CTEs |
| Lot code traceability | batch_id maps to ERP lot codes |
| Records available within 24 hours | API endpoint for FDA audit response generation |
| Electronic records format | Structured JSON exportable to FDA-specified format |
| Records retention 2 years | PostgreSQL 7-year retention |

### 10.4 Audit Package Generation

For regulatory submissions, SUPE.AI generates a signed audit package:

```
audit_package_{batch_id}_{timestamp}.json
├── batch_summary
│   ├── batch_id
│   ├── product_name
│   ├── hs_code
│   └── certifications
├── event_chain[]
│   ├── event metadata
│   ├── canonical_json (exact hashed string)
│   ├── event_hash
│   └── blockchain_proof
│       ├── tx_id
│       ├── block_number
│       └── anchor_timestamp
└── package_signature  (SUPE.AI digital signature over package hash)
```

Regulators can:
1. Recompute hashes from canonical_json and verify they match event_hash
2. Query the Hyperledger Fabric network to verify on-chain anchors
3. Verify SUPE.AI's package signature to confirm the package is unaltered

---

## 11. Target Enterprise Customers

### 11.1 Food & Agricultural Exporters

**Profile**: Indian exporters of coffee, spices, rice, tea, sesame, groundnuts shipping to EU, USA, Japan, Middle East.

**Pain points**:
- EUDR compliance documentation requires geographic origin data that current systems do not collect systematically
- EU border rejections due to inadequate traceability documentation cost $50K-$500K per rejected shipment
- Manual documentation preparation for export certifications takes 3-5 days per shipment
- Trade partners (European importers) demand traceability evidence as a procurement condition

**Adoption drivers**:
- Regulatory non-compliance carries market access risk
- Premium pricing for traceable, certified products
- European buyer contract requirements
- Competitive differentiation against non-traceable suppliers

**Key integration point**: SAP S/4HANA (common among mid-to-large exporters) or Oracle ERP.

### 11.2 Seafood Suppliers

**Profile**: Processors and exporters of shrimp, fish, squid from India, Vietnam, Thailand, Indonesia.

**Pain points**:
- US import bans on seafood from specific origins due to forced labor concerns (UFLPA)
- EU 1005/2008 IUU fishing regulation requires catch documentation
- Cold chain integrity disputes with importers
- FDA FSMA 204 applies to many seafood products

**Adoption drivers**:
- Market access to US and EU requires verifiable supply chain documentation
- Blockchain-verified catch-to-container traceability commands premium prices
- Insurance premium reductions for documented cold chain compliance

### 11.3 Spice Exporters

**Profile**: Exporters of pepper, cardamom, turmeric, chili from India (Kerala, Andhra Pradesh).

**Pain points**:
- FSSAI export registration and documentation requirements
- EU MRL (maximum residue level) compliance rejected shipments due to pesticide concerns
- Adulteration claims from importers (inability to prove product authenticity)
- Manual lot tracking across multiple farmer aggregators

**Adoption drivers**:
- GI (Geographical Indication) tagged products (Malabar pepper, Alleppey cardamom) fetch higher prices when origin is verifiable
- European organic certification linkage requires verifiable input traceability

### 11.4 Pharmaceutical Manufacturers

**Profile**: Indian pharmaceutical manufacturers exporting generics and APIs to US, EU.

**Pain points**:
- FDA 21 CFR Part 11 electronic records requirements
- EU Falsified Medicines Directive (FMD) serialization requirements
- Cold chain documentation for biological products
- Counterfeit drugs in export markets

**Adoption drivers**:
- FDA import alerts for non-compliant traceability cost market access
- Serialization-based anti-counterfeit systems are becoming mandatory

---

## 12. Competitive Landscape

### 12.1 Direct Comparison

| Platform | Blockchain | Architecture | Data Model | Target Market |
|---|---|---|---|---|
| **SUPE.AI** | Hyperledger Fabric | Hash anchoring, off-chain data | ERP-integrated event hashing | Indian/Asian exporters, SME to Enterprise |
| IBM Food Trust | Hyperledger Fabric | Data on-chain (GDPR problematic) | GS1 EPCIS | Large food retailers, global supply chains |
| VeChain | VeChainThor (public) | Token-based, data on-chain | Proprietary | Luxury goods, automotive, food |
| Provenance | Ethereum (public) | Claims and attestations | Social/sustainability focused | Consumer brands, retail |
| OriginTrail | Decentralized knowledge graph | Off-chain graph, on-chain anchors | GS1 EPCIS, semantic web | Logistics, food, pharma |

### 12.2 IBM Food Trust

IBM Food Trust uses Hyperledger Fabric and has significant deployments (Walmart mandated its use for leafy greens suppliers). However:

- IBM stores supply chain data **on-chain**, creating GDPR data deletion challenges
- The platform requires full adoption across the supply chain partial adoption delivers limited value
- Pricing model targets large enterprises; out of reach for mid-market exporters
- No native integration with Indian ERP systems (Tally, SAP India configurations)
- IBM's blockchain initiative has been scaled back significantly since 2022

SUPE.AI's differentiation: off-chain data architecture (solves GDPR), ERP-agnostic integration, India-market pricing.

### 12.3 VeChain

VeChain operates on a public permissioned blockchain with its own cryptocurrency (VET/VTHO). Supply chain data is anchored on VeChainThor.

Problems for enterprise adoption:
- Token economics expose enterprises to cryptocurrency price risk
- Public blockchain creates data exposure concerns
- Regulatory uncertainty in India around cryptocurrency infrastructure
- No native ERP integration requires significant custom development

SUPE.AI's differentiation: no cryptocurrency dependency, permissioned architecture, regulatory clarity.

### 12.4 OriginTrail

OriginTrail is architecturally closest to SUPE.AI in its approach: off-chain data stored in a decentralized knowledge graph (DKG), on-chain anchoring. It uses GS1 EPCIS as its primary data standard.

Differences:
- OriginTrail uses a decentralized public network with its own token (TRAC)
- GS1 EPCIS adoption requires significant enterprise implementation effort
- Knowledge graph model is powerful but complex to implement for mid-market exporters
- No specific India-market focus

SUPE.AI's differentiation: simpler ERP integration, India-first market approach, no token dependency, lower implementation complexity.

### 12.5 SUPE.AI Competitive Positioning

| Dimension | SUPE.AI Position |
|---|---|
| Architecture | Most pragmatic: ERP-native integration without disruption |
| Data privacy | Superior: no raw data on-chain, full GDPR compliance |
| Cost | Mid-market accessible: SaaS pricing without token economics |
| Market focus | India-first with global export compliance built-in |
| Compliance depth | FSSAI + EUDR + FSMA 204 built into core product |
| Blockchain choice | No crypto exposure, enterprise-grade permissioned network |

---

## 13. Risks and Challenges

### 13.1 Technical Risks

**Risk: Oracle problem — data accuracy at source**
The platform proves immutability but not accuracy. A dishonest actor can anchor false data, which then becomes permanently linked to the batch.

*Mitigation*:
- IoT sensor integration for objective measurements (weight, temperature, GPS)
- Third-party certification anchoring (lab test results from accredited bodies)
- Multi-party attestation require endorsement from logistics partner at key handoff points
- Anomaly detection on event data patterns

**Risk: Connector agent reliability**
If the Watcher Service misses events due to CDC failure, network issues, or ERP system downtime, gaps appear in the traceability record.

*Mitigation*:
- CDC with at-least-once delivery semantics (Kafka with offset tracking)
- Event deduplication at processor layer (idempotent processing using erp_event_id)
- Monitoring and alerting on ingestion rate drops
- Dead letter queues for failed events with manual review workflow

**Risk: Hash collision (theoretical)**
SHA-256 has never had a confirmed collision. The probability of accidental collision is negligible (2^-128). Deliberate collision attack is computationally infeasible with current technology.

*Mitigation*: No mitigation needed at present. Plan transition to SHA-3 if SHA-256 weaknesses are discovered.

**Risk: Hyperledger Fabric operational complexity**
Running a production Fabric network requires specialized DevOps expertise. Certificate management, channel configuration, and chaincode upgrades require careful procedure.

*Mitigation*:
- Deploy on managed Fabric infrastructure (IBM Blockchain Platform, AWS Managed Blockchain, or self-managed Kubernetes with Fabric Operator)
- Comprehensive runbook documentation
- Automated certificate rotation scripts
- Blue-green chaincode upgrade procedure

### 13.2 Regulatory Risks

**Risk: Regulatory non-recognition of blockchain proof**
Not all regulators accept blockchain-anchored proof as legally equivalent to notarized or certified documentation.

*Mitigation*:
- SUPE.AI generates traditional PDF audit reports alongside blockchain proof
- Engage with FSSAI and DGFT to develop recognized blockchain traceability framework (India's National Blockchain Strategy supports this)
- Position blockchain proof as supplementary evidence, not replacement for existing documents

**Risk: Cross-border data transfer restrictions**
India's DPDP Act and EU GDPR restrict personal data transfer across borders. Event data may contain personal identifiers (operator names, employee IDs).

*Mitigation*:
- Regional database deployment (EU data stays in EU, Indian data stays in India)
- Anonymize operator identifiers before cross-border event sharing
- Data processing agreements with enterprise customers

### 13.3 Enterprise Adoption Risks

**Risk: ERP integration project scope creep**
ERP integrations are notoriously time-consuming. A "simple" SAP integration can take months due to access permissions, security reviews, and custom configuration.

*Mitigation*:
- Phased onboarding: start with API push (lower IT involvement) before deploying CDC agent
- Pre-built connectors for common SAP/Oracle modules
- Clear integration playbook and professional services support
- Dedicated customer success engineering role

**Risk: Low-quality data from enterprise customers**
ERP data quality is often poor missing fields, inconsistent formats, duplicate records. Low-quality data produces low-value traceability records.

*Mitigation*:
- Data quality scorecard per customer
- Automated data quality checks before anchoring
- Customer dashboard showing data completeness rates
- Contractual data quality SLA requirements

### 13.4 Data Authenticity (Oracle Problem)

The oracle problem is the fundamental limitation of all blockchain-based systems that interact with the physical world. SUPE.AI anchors what is reported, not what physically occurred.

*Mitigation layers*:

1. **IoT anchoring**: Connect GPS-tracked farm sensors, moisture meters, weight scales directly to SUPE.AI. Sensor data signed by the device and anchored independently.
2. **Third-party attestation**: Certifying bodies (SGS, TUV, GLOBALG.A.P.) anchor their inspection reports to specific batch_ids. Buyers can verify that certifications are real.
3. **Cross-validation**: Cross-reference declared farm coordinates against satellite deforestation databases (Hansen Global Forest Watch, Global Forest Watch).
4. **Multi-party confirmation**: Require the receiving organization to anchor a "received" event. Discrepancies between sender's shipment event and receiver's arrival event are flagged.
5. **Statistical anomaly detection**: Flag batches where quantities, timing, or routes deviate significantly from historical patterns.

---

## 14. Scalability Design

### 14.1 Event Ingestion Scalability

The event ingestion pipeline is the highest-throughput component. Scalability is achieved through horizontal stateless services.



Kafka partitioning strategy: partition by `org_id`. This ensures events from the same organization are processed in order (important for batch state consistency) while allowing parallel processing across organizations.

### 14.2 Blockchain Anchoring Scalability

Hyperledger Fabric throughput benchmarks (Fabric 2.x, optimized configuration):
- ~3,000-4,000 TPS on a well-tuned network
- Practical sustained throughput for production workloads: 500-1,000 TPS

For initial deployment (hundreds of enterprises, thousands of daily events), this is more than sufficient.

At scale, **hash batching** extends capacity:

```
Instead of anchoring 1 hash per event:
  -> Anchor 1 Merkle root per N events per time window

Each batch of 1000 events produces one Fabric transaction.
Individual event verification still works:
  -> Verify event hash is a leaf in the batch Merkle tree
  -> Verify Merkle root is anchored on chain
```

Batching implementation:

```python
def batch_anchor_events(events: list[dict]) -> str:
    """
    Compute a Merkle root for a batch of events and anchor it.

    Each event's hash becomes a leaf in a binary Merkle tree.
    The Merkle root is anchored in a single Fabric transaction.

    Returns: anchor tx_id
    """
    # Compute individual hashes
    leaves = [compute_event_hash(e) for e in events]

    # Build Merkle tree
    merkle_root = compute_merkle_root(leaves)

    # Anchor merkle root with batch metadata
    batch_args = {
        "batch_anchor_id": str(uuid.uuid4()),
        "merkle_root": merkle_root,
        "event_ids": [e["event_id"] for e in events],
        "event_count": len(events),
        "window_start": events[0]["timestamp"],
        "window_end": events[-1]["timestamp"]
    }

    return fabric_client.submit_transaction(
        chaincode="anchor-registry",
        function="RecordBatchRoot",
        args=[json.dumps(batch_args)]
    )
```

### 14.3 Off-Chain Database Scalability

PostgreSQL scaling strategy:

| Scale Level | Strategy |
|---|---|
| < 10M events | Single PostgreSQL instance with table partitioning |
| 10M - 100M events | Read replicas for verification queries, write primary for anchoring |
| 100M+ events | Citus (distributed PostgreSQL) or migrate hot path to TimescaleDB |
| Archive tier | Cold events (>2 years) moved to S3-compatible object storage in Parquet format |

### 14.4 Verification API Scalability

Verification queries are read-only and can be served from PostgreSQL read replicas. The verification API is stateless and horizontally scalable.

Redis cache layer for hot batches (actively scanned products):
- Cache key: `verify:{batch_id}`
- TTL: 300 seconds
- Cache invalidation: on any event status change for the batch

### 14.5 Multi-Tenancy Architecture

Each enterprise is an `org_id` in the system. Data isolation is enforced at the application layer (all queries include `org_id` filter) and at the database layer (PostgreSQL Row Level Security policies).

For enterprises requiring full data isolation (e.g., large government-regulated entities), a dedicated SUPE.AI deployment (dedicated Fabric peers, dedicated PostgreSQL instance) can be offered.

---

## 15. Future Expansion Opportunities

### 15.1 Carbon Footprint Verification

Supply chain carbon accounting is becoming mandatory under frameworks like the GHG Protocol, CDP, and the EU Corporate Sustainability Reporting Directive (CSRD).

SUPE.AI can extend event schemas to include carbon intensity data at each supply chain step:

- Farm emissions (fertilizer, diesel, land use)
- Processing energy consumption
- Cold storage power consumption and duration
- Transport distance and mode (truck, ship, air)
- Packaging material carbon footprint

Verified against third-party carbon accounting databases and anchored per event. Buyers can compute Scope 3 emissions for purchased goods from verified event chains.

### 15.2 ESG Reporting Automation

Large enterprises must now report Scope 3 supply chain ESG metrics to investors and regulators. This data currently requires expensive manual surveys of suppliers.

SUPE.AI can generate automated ESG data packages from verified event chains:
- Carbon footprint per product batch
- Water usage (anchored IoT sensor data)
- Labor conditions (anchored third-party audit reports)
- Deforestation risk (GPS coordinates vs. forest cover data)

### 15.3 Anti-Counterfeit Systems

Physical products can be linked to digital identities through:
- NFC chips (serialized, tamper-evident)
- Holographic labels with embedded QR codes
- Invisible chemical markers with batch-level fingerprints

Each physical tag encodes a `batch_id`. Scanning the tag verifies against the SUPE.AI event chain. If a counterfeit product uses a copied QR code, it will either not match the blockchain anchor or the claimed origin data will not match.

Application: pharma, spirits, luxury goods, high-value electronics.

### 15.4 Pharma Cold-Chain Verification

FDA and EMA require continuous temperature monitoring for biologics, vaccines, and temperature-sensitive APIs.

Extension: IoT-connected data loggers anchor temperature readings at defined intervals to SUPE.AI. Any cold chain excursion event is anchored and becomes part of the immutable product history. Receiving parties can verify continuous cold chain compliance before accepting shipment.

### 15.5 Customs & Trade Documentation Automation

Regulators and customs authorities spend significant effort manually verifying trade documents (certificates of origin, phytosanitary certificates, bill of lading).

SUPE.AI can generate machine-verifiable trade packages:
- EUDR due diligence statements with blockchain proof
- FDA prior notice submissions pre-populated from verified event data
- India DGFT export documentation generated from anchored supply chain events

Integration with Single Window systems (India's ICEGATE, EU Customs Single Window) to auto-submit SUPE.AI verified traceability records with shipment declarations.

### 15.6 Farmer Financial Inclusion

Verified farm-level production data unlocks financial services for smallholder farmers:
- Crop insurance underwriting using verified harvest data
- Agricultural lending using anchored crop production as collateral
- Direct premium payments from buyers for certified sustainable practices

---

## 16. Implementation Roadmap

### Phase 0: Foundation (Months 1-3)

**Objective**: Core infrastructure and first internal proof of concept.

**Deliverables**:
- Hyperledger Fabric network (3-org testnet: SUPE.AI, Org1, Org2)
- AnchorRegistry chaincode deployed to test channel
- Event hashing service (SHA-256 canonical pipeline)
- PostgreSQL schema (events, batches, organizations)
- REST API: POST /events, GET /verify/{batch_id}
- Basic verification portal (web)
- Internal test with manually submitted events

**Team**: 2 backend engineers, 1 blockchain engineer, 1 DevOps

---

### Phase 1: MVP (Months 4-6)

**Objective**: Working product with one real enterprise customer.

**Deliverables**:
- ERP Watcher Service (SAP connector via Debezium or API push)
- QR code generation and scanning
- Verification portal (mobile-responsive)
- Organization onboarding flow
- Fabric mainnet deployment (3 nodes, Raft ordering)
- EUDR compliance audit package export
- First paying pilot customer (food exporter) onboarded

**Team**: Add 1 frontend engineer, 1 QA engineer

---

### Phase 2: Enterprise Pilot Expansion (Months 7-12)

**Objective**: 10-20 enterprise customers, multiple ERP integrations.

**Deliverables**:
- Oracle ERP connector
- Tally API connector
- Multi-org Fabric network (10+ organizations)
- Customer dashboard (event ingestion status, data quality scores, verification statistics)
- FSSAI compliance pack
- FDA FSMA 204 compliance pack
- API for third-party integrations (certification bodies, labs)
- SLA monitoring and alerting
- Security audit (penetration test)

**KPIs**: 10+ enterprises, 100K+ events anchored, < 5 min average anchoring latency

---

### Phase 3: ERP Integration Platform (Months 13-18)

**Objective**: Self-service enterprise onboarding, expanded ERP coverage.

**Deliverables**:
- Self-service customer onboarding portal
- Connector marketplace (SAP, Oracle, Tally, Microsoft Dynamics, NetSuite)
- Field mapping configuration UI (no-code ERP field mapping)
- IoT data connector (temperature sensors, GPS trackers)
- Third-party certifier API (lab results, certification body attestations)
- Merkle batch anchoring (scalability for high-volume customers)
- Carbon footprint extension (beta)
- Regional deployment (EU data residency)

**KPIs**: 100+ enterprises, 10M+ events, 5+ ERP integrations

---

### Phase 4: Global Scale & Ecosystem (Months 19-36)

**Objective**: Market leadership in verified supply chain traceability.

**Deliverables**:
- Customs integration (ICEGATE, EU CDS, US ACE)
- ESG reporting module
- Anti-counterfeit NFC/QR integration
- Pharma cold chain module
- Financial services API (insurance, lending data)
- White-label platform for ERP vendors
- Public Fabric network (external organization participation)
- ISO 27001 certification
- SOC 2 Type II certification

**KPIs**: 1000+ enterprises, 100M+ events, Series B funding

---

## 17. Minimal Developer Blueprint

### 17.1 System Components Overview

```
supe-ai/
├── services/
│   ├── api-gateway/          # Express/Fastify API gateway
│   ├── event-processor/      # Core event processing service
│   ├── hashing-service/      # SHA-256 canonical hashing
│   ├── anchoring-service/    # Hyperledger Fabric client
│   ├── verification-api/     # Public verification endpoints
│   ├── watcher-service/      # ERP CDC agent
│   └── qr-service/           # QR code generation
├── blockchain/
│   ├── chaincode/
│   │   └── anchor-registry/  # Go chaincode
│   ├── network/              # Fabric network config
│   └── scripts/              # Deploy, upgrade scripts
├── database/
│   ├── migrations/           # SQL migrations (Flyway/Liquibase)
│   └── seeds/                # Test data
├── connectors/
│   ├── sap/                  # SAP connector config + field maps
│   ├── oracle/               # Oracle connector
│   └── tally/                # Tally XML API connector
├── infra/
│   ├── kubernetes/           # K8s manifests
│   ├── terraform/            # Cloud infrastructure
│   └── monitoring/           # Grafana/Prometheus configs
└── frontend/
    ├── verification-portal/  # Next.js public verification UI
    └── dashboard/            # React enterprise dashboard
```

### 17.2 Microservices Specification

#### Event Processor Service

**Language**: Node.js (TypeScript) or Python
**Responsibilities**: Event validation, database write, orchestration
**Scaling**: Horizontal, stateless
**Dependencies**: PostgreSQL, Kafka (consumer), Hashing Service, Anchoring Service

```typescript
interface EventProcessorConfig {
  kafkaBrokers: string[];
  kafkaTopic: string;
  kafkaGroupId: string;
  postgresUrl: string;
  hashingServiceUrl: string;
  anchoringServiceUrl: string;
  maxRetries: number;
  anchoringBatchSize: number;    // for Merkle batching
  anchoringBatchWindowMs: number;
}
```

#### Hashing Service

**Language**: Python (hashlib) or Rust (sha2 crate) for performance
**Responsibilities**: Canonical serialization, SHA-256 computation
**Scaling**: Horizontal, stateless, CPU-bound
**Interface**: REST (POST /hash) or gRPC

```typescript
// POST /hash
interface HashRequest {
  event: Record<string, unknown>;
  event_type: string;
}

interface HashResponse {
  canonical_json: string;
  event_hash: string;  // 64-char hex
}
```

#### Anchoring Service

**Language**: Go (native Fabric SDK) or Node.js (fabric-network package)
**Responsibilities**: Hyperledger Fabric transaction submission
**Scaling**: Limited by Fabric connection pool; typically 2-3 instances
**Interface**: REST or gRPC

```typescript
// POST /anchor
interface AnchorRequest {
  event_id: string;
  event_hash: string;
  org_id: string;
  batch_id: string;
  event_type: string;
  timestamp: string;
}

interface AnchorResponse {
  tx_id: string;
  block_number: number;
  anchor_timestamp: string;
}
```

#### Verification API

**Language**: Node.js (TypeScript) / Fastify
**Responsibilities**: Batch and event verification, public-facing
**Scaling**: Horizontal, stateless, read-heavy
**Dependencies**: PostgreSQL (read replica), Fabric client (query only), Redis (cache)

### 17.3 API Endpoints

#### Ingestion API (Internal / Enterprise)

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/events` | Submit a supply chain event |
| `POST` | `/v1/events/batch` | Submit a batch of events |
| `GET` | `/v1/events/{event_id}` | Get event status |
| `GET` | `/v1/batches/{batch_id}/events` | List all events for batch |
| `POST` | `/v1/organizations` | Register new organization |
| `POST` | `/v1/products` | Register product definition |
| `POST` | `/v1/batches` | Create batch record |
| `GET` | `/v1/batches/{batch_id}/qr` | Get QR code for batch |
| `GET` | `/v1/dashboard/stats` | Ingestion stats for org dashboard |

#### Verification API (Public)

| Method | Path | Description |
|---|---|---|
| `GET` | `/verify/{batch_id}` | Verify entire batch event chain |
| `GET` | `/verify/event/{event_id}` | Verify single event |
| `GET` | `/verify/{batch_id}/report` | Download audit package (PDF/JSON) |

#### Admin API (Internal)

| Method | Path | Description |
|---|---|---|
| `GET` | `/admin/events/pending` | List events pending anchoring |
| `POST` | `/admin/events/{event_id}/reanchor` | Retry failed anchoring |
| `GET` | `/admin/fabric/status` | Fabric network health |
| `GET` | `/admin/orgs` | List all organizations |

### 17.4 Core Database Tables (DDL Summary)

```sql
-- Required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";  -- for text search

-- Core tables (full DDL in Section 6.2)
-- organizations   org_id, org_name, fabric_msp_id, country, status
-- products        product_id, org_id, product_name, hs_code
-- batches         batch_id, product_id, org_id, batch_code, quantity, unit
-- events          event_id, batch_id, org_id, event_type, event_data (JSONB),
--                   canonical_json, event_hash, source_timestamp,
--                   anchor_status, tx_id, block_number
-- verification_logs  log_id, batch_id, event_id, result, verified_at
-- qr_codes        qr_id, batch_id, qr_code_url

-- Supporting tables
-- data_sharing_agreements   org_a, org_b, permissions, expiry
-- erp_connectors            org_id, erp_type, connector_config (encrypted), status
-- anchor_batches            batch_anchor_id, merkle_root, event_ids[], window
```

### 17.5 Blockchain Chaincode Interface

```go
// Chaincode functions exposed via Fabric gateway

// Invoke (read-write) functions:
// RecordHash(argsJSON string) error
// RecordBatchRoot(argsJSON string) error

// Query (read-only) functions:
// GetHash(eventID string) (*AnchorRecord, error)
// GetBatchRoot(batchAnchorID string) (*BatchAnchorRecord, error)
// GetBatchHistory(batchID string) ([]*AnchorRecord, error)
// VerifyInBatch(eventID string, eventHash string, merkleProof []string) (bool, error)
```

### 17.6 Deployment Architecture

<img width="6657" height="5611" alt="Untitled diagram-2026-03-11-134814" src="https://github.com/user-attachments/assets/567f55ff-1a37-47d7-89d9-d0f3614bac7c" />


### 17.7 Environment Configuration

```bash
# Core database
DATABASE_URL=postgresql://supe:password@rds-endpoint:5432/supeai
DATABASE_REPLICA_URL=postgresql://supe:password@rds-replica:5432/supeai

# Message queue
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092,kafka-3:9092
KAFKA_INGESTION_TOPIC=supply-chain-events
KAFKA_GROUP_ID=event-processor-group

# Fabric network
FABRIC_CHANNEL=supplychain-global
FABRIC_CHAINCODE=anchor-registry
FABRIC_PEER_ENDPOINT=grpcs://peer1.supe.ai:7051
FABRIC_TLS_CERT_PATH=/certs/peer-tls.pem
FABRIC_IDENTITY_CERT_PATH=/certs/identity.pem
FABRIC_IDENTITY_KEY_PATH=/certs/identity.key
FABRIC_MSP_ID=SupeAIMSP

# Cache
REDIS_URL=redis://redis-cluster:6379
VERIFICATION_CACHE_TTL_SECONDS=300

# Services
HASHING_SERVICE_URL=http://hashing-service:3001
ANCHORING_SERVICE_URL=http://anchoring-service:3002

# Feature flags
ENABLE_MERKLE_BATCHING=true
MERKLE_BATCH_SIZE=500
MERKLE_BATCH_WINDOW_MS=60000
```

### 17.8 Getting Started — Local Development

```bash
# Prerequisites: Docker, Docker Compose, Go 1.21+, Node.js 20+

# 1. Start local Fabric network
cd blockchain/network
./start-local-network.sh  # Starts 2 orgs, 3 orderers, deploys chaincode

# 2. Start infrastructure
docker compose up -d postgres redis kafka zookeeper

# 3. Run database migrations
cd database && flyway migrate

# 4. Start core services
docker compose up -d hashing-service anchoring-service event-processor

# 5. Start API gateway
cd services/api-gateway && npm install && npm run dev

# 6. Start verification portal
cd frontend/verification-portal && npm install && npm run dev

# 7. Test with sample event
curl -X POST http://localhost:3000/v1/events \
  -H "Content-Type: application/json" \
  -H "X-Org-ID: test-org-001" \
  -d @test-data/sample-harvest-event.json

# 8. Verify the event
curl http://localhost:3000/verify/BATCH-TEST-001
```

---

## Appendix A: SHA-256 Hash Verification Reference

Given event canonical JSON:
```
{"batch_id":"BATCH-2026-COFFEE-00423","event_type":"harvest","location":{"country":"IN","facility_code":"IN-KA-FARM-00112","name":"Sunrise Coffee Estate"},"operator_id":"OP-0045","org_id":"550e8400-e29b-41d4-a716-446655440000","product_id":"6ba7b810-9dad-11d1-80b4-00c04fd430c8","quantity":2400.0,"timestamp":"2026-01-15T06:00:00.000Z","unit":"kg"}
```

Any verifier without access to SUPE.AI infrastructure can:
1. Obtain the canonical JSON for an event
2. Compute SHA-256 using any standard tool
3. Compare the result against the on-chain hash (queryable via Fabric SDK or SUPE.AI verification API)

```bash
echo -n '{"batch_id":"BATCH-2026-COFFEE-00423",...}' | sha256sum
```

This verification requires no trust in SUPE.AI. The math is the trust.

---

## Appendix B: Glossary

| Term | Definition |
|---|---|
| Canonical JSON | A deterministically serialized JSON string with sorted keys and no whitespace |
| CDC | Change Data Capture — technique for detecting database row changes via transaction logs |
| CTE | Critical Tracking Event — FDA FSMA 204 term for key supply chain events requiring traceability records |
| Event Hash | SHA-256 hexdigest of the canonical JSON representation of a supply chain event |
| Hyperledger Fabric | Enterprise permissioned blockchain framework by the Linux Foundation |
| KDE | Key Data Element — FDA FSMA 204 term for required data fields at each CTE |
| Merkle Root | Cryptographic root of a binary tree of hashes; proves membership of any leaf |
| MSP | Membership Service Provider — Hyperledger Fabric identity management component |
| Oracle Problem | The inability of a blockchain to independently verify that real-world data inputs are truthful |
| Raft | Crash fault tolerant consensus algorithm used by Hyperledger Fabric ordering service |
| Trust Gap | The inability of external parties to independently verify ERP-held supply chain records |
| World State | Hyperledger Fabric's current state database (current value of all ledger keys) |

---

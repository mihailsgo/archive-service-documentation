# TrustLynx Archive Service

A Spring Boot (Java 21) service that normalizes document archiving across multiple backends (OpenText, SharePoint, OneDrive, Azure Blob, DocuWare, file systems) and exposes a consistent HTTP API for document creation, versioning, retrieval, metadata updates, and search. The service also supports failover and scheduled synchronization between archives, metadata transformation, and audit event emission.

This README is a world-level, architecture-grade documentation paper describing how the service works, how it is operated, and how it integrates with the TrustLynx ecosystem.

---

## 1. Executive Summary

The TrustLynx Archive Service is a multi-backend archive gateway. It accepts document payloads (multipart or Base64), enriches and transforms metadata, selects an archive connection based on document type mappings, and executes the operation using a connector specific to each archive technology. The service optionally persists document routing metadata in a database so that external IDs can be normalized and synchronized across primary/failover archives. It exposes REST endpoints for create/update/download/delete/search and publishes audit events for document lifecycle actions.

Key differentiators:
- Connector-based architecture with pluggable backends.
- Declarative mapping of document types to archives and metadata via JSON specs.
- Failover + synchronization to ensure durability during primary archive outages.
- Operational observability via Actuator, Prometheus, structured logs, and audit events.

---

## 2. System Context

Upstream clients
- Internal services and UIs that need to store, retrieve, and search documents.

Downstream archives
- OpenText (OTCS)
- SharePoint (classic and Graph)
- OneDrive (Graph)
- Azure Blob Storage
- DocuWare
- External File System / File Archive System

Other integrations
- Audit event service (TrustLynx audit library)
- Optional document access validation and JWT claims checking

---

## 3. Core Capabilities

- Create document (multipart or Base64)
- Create or replace (create or update version)
- Upload new version
- Download (binary stream or Base64)
- Update metadata
- Delete (optional based on configuration)
- Document info retrieval (v1 + v2)
- Search (direct or report-based)
- Archive request proxy (parameterized OpenText report calls)
- Scheduled synchronization from failover to primary

---

## 4. High-Level Architecture

```
Client
  |
  v
TrustLynx Archive Service (Spring Boot)
  |  - API controllers
  |  - ArchiveService (routing + orchestration)
  |  - ConnectionSelector (mapping from docType -> archive)
  |  - Connectors (OpenText, SharePoint, OneDrive, Azure, etc.)
  |  - Metadata transform (JOLT)
  |  - Audit events
  |  - Optional DB for DocumentInfo
  v
Archive Backends
```

Key internal components
- ArchiveService orchestrates routing, failover logic, ID normalization, and hash verification.
- ArchiveConnectorServiceFactory instantiates connector implementations by ArchiveType.
- Categories loads document type mappings from JSON (JOLT specs).
- ArchiveRequestMappings loads external request mappings for OpenText report-based queries.
- DocumentInfoRepository persists archive routing metadata when DB is enabled.
- SynchronisationService moves documents from failover to primary when enabled.

---

## 5. Archive Routing and Mapping

### 5.1 Document Type Mapping
Document types are mapped via a JSON file configured by:

- opentext.transformSpecJsonPath.cateogries (note spelling in property)
  Example: file:./src/main/resources/mappings.json

Each Category contains:
- name (document type)
- archiveName (target archive connection)
- baseCategoryId, basePath, etc.
- Optional documentName pattern (for renaming)
- JOLT spec for metadata transformation
- usePipeline, syncDelay, disableFailover

### 5.2 Request Mappings
Parameterized report-style queries are defined in a JSON file configured by:

- requestMappings (absolute path)

Each mapping defines:
- name
- archiveName
- requestUrl
- paramsmappings

Used by: GET /api/archiverequest/{requestname}

---

## 6. ID Strategy and Persistence

The service can normalize document IDs based on configuration:

- ArchiveIdType.SEQUENCE
  Uses DB auto-increment IDs (DocumentInfo.id)
- ArchiveIdType.UID
  Uses UUIDs stored in DB (DocumentInfo.uid)
- ArchiveIdType.PREFIX
  Prefixes external IDs with archive name
- ArchiveIdType.UNMODIFIED
  Uses archive-provided ID directly

When DB is enabled (archive-general-settings.database.enabled: true), DocumentInfo stores:
- archiveName / targetArchiveName
- externalId
- archive type
- sync metadata
- owner (optional from JWT claim)

Liquibase manages schema evolution (src/main/resources/liquibase-changeLog.xml).

---

## 7. Failover + Synchronization

### 7.1 Failover Write
If usePipeline is enabled on a connection or category, writes are routed to a failover archive. Metadata is saved in the database so it can be synchronized later.

### 7.2 Synchronization Job
ScheduledSynchronisationService runs based on synchronisation.cron and calls SynchronisationService.synchroniseToMainArchive().

Key behaviors:
- Pulls list of docs stored in fallback
- Replays versions and metadata into target archive
- On success, deletes fallback document
- Retries up to synchronisation.maxRetry

Manual trigger: GET /api/synchronisation/run

---

## 8. API Surface

### Health and Observability
- GET /ping -> pong
- GET /actuator/health
- GET /actuator/metrics
- GET /actuator/prometheus
- GET /actuator/loggers

### v1 APIs
- POST /api/document/create (multipart)
- POST /api/document/create/base64
- POST /api/document/update (create or replace)
- POST /api/document/find
- PUT /api/document/{id}/upload/version (multipart)
- PUT /api/document/{id}/upload/version/base64
- GET /api/document/{id}/download
- GET /api/document/{id}/download/base64
- PUT /api/document/{id}/update/metadata
- DELETE /api/document/{id}
- GET /api/document/{id}/info/latest
- GET /api/document/{id}/object-info
- GET /api/document/{id}/archive-info
- GET /api/archiveservice/documenttypes
- GET /api/archiverequest/{requestname}

### v2 APIs
- POST /api/v2/document/search
- POST /api/v2/document/search/report
- GET /api/v2/document/{id}/info/latest
- GET /api/v2/document/{id}/extended-info/latest
- POST /api/v2/auth/{archiveName} (external auth info)

### OpenAPI / Swagger
- GET /v3/api-docs
- GET /swagger-ui/index.html

---

## 9. Security Model

### JWT Validation
- Controlled by authentication.jwt.enabled
- Header name default: X-User-Context (configurable)
- Secret configured via authentication.jwt.secret
- Validation toggles: authentication.jwt.validation, authentication.jwt.isOptional

JWT claims are checked in service methods (not only at filter level), and are used to:
- validate access
- resolve document owner (systemCodeNameInClaim)

### Default System Auth
- When JWT is disabled, default system credentials can be used with opentext.authentication.defaultSystemCode.
- Document access validation is controlled by authentication.documentAccess.enabled.

### CORS
- Configurable via cors.* properties.
- If wildcard origins are used, credentials are forced off.

---

## 10. Observability and Logging

- Spring Cloud Sleuth for trace correlation (traceId/spanId)
- Micrometer Prometheus registry
- Log pattern includes request/session IDs and trace context

Default log pattern (see application.yml):
```
%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{X-Session-ID} %X{X-Request-ID} %X{traceId} %X{spanId}] %-5p [%t] %logger{36} - %msg%n
```

---

## 11. Configuration Reference (Selected)

### Server
- server.port (default 8090)
- spring.servlet.multipart.maxFileSize / maxRequestSize (default 1000MB)

### Data Source
- spring.datasource.url
- spring.datasource.username
- spring.datasource.password

### Archive Routing
- archive-connections.connections[] (name, url, type, priority, failover, authProviders, usePipeline)
- archive-general-settings.externalIdType (SEQUENCE|UID|UNMODIFIED|PREFIX)
- archive-general-settings.database.enabled
- archive-general-settings.database.deleteEnabled

### Metadata Mapping
- opentext.transformSpecJsonPath.cateogries (mapping JSON)
- opentext.transformSpecJsonPath.docBody (doc metadata JSON)
- requestMappings (JSON file for report request mapping)

### Synchronization
- synchronisation.enabled
- synchronisation.cron
- synchronisation.maxRetry
- synchronisation.checkHash (NONE|DOCUMENT|VERSION)
- synchronisation.retryOnHashCheckFailure
- synchronisation.renamePrefixOnRetry

### Security
- authentication.jwt.enabled
- authentication.jwt.headerName
- authentication.jwt.secret
- authentication.jwt.validation
- authentication.jwt.allowedClockSkewSeconds

### CORS
- cors.enabled
- cors.origins
- cors.methods
- cors.headers
- cors.allowCredentials

### Audit
- Audit events are emitted via TrustLynx AuditService on create/update/delete/download/info.

---

## 12. Deployment

### 12.1 Local Development
- Java 21
- Gradle wrapper

Build:
```
./gradlew bootJar
```

Run with external configuration:
```
java -jar build/libs/dmss-archive-services.jar \
  --spring.profiles.active=devel,jwtSecurity \
  --spring.config.location=/path/to/application.yml
```

### 12.2 Docker
Dockerfile builds a fat jar and runs on Temurin 21.

```
docker build -t trustlynx-archive-service .
```

### 12.3 Postgres (dev)
```
docker compose -f docker/docker-compose.yml up
```

### 12.4 Kubernetes / OpenShift
Template manifests are provided in kube/:
- Deployment uses mounted ConfigMaps for application.yml, metaForDoc.json, metaspec.json
- Readiness/Liveness probes on /ping

---

## 13. Failure Modes and Recovery

- Primary archive unavailable -> failover archive used (if configured)
- Hash mismatch -> document rename + optional retry
- Sync failures -> retry counter increments, document remains in fallback
- Invalid JWT -> request rejected by JwtAuthService

---

## 14. Testing and Quality

- JUnit + Spring Test + WireMock
- Jacoco coverage reports
- Dependency check and SonarQube support

To run tests:
```
./gradlew test
```

---

## 15. Glossary

- Archive Connection: A configured backend archive (OpenText, SharePoint, Azure Blob, etc.)
- Category: Document type mapping record with metadata transformation and routing rules.
- Failover: Secondary archive used when primary is unavailable or pipeline is enabled.
- External ID: Document ID assigned by the target archive backend.
- DocumentInfo: Local database record tracking archive routing and sync state.

---

## 16. Repository Mapping

- Codebase: C:\Repos\dmss-archive-services
- Documentation repo: C:\Repos\archive-service-documentation

---

## 17. Contact / Ownership

TrustLynx platform services team.


# Enterprise RAG: SharePoint / OneDrive → Apache Tika → Amazon OpenSearch

A Java-based enterprise document-ingestion architecture for Microsoft 365 content, Apache Tika extraction, Amazon Textract OCR, Amazon Bedrock Titan Text Embeddings V2, and Amazon OpenSearch Service.

> **Status:** Architecture and implementation blueprint. Code snippets are illustrative starting points, not a complete production application. Pin and test compatible dependency versions, SDK APIs, OpenSearch engine versions, and AWS Region capabilities before deployment.

## Table of contents

1. [Goals and assumptions](#1-goals-and-assumptions)
2. [Target architecture](#2-target-architecture)
3. [Technology choices](#3-technology-choices)
4. [Microsoft Entra ID and Graph setup](#4-microsoft-entra-id-and-graph-setup)
5. [Incremental SharePoint and OneDrive synchronization](#5-incremental-sharepoint-and-onedrive-synchronization)
6. [S3 staging and document manifest](#6-s3-staging-and-document-manifest)
7. [Apache Tika extraction](#7-apache-tika-extraction)
8. [Textract OCR](#8-textract-ocr)
9. [Normalization and chunking](#9-normalization-and-chunking)
10. [Titan Text Embeddings V2](#10-titan-text-embeddings-v2)
11. [Amazon OpenSearch index and SigV4](#11-amazon-opensearch-index-and-sigv4)
12. [ACL and enterprise security](#12-acl-and-enterprise-security)
13. [Hybrid retrieval and RAG](#13-hybrid-retrieval-and-rag)
14. [AWS deployment design](#14-aws-deployment-design)
15. [Workflow orchestration](#15-workflow-orchestration)
16. [IAM and network security](#16-iam-and-network-security)
17. [Reliability and document lifecycle](#17-reliability-and-document-lifecycle)
18. [Monitoring and operations](#18-monitoring-and-operations)
19. [Java project structure](#19-java-project-structure)
20. [Implementation roadmap](#20-implementation-roadmap)
21. [Production checklist](#21-production-checklist)
22. [Official references](#22-official-references)

---

## 1. Goals and assumptions

### Goals

- Ingest documents from multiple SharePoint department sites and OneDrive locations.
- Discover new, modified, and deleted files incrementally.
- Preserve source metadata and document provenance.
- Extract text and metadata from PDF, DOCX, PPTX, XLSX, HTML, and other supported formats.
- Use Amazon Textract for scanned PDFs and document tables/forms where appropriate.
- Generate chunk embeddings using Amazon Titan Text Embeddings V2.
- Index chunks into an AWS-managed Amazon OpenSearch Service domain.
- Enforce Microsoft Entra ID / SharePoint permissions during retrieval.
- Support retries, replay, reprocessing, auditability, and operational monitoring.

### Assumptions to validate

- OpenSearch is **Amazon OpenSearch Service managed domain**, not OpenSearch Serverless.
- The domain is configured for IAM/SigV4 authentication, preferably in a VPC.
- The ingestion implementation is Java.
- Titan Text Embeddings V2 is the embedding model.
- Textract is the OCR/document-analysis service.
- SharePoint permissions are primarily department-based, but document-level exceptions may exist.
- The target AWS Region supports the selected Bedrock model and required Textract features.

Do not assume that department metadata alone represents effective SharePoint access. The source permission model must be evaluated and reproduced safely.

## 2. Target architecture

```text
Microsoft 365
  SharePoint sites / document libraries / OneDrive
             |
             v
Microsoft Entra ID + Microsoft Graph API
  - app-only authentication
  - site and drive discovery
  - Delta API
  - file download
  - permissions and sharing information
             |
             v
Java Graph connector
             |
       +-----+----------------------+
       |                            |
       v                            v
DynamoDB sync state             SQS queues
(delta links, versions)         (upsert / delete / ACL)
       |                            |
       +-------------+--------------+
                     |
                     v
              Amazon S3 staging
       (original files, manifests, artifacts)
                     |
                     v
          Step Functions / ECS Fargate
                     |
                     v
             Apache Tika (Java)
       (format detection, text, metadata)
                     |
              OCR decision
                /      \
              no        yes
              |          |
              |      Amazon Textract
              |      (async PDF analysis)
              |          |
              +-----+----+
                    |
                    v
       Normalize and structure document
       (pages, headings, tables, slide/sheet context)
                    |
                    v
          Structure-aware chunking
                    |
                    v
       Amazon Bedrock Titan Embeddings V2
                    |
                    v
       Java OpenSearch indexing adapter
       (AWS SigV4 + Bulk API)
                    |
                    v
          Amazon OpenSearch Service
       (BM25 + vector + metadata + ACL)
                    |
                    v
          Authenticated RAG retrieval API
       (Entra identity -> ACL filter -> search)
                    |
                    v
              LLM / RAG response
```

### Core design principle

Keep these responsibilities separate:

1. **Graph connector:** source discovery, download, delta synchronization, permission discovery.
2. **Tika/Textract processing:** extraction, OCR, structure preservation.
3. **Indexing pipeline:** chunking, embeddings, ACL enrichment, SigV4 bulk indexing.
4. **Retrieval API:** user authentication, authorization, filtered search, citations.

Tika is the extraction engine, not the complete enterprise synchronization and authorization system.

## 3. Technology choices

| Layer | Technology | Purpose |
|---|---|---|
| Source | SharePoint Online / OneDrive | Enterprise documents |
| Identity | Microsoft Entra ID | App and user identity |
| Source API | Microsoft Graph Java SDK / Graph REST | Discovery, delta, download, permissions |
| Staging | Amazon S3 | Source files and processing artifacts |
| State | DynamoDB | Delta checkpoints, versions, workflow state |
| Messaging | SQS + DLQ | Asynchronous processing |
| Orchestration | Step Functions Standard | Durable workflows |
| Compute | ECS Fargate | Java workers and Tika |
| Extraction | Apache Tika 4.x | Document parsing |
| OCR | Amazon Textract | Scanned documents, tables, forms |
| Embeddings | Amazon Bedrock Titan Text Embeddings V2 | Vector generation |
| Search | Amazon OpenSearch Service | Keyword, vector, hybrid retrieval |
| Monitoring | CloudWatch | Logs, metrics, alarms |
| Secrets | AWS Secrets Manager | Microsoft credentials |
| Encryption | AWS KMS | Encryption at rest |

## 4. Microsoft Entra ID and Graph setup

### 4.1 Register an application

Create an app registration in the Microsoft Entra admin center for the ingestion service.

Recommended initial configuration:

- Tenant-specific application.
- OAuth 2.0 client credentials flow for unattended ingestion.
- Certificate-based credentials preferred for production.
- Client secret acceptable for a controlled proof of concept.
- Store credentials in AWS Secrets Manager; never in source code or container images.

### 4.2 Permissions: least privilege

Evaluate the following Graph application permissions against the exact endpoints used:

- `Sites.Selected`: grant access only to explicitly approved SharePoint sites.
- `Files.Read.All`: consider only where the required OneDrive access model needs it.
- `Sites.Read.All`: use only if site discovery or content access genuinely requires broader site-wide access.

Do not grant all permissions by default. `Sites.Selected` requires a separate explicit grant on each approved site. Access to individual users' OneDrive locations must be designed and tested separately.

For ACL discovery, determine which Graph permission endpoints and permission scopes are needed. Some sharing-change tracking scenarios require elevated permissions. Avoid granting tenant-wide `Sites.FullControl.All` merely for convenience.

### 4.3 Site and drive inventory

Maintain a configuration or registry for every approved site and drive. Use stable Graph IDs rather than folder paths, because paths and names can change.

Example:

```yaml
sharepoint:
  tenant-id: ${MS_TENANT_ID}
  client-id: ${MS_CLIENT_ID}
  sites:
    - department: Finance
      site-id: ${FINANCE_SITE_ID}
      drive-id: ${FINANCE_DRIVE_ID}
    - department: HR
      site-id: ${HR_SITE_ID}
      drive-id: ${HR_DRIVE_ID}
    - department: Engineering
      site-id: ${ENGINEERING_SITE_ID}
      drive-id: ${ENGINEERING_DRIVE_ID}
```

Keep the department value as descriptive metadata, not as the sole authorization control.

### 4.4 Java Graph client example

Illustrative dependencies (pin versions through a Maven BOM or dependency management):

```xml
<dependency>
  <groupId>com.microsoft.graph</groupId>
  <artifactId>microsoft-graph</artifactId>
  <version>${graph.sdk.version}</version>
</dependency>
<dependency>
  <groupId>com.azure</groupId>
  <artifactId>azure-identity</artifactId>
  <version>${azure.identity.version}</version>
</dependency>
```

Illustrative client factory; exact constructor and generated SDK APIs vary by Graph SDK major version:

```java
import com.azure.identity.ClientSecretCredential;
import com.azure.identity.ClientSecretCredentialBuilder;
import com.microsoft.graph.serviceclient.GraphServiceClient;

public final class GraphClientFactory {
    public static GraphServiceClient create(
            String tenantId,
            String clientId,
            String clientSecret) {

        ClientSecretCredential credential =
            new ClientSecretCredentialBuilder()
                .tenantId(tenantId)
                .clientId(clientId)
                .clientSecret(clientSecret)
                .build();

        return new GraphServiceClient(
            credential,
            new String[] {"https://graph.microsoft.com/.default"}
        );
    }
}
```

For production, prefer certificate credentials or a supported workload identity pattern over a long-lived client secret.

## 5. Incremental SharePoint and OneDrive synchronization

### 5.1 Use Graph Delta API

For a drive:

```http
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/root/delta
```

The initial delta traversal discovers existing items. Follow every `@odata.nextLink` page. At the end, persist the returned `@odata.deltaLink`. Subsequent sync cycles call the saved delta link.

Handle:

- New file: enqueue an upsert.
- Modified file: enqueue an upsert/reprocess.
- Deleted item: enqueue deletion for all indexed chunks.
- Renamed/moved item: update metadata and source references; verify whether the item ID is stable.
- Permission change: enqueue ACL refresh independently of content reprocessing.

Maintain a separate delta checkpoint for each drive. A failure in one department must not block other drives.

### 5.2 Safe checkpointing

Do not advance the saved delta token before all changes from the traversal have been durably recorded.

Recommended pattern:

1. Read the current checkpoint for a drive.
2. Call Delta API and follow all `nextLink` pages.
3. Persist discovered change events to a durable outbox or SQS.
4. Verify durable acceptance of all events.
5. Save the final `deltaLink` using a conditional DynamoDB update.
6. If the run fails before checkpoint commit, replay safely using idempotent event handling.

SQS acceptance and DynamoDB checkpoint updates are not one atomic transaction. Use an outbox/ledger pattern or a replay-safe design so a crash cannot silently skip changes.

### 5.3 Notifications

Graph change notifications can reduce detection latency, but use them as a trigger rather than the only source of truth:

- Subscribe to supported drive/site resources.
- Validate notification endpoints and renew subscriptions.
- On notification, run Delta API for the relevant drive.
- Retain periodic Delta polling as reconciliation.

### 5.4 Delta processing pseudocode

```java
for (DriveConfig drive : configuredDrives) {
    String cursor = checkpointStore.loadDeltaLink(drive.id());

    DeltaTraversal traversal = graphDeltaClient.readAllPages(
        drive.id(), cursor
    );

    for (DriveItemChange change : traversal.changes()) {
        // Persist durable event/outbox record before checkpoint commit.
        eventOutbox.record(toIngestionEvent(drive, change));
    }

    eventOutbox.publishPending(drive.id());

    // Commit only after the traversal's events are durably recoverable.
    checkpointStore.commitDeltaLink(
        drive.id(), traversal.finalDeltaLink()
    );
}
```

This is pseudocode: implement paging, `nextLink`/`deltaLink` handling, throttling, retry, and SDK-specific response parsing.

### 5.5 Throttling and retries

- Respect Graph `Retry-After` on HTTP 429 and applicable 503 responses.
- Use bounded exponential backoff with jitter for transient errors.
- Do not retry permanent authorization or malformed-request errors indefinitely.
- Record request IDs and correlation IDs for support.
- Avoid parallel requests that exceed tenant throttling limits.

## 6. S3 staging and document manifest

Stage original documents before parsing. This makes processing repeatable and supports re-embedding when models or chunking strategies change.

Suggested layout:

```text
s3://enterprise-rag-documents/
  raw/{tenant}/{drive-id}/{item-id}/{version}/source
  extracted/{document-id}/{content-version}/document.json
  textract/{document-id}/{job-id}/results.json
  manifests/{document-id}.json
```

Use opaque IDs in object keys where practical. Avoid putting sensitive filenames or personal data in broadly visible S3 paths.

Recommended bucket configuration:

- Block Public Access enabled.
- SSE-KMS encryption.
- Versioning enabled.
- Least-privilege bucket policies.
- TLS-only access.
- Lifecycle policies for temporary artifacts.
- Access logging / CloudTrail data events as required by policy.
- Malware scanning if required by enterprise security standards.

Example manifest:

```json
{
  "tenantId": "tenant-guid",
  "siteId": "graph-site-id",
  "driveId": "graph-drive-id",
  "itemId": "graph-drive-item-id",
  "documentId": "stable-internal-document-id",
  "department": "Finance",
  "fileName": "AnnualBudget.pdf",
  "s3Bucket": "enterprise-rag-documents",
  "s3Key": "raw/tenant/drive/item/version/source",
  "eTag": "source-etag",
  "contentHash": "sha256-value",
  "sourceModified": "2026-12-15T10:00:00Z",
  "status": "STAGED"
}
```

Treat Graph IDs and source URLs as metadata with appropriate access controls. Do not expose them unnecessarily in model prompts or user-facing responses.

## 7. Apache Tika extraction

### 7.1 Embedded Tika versus Tika Pipes

For this architecture, use Apache Tika as an embedded Java library inside an ECS processing worker initially. This provides direct control over parsing, document routing, OCR decisions, error handling, and normalized output.

Tika Pipes and its Microsoft Graph fetcher/OpenSearch emitter can be evaluated separately. Do not assume the built-in OpenSearch emitter supports AWS SigV4 for an IAM-authenticated managed domain. A custom SigV4 indexing adapter is the safer integration boundary.

### 7.2 Maven dependencies

Use one compatible Tika release for all Tika modules. Example:

```xml
<properties>
  <tika.version>${approved.tika.version}</tika.version>
</properties>

<dependencies>
  <dependency>
    <groupId>org.apache.tika</groupId>
    <artifactId>tika-core</artifactId>
    <version>${tika.version}</version>
  </dependency>
  <dependency>
    <groupId>org.apache.tika</groupId>
    <artifactId>tika-parsers-standard-package</artifactId>
    <version>${tika.version}</version>
  </dependency>
</dependencies>
```

Pin an approved stable release after compatibility and security testing; do not blindly use a version copied from an example.

### 7.3 Basic extraction example

```java
import org.apache.tika.Tika;
import org.apache.tika.metadata.Metadata;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class TikaDocumentExtractor {
    private final Tika tika = new Tika();

    public ExtractedDocument extract(Path file) throws Exception {
        Metadata metadata = new Metadata();

        try (InputStream in = Files.newInputStream(file)) {
            String text = tika.parseToString(in, metadata);
            return new ExtractedDocument(
                text,
                metadata.get("Content-Type"),
                metadata.get("resourceName")
            );
        }
    }
}
```

`ExtractedDocument` is an application DTO to implement.

### 7.4 Production parser example

For greater control, use `AutoDetectParser`, a bounded content handler, and `ParseContext`:

```java
import org.apache.tika.metadata.Metadata;
import org.apache.tika.parser.AutoDetectParser;
import org.apache.tika.parser.ParseContext;
import org.apache.tika.sax.BodyContentHandler;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class ProductionTikaParser {
    public ExtractedDocument parse(Path path) throws Exception {
        AutoDetectParser parser = new AutoDetectParser();
        Metadata metadata = new Metadata();
        BodyContentHandler handler =
            new BodyContentHandler(5_000_000);
        ParseContext context = new ParseContext();

        try (InputStream in = Files.newInputStream(path)) {
            parser.parse(in, handler, metadata, context);
        }

        return new ExtractedDocument(
            handler.toString(),
            metadata.get("Content-Type"),
            metadata.get("resourceName")
        );
    }
}
```

The character limit is illustrative. Set limits based on document size, heap, and workload. Add parser timeouts, archive-bomb protections, file-size limits, temporary-file controls, and isolated processing for untrusted documents.

### 7.5 Format-specific handling

| Format | Processing |
|---|---|
| DOCX | Tika extraction; preserve headings and paragraph structure where possible |
| PPTX | Extract slide text; retain slide number and speaker notes if in scope |
| XLSX | Preserve worksheet names, table boundaries, row/column context |
| Text PDF | Tika extraction with page-aware handling |
| Scanned PDF | Textract OCR, optionally supplemented with Tika metadata |
| HTML | Tika extraction and source metadata |
| CSV | Structured parser or Tika, depending on required table semantics |
| Images | Textract where applicable; optional vision enrichment for semantic content |

Do not flatten every workbook, slide deck, or table into an undifferentiated text string. Preserve structural context in the normalized representation.

## 8. Textract OCR

### 8.1 Routing strategy

1. Run Tika extraction.
2. Inspect content type, extracted text length, and page-level text availability.
3. If the PDF is scanned or extraction quality is insufficient, route it to Textract.
4. Normalize Textract output and preserve page and table information.
5. Merge with Tika metadata without duplicating text.

Do not use a single global “minimum characters” threshold as the only OCR decision. Evaluate by file type and page. A mixed PDF can contain both text and scanned pages.

### 8.2 Asynchronous processing

For multipage PDF/TIFF files in S3, use Textract asynchronous document analysis:

- `StartDocumentAnalysis`
- `GetDocumentAnalysis`

Use `TABLES` and `FORMS` when those features are required and supported by the chosen API and document type.

Illustrative Java start request:

```java
import software.amazon.awssdk.services.textract.TextractClient;
import software.amazon.awssdk.services.textract.model.*;

public class TextractProcessor {
    private final TextractClient client = TextractClient.create();

    public String startAnalysis(String bucket, String key) {
        StartDocumentAnalysisRequest request =
            StartDocumentAnalysisRequest.builder()
                .documentLocation(
                    DocumentLocation.builder()
                        .s3Object(
                            S3Object.builder()
                                .bucket(bucket)
                                .name(key)
                                .build()
                        )
                        .build()
                )
                .featureTypes(FeatureType.TABLES, FeatureType.FORMS)
                .build();

        return client.startDocumentAnalysis(request).jobId();
    }
}
```

Add the AWS SDK Textract module and use a dependency BOM to align SDK versions.

### 8.3 Completion workflow

1. Start the Textract job and persist its job ID.
2. Configure the required SNS notification role/topic.
3. Receive completion through SNS and an SQS subscription.
4. Validate the notification and correlate it to the document/job.
5. Retrieve all result pages with `GetDocumentAnalysis`.
6. Follow every `NextToken`.
7. Convert blocks into normalized text, tables, forms, and page references.
8. Continue chunking and indexing.

Do not keep an ECS task polling for a long-running Textract job. Resume processing from the completion event.

### 8.4 Tables and diagrams

Textract is useful for OCR, tables, and forms, but it does not fully interpret the semantic meaning of complex architecture diagrams, flowcharts, or visual relationships.

For diagrams, consider an optional multimodal enrichment step using an approved vision-capable model on Bedrock. Store the description separately, include page/image provenance, and do not treat generated descriptions as verbatim source text.

## 9. Normalization and chunking

### 9.1 Normalized document model

Normalize Tika and Textract results into one internal representation before chunking.

Suggested fields:

```json
{
  "documentId": "stable-document-id",
  "source": "SharePoint",
  "fileName": "AnnualBudget.pdf",
  "mimeType": "application/pdf",
  "pages": [
    {
      "pageNumber": 1,
      "text": "Page text...",
      "tables": []
    }
  ],
  "metadata": {
    "siteId": "site-id",
    "driveId": "drive-id",
    "department": "Finance"
  }
}
```

### 9.2 Initial chunking settings

| Parameter | Initial value |
|---|---:|
| Chunk size | 500–800 tokens |
| Overlap | 75–100 tokens |
| Embedding dimensions | 1,024 |
| Model input limit | Stay within model's documented limit |
| Chunk boundary | Prefer headings, paragraphs, pages, tables, slides, sheets |

Titan Text Embeddings V2 supports 1,024, 512, or 256 dimensions and an input limit of up to 8,192 tokens. Keep chunks substantially smaller than the maximum to improve retrieval precision.

### 9.3 Format-specific chunking

- **PDF:** page and heading-aware; retain page number.
- **Word:** section heading and paragraph-aware.
- **Excel:** worksheet/table-aware; include workbook and sheet names and column headers.
- **PowerPoint:** slide-aware; include slide title/number.
- **Tables:** preserve row/column headers and enough context to interpret values.
- **Scanned PDF:** retain OCR page references and table structure.
- **Diagrams:** keep generated descriptions distinct from extracted source text.

Example chunk:

```json
{
  "documentId": "finance-budget-001",
  "chunkId": "finance-budget-001-0005",
  "pageNumber": 5,
  "section": "Operating Expenses",
  "chunkType": "TABLE",
  "content": "Department | Budget | Actual\n...",
  "department": "Finance"
}
```

Use deterministic chunk IDs and record the chunking version. Reprocessing with a different chunking algorithm should be traceable.

## 10. Titan Text Embeddings V2

### 10.1 Model configuration

- Model ID: `amazon.titan-embed-text-v2:0`
- Default target dimensions: 1,024
- Alternatives: 512 or 256 dimensions
- Normalization: enabled
- Use the same model and dimension settings for both document and query embeddings.

### 10.2 Java example

Maven dependency:

```xml
<dependency>
  <groupId>software.amazon.awssdk</groupId>
  <artifactId>bedrockruntime</artifactId>
</dependency>
```

Use the AWS SDK BOM to manage versions.

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import software.amazon.awssdk.core.SdkBytes;
import software.amazon.awssdk.services.bedrockruntime.BedrockRuntimeClient;
import software.amazon.awssdk.services.bedrockruntime.model.*;
import java.util.List;
import java.util.Map;

public class TitanEmbeddingService {
    private final BedrockRuntimeClient client =
        BedrockRuntimeClient.create();
    private final ObjectMapper mapper = new ObjectMapper();

    public List<Float> embed(String text) throws Exception {
        Map<String, Object> body = Map.of(
            "inputText", text,
            "dimensions", 1024,
            "normalize", true
        );

        InvokeModelResponse response = client.invokeModel(
            InvokeModelRequest.builder()
                .modelId("amazon.titan-embed-text-v2:0")
                .contentType("application/json")
                .accept("application/json")
                .body(SdkBytes.fromUtf8String(
                    mapper.writeValueAsString(body)))
                .build()
        );

        Map<?, ?> result = mapper.readValue(
            response.body().asUtf8String(), Map.class);

        @SuppressWarnings("unchecked")
        List<Float> vector = (List<Float>) result.get("embedding");
        return vector;
    }
}
```

Production requirements:

- Validate input length and token limits.
- Add bounded retries with exponential backoff and jitter.
- Handle Bedrock throttling.
- Cache embeddings by content hash + model ID + dimensions + normalization setting.
- Track model version/configuration for re-embedding.
- Measure latency, request count, and token usage.
- Reuse the same embedding configuration for query vectors.

## 11. Amazon OpenSearch index and SigV4

### 11.1 Index design

Use one record per chunk. Keep stable source/document identifiers and ACL fields on every chunk so that filtering works at retrieval time.

Illustrative mapping for Titan V2 1,024-dimensional vectors:

```json
PUT enterprise-rag-v1
{
  "settings": {
    "index": {
      "knn": true,
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  },
  "mappings": {
    "properties": {
      "document_id": { "type": "keyword" },
      "chunk_id": { "type": "keyword" },
      "site_id": { "type": "keyword" },
      "drive_id": { "type": "keyword" },
      "department": { "type": "keyword" },
      "file_name": {
        "type": "text",
        "fields": {
          "keyword": { "type": "keyword" }
        }
      },
      "content": { "type": "text" },
      "section": { "type": "text" },
      "page_number": { "type": "integer" },
      "allowed_groups": { "type": "keyword" },
      "allowed_users": { "type": "keyword" },
      "content_hash": { "type": "keyword" },
      "source_modified": { "type": "date" },
      "embedding": {
        "type": "knn_vector",
        "dimension": 1024,
        "method": {
          "name": "hnsw",
          "engine": "faiss",
          "space_type": "cosinesimil"
        }
      }
    }
  }
}
```

This is a starting mapping, not a universal sizing prescription. Confirm the selected OpenSearch Service engine/version supports the mapping and method. Benchmark `cosinesimil` versus other supported metrics; normalized Titan vectors make cosine similarity a reasonable initial choice.

### 11.2 Java client with AWS SigV4

For IAM-authenticated Amazon OpenSearch Service domains, use an AWS SigV4-capable transport. The OpenSearch Java client provides an AWS SDK 2.x transport.

Illustrative Maven dependencies:

```xml
<dependency>
  <groupId>org.opensearch.client</groupId>
  <artifactId>opensearch-java</artifactId>
  <version>${opensearch-java.version}</version>
</dependency>
<dependency>
  <groupId>software.amazon.awssdk</groupId>
  <artifactId>aws-crt-client</artifactId>
</dependency>
```

Use a compatible, tested dependency set and AWS SDK BOM.

Illustrative client factory (verify the constructor and transport API against the selected client version):

```java
import org.opensearch.client.opensearch.OpenSearchClient;
import org.opensearch.client.transport.aws.AwsSdk2Transport;
import org.opensearch.client.transport.aws.AwsSdk2TransportOptions;
import software.amazon.awssdk.http.SdkHttpClient;
import software.amazon.awssdk.http.crt.AwsCrtHttpClient;
import software.amazon.awssdk.regions.Region;

public class OpenSearchFactory {
    public static OpenSearchClient create(
            String host, Region region) {

        SdkHttpClient httpClient = AwsCrtHttpClient.builder().build();

        AwsSdk2Transport transport = new AwsSdk2Transport(
            httpClient,
            host,
            "es",
            region,
            AwsSdk2TransportOptions.builder().build()
        );

        return new OpenSearchClient(transport);
    }
}
```

The host should be the domain hostname without `https://` or a path. Use the ECS task role for credentials; do not store AWS access keys in application configuration.

### 11.3 Bulk indexing and version replacement

- Use deterministic IDs such as `documentId + "-" + chunkNumber`.
- Use the Bulk API rather than one request per chunk.
- Inspect every bulk item response; a successful HTTP response can still contain individual item failures.
- Retry only retryable failed items.
- Apply bounded batch sizes and backpressure.
- Remove obsolete chunks when a document shrinks or is re-chunked.
- Use a document-version strategy so retrieval does not expose a mixture of old and new chunks.

For high-assurance replacement, write new chunks under a new content version, verify all writes, then atomically switch a document-level active-version pointer used by retrieval, or use a carefully managed index/alias rebuild strategy. Do not assume multiple bulk requests are atomic.

### 11.4 Index versioning

Use versioned indices such as:

```text
enterprise-rag-v1
enterprise-rag-v2
```

Build and validate a new index, then switch an alias when the reindex is complete. Keep rollback procedures and retention policies.

## 12. ACL and enterprise security

### 12.1 Authorization model

Preserve effective SharePoint access, not merely department labels.

Potential access dimensions:

- Department/site access.
- Entra ID group membership.
- Nested group membership.
- Direct user grants.
- Unique permissions on folders/files.
- Sharing links and external guests.
- Deny/restriction semantics where applicable.

Use Entra object IDs, not display names, as stable identity keys.

Example chunk ACL metadata:

```json
{
  "document_id": "finance-policy-001",
  "department": "Finance",
  "allowed_groups": [
    "entra-group-object-id-1",
    "entra-group-object-id-2"
  ],
  "allowed_users": [
    "entra-user-object-id-123"
  ],
  "acl_version": "acl-15"
}
```

### 12.2 ACL synchronization

Run ACL synchronization independently of document extraction and embeddings.

1. Discover permission changes or schedule reconciliation.
2. Retrieve relevant permission assignments.
3. Resolve inherited versus unique permissions.
4. Resolve groups and users using approved Graph/Entra APIs.
5. Normalize effective access into stable object IDs.
6. Update ACL metadata on all active chunks for the document.
7. Record ACL version, sync time, and outcome.
8. Alert on unsupported or unresolved permissions.

Do not assume that a drive delta response alone fully represents every permission change. Design periodic permission reconciliation and validate Graph notification/permission APIs for the tenant.

### 12.3 Fail-closed behavior

If permission state is stale, incomplete, or cannot be resolved, do not broaden access. Affected content should be withheld from retrieval until authorization is safely reconciled.

### 12.4 Retrieval-time enforcement

The RAG API must:

1. Authenticate the caller through Microsoft Entra ID.
2. Validate token issuer, audience, signature, expiry, and tenant.
3. Obtain trusted user and group object IDs.
4. Resolve nested group membership if required by policy.
5. Construct ACL filters server-side.
6. Apply the filters to every retrieval path.
7. Send only authorized chunks to the LLM.

Example group-based filter:

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "content": "financial forecast"
          }
        }
      ],
      "filter": [
        {
          "terms": {
            "allowed_groups": [
              "finance-users-object-id",
              "finance-managers-object-id"
            ]
          }
        }
      ]
    }
  }
}
```

For direct user grants, add a user-ID authorization branch. A typical access clause is a `bool.should` combining an authorized group match and an authorized user match, with `minimum_should_match: 1`, nested inside the mandatory filter.

Never trust a client-supplied group list. Resolve identities from a trusted authentication/authorization service.

**Security boundary:** Keep OpenSearch private and inaccessible to end users. Only the authenticated retrieval service should have data-plane access. Query-time ACL filters are not a substitute for restricting direct access to the domain.

## 13. Hybrid retrieval and RAG

Combine BM25 keyword search with vector similarity search:

- BM25 helps exact terms, policy numbers, names, and identifiers.
- Vector search helps semantic similarity and paraphrases.
- Hybrid ranking can improve recall and relevance.

Suggested flow:

```text
User question
    |
Entra authentication and identity resolution
    |
Query embedding (Titan V2, same dimensions/config)
    |
+----------------------+----------------------+
| BM25 keyword search  | Vector similarity    |
| with ACL filter      | with ACL filter      |
+----------------------+----------------------+
                       |
              Hybrid score fusion
          (normalization / RRF as supported)
                       |
             ACL-filtered top candidates
                       |
          Optional reranking / deduplication
                       |
           Context assembly with citations
                       |
                  Bedrock LLM
                       |
          Answer with source references
```

Ensure ACL restrictions apply to every retrieval branch, including any reranking or secondary fetch. Return document name, page/slide/sheet, and source link where the caller is authorized to see it.

## 14. AWS deployment design

### 14.1 ECS services

Use ECS Fargate for Tika and Java workers. It provides more predictable memory/CPU allocation than Lambda for large PDFs and parser workloads.

Illustrative starting sizes; load test and tune:

| Service | Starting size | Responsibility |
|---|---:|---|
| Graph connector | 1 vCPU / 2 GB | Delta sync and downloads |
| Tika processor | 2 vCPU / 4–8 GB | Parsing and extraction |
| OCR coordinator | 0.5–1 vCPU / 2 GB | Textract job lifecycle |
| Embedding worker | 1 vCPU / 2 GB | Titan requests |
| Indexing worker | 1–2 vCPU / 2–4 GB | Bulk indexing |
| ACL worker | 1 vCPU / 2 GB | Permission synchronization |

Scale each worker based on queue depth, queue age, CPU, memory, and downstream throttling.

### 14.2 AWS services

| Resource | Recommendation |
|---|---|
| VPC | Private subnets across multiple AZs |
| ECS Fargate | Separate task/service roles |
| S3 | SSE-KMS, versioning, lifecycle |
| SQS | Separate upsert, delete, ACL queues and DLQs |
| DynamoDB | On-demand initially; conditional writes |
| Step Functions | Standard workflows |
| EventBridge | Scheduled reconciliation |
| OpenSearch Service | VPC domain, Multi-AZ as required |
| Secrets Manager | Microsoft credentials/certificates |
| KMS | Encryption keys and key policies |
| CloudWatch | Logs, metrics, alarms |
| SNS | Textract completion notifications |

### 14.3 Networking

- Deploy OpenSearch in private subnets.
- Permit OpenSearch traffic only from approved application security groups.
- Use VPC endpoints for supported AWS services where practical.
- Provide controlled outbound HTTPS to Microsoft Graph and Entra endpoints through NAT or an approved proxy.
- Do not expose the OpenSearch endpoint publicly.
- Review DNS, TLS inspection, proxy behavior, and Microsoft endpoint allowlists.
- Use least-privilege security groups and NACLs.

### 14.4 Example ECS task definition fragment

```json
{
  "family": "rag-tika-worker",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "2048",
  "memory": "8192",
  "containerDefinitions": [
    {
      "name": "tika-worker",
      "image": "ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/rag-tika:VERSION",
      "essential": true,
      "environment": [
        {"name": "AWS_REGION", "value": "us-east-1"},
        {"name": "S3_BUCKET", "value": "enterprise-rag-documents"},
        {"name": "OPENSEARCH_HOST", "value": "domain-hostname"},
        {"name": "OPENSEARCH_INDEX", "value": "enterprise-rag-v1"}
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/enterprise/rag/tika",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "worker"
        }
      }
    }
  ]
}
```

This is a fragment. Add execution role, task role, secret references, health checks, ephemeral storage, stop timeout, resource limits, and deployment settings before use.

## 15. Workflow orchestration

Use separate workflows for source synchronization, document processing, and ACL synchronization.

### 15.1 Source synchronization workflow

```text
START
  -> Load per-drive delta checkpoint
  -> Call Graph Delta API
  -> Follow all nextLink pages
  -> Classify changes
       -> New/modified: durable upsert event
       -> Deleted: durable delete event
       -> ACL-related change: durable ACL event
  -> Verify events are durably recorded
  -> Commit final deltaLink
  -> END
```

### 15.2 Document processing workflow

```text
START
  -> Read staged file
  -> Apache Tika extraction
  -> Determine whether OCR is required
       -> No: continue
       -> Yes: start Textract async job
                -> wait for SNS/SQS completion event
                -> retrieve all Textract result pages
  -> Normalize text, tables, pages, metadata
  -> Structure-aware chunking
  -> Retrieve current ACL snapshot
  -> Generate Titan embeddings
  -> Bulk index with SigV4
  -> Verify all bulk item outcomes
  -> Mark document version indexed
  -> END
```

### 15.3 Deletion workflow

```text
Graph deletion event
  -> Mark source document unavailable
  -> Prevent retrieval of its active version
  -> Delete all chunks for document ID
  -> Remove/expire staged artifacts per retention policy
  -> Record deletion audit event
```

Use tombstones or an active-version registry so a deletion is enforced even if physical chunk deletion is delayed.

### 15.4 ACL workflow

```text
Permission event or reconciliation
  -> Retrieve current SharePoint permissions
  -> Resolve inherited and unique access
  -> Resolve groups and direct user grants
  -> Build effective ACL
  -> If unresolved: fail closed
  -> Update all active chunks
  -> Verify update
  -> Record ACL version and sync time
```

## 16. IAM and network security

Create separate IAM roles for each service.

| Role | Minimum responsibility |
|---|---|
| Graph connector | S3 staging, DynamoDB checkpoint, SQS publish |
| Tika processor | S3 read/write, queue consume, state update |
| Textract coordinator | Textract start/get, required S3 access |
| Embedding worker | Bedrock `InvokeModel` for approved model |
| Indexing worker | OpenSearch HTTP data-plane actions on target domain/index |
| ACL worker | Required Graph access, DynamoDB, OpenSearch ACL updates |
| Step Functions role | Invoke only required ECS, SQS, SNS, and state actions |

Illustrative OpenSearch domain-scoped IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "es:ESHttpPost",
        "es:ESHttpPut",
        "es:ESHttpGet",
        "es:ESHttpDelete"
      ],
      "Resource": [
        "arn:aws:es:us-east-1:ACCOUNT_ID:domain/enterprise-rag/*"
      ]
    }
  ]
}
```

Tune actions to the actual client operations and restrict resource paths where possible. Also configure the domain resource policy and OpenSearch fine-grained access control. IAM domain access and OpenSearch index permissions are separate authorization layers.

Never embed AWS access keys in application properties, container images, or source control. Use ECS task roles and Secrets Manager for Microsoft credentials.

## 17. Reliability and document lifecycle

### 17.1 Processing states

Recommended document state values:

| State | Meaning |
|---|---|
| DISCOVERED | Found through Graph |
| STAGED | Original file stored in S3 |
| EXTRACTED | Tika extraction completed |
| OCR_PENDING | Textract job started |
| NORMALIZED | Content normalized |
| EMBEDDED | Embeddings generated |
| INDEXED | All expected chunks indexed |
| FAILED | Processing failed |
| DELETED | Source item deleted/tombstoned |

Store status, source version, content hash, ACL version, model version, chunking version, timestamps, and error details in DynamoDB.

### 17.2 Idempotency and deduplication

Use:

- Graph drive ID + item ID as source identity.
- ETag/cTag where appropriate as source version signals.
- SHA-256 content hash for byte-level change detection.
- Stable chunk IDs.
- Idempotency keys for SQS events and Textract jobs.
- Model ID + dimension + normalization + content hash for embedding cache keys.

A permission-only change should update ACL metadata without re-extracting or re-embedding unchanged content.

### 17.3 Retries and DLQs

| Failure | Handling |
|---|---|
| Graph 429/503 | Honor Retry-After; bounded retry |
| Graph 401 | Refresh token; investigate credential issue |
| Graph 403 | Do not retry indefinitely; alert on permission/configuration |
| S3 transient failure | Bounded retry with backoff |
| Tika parser failure | Isolate file; retry only if transient |
| Textract failure | Retry eligible jobs; record permanent failures |
| Bedrock throttling | Backoff with jitter and queue control |
| OpenSearch bulk item failure | Retry failed items only where safe |
| ACL resolution failure | Fail closed for affected content |

Configure DLQs, redrive procedures, poison-message handling, and an operator replay tool. Keep error messages free of unnecessary document contents or secrets.

### 17.4 Reprocessing

Support reprocessing by reason:

- Parser/Tika version upgrade.
- Chunking algorithm change.
- Embedding model or dimension change.
- OCR configuration change.
- Metadata schema change.

Record pipeline version on each chunk. Prefer building a new index generation and switching an alias for large-scale re-embedding.

## 18. Monitoring and operations

Recommended CloudWatch metrics and alarms:

| Metric | Purpose |
|---|---|
| Documents discovered | Source volume |
| Documents staged | Download/staging throughput |
| Documents indexed | End-to-end throughput |
| Graph delta sync lag | Source freshness |
| Queue age and depth | Backlog |
| Tika failures | Parser quality |
| OCR jobs pending/failed | Textract health |
| Bedrock latency/throttles | Embedding performance |
| OpenSearch bulk failures | Indexing reliability |
| ACL synchronization lag | Security freshness |
| Orphaned chunks | Lifecycle integrity |
| ECS CPU/memory | Capacity planning |
| OpenSearch JVM/storage/latency | Domain health |

**ACL synchronization lag is a security-critical metric.** A document that has become restricted in SharePoint must not remain accessible through a stale OpenSearch ACL. Define a maximum acceptable lag and a fail-closed policy.

Log correlation identifiers such as tenant, site, drive, item, document, workflow execution, and trace IDs. Avoid logging document bodies, access tokens, client secrets, or unnecessary personal information.

## 19. Java project structure

Suggested Maven multi-module or package layout:

```text
enterprise-rag-ingestion/
├── graph-connector/
│   ├── GraphClientFactory.java
│   ├── SharePointDiscoveryService.java
│   ├── DeltaSyncService.java
│   └── FileDownloadService.java
├── document-processing/
│   ├── TikaDocumentExtractor.java
│   ├── DocumentRouter.java
│   ├── TextractProcessor.java
│   ├── TextractResultAssembler.java
│   └── TableNormalizer.java
├── chunking/
│   ├── DocumentChunker.java
│   ├── PdfChunker.java
│   ├── WordChunker.java
│   ├── ExcelChunker.java
│   └── PowerPointChunker.java
├── embedding/
│   ├── TitanEmbeddingService.java
│   └── EmbeddingCache.java
├── indexing/
│   ├── OpenSearchFactory.java
│   ├── OpenSearchBulkIndexer.java
│   └── IndexManagementService.java
├── security/
│   ├── SharePointAclService.java
│   ├── EntraGroupService.java
│   ├── AclSynchronizationService.java
│   └── AuthorizationService.java
├── orchestration/
│   ├── SqsMessageConsumer.java
│   ├── DocumentWorkflowService.java
│   └── DocumentStateRepository.java
└── common/
    ├── DocumentMetadata.java
    ├── DocumentChunk.java
    ├── ProcessingStatus.java
    └── ErrorHandler.java
```

Separate deployable workers can share common Java libraries and DTOs. This permits independent scaling of Graph sync, Tika parsing, OCR coordination, embedding, indexing, and ACL processing.

## 20. Implementation roadmap

### Phase 1 — Connectivity and basic ingestion

- Register Entra application.
- Approve least-privilege Graph permissions.
- Discover approved sites and drives.
- Implement Graph Delta API and checkpointing.
- Download files to S3.
- Deploy Java/Tika ECS worker.
- Test PDF, DOCX, PPTX, XLSX extraction.

### Phase 2 — OCR and normalization

- Add scanned-PDF detection.
- Integrate asynchronous Textract.
- Process SNS/SQS completion.
- Retrieve all paginated Textract blocks.
- Normalize tables and page references.
- Implement structure-aware chunking.

### Phase 3 — Embeddings and indexing

- Enable Titan Text Embeddings V2 in the target Region.
- Implement embedding cache and retries.
- Create OpenSearch mapping.
- Implement Java SigV4 client.
- Add bulk indexing and per-item failure handling.
- Test keyword, vector, and hybrid search.

### Phase 4 — Enterprise security

- Map SharePoint effective permissions.
- Resolve Entra groups and nested membership as required.
- Implement ACL synchronization and reconciliation.
- Enforce server-side ACL filters.
- Test direct grants, unique permissions, sharing links, guests, and revoked access.
- Verify fail-closed behavior.

### Phase 5 — Production hardening

- Configure retries, DLQs, replay, and idempotency.
- Add dashboards and alarms.
- Load-test representative files and concurrency.
- Implement versioned reindexing and rollback.
- Validate deletion and ACL propagation.
- Complete threat modeling, penetration testing, disaster recovery, and operational runbooks.

## 21. Production checklist

### Microsoft 365

- [ ] Entra application registered.
- [ ] Least-privilege Graph permissions approved.
- [ ] Explicit site grants configured where using `Sites.Selected`.
- [ ] OneDrive access model verified.
- [ ] Delta sync tested for create/update/delete/move.
- [ ] Graph throttling and token renewal tested.
- [ ] Permission and sharing-link coverage documented.

### AWS infrastructure

- [ ] VPC and private subnets configured.
- [ ] OpenSearch VPC domain secured.
- [ ] ECS task roles configured.
- [ ] S3 encryption/versioning/lifecycle configured.
- [ ] SQS queues and DLQs created.
- [ ] DynamoDB state tables created.
- [ ] Step Functions and EventBridge configured.
- [ ] KMS and Secrets Manager policies reviewed.
- [ ] VPC endpoints/NAT/proxy connectivity tested.

### Document processing

- [ ] Tika parser formats tested.
- [ ] Large and malformed documents tested.
- [ ] OCR routing validated on mixed and scanned PDFs.
- [ ] Textract asynchronous workflow and pagination tested.
- [ ] Table and spreadsheet normalization validated.
- [ ] Chunk boundaries and metadata reviewed.
- [ ] Embedding dimensions match OpenSearch mapping.

### Search and security

- [ ] SigV4 authentication tested from ECS.
- [ ] Bulk partial failures handled.
- [ ] Hybrid retrieval evaluated.
- [ ] ACL filters applied to every retrieval path.
- [ ] Group membership is resolved from trusted identity data.
- [ ] Direct user grants and nested groups tested if in scope.
- [ ] Stale/unknown ACLs fail closed.
- [ ] Deleted documents and obsolete chunks are not retrievable.
- [ ] OpenSearch is not directly accessible by end users.

### Operations

- [ ] Dashboards and alarms configured.
- [ ] Queue replay and DLQ runbooks documented.
- [ ] Reprocessing and index rollback tested.
- [ ] Audit and retention requirements approved.
- [ ] Capacity and cost tests completed.

## 22. Official references

Use these vendor references to validate current API behavior, supported Regions, SDK versions, and service limits before implementation.

### Apache Tika

- [Apache Tika documentation](https://tika.apache.org/)
- [Apache Tika Pipes](https://tika.apache.org/4.0.0/pipes.html)
- [Tika Microsoft Graph fetcher](https://tika.apache.org/docs/4.0.x/pipes/plugins/microsoft-graph.html)
- [Apache Tika downloads](https://tika.apache.org/download.html)

### Microsoft Graph and Entra ID

- [Microsoft Graph Delta query](https://learn.microsoft.com/graph/delta-query-overview)
- [DriveItem Delta API](https://learn.microsoft.com/graph/api/driveitem-delta)
- [Microsoft Graph permissions overview](https://learn.microsoft.com/graph/permissions-overview)
- [Selected permissions overview](https://learn.microsoft.com/graph/permissions-selected-overview)
- [Microsoft Graph Java SDK](https://github.com/microsoftgraph/msgraph-sdk-java)
- [Microsoft identity platform client credentials flow](https://learn.microsoft.com/entra/identity-platform/v2-oauth2-client-creds-grant-flow)

### Amazon Textract and Bedrock

- [Textract asynchronous operations](https://docs.aws.amazon.com/textract/latest/dg/async.html)
- [Textract StartDocumentAnalysis](https://docs.aws.amazon.com/textract/latest/dg/API_StartDocumentAnalysis.html)
- [Textract GetDocumentAnalysis](https://docs.aws.amazon.com/textract/latest/dg/API_GetDocumentAnalysis.html)
- [Titan Text Embeddings models](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html)
- [Bedrock InvokeModel API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html)
- [AWS SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html)

### Amazon OpenSearch Service

- [OpenSearch Java client](https://opensearch.org/docs/latest/clients/java/)
- [AWS SDK 2.x transport for OpenSearch Java client](https://opensearch.org/docs/latest/clients/java/)
- [Amazon OpenSearch Service IAM access control](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ac.html)
- [Fine-grained access control](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/fgac.html)
- [OpenSearch vector search](https://opensearch.org/docs/latest/vector-search/)
- [OpenSearch hybrid search](https://opensearch.org/docs/latest/vector-search/ai-search/hybrid-search/)

### AWS orchestration and compute

- [Step Functions ECS integration](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html)
- [Amazon ECS on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)

---

## Important implementation notes

1. **Version compatibility:** The Java snippets illustrate integration patterns. Verify generated Microsoft Graph SDK method names and OpenSearch Java transport constructors against the exact dependency versions selected for the project.
2. **SigV4:** The OpenSearch service signing name for a managed domain is `es`. OpenSearch Serverless uses a different signing name (`aoss`); this design targets a managed domain.
3. **Tika emitter:** Do not assume the built-in Tika OpenSearch emitter handles IAM SigV4. Use the separate Java OpenSearch indexing adapter unless you have tested a custom SigV4 emitter.
4. **ACL fidelity:** Department-level ACL tags are insufficient if documents have unique permissions, direct user grants, nested groups, external sharing, or sharing links. Validate effective access and fail closed when it cannot be resolved.
5. **Textract:** Use asynchronous APIs for multipage documents and retrieve every result page. Confirm feature support and service quotas for the target Region.
6. **OpenSearch sizing:** Shard count, replicas, vector engine, HNSW parameters, and similarity metric must be benchmarked against expected corpus size, update rate, and query concurrency.
7. **Cost:** Estimate S3 storage/requests, ECS runtime, Textract pages/features, Bedrock embedding tokens, OpenSearch instance/storage capacity, NAT data processing, and CloudWatch ingestion. Run a representative pilot before committing to production sizing.

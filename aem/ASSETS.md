# AEM Assets HTTP API & Direct Binary Upload

> Source: [Adobe Experience League — Assets HTTP API](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/admin/mac-api-assets), [Direct Binary Upload Specification](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/admin/developer-reference-material-apis)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## Overview

AEM Assets provides two complementary API mechanisms for managing digital assets:

1. **Assets HTTP REST API:** High-level JSON-based CRUD operations for folder creation, metadata extraction, property modification, and asset lifecycle management.
2. **Direct Binary Upload Protocol:** Cloud-native 3-step protocol that streams binary files directly to cloud object storage (AWS S3 / Azure Blob Storage), bypassing the AEM JVM to enable high-throughput, multi-gigabyte uploads without JVM heap saturation.

---

## 1. Assets HTTP REST API (CRUD & Metadata)

The Assets HTTP API exposes standard RESTful endpoints under `/api/assets/*`.

### Create a Folder
```http
POST /api/assets/wknd-marketing
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

{
  "class": "assetFolder",
  "properties": {
    "title": "WKND Marketing Campaign 2026",
    "jcr:title": "WKND Marketing Campaign 2026"
  }
}
```

### Retrieve Asset Metadata
```http
GET /api/assets/wknd/photos/hero.jpg.json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
Accept: application/json
```

#### JSON Response Schema
```json
{
  "class": "asset",
  "properties": {
    "name": "hero.jpg",
    "title": "Hero Banner Image",
    "dc:format": "image/jpeg",
    "dam:sha1": "8f481a7b8e39d8924b1a43a0e9a16f2b",
    "dam:size": 245102,
    "dam:status": "approved",
    "cq:lastModified": "2026-11-10T14:22:00.000Z"
  },
  "entities": [
    {
      "class": "rendition",
      "rel": ["rendition"],
      "href": "/api/assets/wknd/photos/hero.jpg/renditions/cq5dam.thumbnail.319.319.png"
    }
  ]
}
```

### Update Asset Metadata
```http
PUT /api/assets/wknd/photos/hero.jpg
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

{
  "class": "asset",
  "properties": {
    "dc:title": "Updated Hero Banner Title",
    "dc:description": "Primary visual asset for Autumn campaign",
    "photographer": "Jane Doe",
    "dam:status": "approved"
  }
}
```

### Delete an Asset
```http
DELETE /api/assets/wknd/photos/hero.jpg
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
```

---

## 2. Direct Binary Upload Protocol (AEMaaCS Standard)

In AEM as a Cloud Service, uploading file binaries directly via standard multipart POST to the AEM JVM is prohibited for large files. Clients must execute the **Direct Binary Upload** 3-step sequence.

```mermaid
sequenceDiagram
    autonumber
    actor Client as API Client / Uploader
    participant AEM as AEM Author (/api/assets/...)
    participant CloudStore as Cloud Blob Storage (Azure / S3)
    participant Microservice as Asset Compute Service

    Client->>AEM: 1. POST {folder}.initiateUpload.json<br/>(fileName, fileSize)
    AEM-->>Client: Return uploadToken, mimeType, uploadURIs (pre-signed parts)
    
    loop Per Target Cloud Part / Chunk
        Client->>CloudStore: 2. PUT binary chunk to uploadURI<br/>(Content-Length, Content-Type)
        CloudStore-->>Client: 201 Created / 200 OK
    end

    Client->>AEM: 3. POST {folder}.completeUpload.json<br/>(uploadToken, fileName, mimeType, uploadDuration)
    AEM->>Microservice: Trigger Rendition Generation & Metadata Extraction
    AEM-->>Client: 201 Created { asset path, status: "processing" }
```

### Step 1: Initiate Upload Request
Request pre-signed direct upload URIs from AEM for the target folder.

```http
POST /api/assets/wknd/campaigns.initiateUpload.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

fileName=keynote-presentation.mp4&fileSize=524288000
```

#### Step 1 JSON Response
```json
{
  "folderPath": "/content/dam/wknd/campaigns",
  "files": [
    {
      "fileName": "keynote-presentation.mp4",
      "mimeType": "video/mp4",
      "uploadToken": "wKndToken_8f481a7b8e39d8924b1a43a0e9a16f2b",
      "uploadURIs": [
        "https://aemstorageaccount.blob.core.windows.net/aem-binaries/part-1?sv=2026-05&sig=...",
        "https://aemstorageaccount.blob.core.windows.net/aem-binaries/part-2?sv=2026-05&sig=..."
      ],
      "minPartSize": 104857600,
      "maxPartSize": 104857600,
      "completeURI": "/api/assets/wknd/campaigns.completeUpload.json"
    }
  ]
}
```

### Step 2: Stream Binary to Cloud Storage
Upload each split byte slice directly to its respective pre-signed cloud storage URL.

```http
PUT https://aemstorageaccount.blob.core.windows.net/aem-binaries/part-1?sv=2026-05&sig=...
Content-Type: video/mp4
Content-Length: 104857600

<104857600 bytes binary stream>
```

> [!IMPORTANT]
> The HTTP headers sent to cloud blob storage must match the pre-signed signature criteria. Do not add custom authorization headers (e.g. Bearer tokens) to cloud blob upload requests.

### Step 3: Complete Upload & Register Asset
Notify AEM that the binary transfer has finished so AEM can bind the JCR node and trigger Asset Compute microservices.

```http
POST /api/assets/wknd/campaigns.completeUpload.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

fileName=keynote-presentation.mp4&mimeType=video/mp4&uploadToken=wKndToken_8f481a7b8e39d8924b1a43a0e9a16f2b&uploadDuration=4200&createVersion=true
```

#### Step 3 JSON Response
```json
{
  "path": "/content/dam/wknd/campaigns/keynote-presentation.mp4",
  "status": "processing",
  "created": true
}
```

---

## 3. Renditions & Sub-Assets

- **Standard Renditions:** Generated asynchronously by Asset Compute microservices (e.g. `cq5dam.thumbnail.140.100.png`, `cq5dam.thumbnail.319.319.png`, `cq5dam.web.1280.1280.jpeg`).
- **Custom Renditions API:** Add custom renditions via POST:
  ```http
  POST /api/assets/wknd/photos/hero.jpg/renditions/custom-banner.png
  Content-Type: image/png
  Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
  
  <raw binary bytes>
  ```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **`minPartSize` Enforcement:** If a file exceeds `minPartSize`, it MUST be split according to the `uploadURIs` array. Uploading the full file to `uploadURIs[0]` when multiple parts are returned will result in corrupted asset binaries.
- **Folder Auto-Creation:** If the target folder path in `initiateUpload.json` does not exist, AEM will automatically create the folder hierarchy if the calling user has `jcr:addChildNodes` permissions on the parent path.
- **Version Preservation:** Setting `createVersion=true` in `completeUpload.json` preserves prior asset metadata and renditions under JCR version history (`/jcr:system/jcr:versionStorage`).

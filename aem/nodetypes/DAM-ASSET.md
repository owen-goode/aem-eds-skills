# JCR Node Type: dam:Asset

> Source: [Adobe Experience League — DAM JCR Structure](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/admin/mac-api-assets), [Apache Jackrabbit Oak NodeType Definitions](https://jackrabbit.apache.org/oak/docs/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../ASSETS]] | [[../REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

`dam:Asset` is the primary JCR container node representing a digital asset (image, video, document, audio) stored within the AEM Digital Asset Management (DAM) repository under `/content/dam/*`.

- **Primary Type:** `dam:Asset`
- **Supertype:** `nt:hierarchyNode`
- **Standard Mixins:** `mix:versionable`, `mix:lockable`, `mix:referenceable`
- **Primary Content Child Node:** `jcr:content` (`dam:AssetContent`)

```text
/content/dam/wknd/photos/hero.jpg          [dam:Asset]
└── jcr:content                           [dam:AssetContent] (mix:versionable)
    ├── metadata                          [nt:unstructured] (XMP & EXIF properties)
    ├── renditions                        [nt:folder]
    │   ├── original                      [nt:file] (Original uploaded binary)
    │   │   └── jcr:content               [dam:AssetContent / nt:resource]
    │   ├── cq5dam.thumbnail.319.319.png  [nt:file]
    │   └── cq5dam.web.1280.1280.jpeg     [nt:file]
    ├── subassets                         [nt:folder] (Optional extracted pages/layers)
    └── related                           [nt:unstructured] (Asset relations)
```

---

## 2. Core Properties Reference

### Properties on `dam:Asset/jcr:content` (`dam:AssetContent`)

| Property | JCR Type | Flags / Constraints | Description |
|----------|----------|---------------------|-------------|
| `jcr:primaryType` | `Name` | `MANDATORY` | Value: `dam:AssetContent` |
| `cq:lastModified` | `Date` | `AUTOLOAD` | Timestamp of last modification on Author. |
| `cq:lastModifiedBy` | `String` | `READ_ONLY` | User ID or technical account responsible for modification. |
| `cq:lastReplicationAction` | `String` | `SYSTEM` | Replication status (`Activate` or `Deactivate`). |
| `cq:lastReplicated` | `Date` | `SYSTEM` | Timestamp when asset was published to Publish tier. |
| `dam:assetState` | `String` | `INDEXED` | Processing state: `processed`, `processing`, or `failed`. |
| `dam:processingProfile` | `String` | `OPTIONAL` | Relative path to assigned Asset Compute processing profile. |

### Standard Properties on `jcr:content/metadata`

| Property | JCR Type | Description |
|----------|----------|-------------|
| `dc:title` | `String` | Dublin Core Asset Title. |
| `dc:description` | `String` | Asset description / summary. |
| `dc:format` | `String` | MIME type (e.g. `image/jpeg`, `video/mp4`, `application/pdf`). |
| `dam:sha1` | `String` | Content-addressable SHA-1 checksum of the original binary. |
| `dam:size` | `Long` | File size in bytes. |
| `dam:status` | `String` | Asset review status (`approved`, `rejected`, `draft`). |
| `dam:extracted` | `Date` | Timestamp of last metadata extraction. |
| `photoshop:ColorMode` | `Long` | Color space / profile (e.g. `3` for RGB, `4` for CMYK). |
| `tiff:ImageWidth` | `Long` | Horizontal resolution in pixels. |
| `tiff:ImageLength` | `Long` | Vertical resolution in pixels. |

---

## 3. Direct REST / Sling POST Operations

### Create Asset via Direct Binary Upload
See [[../ASSETS#Direct Binary Upload Protocol]] for the 3-step sequence.

> [!NOTE]
> Direct Binary Upload is the standard (mandatory) upload mechanism in AEMaaCS; see [[../VERSIONS]].

### Update Metadata Properties via Sling POST
```http
POST /content/dam/wknd/photos/hero.jpg/_jcr_content/metadata
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

dc:title=Autumn%20Keynote%20Hero&dam:status=approved&:status=browser
```

### Move / Rename Asset via Sling POST
```http
POST /content/dam/wknd/photos/hero.jpg
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

:operation=move&:dest=/content/dam/wknd/archive/hero-old.jpg
```

### Delete Asset
```http
POST /content/dam/wknd/photos/hero.jpg
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

:operation=delete
```

---

## 4. QueryBuilder Predicates & Indexing

Assets are indexed by the default Oak Lucene index at `/oak:index/damAssetLucene`.

> [!TIP]
> Use `p.hits=selective` with `p.properties` to return only the properties you need, and always bound results with `p.limit`.

```http
POST /bin/querybuilder.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

path=/content/dam/wknd
&type=dam:Asset
&1_property=jcr:content/metadata/dc:format
&1_property.value=image/jpeg
&2_property=jcr:content/metadata/dam:status
&2_property.value=approved
&p.hits=selective
&p.properties=jcr:path%20jcr:content/metadata/dc:title%20jcr:content/metadata/dam:size
&p.limit=20
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **`original` Rendition Protection:** Deleting the `original` rendition node directly without deleting the parent `dam:Asset` leaves the asset in an unprocessable orphaned state.
- **Binary Detachment:** Binaries in `jcr:data` under `renditions/original/jcr:content` are references to cloud object storage. Querying `jcr:data` over REST returns binary stream length or an HTTP redirect to a temporary pre-signed blob URI.

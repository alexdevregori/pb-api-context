# Productboard API Spec Changelog

## 2026-12-17

### `plugin-integrations.yaml`
- `GET /plugin-integrations/{integrationId}/connections/{entityId}`: response codes added: 308, 503
- Schemas added: UUID, ResourceLinks

## 2026-12-11

### New spec files
- `pbfm.yaml`

## 2026-11-02

### `entities.yaml`
- `GET /entities/{id}`: response codes added: 308
- `GET /entities/{id}/relationships`: response codes added: 308

## 2026-10-09

### `entities.yaml`
- Schemas added: RelationshipConfigurationField, RelationshipFields, RelationshipFieldValue, RelationshipFieldsUpdate, RelationshipFieldValueUpdate
- **Schemas removed (breaking):** EntityRelationshipBulkCreate, EntityRelationshipBulkItemStatus, EntityRelationshipBulkItemResult, EntityRelationshipsBulkResponseBody, Field, FieldReference, FieldOrigin, FieldCreateType, TeamsFieldAssign
- Schema `ConfigurationRelationship`: properties added: fields
- Schema `EntityRelationship`: properties added: fields
- Schema `EntityRelationshipCreate`: properties added: fields

## 2026-09-09

### `entities.yaml`
- `GET /entities`: params added: ref:#/components/parameters/PbBeta
- `GET /entities/{id}`: params added: ref:#/components/parameters/PbBeta
- `POST /entities/search`: params added: ref:#/components/parameters/PbBeta
- `GET /entities/fields/{id}/values`: params added: query:query
- Schemas added: EntityRelationshipBulkCreate, EntityRelationshipBulkItemStatus, EntityRelationshipBulkItemResult, EntityRelationshipsBulkResponseBody, DocumentReferenceFieldValue

### `notes.yaml`
- **Endpoints removed (breaking):** `/notes/{id}/comments`
- **Schemas removed (breaking):** UserReference, RelationshipsFieldValue

## 2026-07-20

### New spec files
- `customer-scores.yaml`

## 2026-07-10

### `notes.yaml`
- Endpoints added: `/notes/{id}/comments`

## 2026-07-02

### `notes.yaml`
- Schemas added: NoteSearchSearch
- Schema `NoteSearchData`: properties added: search

## 2026-06-18

### `entities.yaml`
- Schema `EntitySearchCustomFieldFilterValue`: properties added: isSet

## 2026-06-16

### `entities.yaml`
- `GET /entities`: params added: query:teams[id], query:teams[name]
- Schemas added: EntityUpdateMetadata, ApiSourceUpdate
- Schema `EntitySearchFieldFilters`: properties added: teams

## 2026-06-10

### `notes.yaml`
- `GET /notes`: params added: query:type[]

## 2026-06-04

### `entities.yaml`
- `GET /entities`: params added: query:metadata[source][system], query:metadata[source][recordId]

Automated changes detected by the watcher. New entries appear at the top.


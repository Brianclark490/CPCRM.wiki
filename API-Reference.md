# API Reference

All endpoints require Descope authentication unless noted otherwise. Send the session token in the `Authorization: Bearer <token>` header.

Error responses use: `{ "error": "message", "code": "ERROR_CODE" }`

## Dynamic record endpoints

These work for any object type — account, opportunity, or custom objects.

### List records
```
GET /api/objects/:apiName/records?search=&page=1&limit=20&sort_by=name&sort_dir=asc
```
- **Permissions**: requires `can_read` on the object for the user's role
- **Visibility**: filtered by role (admin=all, manager=team, user=own)
- **Response**: `{ data: Record[], total: number, page: number, limit: number, object: ObjectDefinition }`

### Get record
```
GET /api/objects/:apiName/records/:id
```
- Returns record with field_values, resolved field labels, and related records
- Fields filtered by visible_to_roles for the user's role
- Returns 404 if record doesn't exist or isn't visible to the user

### Create record
```
POST /api/objects/:apiName/records
```
- **Permissions**: requires `can_create` on the object
- **Body**: `{ name: string, field_values: { [fieldApiName]: value } }`
- Validates field_values against field_definitions (type, required, options)
- Sets owner_id from authenticated user
- **Response**: 201 with created record

### Update record
```
PUT /api/objects/:apiName/records/:id
```
- **Permissions**: requires `can_update` on the object
- **Body**: partial — only include fields being changed
- Validates changed fields only
- Updates `updated_at` timestamp
- Hidden fields in the request are silently ignored

### Delete record
```
DELETE /api/objects/:apiName/records/:id
```
- **Permissions**: requires `can_delete` on the object
- Deletes record and associated record_relationships
- **Response**: 204

## Record relationships

### Link records
```
POST /api/records/:id/relationships
```
- **Body**: `{ relationship_id: string, target_record_id: string }`
- Validates relationship exists and record types match
- parent_child: only one parent allowed

### Unlink records
```
DELETE /api/records/:id/relationships/:relId
```

### Get related records
```
GET /api/records/:id/related/:objectApiName?page=1&limit=20
```

## Admin endpoints

All admin endpoints require the `admin:access` permission.

### Object definitions
```
POST   /api/admin/objects                          — Create object
GET    /api/admin/objects                          — List all objects
GET    /api/admin/objects/:id                      — Get object + fields + relationships + layouts
PUT    /api/admin/objects/:id                      — Update object
DELETE /api/admin/objects/:id                      — Delete object (custom only, no records)
```

### Field definitions
```
POST   /api/admin/objects/:objectId/fields         — Add field
GET    /api/admin/objects/:objectId/fields          — List fields
PUT    /api/admin/objects/:objectId/fields/:id      — Update field
DELETE /api/admin/objects/:objectId/fields/:id      — Delete field (custom only)
PATCH  /api/admin/objects/:objectId/fields/reorder  — Reorder fields
```

### Relationship definitions
```
POST   /api/admin/relationships                    — Create relationship
GET    /api/admin/objects/:objectId/relationships   — List relationships
DELETE /api/admin/relationships/:id                 — Delete relationship (custom only)
```

### Layout definitions
```
POST   /api/admin/objects/:objectId/layouts         — Create layout
GET    /api/admin/objects/:objectId/layouts          — List layouts
GET    /api/admin/objects/:objectId/layouts/:id      — Get layout with fields
PUT    /api/admin/objects/:objectId/layouts/:id      — Update layout metadata
PUT    /api/admin/objects/:objectId/layouts/:id/fields — Set field arrangement
DELETE /api/admin/objects/:objectId/layouts/:id      — Delete layout (not default)
```

### Object permissions
```
GET /api/admin/objects/:objectId/permissions        — Get role permissions
PUT /api/admin/objects/:objectId/permissions        — Update role permissions
```

### Team management
```
POST   /api/admin/teams                            — Create team
GET    /api/admin/teams                            — List teams
GET    /api/admin/teams/:id                        — Get team + members
PUT    /api/admin/teams/:id                        — Update team
DELETE /api/admin/teams/:id                        — Delete team
POST   /api/admin/teams/:id/members                — Add member
DELETE /api/admin/teams/:id/members/:userId         — Remove member
```

### Current user endpoints
```
GET /api/teams/mine                                — Get user's teams
GET /api/permissions/mine                          — Get user's effective permissions
```

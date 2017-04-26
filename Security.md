# General
- API Security purely relies on OAuth 2.0
- Roles must be part of the Access Token
- yaap-as provides an embedded OAuth 2.0 Authorization Server but is compatible with any other AS as long as the Access Token (JWT) follows the definition below

# Authorization / multi tenancy
- Role-based security 
- The following roles exist 
  - admin (global)
  - api-owner (per tenant)
  - api-consumer (per tenant)
  - tenant-admin (per tenant), maybe used in the future
- Each API belongs to a tenant and sets its audience (i.e. for which api-consumer-tenants the API is visible, no tenant means public visible to any 3rd party developer)
- API owners can fully manage all APIs belonging to the same tenant
- API consumers can see and register to all APIs visible for their tenant AND public apis

## Access Token
- Must be Bearer Token in Authorizaton Header (later configurable)
- Must be a signed JWT (for testing purpose HS256 with pw 'secret', later RS256)
- JWT Payload (sub and roles attributes are mandatory):
{
  "sub": "1234567890",
  "roles": {
    "admin": true,
    "apiOwner": ["api-owner_tenant-1", "api-owner_tenant-2"],
    "apiConsumer": ["api-consumer_tenant-1"],
    "tenantAdmin": ["tenant-admin_tenant-1"]
  }
}
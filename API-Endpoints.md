# General Properties for Endpoints
- API output as JSON and able to get requests with JSON objects.
- API responses follow HTTP Response Code standards.
- Routes configured by RESTFUL approach.
  - GET resource/ -> List resources
  - GET resource/:id -> Output specific resource
  - POST resource -> Create resource
  - PUT resource/:id -> Update specific resource
  - DELETE resource/:id -> Delete specific resource

# Authenticate Endpoint

Endpoint consumes _GithubnizeUser_ Schema

**POST /auth/callback**
- The endpoint is called by GitHub authentication service

# Tag Endpoint

Endpoint consumes _GithubnizeTag_ Schema and _GithubnizeRepo_ Schema

**GET /tag**
- Lists all user tags

**GET /tag/:tagId**
- Lists all repositories added to the tag with the given id

**POST /tag**
- Creates a new tag

**POST /tag/:tagId**
- Adds the repository to the tag with the given id

**PUT /tag/:tagId**
- Updates the tag with the given id with the given data

**DELETE /tag/:tagId**
- Deletes the tag with the given id

**DELETE /tag/:tagId/:repoId**
- Removes the repository with the given id from the tag with given id

# Repo Endpoint

Endpoint consumes _GithubnizeTag_ Schema and _GithubnizeRepo_ Schema

**GET /repo/:repoId**
- Lists all tags assigned to the repository with the given id

# Invitations
```
PUT     /api/projects/<project_name_or_id>/invitations/<email>
GET     /api/projects/<project_name_or_id>/invitations/<email>
DELETE  /api/projects/<project_name_or_id>/invitations/<email>

# Batch invite, request body is json dictionary of emails (see example)
PATCH   /api/projects/<project_name_or_id>/invitations

# List all invitations
GET     /api/projects/<project_name_or_id>/invitations

# Accept an invitation
POST    /api/invitations/<invitation_token>
```
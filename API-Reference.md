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

# Projects
This is a proposed API and has not been implemented or finalized yet.

## List projects you have access to
```
GET     /api/projects
```
### Response
```
[
    {
        "project_name": "",
        "role": ""
    },
    ...
]
```

## Apply for a new project
```
POST     /api/applications
```
### Request
```
{
    "desired_project_name": "",
    "descriptions": "",
    "moc_contact": ""
}
```

## Approve a project application
```
POST    /api/applications/<id>/review
```
### Request
```
{
    "action": "approve",
    "approve_as": {
        "project_name": "",
        "project_domain_name": ""
    }
}
```

## Deny project application
```
POST     /api/applications/<id>/review
```
### Request
```
{
    "action": "deny"
    "reason": ""
}
```

## Get status of applied projects
```
GET     /api/applications

Supported queries:
?status={approved|denied|pending|canceled}
?all=true  # admin only operation
```
Note: canceled queries do not show by default.

### Response
```
[
    {
        "application_id": "",
        "desired_project_name": ""
    },
    ...
]
```

## Delete application for project
```
DELETE  /api/applications/<application_id>
```

## Get more information about application
```
GET     /api/applications/<application_id>
```

### Response
```
{
    "application_id": "",
    "desired_project_name": "",
    "owner": "",
    "moc_contact": "",
    "status": "pending|approved|canceled",
    "approved_as": "approved_project_name"
}
```
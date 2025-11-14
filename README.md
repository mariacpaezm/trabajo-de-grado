Users (id, name, email, role)
    │
    ├──< Projects (id, title, created_at, user_id)
    │         ├──< Assets (id, type, url, project_id)
    │         └──< Templates (id, name, category)

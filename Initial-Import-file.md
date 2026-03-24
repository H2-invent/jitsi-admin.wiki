# Initial Setup Import

The `app:setup:initial` command can be used to import an initial configuration from a JSON file.

## File Location

The file must be placed in the project root and must be named exactly:

```text
initial-setup.json
```

The command looks for the file at:

```text
<project-root>/initial-setup.json
```

## Run the Command

```bash
php bin/console app:setup:initial
```

## Expected JSON Format

The JSON file must have the following structure:

```json
{
  "username": "admin@example.com",
  "server": {
    "name": "My Server",
    "url": "livekit-url-here.com",
    "app_id": "my-app-id",
    "app_secret": "add-your-secret-here",
    "keycloak_groups": [
      "\\all"
    ],
    "middleware": "https://livekit.meetling.de"
  }
}
```

## Required Fields

### Root Level

| Field | Type | Required | Description |
|---|---|---|---|
| `username` | string | yes | User email address |

### `server`

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Display name of the server |
| `url` | string | yes | Server URL |
| `app_id` | string | yes | Client or application ID |
| `app_secret` | string | yes | Application secret |
| `keycloak_groups` | array | yes | List of Keycloak groups, for example `\\all` for all groups |
| `middleware` | string | yes | Middleware URL |

## Validation

The file is validated before the import starts.

The following rules currently apply:

- `username` must not be empty and must be a valid email address.
- `server.name` must not be empty.
- `server.url` must not be empty.
- `server.app_id` must not be empty.
- `server.app_secret` must not be empty.
- `server.keycloak_groups` must not be empty and must be an array.
- `server.middleware` must not be empty.

## Important Notes

### `username`

`username` must be a valid email address.

Valid:

```json
{
  "username": "admin@example.com"
}
```

Invalid:

```json
{
  "username": "admin"
}
```

### `keycloak_groups`

`keycloak_groups` must be a JSON array, not a single string. It can contain either a Keycloak group or an email domain.

Correct:

```json
{
  "keycloak_groups": [
    "group-admin",
    "example.com"
  ]
}
```

Incorrect:

```json
{
  "keycloak_groups": "group-admin"
}
```

### `url`

Currently, only a non-empty value is validated for `url`. The value is **not** currently checked to ensure that it is technically a valid URL.

## Examples

### Minimal Valid Example

```json
{
  "username": "admin@example.com",
  "server": {
    "name": "Main Server",
    "url": "https://api.example.com",
    "app_id": "app-client",
    "app_secret": "secret-value",
    "keycloak_groups": [
      "admins"
    ],
    "middleware": "https://livekit.meetling.de"
  }
}
```

### Example with Multiple Groups

```json
{
  "username": "user@example.com",
  "server": {
    "name": "Production",
    "url": "https://prod.example.com",
    "app_id": "prod-app",
    "app_secret": "top-secret",
    "keycloak_groups": [
      "prod-admin",
      "example.com",
      "prod-support"
    ],
    "middleware": "keycloak"
  }
}
```

## Common Errors

### File Not Found

If the file is not located in the project root or has the wrong name, the import will fail.

Expected file name:

```text
initial-setup.json
```

### Invalid JSON Syntax

The file must contain valid JSON. Typical errors include:

- missing commas
- incorrect quotation marks
- trailing commas
- comments inside the JSON file

JSON does not support comments.

### Wrong Type for `keycloak_groups`

This field must be an array.

Incorrect:

```json
{
  "keycloak_groups": "admins"
}
```

Correct:

```json
{
  "keycloak_groups": ["admins"]
}
```

## Summary

For a successful import:

- the file `initial-setup.json` must exist in the project root
- the JSON syntax must be valid
- the expected structure must be followed
- `username` must be a valid email address
- `keycloak_groups` must be provided as an array
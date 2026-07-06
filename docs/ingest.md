# Sending events to Plotline

Send analytics events to `POST https://ingest.plotline.example/v1/events`. Every event needs a
`workspace_id` and may carry custom `properties`.

## Limits

- Events may include up to **128 custom properties**.
- Property values are truncated at 1,024 characters.
- Events older than 48 hours are rejected.

## Common rejection reasons

| Response | Meaning |
|---|---|
| `422` | The event failed validation — see the error detail in the response body. |
| `403` | The organisation is suspended — contact your account manager. |

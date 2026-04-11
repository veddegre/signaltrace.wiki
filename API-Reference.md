SignalTrace exposes simple endpoints for automation and integration.

---

## Authentication

Use a Bearer token:

```
Authorization: Bearer <your-token>
```

Or query parameter:

```
?api_key=<your-token>
```

---

## /export/json

Returns structured JSON event data.

### Example

```
GET /export/json
```

### Filters

- `ip=`
- `path=`
- `date_from=`
- `date_to=`

---

## /export/csv

Returns CSV-formatted data for SIEM ingestion.

### Example

```
GET /export/csv
```

---

## /feed/ips.txt

Returns a deduplicated list of IPs.

### Behavior

- Filtered by:
  - confidence threshold
  - time window
- Configured in Settings

---

## Notes

- Endpoints are stateless
- Safe to poll on a schedule
- Designed for automation and SIEM ingestion
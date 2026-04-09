# APISIX on Railway

Deploy Apache APISIX API Gateway with the Dashboard UI on Railway.

## Services

| Service | Port | Description |
|---------|------|-------------|
| **apisix** | 9080 (HTTP), 9443 (HTTPS) | API Gateway - assign a public domain |
| **apisix-dashboard** | 9000 | Management UI - assign a public domain |
| **etcd** | 2379 | Config store - keep on private network only |

## Deploy to Railway

1. Import `railway/docker-compose.yml` into your Railway project
2. Assign public domains to the **apisix** and **apisix-dashboard** services
3. Do **not** assign a public domain to **etcd** (it should remain private)
4. Deploy

## Post-Deploy

- Open the dashboard at your assigned domain and log in with `admin` / `admin`
- Configure routes via the dashboard UI to point to your upstream services
- APISIX will proxy traffic through the gateway domain

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `APISIX_IMAGE_TAG` | `3.14.1-debian` | APISIX Docker image tag |
| `APISIX_DASHBOARD_IMAGE_TAG` | `3.0.1` | Dashboard Docker image tag |

## Security

**Change these defaults before production use:**

- APISIX Admin API key in `apisix_conf/config.yaml` (default: `edd1c9f034335f136f87ad84b625c8f1`)
- Dashboard login credentials in `dashboard_conf/conf.yaml` (default: `admin`/`admin`)
- Dashboard JWT secret in `dashboard_conf/conf.yaml` (default: `secret`)

## Local Testing

```bash
cd railway
docker compose up -d
```

- Gateway: http://localhost:9080
- Admin API: http://localhost:9180
- Dashboard: http://localhost:9000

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

## Layout

```
railway/
  docker-compose.yml           # Railway imports this
  apisix/
    Dockerfile                 # Extends apache/apisix, bakes in config
    config.yaml                # APISIX config
  apisix-dashboard/
    Dockerfile                 # Extends apache/apisix-dashboard, bakes in config
    conf.yaml                  # Dashboard config
```

### Why custom Dockerfiles?

Railway converts compose bind mounts into Railway Volumes, which can only mount at directories and replace the existing contents of the target path. Mounting a config file directly does not work, and mounting the parent directory wipes out the default files. The workaround is to bake the configs into custom images built from Dockerfiles in the repo, which Railway builds on deploy.

## Image Versions

Pinned in the Dockerfiles:

- `apache/apisix:3.14.1-debian` (in `apisix/Dockerfile`)
- `apache/apisix-dashboard:3.0.1-alpine` (in `apisix-dashboard/Dockerfile`)
- `bitnamilegacy/etcd:3.5.11` (in `docker-compose.yml`)

To upgrade, edit the `FROM` line in the relevant Dockerfile (or the `image:` field for etcd) and redeploy.

## Security

**Change these defaults before production use:**

- APISIX Admin API key in `apisix/config.yaml` (default: `edd1c9f034335f136f87ad84b625c8f1`)
- Dashboard login credentials in `apisix-dashboard/conf.yaml` (default: `admin`/`admin`)
- Dashboard JWT secret in `apisix-dashboard/conf.yaml` (default: `secret`)

## Local Testing

```bash
cd railway
docker compose up -d
```

- Gateway: http://localhost:9080
- Admin API: http://localhost:9180
- Dashboard: http://localhost:9000

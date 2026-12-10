# PowerDNS platform-deploy

Helmfile-based packaging for PowerDNS Authoritative, Recursor, ExternalDNS, and related cluster manifests. Charts and images are expected to already be available in Artifactory; this tree holds values, secret templates, networking/storage manifests, and a single merged helmfile.

## Merge into an existing helmfile

From a root helmfile (for example GitLab `k8s-prod` style):

```yaml
helmfiles:
  - path: platform-deploy/helmfile.yaml.gotmpl
```

`helmfile.core.yaml.gotmpl` is an identical alias for layouts that expect that filename. Prefer including **one** of the two so releases are not applied twice.

Selector examples:

```bash
helmfile -f platform-deploy/helmfile.yaml.gotmpl list
helmfile -f platform-deploy/helmfile.yaml.gotmpl -l service=powerdns sync
helmfile -f platform-deploy/helmfile.yaml.gotmpl -l tier=app sync
```

## Deploy order

Apply manifests with `kubectl` (after replacing every `REPLACE_*`), then sync helm releases:

1. **Namespace** — `dns-system` (helmfile `createNamespace: true`, or create manually)
2. **Secrets** — `security/` (`artifactory-pull-secret`, `pg-db-secret`, `pdns-api-secret`, `pdns-auth-config-secret`)
3. **Storage** — `storage/host-path-storage.yaml` (only if provisioning local/manual PVs)
4. **Networking** — `networking/dns-ippool.yaml`, then `networking/shared-gateway.yaml` as needed
5. **PostgreSQL** — prefer existing HA Postgres; init DB/role/schema once. Set `deployPostgresql: true` in the helmfile environment only if this package should install the chart
6. **PowerDNS auth** — release `pdns-auth` (`service=powerdns`, `tier=app`)
7. **Recursor** — release `pdns-recursor` (`service=pdns-recursor`, `tier=app`)
8. **ExternalDNS** — `khw` → `ksw` → `kprod` (unique `txtOwnerId` / zone filters)

Never apply YAML that still contains `REPLACE_*` placeholders.

## Labels

Every helm release sets:

| Label | Purpose |
|---|---|
| `service=<name>` | `powerdns`, `pdns-recursor`, `external-dns`, `postgresql` |
| `tier=app` | Application releases |
| `tier=db` | Database releases |

## Constants (defaults / comments)

| Item | Value |
|---|---|
| Registry | `artifactory.tahaa.local/tahaa-image-local` |
| Helm OCI | `oci://artifactory.tahaa.local/tahaa-helm-local` |
| Namespace | `dns-system` |
| Domain / zones | `tahaa.local`; `pilot.tahaa.local`, `hw.tahaa.local`, `sw.tahaa.local` |
| Contexts | `kprod` (auth/recursor), ExternalDNS also on `khw` / `ksw` |
| Auth image | `powerdns/pdns-auth-49:4.9.20` |
| Recursor image | `powerdns/pdns-recursor-54:5.4.9` |
| ExternalDNS | image `v0.24.0`, chart `1.24.0` |
| Node label | `dns-worker=true` |

## Layout

```
platform-deploy/
  helmfile.yaml.gotmpl
  helmfile.core.yaml.gotmpl
  networking/          # Gateway, Cilium IP pool + L2 policy
  shared/postgresql/   # DB helm override / connection notes
  security/            # pull secret, DB, API, auth config templates
  storage/             # manual/hostPath StorageClass + PV/PVC
  services/powerdns/   # auth, recursor, external-dns values + debug/
```

## Debug overlay

`services/powerdns/debug/debug-powerdns-helm-values-override.yaml` lowers replicas and resources and raises log level for non-prod troubleshooting. Do not use it for production sync.

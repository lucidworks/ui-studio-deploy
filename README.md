<!-- Plain Markdown, not AsciiDoc, is deliberate: unlike fusion-cloud-native, this product has no
     doc-site tag-region pipeline that .adoc would feed into today. Don't "fix" this by converting
     to .adoc without checking whether that's changed. -->

# self-hosted-ui-studio

Standalone Helm chart for deploying the full self-hosted UI Studio stack — `ui-studio-api`,
`ui-studio-auth`, `fusion-bridge`, `ui-studio-customer-ui`, and Nginx — into a customer-operated
Kubernetes cluster. **Multi-pod**: each service is its own `Deployment` + `Service`, independently
scalable (`replicaCount`), reaching each other over real Kubernetes Service DNS names rather than a
shared pod's localhost. Requires an **externally-managed Postgres** — this chart has no
bundled-Postgres option. Uses plain `Deployment`/`Service`/`ConfigMap`/`Secret`/`NetworkPolicy`
resources only.

**Helm:** requires Helm 3.x or later. **Image architectures:** `ui-studio-api`, `ui-studio-auth`, `fusion-bridge`, and
`ui-studio-customer-ui` are built for both `linux/amd64` and `linux/arm64`; `nginx`,
`springboard-assets`, and `material-icons-assets` are `linux/amd64` only.

See `selfhosted-example/` for the shape of every file referenced below.

**Config tiers.** This chart ships four config files: `infrastructure.yaml` (Lucidworks-exported,
do not edit), `environment.yaml` (customer-filled network/auth locations), `operations.yaml`
(fusion-bridge only), and `composition.lock.json` (the Lucidworks-exported composition itself).
Datastore wiring (`searchServiceDatastores`/`typeaheadServiceDatastores`/
`fusionQueryProfileDatastores`/`fusionInstances`) lives in `infrastructure.yaml`.

**IdP.** SSO config (`composition.lock.json`'s `authSettings.sso.oidc`) is OIDC-only —
`ui-studio-auth`'s self-hosted profile has no SAML support yet. `clientId` carries over from the
SaaS composition as-is; the rest of the OIDC URIs/scopes live in `environment.yaml` (pre-filled by
the export with the composition's current, working values, so a deployment keeping the same IdP
needs no changes), and the client secret goes in `secrets.values.yaml`'s `sso_client_secret` — never
as literal values in `infrastructure.yaml` or `composition.lock.json` itself. Whether your IdP's
claim names (groups/roles especially) match what `ui-studio-auth` expects out of the box isn't
something this chart can verify for you — confirm against your own IdP's actual claims.

**Signing.** `composition.lock.json` is a plain, **unsigned** export today. Treat it like any other
exported config file, not as a cryptographically verified artifact.

## Download a release

Every release is published as a GitHub Release on this repository — download it yourself, no file
transfer from Lucidworks required. Pick the version you want from this repo's **Releases** page and
download its assets: the packaged Helm chart (`self-hosted-ui-studio-X.Y.Z.tgz`) and every file
under `selfhosted-example/` — everything the steps below reference.

Your cluster needs internet access to actually run this: `helm install` pulls every image directly
from Lucidworks' public registry, not from anything in this download. See "Using your own registry"
below if that's not an option.

## External Postgres (required)

This chart does not run Postgres itself — point `db.url`/`db.username` in `environment.yaml` and
`db-password` in `secrets.values.yaml` at your own externally-managed instance (a managed cloud
database, an existing on-prem Postgres, etc.). `ui-studio-api`/`ui-studio-auth`/`fusion-bridge` each
use their own schema (`app_studio_api`/`app_studio_auth`/`fusion_bridge`) on the same instance,
created automatically on first start — none of the three uses `public`. A role that can create
schemas (the one Postgres privilege this chart requires) is sufficient for all three: each service
creates its own new schema on demand, which needs no privilege on the pre-existing `public` schema
specifically.

Locking the instance down — network access, encryption at rest, backups, the DB role's actual
privileges — is your own responsibility. pgjdbc's default `sslmode=prefer` falls back to plaintext
if TLS isn't available and never verifies the server certificate either way, so use
`sslmode=verify-full` (or at least `verify-ca`) in `db.url`. This chart has no dedicated mount for a
CA cert, but its existing per-service `secretKeys` mechanism (see `values.yaml`'s `services`
comment) already covers it: add the CA PEM to `secrets.values.yaml` under a new key (e.g.
`db-ca-cert`), add that key to `secretKeys` for whichever services need it, and reference it at
`/secrets/db-ca-cert` — the same path every other secret already mounts at:
```
db:
  url: "jdbc:postgresql://external-db.acme.example.com:5432/selfhosted?sslmode=verify-full&sslrootcert=/secrets/db-ca-cert"
```

Requires PostgreSQL 15 or later.

**Session storage** already lives in the database (`ui-studio-auth` uses `spring-session-jdbc`), not
in one pod's memory, so multiple `ui-studio-auth` pods behind nginx share session state
automatically — no extra configuration beyond pointing `db.url` at the one shared instance above.

## Ports and NetworkPolicy, one service per Deployment

| Service        | Port | Bind address | Reachable from |
|----------------|------|---------------|----------------|
| nginx          | 8080 | `0.0.0.0`     | the only Service exposed outside the cluster, via whatever Ingress/LB you front it with |
| ui-studio-auth | 8081 | `0.0.0.0`     | nginx's pods only, via its own `NetworkPolicy` |
| ui-studio-api | 8082 | `0.0.0.0`     | nginx's pods only, via its own `NetworkPolicy` |
| fusion-bridge  | 8083 | `0.0.0.0`     | ui-studio-api's pods only, via its own `NetworkPolicy` — **not** reachable from nginx |
| ui-studio-customer-ui | 9000 | `0.0.0.0` | nginx's pods only, via its own `NetworkPolicy` |
| management (the three Java services) | per-service `managementPort` (8090/8091/8092 by default) | `0.0.0.0` | kubelet probes only — **not** proxied by nginx, and closed to every pod unless you configure `networkPolicy.managementAccess.from` |

A per-service `NetworkPolicy` (`templates/networkpolicy.yaml`, `values.yaml`'s
`networkPolicy.enabled`, default `true`) restricts each service's main port to the one caller that
legitimately needs it, so none of ui-studio-api/ui-studio-auth/fusion-bridge/ui-studio-customer-ui can be reached
directly by another workload in the cluster, bypassing nginx's auth gate entirely. This requires a
CNI that enforces NetworkPolicy (Calico, Cilium, etc.) — on one that doesn't, this is silently a
no-op, not an error, and there is no fallback protection in that case. `ui-studio-api`/
`ui-studio-auth` trust the `x-lw-*` identity headers unconditionally, so any other pod that can
reach these Services directly can forge those headers and impersonate any user/customer — this
policy is the only thing stopping that.

**Management ports are closed to every pod by default too.** We tested this directly: a
liveness/readiness-probed pod stayed healthy under a NetworkPolicy that blocked every other pod,
because kubelet's own probe traffic bypasses NetworkPolicy regardless of what it allows — so
closing this port costs nothing for health checks. If you run an in-cluster Prometheus, its
scrape traffic is ordinary pod-to-pod traffic and does need an explicit rule: set
`networkPolicy.managementAccess.from` to its pod/namespace selector (see `values.yaml`'s
comment). Left at its empty default, closed to every non-hostNetwork pod -- traffic from the
pod's own node (kubelet, and any `hostNetwork: true` pod or process on that node) is not
filtered by NetworkPolicy either way.

**`health`'s own detail visibility is locked down too.** All three Java services show only
UP/DOWN on this port's `/actuator/health`, never database status or disk space -- not even to a
caller who reaches it anyway and forges an identity header -- and actuator exposure across all
three is limited to `health`/`prometheus` only, never `env`/`beans`/`loggers`/`mappings`.

## Pod Security Admission

Every pod admits under Kubernetes' built-in `restricted` policy (`pod-security.kubernetes.io/enforce:
restricted` on the namespace) -- the strictest built-in level, common on government and other
security-conscious clusters. No container hardcodes a Unix UID either, so this also works on
platforms that assign their own, like OpenShift's `restricted-v2` SCC. We tested both directly
against a real cluster: a government cluster defaulting to `restricted` previously saw every
Deployment stuck at `0/2` with zero pods ever created, and we confirmed that's fixed -- including
running the chart's own init containers under an arbitrary UID neither this chart nor its images
declare, matching how a platform like OpenShift would actually assign one -- not just that the
configuration looks right on paper.

## External TLS-terminating LB/Ingress (required)

**Yes, you need one.** The `self-hosted-ui-studio` Service (nginx's own) is a plain `ClusterIP` —
not reachable from outside the cluster by itself. This chart does not create a `LoadBalancer`-type
Service or an `Ingress` resource, deliberately: self-hosted clusters vary too much (a hardware LB,
an existing Ingress controller, `MetalLB`, or nothing at all) for this chart to assume one specific
mechanism. Point whatever you already have at this Service's port 80, terminating TLS there — nginx
itself only ever speaks plain HTTP.

**Your LB must set the `X-Forwarded-Proto` header itself, overwriting any value already on the
request, not just passing one through.** `ui-studio-auth` trusts it as-is to decide
the sign-in redirect's scheme and the session cookie's security flag. Make nginx reachable only
through that LB — a client reaching it directly could forge the header to affect those two things.
We've tested this directly: it does not let a request skip signing in.

## The Nginx auth gate

Nginx is the **only** entry point exposed outside the cluster, and it's also what stands between the
internet and three services (`ui-studio-api`/`ui-studio-auth`/`fusion-bridge`) that trust the
`x-lw-user-principal`/`x-lw-user-email`/`x-lw-customer-uuid`/`x-lw-app-uuid`/
`x-lw-composition-uuid`/`x-lw-user-context` headers **unconditionally**, with no verification of
their own. `templates/nginx-config-configmap.yaml` makes that safe:

1. Every request to `/` is gated by `auth_request /_authz`, which subrequests `ui-studio-auth`'s
   own ext_authz endpoint at the *original* URI (with the real `Host` header forwarded explicitly),
   so the request resolves to the right composition exactly as it does on the real platform.
2. On success, the catch-all `location /` block reads the identity headers from the auth
   subrequest's own response and **overwrites — never appends —** those same headers before
   proxying to `ui-studio-api`. `proxy_set_header` always replaces, so a client-supplied
   `x-lw-user-principal` can never survive. A new `x-lw-*` header added to either service needs a
   matching entry here.
3. On denial (401 from the subrequest), `error_page 401 = @login` hands the **original** request to
   `ui-studio-auth` for real — its own entry point resolves the composition and redirects into the
   OIDC flow exactly as it already does in SaaS.
4. The auth flow itself (`/{composition}/oauth2/authorization/*`, `/login/oauth2/code/*`,
   `/{composition}/logout`) is proxied straight through, never gated — gating it would be a redirect
   loop.
5. `/internal/` is explicitly `return 404`'d at nginx, since nginx itself never proxies to that
   prefix either way.

A browser's default (HTML) request is routed to the SPA shell — not ui-studio-api, which only ever
returns JSON/CSV — via nginx's `location /__ui-studio-customer-ui-shell/`, proxied to ui-studio-customer-ui's own pod; a same-origin
`Accept: application/json` re-fetch still falls through to the gated proxy to ui-studio-api. ui-studio-customer-ui
reads the customer identity it needs from `infrastructure.yaml`'s `customer.name` at runtime (set
by an initContainer on ui-studio-customer-ui's own Deployment), the same file `ui-studio-api`/`ui-studio-auth` already
read it from — SaaS and self-hosted share the exact same build artifact.

**CSP includes `script-src 'unsafe-inline'`, matching the production platform.** ui-studio-customer-ui's
shell page has several inline scripts of its own (early-render kickoff, a preconnect hint, a
skeleton placeholder, and the icon stylesheet loader), which need this to execute — the same CSP
the production platform already serves this exact HTML with.

## 1. Create the config ConfigMap

This chart does not generate `infrastructure.yaml`/`environment.yaml`/`operations.yaml`/
`composition.lock.json` itself — it only mounts a ConfigMap named `<release>-config` containing
them, shared read-only across every service's Deployment. These come from the export zip Lucidworks
provides, named `selfhosted-<composition-id>-v<version>.zip` — the version number is the composition
version it was exported from, so if you've received more than one export for the same composition,
the filename tells you which is newer without opening it.

```bash
kubectl create configmap self-hosted-ui-studio-config \
  --from-file=infrastructure.yaml=<path to the Lucidworks-exported file> \
  --from-file=environment.yaml=<path to your filled-in copy of environment.yaml.example> \
  --from-file=operations.yaml=<path, optional, fusion-bridge only> \
  --from-file=composition.lock.json=<path to the Lucidworks-exported composition export>
```

(substitute the real release name for `self-hosted-ui-studio` if you install under a different
one.)

**`environment.yaml`'s `selfhosted.seeding.enabled` must be `true`, on every install.** It defaults
to `false` in `ui-studio-api`, `ui-studio-auth`, *and* `fusion-bridge` alike — each one silently
skips its own seeding with just an INFO log line (no error, no crash) if left unset, which looks
exactly like a working install that simply has no data in it. See
`selfhosted-example/environment.yaml.example` for the full `seeding:` block, including the
`dry-run` option for checking a new/edited `environment.yaml`/`infrastructure.yaml` before
committing to it.

**`signal-store-api-url`** (top-level in `environment.yaml`, not under `selfhosted:` — the same flat
shape as the Fusion instance URLs, since `ui-studio-api` reads it the same way) is only required if
the composition uses a separate signal store application for search analytics; leave the placeholder
if it doesn't. See `selfhosted-example/environment.yaml.example` for where it sits in the file.

**`render.query-debug-enabled`** (top-level in `environment.yaml`, not under `selfhosted:` — it
governs the same render API regardless of SaaS vs. self-hosted) defaults to `false` and should stay
that way on a real install: it's the operator-side kill switch for a caller's own
`?includeQuery=true` on the public, *unauthenticated* render endpoint, which otherwise returns the
exact Fusion request (URL, query profile, params) for every component's datastore query —
infrastructure detail a real customer's anonymous visitors should never see. Verified live: **both**
this property *and* the caller's own `includeQuery=true` have to be true for the debug info to
appear — either one alone suppresses it.

### Testing a config change safely (dry-run)

Before committing to any of the `environment.yaml` changes below on a real install, set
`selfhosted.seeding.dry-run: true` (alongside `seeding.enabled: true` — `dry-run` only takes effect
once seeding itself is on) and restart the affected service(s). Each seeding service still reads,
parses, and validates the file exactly as it would for real, and logs `[dry-run] would ...` for
every write it would have made — but skips every actual write. Verified live: with `dry-run: true`,
neither the database nor the running behavior changes at all, even when the edited config would
otherwise have flipped something (confirmed by toggling `selfhosted.auth-enabled` under `dry-run`
and seeing both the DB row and the live redirect behavior stay exactly as they were). Set
`dry-run: false` again once you're satisfied, and restart once more to apply for real.

### Publishing and unpublishing (no reinstall needed)

`environment.yaml`'s `selfhosted.published` (`true`/`false`) controls whether `ui-studio-api` seeds
this composition as published and reachable, or takes it down. Unlike the composition data itself,
this is read fresh on every pod start, so flipping it is just:

1. Edit `environment.yaml`, flip `selfhosted.published`.
2. Recreate the `<release>-config` ConfigMap (same command as "1. Create the config ConfigMap"
   above, with the edited file).
3. Restart `ui-studio-api` only — `environment.yaml` is only read at pod startup, unlike the
   branding ConfigMap above:
   ```bash
   kubectl rollout restart deploy/self-hosted-ui-studio-ui-studio-api
   ```

Setting `published: false` actually unpublishes: the composition's `published` flag is cleared and
its claimed host is released (not just left dangling), so the page starts returning `401` rather
than silently continuing to serve stale content. Setting it back to `true` republishes under the
same host. Confirm either way with:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<your-host>/<path-slug>
```

### Changing the public host or path-slug (no reinstall needed)

`environment.yaml`'s `selfhosted.public-host`/`selfhosted.path-slug` together form the composition's
served path (`<public-host>/<path-slug>`). Both `ui-studio-api` and `ui-studio-auth` recompute this
from `environment.yaml` on every restart, so changing either is the same flow as publish/unpublish
above:

1. Edit `environment.yaml` — change `public-host` and/or `path-slug`.
2. Recreate the `<release>-config` ConfigMap.
3. Restart **both** `ui-studio-api` and `ui-studio-auth` this time (unlike plain
   publish/unpublish, which only needs `ui-studio-api`) — the served path is part of
   `ui-studio-auth`'s own tenant-resolution config, not just `ui-studio-api`'s render path:
   ```bash
   kubectl rollout restart deploy/self-hosted-ui-studio-ui-studio-api deploy/self-hosted-ui-studio-ui-studio-auth
   ```

Verified live: the new host/path-slug combination serves correctly (including search), the
composition's previous host claim is released (not left dangling — same mechanism as
publish/unpublish), and the **old** host/path-slug cleanly returns `403` rather than still serving
stale content or erroring. (If you're on a `ui-studio-auth` build that predates
STDO-603/STDO-604 — "Return 403 for unresolvable tenants" — the old path returns a raw `500`
instead; that's a bug in that older build, not something this flow does.)

If you only change `path-slug` and keep `public-host`, your DNS/edge LB config (see "External
TLS-terminating LB/Ingress" above) doesn't need touching — only the path changes. If you also
change `public-host`, update your DNS/edge LB to point the new host at this chart's Service first,
the same as you would for the very first install.

### Enabling SSO (`selfhosted.auth-enabled`)

`environment.yaml`'s `selfhosted.auth-enabled` is the only source of truth for whether this
composition requires login — `composition.lock.json` never carries real `authSettings` for a
self-hosted install (see that file's own export notes). Turning it on for a composition that never
had SSO configured on the SaaS side needs most of the `selfhosted.oidc.*` block too (see
`selfhosted-example/environment.yaml.example`): `client-id`, `issuer-uri`, `authorization-uri`,
`token-uri`, `userinfo-uri`, `jwks-uri`, and `scopes` are all required — leaving any of them as a
placeholder makes `ui-studio-auth` skip seeding SSO config entirely (with a warning naming the
field), rather than save a half-configured row. `end-session-endpoint` is the one exception: RP-
Initiated Logout is optional per the OIDC spec, so leave it unset if your IdP doesn't have one —
the SSO config still seeds successfully, it just won't redirect to the IdP on sign-out (falling
back to a plain app logout instead).

1. Edit `environment.yaml` — set `auth-enabled: true` and fill in `oidc.*`.
2. Recreate the `<release>-config` ConfigMap.
3. Restart `ui-studio-auth` only — this is purely identity/SSO config, not the served path:
   ```bash
   kubectl rollout restart deploy/self-hosted-ui-studio-ui-studio-auth
   ```

Verified live end to end against a real, functioning OIDC IdP: a visit to the composition
redirects all the way to the IdP's real login page, and a successful login returns a working,
authenticated session. Setting `auth-enabled: false` and restarting reverts to anonymous access the
same way.

**What this does and doesn't prove for your own IdP (ADFS, Okta, etc.):** the redirect/callback
mechanics above are IdP-agnostic and verified end to end. Still your own responsibility to confirm:
claim shape (see "IdP" above — `ui-studio-auth` reads exactly one configurable claim, default
`sub`, as the user principal, and consumes no groups/roles claims anywhere), TLS/certificate trust
if your IdP uses your own internal CA (see "Trusting a private CA" below), any IdP-specific OIDC
quirks (scope/resource handling, token lifetime/signing defaults, logout semantics), network
reachability from this cluster to your IdP, and any MFA/conditional-access step your IdP might
insert into the flow.

### Trusting a private CA (optional)

If your IdP (or your Fusion instance, or any other HTTPS endpoint named in `environment.yaml`) is
signed by your own internal/corporate CA rather than a publicly-trusted one, `ui-studio-api`,
`ui-studio-auth`, and `fusion-bridge` will each fail to connect to it with a `PKIX path building
failed` error — their JVMs only trust the stock public CAs by default.

To fix this, add your CA certificate (PEM-encoded) to `secrets.values.yaml` under a key of your
choosing, then point `global.customCaSecretKey` at it:

```yaml
# secrets.values.yaml
secrets:
  idp-ca-cert: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
```

```bash
helm upgrade --install self-hosted-ui-studio ./self-hosted-ui-studio-*.tgz \
  -f secrets.values.yaml \
  --set global.customCaSecretKey=idp-ca-cert \
  # ... your other usual flags
```

Each service clones its own JVM's stock public-CA truststore and adds this certificate to the
clone — your IdP's connection starts trusting it, and every other HTTPS call these services make
keeps working exactly as before.

Two things to know before you rely on this:
- **If your certificate chains through an intermediate CA** (common in real enterprise PKI), supply
  the **full chain** here — the intermediate certificate(s) as well as the root — as concatenated
  PEM blocks in this one value. A root-only certificate will not resolve the chain for a
  leaf certificate signed by an intermediate.
- **If your CA is ever rotated/re-signed**, updating this secret alone is not enough — each
  service's truststore is built once, by an initContainer, when its pod starts. Update the secret,
  then restart every service (`kubectl rollout restart deploy/<release>-ui-studio-api
  deploy/<release>-ui-studio-auth deploy/<release>-fusion-bridge`) to rebuild it.

## 1b. Logo and favicon (optional)

If the composition has a logo/favicon, the export zip also contains a `branding/` directory
alongside `infrastructure.yaml`. The export names each file by its real extension (e.g.
`logo.svg`, `favicon.png`), and `infrastructure.yaml`'s `branding.logoPath`/`faviconPath` names the
exact served path nginx expects for each — so the ConfigMap key MUST match the exported filename
exactly, or the rendered page's request for it 404s. Point `kubectl` at the unzipped `branding/`
directory itself rather than naming individual keys, so the keys are always exactly the exported
filenames. Create a **separate** ConfigMap, named `<release>-branding`:

```bash
kubectl create configmap self-hosted-ui-studio-branding \
  --from-file=<path to the unzipped export>/branding/
```

This ConfigMap can hold just one of `logo.*`/`favicon.*`, or be skipped entirely if the export's
`branding/` directory is empty/absent — nginx mounts it as `optional: true`, so the composition
renders with no logo/favicon rather than failing to start.

### Updating the logo/favicon later (no reinstall needed)

To swap in a new image **under the same filename** `infrastructure.yaml` already references (e.g.
replacing `logo.png` with a different `logo.png`), just recreate the ConfigMap from the directory
again:

```bash
kubectl create configmap self-hosted-ui-studio-branding \
  --from-file=<path to branding/> --dry-run=client -o yaml | kubectl apply -f -
```

No `helm upgrade` and no pod restart required — nginx serves these files straight from the mounted
ConfigMap volume on every request, and Kubernetes syncs an updated ConfigMap volume into the
running pod on its own (observed within about a minute in testing; this is kubelet's normal
periodic sync, not something this chart controls). Confirm with:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<your-host>/branding/logo.png
```

Two things that are **not** instant:
- A visitor's own browser may still show the old image for up to 5 minutes
  (`Cache-Control: public, max-age=300` on this path).
- This only works for swapping the *content* of an existing filename. Changing to a **different
  filename or extension** (e.g. `logo.png` → `logo.svg`) means `infrastructure.yaml`'s
  `branding.logoPath`/`faviconPath` must change too — that file is only read by `ui-studio-api` at
  pod startup, so that case needs the ConfigMap holding `infrastructure.yaml` recreated **and**
  `ui-studio-api` restarted (`kubectl rollout restart deploy/<release>-ui-studio-api`), not just the
  branding ConfigMap.

## 2. Create the secrets file

```bash
cp selfhosted-example/secrets.values.yaml.example secrets.values.yaml
# edit secrets.values.yaml with real values — treat it like any other credentials file: keep it
# out of version control and don't share it outside your own deployment process.
```

`.gitignore`/`.helmignore` both exclude `secrets.values.yaml` (and `*.secrets.yaml`) so it can't be
accidentally committed or bundled into a `helm package` archive — but that's a backstop, not a
substitute for care. Prefer keeping the filled-in file **outside** the chart directory entirely and
pointing `-f` at it, e.g. `-f ../secrets.values.yaml`.

Only create `registry.values.yaml` if you're using your own registry mirror instead of Lucidworks'
public one — see "Using your own registry" below.

## 3. Install

Install straight from the chart `.tgz` you downloaded above — no `git clone` needed:

```bash
helm install self-hosted-ui-studio self-hosted-ui-studio-X.Y.Z.tgz -f secrets.values.yaml
```

The cluster needs internet access to pull images from Lucidworks' public registry at install and
upgrade time — see "Using your own registry" below if that's not an option.

## 4. Verify

```bash
kubectl get pods
# expect: 2 pods each for ui-studio-api, ui-studio-auth, fusion-bridge, ui-studio-customer-ui and nginx (10 total,
# at the default replicaCount: 2), all Running/Ready — see values.yaml to confirm your own
# replicaCount overrides if this doesn't match.

kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'
# confirm every image reference starts with ghcr.io/lucidworks/ui-studio-deploy/ (or your own
# registry.values.yaml prefix, if you're using one) — anything else means a stale/local override is
# still in effect.

kubectl logs deploy/self-hosted-ui-studio-nginx --all-containers
# every initContainer should log a successful copy, not an ImagePullBackOff.
```

## Using your own registry (optional)

By default, every image pulls straight from Lucidworks' own public registry
(`global.imageRegistry` in `values.yaml`) — no registry setup, no credentials, nothing to configure.

If you'd rather mirror the images into your own registry first, copy
`registry.values.yaml.example` to `registry.values.yaml`, pull/retag/push each image yourself to
your own prefix (e.g. `artifactory.client.local:5443/team-a/product`), and set `imageRegistry` to
that same prefix. Pass it alongside your other values files: `-f registry.values.yaml -f
secrets.values.yaml`.

If your own registry requires authentication to pull from inside the cluster, create a
`kubernetes.io/dockerconfigjson` Secret in the install namespace and set `imagePullSecretName` to
its name:

```bash
kubectl create secret docker-registry my-registry-cred \
  --docker-server=artifactory.client.local:5443 \
  --docker-username=<...> --docker-password=<...>
```

(`--docker-password` on the command line is visible via `ps` while it runs and can land in shell
history — reuse an existing `docker login` instead where you can:
`kubectl create secret generic my-registry-cred --type=kubernetes.io/dockerconfigjson
--from-file=.dockerconfigjson=$HOME/.docker/config.json`.)

Leave `imagePullSecretName` blank if your own registry allows anonymous pulls from inside the
cluster — Lucidworks' public registry already does, which is why it needs no secret by default.

## Air-gapped install (optional)

Everything above assumes your cluster can reach *some* registry — Lucidworks' public one by
default, or your own (see "Using your own registry" above). If your environment genuinely has no
network path to any registry at all, ask Lucidworks for an air-gapped bundle instead.

The bundle is a directory containing every image as a `.tar` file, a manifest
(`image-manifest.tsv`), and the packaged chart — delivered to you via whatever side channel you and
Lucidworks already use (physical media, a one-way transfer gateway), never a download link: if you
could reach a link, you could reach a registry directly instead, and wouldn't need this path.

To use it:

1. Authenticate `docker` (or `podman`) against your own internal registry yourself — the bundle's
   own `import-images.sh` never handles registry credentials, only the target prefix.
2. From inside the bundle directory, run:

   ```bash
   ./import-images.sh --registry your.registry.local:5000
   ```

   (or copy `registry.values.yaml.example` to `registry.values.yaml` inside the bundle first and
   run `./import-images.sh` with no arguments — it reads the prefix from there instead.)
3. Once every image is pushed, install exactly as in "Using your own registry" above, pointing
   `imageRegistry` at that same prefix.

**Known gap:** each tar's checksum in the manifest guards against corruption in transit (a damaged
copy, a bit flip on physical media), not against deliberate tampering — the manifest travels
unsigned, in the same bundle as the tars it describes.

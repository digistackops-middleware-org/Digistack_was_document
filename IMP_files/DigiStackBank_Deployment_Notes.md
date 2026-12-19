# DigiStack Bank IHS / WebSphere Plug-in — Explained in Simple Terms

## 1. What these files are

There are two web servers (IHS = IBM HTTP Server), each with two files:

- **IHS-01 (webserver1)**: `DigiStackBank_plugin-cfg.xml` + `DigiStackBank_httpd.conf`
- **IHS-02 (webserver2)**: `DigiStackBank_IHS02_plugin-cfg.xmlBank_IHS02_httpd.conf`

- The **httpd.conf** file tells IHS how to run (ports, TLS, loading the plug-in module).
- The **plugin-cfg.xml** file tells IHS *which* WebSphere server to send each user request to.

## 2. ⚠️ Biggest warning: these are templates, not ready-to-use files

These files contain **made-up example values** (placeholder names like `MAIN_NODE...`, example ports like `9443`, example hostnames). They are **not safe to copy directly into production**.

Real values must come from your actual WebSphere environment:

- Real server names
- Real hostnames/IPs
- Real HTTPS ports
- Real context roots
- Real CloneIDs and certificates

**Best practice:** Don't hand-edit this file for production. Instead, let **WebSphere's Deployment Manager (DMGR) generate the plug-in file** automatically. The generated file is always correct for your environment — hand-written files can be wrong, and regenerating later can overwrite your manual changes.

## 3. How traffic flows (the assumed design)

```
Customer (browser)
   ↓ HTTPS (TLS)
F5 load balancer  ← redirects HTTP→HTTPS, checks SSL, sets X-Forwarded-For
   ↓ HTTPS (re-encrypted, port 443)
IHS web server    ← second TLS connection ends here
   ↓ HTTPS
WebSphere app servers (via plug-in)
```

Key points:

1. **F5** forces users to HTTPS and handles the first SSL certificate.
2. F5 then sends traffic **encrypted again** (port 443. IHS decrypts, then the plug-in forwards to WebSphere over HTTPS ports.
4. F5 keeps the original **Host header** (so subdomain routing works) and cleans the `X-Forwarded-For` header.
5. The firewall only allows IHS:443 traffic **from the F5**.

⚠️ **Important:** This is an assumption. If your F5 actually sends plain HTTP to IHS (TLS offload only), these files **won't work as-is** — the port and redirect settings must be redesigned for that setup.

## 4. What values you must replace

| Replace | Why |
|---|---|
| `replace-...digistack.internal` hostnames | Real backend IPs/hosts |
| `MAIN_NODE...`, `ATM_NODE...`, etc. | Real WebSphere server names |
| Port `9443` | The real HTTPS WebContainer port of each server |
| Context root `/` | The real context root of each deployed app |
| Example CloneIDs | Real ones from DMGR (needed for session stickiness) |
| Certificate/keyring info | Real certs imported into IHS's key database |
| `webserver2` paths in IHS-02's files | Don't copy IHS-01's file with IHS-01's paths! |

## 5. How requests are routed

| URL | Goes to |
|---|---|
| `https://digistack.cloud/` | **MAIN-Cluster** |
| `https://digistack.cloud/atm`, `/payment`, `/loan` | **MAIN-Cluster** (still!) |
| `https://atm.digistackM-Cluster** |
| `https://payment.digistack.cloud/` | **PAYMENT-Cluster** |
| `https://loan.digistack.cloud/` | **LOAN-Cluster** |

**Easy-to-miss point:** `/payment` on the main site does **NOT** go to PAYMENT-Cluster. It goes to MAIN-Cluster, which then calls the payment service internally (private calls). Only the `payment.digistack.cloud` subdomain goes directly to PAYMENT-Cluster.

## 6. Steps to

1. Register each IHS as a web server definition: `webserver1` (IHS-01) and `webserver2` (IHS-02).
2. Map your applications to both web server definitions.
3. In Admin Console: **Servers > Server Types > Web servers**.
4. For each: click **Generate Plug-in**, then **Propagate Plug-in** (this pushes the correct file to each IHS).
5. **Check the generated file** — verify VirtualHost groups, URIs, cluster routes, ports, CloneIDs. The generated file is the **source of truth**.
6. Confirm each IHS points to its own correct plug-in file (via `WebSpherePluginConfig` in httpd.conf).

## 7. Before restarting IHS — test first!

Run these on **never restart without testing):

```bash
/opt/IBM/HTTPServer/bin/versionInfo.sh | grep -i Architecture  -bit
/opt/IBM/HTTPServer/bin/httpd -t -f /opt/IBM/HTTPServer/conf/httpd.conf   # syntax check
/opt/IBM/HTTPServer/bin/httpd -M -f /opt/IBM/HTTPServer/conf/httpd.conf   # check loaded modules
```

Also verify:

- Key database path and certificate label are correct
- Plug-in module path is correct
- Log directory exists
- File permissions allow the IHS service account to read them

These files have **never been tested** against your actual IHS installation — testing on the real server is mandatory.

## 8. Why retry settings are set to "0" (important for a bank!)

The template sets:

- `request503Retry="0"`
- `PostBufferSize="0"`
- `ServerIOTimeoutRetry="0"`

**Why?** For money-transfer POST requests, automatically retrying a failed request could cause a **double payment** (e.g., twice = $200 gone). So the plug-in won't silently retry POSTs.

⚠️ **But this is not enough by itself.** The application itself must also be safe:

- Use idempotency keys (unique transaction IDs)
- Provide transaction status inquiry ("did my transfer go through?")
- Have reconciliation processes
- Design retries safely

## 9. About the worker settings (sizing)

The httpd.conf uses 10 processes × 40 threads = **400 concurrent workers per IHS**. This is just your existing lab baseline — **not a recommended production number**.

Before production, validate based on:

- Actual CPU/RAM of the IHS servers
- Backend capacity
- Expected number of concurrent users
- Real load-testing results

---

## Quick summary checklist

- ✅ Generate plug-in files from DMGR — don't hand-edit for production
- ✅ Replace all placeholder hostnames, server names, ports, and CloneIDs
- ✅ Remember: `/payment` on main site ≠ PAYMENT-Cluster
- ✅ Verify F5 sends HTTPS to IHS:443 (matches this design)
- ✅ Import backend certificates into IHS key databases
- ✅ IHS-02 files must use `webserver2` paths, not IHS-01's
- ✅ Run `httpd -t` syntax check before any restart
- ✅ Retry settings prevent double-charges, but app-level idempotency is still required
- ✅ Load-test worker settings before production

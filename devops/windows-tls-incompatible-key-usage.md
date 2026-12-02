# Windows TLS Error "Incompatible Key Usage": When the Certificate Is Fine but Windows Disagrees

A troubleshooting guide for `x509: certificate specifies an incompatible key usage` (Go) and `SEC_E_CERT_WRONG_USAGE` (Windows Schannel) when the server certificate is perfectly valid.

## Table of Contents

1. [The Problem in Plain English](#the-problem-in-plain-english)
2. [The Wrong Turn: Blaming the Proxy](#the-wrong-turn-blaming-the-proxy)
3. [Why Go on Windows Fails When OpenSSL Works](#why-go-on-windows-fails-when-openssl-works)
4. [What Windows Actually Did](#what-windows-actually-did)
5. [Diagnosis Flow](#diagnosis-flow)
6. [The Fix: Add One Root Certificate](#the-fix-add-one-root-certificate)
7. [Gotchas Along the Way](#gotchas-along-the-way)
8. [Things Not To Do](#things-not-to-do)
9. [Permanent Fix and Fallbacks](#permanent-fix-and-fallbacks)

---

## The Problem in Plain English

**You see this error** (here from `terraform plan` with the STACKIT provider, but any Go program on Windows can show it):

```text
Calling API: Get "https://iaas.api.stackit.cloud/v2/organization/"
get new access token: Post "https://accounts.stackit.cloud/oauth/v2/token":
tls: failed to verify certificate: x509: certificate specifies an incompatible key usage
```

**The same host fails in other Windows-native tools:**

```text
curl: (35) schannel: next InitializeSecurityContext failed:
SEC_E_CERT_WRONG_USAGE (0x80090349) - The certificate is not valid for the requested usage.
```

**The weird part:**

- The server certificate is a normal public certificate.
- It is allowed to be used as a TLS server certificate.
- It works from macOS, Linux, and from `openssl` on the very same Windows machine.

---

## The Wrong Turn: Blaming the Proxy

The error text mentions the *certificate*, and the machine sits behind a corporate proxy. The obvious theory is that the proxy intercepts TLS and re-signs the certificate with a bad one.

**That theory was checked and is wrong here.** Look at the certificate that actually arrives through the proxy:

```bash
openssl s_client -proxy PROXY_HOST:PORT -connect accounts.stackit.cloud:443 \
  -servername accounts.stackit.cloud </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer -subject -ext extendedKeyUsage
```

```text
issuer=C=CH, O=SwissSign AG, CN=SwissSign RSA TLS OV ICA 2022 - 1
subject=... CN=*.accounts.stackit.cloud
X509v3 Extended Key Usage:
    TLS Web Server Authentication, TLS Web Client Authentication
```

- The issuer is a **public CA**, not a corporate one. No interception.
- The Extended Key Usage (EKU) **includes `TLS Web Server Authentication`**. The leaf is fine.
- The local proxy was a plain `CONNECT` tunnel. It never touches TLS.

> **Tip:** `openssl s_client` ignores `HTTPS_PROXY`. Pass `-proxy host:port` explicitly, otherwise it tries a direct connection, fails silently, and prints nothing useful.

So the leaf is valid and the tunnel is transparent. The problem is on the **client side**: how Windows validates the chain.

---

## Why Go on Windows Fails When OpenSSL Works

Two different trust stores are in play on the same machine:

| Tool | Certificate verifier | Trust anchors |
|------|---------------------|---------------|
| `openssl`, Git Bash `curl` | OpenSSL | A PEM bundle (for example a combined corporate CA bundle) |
| Go on Windows (Terraform, providers) | Windows CryptoAPI | The **Windows certificate store** |
| `C:\Windows\System32\curl.exe` | Schannel | The **Windows certificate store** |

Go on Windows deliberately delegates verification to the operating system. Consequences:

- `SSL_CERT_FILE` and `SSL_CERT_DIR` are **ignored on Windows**. They only work on Unix-like systems.
- A passing `openssl` or Git Bash `curl` test proves nothing about Go.
- `C:\Windows\System32\curl.exe` is the right reproducer, because it fails the same way as Go.

---

## What Windows Actually Did

The server sends the leaf and the intermediate CA. The **root** is not sent; the client must already trust it. `certutil -urlfetch -verify` shows the chain Windows built:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1f77b4','primaryTextColor':'#fff','primaryBorderColor':'#145a8c','lineColor':'#5a5a5a'}}}%%
graph TD
    L["Leaf: *.accounts.stackit.cloud<br/>EKU: serverAuth OK"]:::green
    I["Intermediate: SwissSign RSA TLS OV ICA 2022 - 1"]:::blue
    R["Root: SwissSign RSA TLS Root CA 2022 - 1<br/>NOT in local trust store"]:::red
    X["Same key, cross-signed by<br/>SwissSign Gold CA - G2"]:::orange
    G["Trust anchor: SwissSign Gold CA - G2<br/>rejected for TLS server use on this machine"]:::red

    L --> I
    I --> R
    I -.->|"Windows fetches this cross-certificate via AIA"| X
    X --> G

    classDef green fill:#50C878,stroke:#2E8B57,color:#fff
    classDef blue fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef orange fill:#F5A623,stroke:#B87A0F,color:#fff
    classDef red fill:#E74C3C,stroke:#A93226,color:#fff
```

What this shows:

1. The proper root, `SwissSign RSA TLS Root CA 2022 - 1`, **was not present** in the local store (`certutil -user -store root <sha1>` returned `NTE_NOT_FOUND`).
2. Without a trusted root to stop at, Windows followed the **cross-signed** version of that root up to an older anchor, `SwissSign Gold CA - G2`.
3. That path ended in a chain that Windows does not accept for the *TLS server* purpose, so it reports "wrong usage".

The leaf and intermediate were never the problem. The chain Windows chose was.

### Why the root was missing

Windows normally downloads missing roots on demand from Windows Update. On this machine that could not happen:

```text
> netsh winhttp show proxy
    Direct access (no proxy server).
```

- The network only allows internet access **through a proxy**.
- Browsers and CLI tools use that proxy via user settings or `HTTPS_PROXY`.
- Windows' own background services (root updates, AIA and CRL fetches) use **WinHTTP**, which was set to "direct", so they time out.
- A side effect is visible in the verify output: CRL and OCSP fetches failed with `HTTP 504` and `CRYPT_E_REVOCATION_OFFLINE`. This is unrelated to the key-usage error (Go does not check revocation) but confirms Windows cannot reach the internet by itself.

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1f77b4','primaryTextColor':'#fff','primaryBorderColor':'#145a8c','lineColor':'#5a5a5a'}}}%%
graph LR
    U["Your tools<br/>curl, git, terraform"]:::green -->|"HTTPS_PROXY / user settings"| P["Proxy"]:::blue
    W["Windows root updater<br/>and AIA / CRL fetch"]:::orange -->|"WinHTTP: direct access"| X["Blocked by network"]:::red
    P --> N["Internet"]:::teal

    classDef green fill:#50C878,stroke:#2E8B57,color:#fff
    classDef blue fill:#4A90E2,stroke:#2E5C8A,color:#fff
    classDef orange fill:#F5A623,stroke:#B87A0F,color:#fff
    classDef red fill:#E74C3C,stroke:#A93226,color:#fff
    classDef teal fill:#1ABC9C,stroke:#138D75,color:#fff
```

> **Note on certainty:** The sequence "missing root, then cross-signed path, then wrong usage" matches every observation, and the fix below resolved it. The exact reason Windows rejects the `Gold CA - G2` path for server authentication was not independently verified.

---

## Diagnosis Flow

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1f77b4','primaryTextColor':'#fff','primaryBorderColor':'#145a8c','lineColor':'#5a5a5a'}}}%%
flowchart TD
    A["Go or Schannel error:<br/>incompatible key usage / WRONG_USAGE"]:::red --> B{"curl.exe from System32<br/>fails with SEC_E_CERT_WRONG_USAGE?"}
    B -->|No| Z["Different problem.<br/>Not covered here"]:::gray
    B -->|Yes| C{"openssl s_client -proxy ...<br/>issuer is a public CA<br/>and EKU has serverAuth?"}
    C -->|"No: corporate issuer or EKU missing"| D["Genuine TLS interception<br/>or bad proxy certificate.<br/>Ask the proxy team"]:::orange
    C -->|Yes| E{"Root certificate present in<br/>certutil -user -store root ?"}
    E -->|Present| F["Run the X509Chain diagnostic<br/>to find the flagged element"]:::orange
    E -->|Missing| G["Add only the missing root<br/>to the user store"]:::green
    G --> H["Retest with curl.exe and terraform plan"]:::green

    classDef red fill:#E74C3C,stroke:#A93226,color:#fff
    classDef orange fill:#F5A623,stroke:#B87A0F,color:#fff
    classDef green fill:#50C878,stroke:#2E8B57,color:#fff
    classDef gray fill:#95A5A6,stroke:#707B7C,color:#fff
```

---

## The Fix: Add One Root Certificate

Add only the missing root to the **current user** store. Run in PowerShell, in a scratch folder outside any Git repository. Replace `PROXY_HOST:PORT` in the commands with your proxy address (`echo $env:HTTPS_PROXY` shows it).

### 1. Reproduce (before)

```powershell
mkdir $HOME\tls-fix; cd $HOME\tls-fix
curl.exe -v --proxy http://PROXY_HOST:PORT https://accounts.stackit.cloud 2>&1 | Select-String "schannel|HTTP/"
```

Expected on an affected machine: `SEC_E_CERT_WRONG_USAGE (0x80090349)`.

### 2. Confirm the root is missing

```powershell
certutil -user -store root 81340abe4ccdcecce77dcc8ad457e245a0775dce
```

`NTE_NOT_FOUND` means the root is absent.

### 3. Export that single root from Microsoft's current root list

`certutil -generateSSTFromWU` downloads the current Microsoft-trusted root list. Pick out one certificate by thumbprint instead of installing the whole list.

```powershell
certutil -generateSSTFromWU roots.sst

$col = New-Object Security.Cryptography.X509Certificates.X509Certificate2Collection
$col.Import("$PWD\roots.sst")
$c = $col | Where-Object Thumbprint -eq '81340ABE4CCDCECCE77DCC8AD457E245A0775DCE'
$c.Subject
$c.GetCertHashString('SHA256')
[IO.File]::WriteAllBytes("$PWD\swisssign-tls-root-2022-1.cer", $c.RawData)
```

Check the output:

- `Subject` must be `CN=SwissSign RSA TLS Root CA 2022 - 1, O=SwissSign AG, C=CH`.
- Observed SHA-256 on the affected machine:
  `193144F431E0FDDB740717D4DE926A571133884B4360D30E272913CBE660CE41`
- **Verify the fingerprint independently** against the value SwissSign publishes on its official CA certificate page. The list came from Windows Update through the same network path, so it cannot vouch for itself. This is the one moment where you decide to trust a new root.

### 4. Install it (user store, one certificate)

```powershell
certutil -user -addstore root swisssign-tls-root-2022-1.cer   # confirm the security prompt
certutil -urlcache * delete                                   # drop cached chain data
```

### 5. Retest (after)

```powershell
curl.exe -v --proxy http://PROXY_HOST:PORT https://accounts.stackit.cloud 2>&1 | Select-String "schannel|HTTP/"
terraform plan
```

The TLS handshake now succeeds, and `terraform plan` proceeds.

### Rollback

```powershell
certutil -user -delstore root 81340abe4ccdcecce77dcc8ad457e245a0775dce
```

### If it still fails: find the flagged chain element

```powershell
openssl s_client -proxy PROXY_HOST:PORT -connect accounts.stackit.cloud:443 -servername accounts.stackit.cloud </dev/null 2>$null | openssl x509 -outform DER -out leaf.cer
$cert = New-Object Security.Cryptography.X509Certificates.X509Certificate2 "$PWD\leaf.cer"
$ch = New-Object Security.Cryptography.X509Certificates.X509Chain
$ch.ChainPolicy.RevocationMode = 'NoCheck'
$null = $ch.ChainPolicy.ApplicationPolicy.Add((New-Object Security.Cryptography.Oid '1.3.6.1.5.5.7.3.1'))
$ch.Build($cert)
$ch.ChainStatus | Format-List Status, StatusInformation
$ch.ChainElements | ForEach-Object { "{0} | {1} | {2}" -f $_.Certificate.Subject, $_.Certificate.Thumbprint, ($_.ChainElementStatus.Status -join ',') }
```

This builds the chain with the TLS server purpose (OID `1.3.6.1.5.5.7.3.1`), the same check Schannel and Go apply, and prints the status of every element.

---

## Gotchas Along the Way

These cost time during the investigation, so they are worth writing down.

| Symptom | Cause | Fix |
|---------|-------|-----|
| `FINDSTR: Cannot open schannel` | In Git Bash, MSYS converts `/i` in `findstr /i` into a path | Use `grep -i`, or run in PowerShell with `Select-String` |
| `curl` in Git Bash passes, `terraform` fails | Git Bash `curl` is an OpenSSL build with its own CA bundle | Use `C:\Windows\System32\curl.exe` (Schannel) |
| `certutil` flag mangled in Git Bash | MSYS path conversion | Prefix with `MSYS_NO_PATHCONV=1` |
| `grep swisssign` on `certutil -store root` finds nothing | Microsoft-trusted roots are loaded on demand and are not listed until used | Query by thumbprint instead, or check the Microsoft list from `-generateSSTFromWU` |
| `openssl s_client` prints no certificate | It ignores `HTTPS_PROXY`, and `2>/dev/null` hid the error | Pass `-proxy host:port` |
| `SSL_CERT_FILE` has no effect on Terraform | Go on Windows uses the Windows store only | Fix the Windows store, or run in WSL or Linux |

---

## Things Not To Do

- **Do not bulk-install the whole root list** (`certutil -addstore root roots.crt`).
  - Roots in the Microsoft list carry per-root restrictions (allowed purposes, distrust dates) that Windows applies when it manages them itself.
  - Roots added by hand are trusted for everything, so those restrictions are lost.
  - The user store also shows a confirmation prompt per certificate, so a bulk import is slow and easy to get half-done. In this case it did not even install the needed root.
- **Do not disable certificate verification** in the provider or client. It sends credentials over an unverified channel.
- **Do not trust a root you have not verified.** Always compare the fingerprint with the CA's published value.

---

## Permanent Fix and Fallbacks

**Permanent fix (IT or platform team):**

- Make WinHTTP use the corporate proxy so Windows can update its root list and follow AIA and CRL links. For example `netsh winhttp set proxy ...` or `netsh winhttp import proxy source=ie` (administrator rights required), or deploy it by Group Policy.
- Or deploy the missing root to managed machines centrally.
- Without this, other recently issued public CAs will fail the same way on every new machine.

**Fallbacks if adding the root to the user store is blocked by policy:**

- Run Terraform in **WSL2** with `SSL_CERT_FILE` pointing at a CA bundle. Go on Linux honors it and never uses the Windows store.
- Run `plan` and `apply` from a **CI/CD pipeline** or a Linux runner outside the restricted client network.

---

## Quick Reference

```text
Symptom      x509: certificate specifies an incompatible key usage   (Go)
             SEC_E_CERT_WRONG_USAGE (0x80090349)                     (Schannel)
Not caused   by the server certificate, its EKU, or the proxy tunnel
Caused by    Windows trust store missing the proper root, so it builds
             a cross-signed chain it rejects for TLS server use
Root cause   Windows (WinHTTP) cannot reach the internet to fetch roots
Fix          Add the single missing root to the user store, after
             verifying its fingerprint
Verify       C:\Windows\System32\curl.exe, then terraform plan
```

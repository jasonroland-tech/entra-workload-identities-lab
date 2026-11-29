# Entra Workload Identities: App Registrations, Managed Identity and Consent

> **Loom walkthrough (7 min):** _link coming soon_

**Lab 11 of the Lakeview Health identity series.**

**The problem:** in the cloud, scripts and apps sign in far more often than people do, and they're usually the weakest identities in a tenant. A client secret pasted into a script can be copied and used from anywhere. Lakeview Health also let any user click Accept on an app's permission screen, which is how consent phishing takes over accounts without ever stealing a password.

**What I built:** two kinds of non human identity done the secure way, plus a consent lockdown.
1. **An app registration that signs in with a certificate,** not a secret, whose private key can't leave the server. It holds one read permission, and a write attempt is blocked.
2. **A managed identity that reads a Key Vault secret with no credential at all.** Azure issues its tokens, and its only permission is reading secrets in one vault.
3. **User consent turned off,** with an admin approval workflow so users can still request apps.

**Outcome:** the app read users and was refused when it tried to create one (403). The runbook read the secret without any password, key or certificate in its code, and without printing the value. Users can no longer grant apps access to company data on their own.

| | |
| --- | --- |
| **Tools** | Microsoft Entra ID, Microsoft Graph PowerShell, Azure Key Vault, Azure Automation, Azure RBAC, Windows certificate store |
| **Skills** | Service principals, certificate authentication, application permissions and admin consent, managed identities, secrets management, consent governance |
| **Time** | About 1 hour |

---

## Architecture

```mermaid
flowchart LR
    subgraph DC["DC01 (Windows Server)"]
        KEY["Private key<br/>non exportable<br/>CurrentUser store"]
        PS["Connect-GraphWithCert.ps1"]
    end
    subgraph Entra["Microsoft Entra ID"]
        APP["app-lakeview-user-report<br/>public certificate only<br/>Graph User.Read.All"]
        MI["aa-lakeview<br/>system assigned<br/>managed identity"]
        CON["User consent: off<br/>Admin consent requests: on"]
    end
    subgraph Azure["Azure, rg-lakeview-dev"]
        AA["Automation account<br/>aa-lakeview (East US 2)"]
        KV["Key Vault<br/>kv-lakeview-lab-4821<br/>demo-api-key"]
    end
    GRAPH["Microsoft Graph"]
    KEY --> PS
    PS -- "signs with the private key" --> APP
    APP -- "read users ✅<br/>create user ❌ 403" --> GRAPH
    AA -. "identity tied to<br/>this resource" .- MI
    MI -- "Key Vault Secrets User<br/>on this vault only" --> KV
```

**Identity inventory**

| Identity | Type | Permission | Credential | Lifetime |
| --- | --- | --- | --- | --- |
| app-lakeview-user-report | App registration and service principal | Graph `User.Read.All` (application), admin consented | Certificate, private key on DC01 only | Certificate expires in 6 months |
| aa-lakeview | System assigned managed identity | Key Vault Secrets User on one vault | None: Azure issues and rotates tokens | Deleted with the Automation account |

---

## Prerequisites

| Need | Details |
| --- | --- |
| Tenant and subscription | Global Administrator (or Application Administrator plus Privileged Role Administrator) and Owner on the subscription |
| Resource group | `rg-lakeview-dev` from [Lab 8](https://github.com/jasonroland-tech/azure-rbac-policy-lab) |
| Windows machine | DC01 from [Lab 1](https://github.com/jasonroland-tech/active-directory-lab), for the Windows certificate store |
| Software | Windows PowerShell 5.1 or 7; the script installs `Microsoft.Graph.Users` on first run |
| Region | On a Free Trial, Automation accounts are only allowed in East US, East US 2, West US, North Europe, Southeast Asia and Japan West |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| App registrations | `app-<company>-<purpose>` | `app-lakeview-user-report` |
| Key vaults | `kv-<company>-<purpose>-<digits>` (globally unique) | `kv-lakeview-lab-4821` |
| Automation accounts | `aa-<company>` | `aa-lakeview` |
| Runbooks | `Verb-Noun`, like PowerShell | `Get-SecretWithManagedIdentity` |
| Certificate subject | `CN=<app name>` | `CN=app-lakeview-user-report` |

---

## How it works

### Part 1: An app that signs in with a certificate

### 1. Register the app and give it one read permission
Registering the app created its **service principal**, the identity that actually signs in. I removed the default delegated `User.Read` and added only the **application** permission `User.Read.All`. Application permissions work with no user present, so an admin has to consent to them once.

<img src="screenshots/01-user-read-all-granted.png" width="850" alt="API permissions: only User.Read.All, Application, granted">

### 2. Create a certificate whose private key can't leave DC01
The key pair was created on DC01 and the private key was marked **non exportable**, so Windows refuses to copy it out, even for an admin. Only the public half was exported and uploaded to Entra. The **Client secrets (0)** tab stays empty.

```powershell
$cert = New-SelfSignedCertificate -Subject "CN=app-lakeview-user-report" `
    -CertStoreLocation Cert:\CurrentUser\My -KeyExportPolicy NonExportable `
    -NotAfter (Get-Date).AddMonths(6)
Export-Certificate -Cert $cert -FilePath C:\Temp\app-lakeview.cer   # public half only
```

<img src="screenshots/02-certificate-uploaded.png" width="850" alt="Certificate uploaded, expires in 6 months, no client secrets">

### 3. Sign in as the app and test least privilege
[`Connect-GraphWithCert.ps1`](scripts/Connect-GraphWithCert.ps1) signed in to Graph as the app (**AuthType: AppOnly**, no user, no password), listed users, then tried to create one. Entra refused with **403**, because the app can only read.

```powershell
Connect-MgGraph -TenantId $TenantId -ClientId $ClientId -CertificateThumbprint $Thumbprint
```

<img src="screenshots/03-app-only-signin-write-blocked.png" width="850" alt="Signed in as app, AppOnly, users listed, write blocked 403">

### Part 2: A managed identity with no credential at all

### 4. Store a secret in Key Vault
The vault uses **Azure RBAC** for access. Even as subscription Owner, I couldn't add a secret until I gave myself **Key Vault Secrets Officer**: managing the vault and reading what's inside are separate permissions.

<img src="screenshots/04-key-vault-secret.png" width="850" alt="demo-api-key secret enabled in the vault">

### 5. Create the Automation account and its identity
The first attempt failed: Free Trial subscriptions can only create Automation accounts in six regions, and North Central US isn't one. I created it in **East US 2** in the same resource group. Its **system assigned managed identity** is tied to the account's lifecycle.

<img src="screenshots/05x-automation-region-blocked.png" width="850" alt="Deployment failed: Free Trial subscriptions limited to six regions">

<img src="screenshots/05-managed-identity-on.png" width="850" alt="aa-lakeview system assigned identity status On">

### 6. Grant the identity, not a person
The managed identity got **Key Vault Secrets User** (read only) on **this one vault**. The IAM page lists it as its own identity type: Managed identity.

<img src="screenshots/06-vault-role-assignments.png" width="850" alt="Vault role assignments: user as Secrets Officer, aa-lakeview as Secrets User">

### 7. Read the secret with no credential in the code
The runbook ([`Get-SecretWithManagedIdentity.ps1`](runbooks/Get-SecretWithManagedIdentity.ps1)) has no password, key or certificate. It prints only the secret's length, proving access without exposing the value.

```powershell
Connect-AzAccount -Identity | Out-Null
$secret = Get-AzKeyVaultSecret -VaultName $VaultName -Name $SecretName -AsPlainText
Write-Output "Read '$SecretName' from $VaultName using managed identity. Length: $($secret.Length) characters."
```

<img src="screenshots/07-runbook-read-secret-output.png" width="850" alt="Runbook output: read demo-api-key, length 18 characters">

<img src="screenshots/07-runbook-read-secret-logs.png" width="850" alt="Job completed with 0 errors and 0 warnings">

### Part 3: Govern app consent

### 8. Users can't grant apps access on their own
User consent is set to **Do not allow**, which closes off consent phishing: an attacker's "Document Viewer" app can't get a user to click Accept and walk away with mailbox or file access.

<img src="screenshots/08-user-consent-disabled.png" width="850" alt="User consent settings: Do not allow user consent">

### 9. But they can ask
**Admin consent requests** are on, with me as reviewer, email notifications, reminders and a 30 day expiry. Blocked users get a Request approval button instead of a dead end.

<img src="screenshots/09-admin-consent-workflow.png" width="850" alt="Admin consent requests: Yes, reviewer selected, 30 day expiry">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| App signs in | AuthType AppOnly, no user or password | ✅ |
| App reads users | User list returned | ✅ |
| App creates a user | Blocked with 403 | ✅ |
| Private key | Non exportable, stays on DC01 | ✅ |
| Client secrets | None exist | ✅ |
| Runbook reads the secret | Success, value never printed | ✅ 18 characters |
| Managed identity scope | Secrets User on one vault only | ✅ |
| User consent | Disabled; admin requests enabled | ✅ |
| Cleanup | All lab resources deleted, DC01 stopped | ✅ |

## Verification checklist

- [x] App has only `User.Read.All` (application), admin consented
- [x] Certificate private key created on DC01 as non exportable
- [x] No client secrets on the app
- [x] Script signs in AppOnly, reads users, and is blocked from writing
- [x] Key Vault uses Azure RBAC; I needed Secrets Officer to add a secret
- [x] Automation account's system assigned identity is on
- [x] Identity has Key Vault Secrets User on this vault only
- [x] Runbook reads the secret without printing it
- [x] User consent off and admin consent workflow on
- [x] Automation account, vault, app registration and certificate deleted; DC01 stopped

---

## Troubleshooting and lessons learned

| Error | Cause | Fix |
| --- | --- | --- |
| **"Free Trial and Student subscriptions cannot create accounts in this location"** | Trial subscriptions only allow Automation accounts in six regions | Created it in East US 2; it can still read a vault in another region |
| **Only PowerShell 7.2 offered for the runbook** | The newer runtime environments experience wasn't enabled on the account | 7.2 includes the Az modules the runbook needs; production would pin to a supported runtime |
| **NuGet provider prompt on first run** | PowerShellGet needs NuGet to install the Graph module | Answered Y once; later runs skip it |

- **A certificate beats a secret,** but only if the private key is protected. Non exportable means the key can't be copied, even by an admin on that server.
- **Application permissions are powerful.** `User.Read.All` with no user present can read every user in the tenant, so it needs admin consent and a clear owner.
- **Owner isn't everything.** Subscription Owner couldn't write a secret until it got a Key Vault data role. Control plane and data plane permissions are separate on purpose.
- **System assigned identities can't be orphaned.** The identity lives and dies with its Automation account, so deleting the account removes it too. No leftover identity holding vault access.
- **Prove access without exposing secrets.** Printing a secret's length shows the read worked without leaking the value into job logs.

---

## Cleanup

1. Delete the Automation account `aa-lakeview`. Its managed identity is deleted with it.
2. Delete the Key Vault, then purge it under **Manage deleted vaults** (soft delete keeps it for 7 days otherwise).
3. Delete the app registration `app-lakeview-user-report`.
4. Remove the certificate from DC01:
   ```powershell
   Get-ChildItem Cert:\CurrentUser\My | Where-Object Subject -eq "CN=app-lakeview-user-report" | Remove-Item
   ```
5. Stop DC01 (Stopped, deallocated).
6. Keep the consent settings; they're a security baseline, not lab scaffolding.

## What I'd do in production

- **Workload identity federation instead of certificates** where possible, for example GitHub Actions signing in with OIDC, so there's no credential to store at all.
- **Certificates from a trusted CA, stored in Key Vault,** with automatic renewal and alerts before expiry.
- **Conditional Access for workload identities** (needs Workload Identities Premium) to limit where service principals can sign in from.
- **Regular review of app permissions and owners,** feeding unused or ownerless apps into the same audit as [Lab 10](https://github.com/jasonroland-tech/okta-identity-audit).
- **Pin runbooks to a supported runtime** and upgrade before older versions retire.
- **A group of reviewers** for admin consent requests, not one person.

Rebuild it yourself: [LAB-GUIDE.md](LAB-GUIDE.md).

## Repo contents

| Path | What's there |
| --- | --- |
| [`scripts/Connect-GraphWithCert.ps1`](scripts/Connect-GraphWithCert.ps1) | App only Graph sign in with a certificate, plus the write test |
| [`runbooks/Get-SecretWithManagedIdentity.ps1`](runbooks/Get-SecretWithManagedIdentity.ps1) | Automation runbook that reads a secret with the managed identity |
| [`screenshots/`](screenshots) | Redacted evidence for every step |

---

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | **entra-workload-identities-lab** (this repo) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All names and data are fictional; tenant names, IDs, thumbprints and subscription details are redacted.

# AD PKI Deployment

**Two-Tier Certificate Authority Infrastructure**  
Microsoft Software & Systems Academy (MSSA) | Server and Cloud Administration

![Two-tier AD PKI illustrated cover: offline Root CA and issuing CA](images/pki-cover.jpg)

## Overview

I deployed a two-tier Public Key Infrastructure (PKI) using Windows Server and Active Directory Certificate Services (AD CS) in a simulated Contoso environment. The design centralizes certificate management and keeps the Root CA offline between maintenance tasks.

### Lab scenario

As more internal services use certificates, managing trust and revocation by hand becomes difficult. Contoso needed an issuing CA for regular certificate operations without leaving the Root CA and its private key exposed all the time.

Without centralized management, certificate issuance and trust settings could become inconsistent. The Root CA's private key also presents a security risk: if it were compromised, certificates trusted under that root could be affected.

I configured a **standalone offline Root CA** to sign an **Active Directory-integrated subordinate CA**, then used Group Policy to configure Root CA trust distribution. I also configured locations where clients could retrieve certificate and revocation information.

**Technologies:** Windows Server 2025, AD CS, Active Directory, Group Policy, DNS, HTTP certificate distribution, RSA, SHA256

---

## Infrastructure

| System | Role |
|---|---|
| `CA-SVR1` / `ContosoRootCA` | Standalone Root CA, taken offline after setup |
| `LON-SVR1` / `Contoso-IssuingCA` | Enterprise subordinate CA and HTTP certificate distribution host |
| `LON-DC1` | Active Directory, DNS, and Group Policy |
| `contoso.com` | Lab domain |

![Conceptual illustration of a two-tier PKI with offline Root CA, issuing CA, and domain infrastructure](images/pki-architecture.jpg)

*The illustration shows the design; the screenshots below record the lab configuration.*

---

## 1. Configure the Offline Root CA

I installed AD CS on `CA-SVR1` and configured a **Standalone Root CA** named `ContosoRootCA`.

| Setting | Value |
|---|---|
| Cryptographic provider | Microsoft Software Key Storage Provider |
| Key algorithm and length | RSA, 4096-bit |
| Signing hash | SHA256 |

![Root CA RSA 4096-bit key and SHA256 configuration](images/01-root-ca-cryptography.png)

The Root CA signs the subordinate CA's certificate and serves as the trust anchor. It does not need Active Directory integration for that role. I kept everyday certificate issuance on the separate issuing CA so the root could remain offline.

## 2. Configure CDP and AIA

I configured two extensions on `ContosoRootCA`, both using an HTTP location under `http://lon-svr1.contoso.com/CertData/`:

- **CDP (CRL Distribution Point):** Tells clients where to find certificate revocation information.
- **AIA (Authority Information Access):** Helps clients locate issuing CA certificates when building a trust chain.

Clients need both revocation information and the certificates used to build a trust chain. CDP supplies a location for the revocation list; AIA identifies a location for the issuing CA certificate. A certificate can be revoked before its expiration date, so its validity period alone does not establish that it should still be trusted.

![Certificate Revocation List distribution point settings](images/02-cdp-configuration.png)

*CDP settings include the configured HTTP distribution location and certificate/CRL options.*

![Authority Information Access settings](images/03-aia-configuration.png)

*The AIA location was configured for inclusion in issued certificates.*

I published the Root CA's CRL and exported its public certificate for distribution through `LON-SVR1`. These public files can be made available to other systems without exposing the Root CA's private key.

These locations help clients obtain validation information without contacting the offline Root CA. The configuration was captured, but I did not record a separate test of HTTP accessibility.

## 3. Deploy and Sign the Subordinate CA

Next, I installed AD CS on `LON-SVR1` and configured an **Enterprise Subordinate CA** named `Contoso-IssuingCA`.

Unlike the standalone Root CA, an Enterprise CA integrates with Active Directory for certificate services within the domain. Before it could operate under the root's authority, its certificate request had to be approved and signed by `ContosoRootCA`.

I imported `RootCA.cer` into the server's trusted root store, prepared the public certificate and CRL files under `C:\inetpub\wwwroot\CertData`, and generated a subordinate CA certificate request. I then submitted it to `ContosoRootCA` for approval.

![ContosoRootCA issuing the subordinate CA certificate using SubCA template](images/04-subordinate-certificate-issued.png)

The Root CA issued **Request ID 3** using the **SubCA** template, linking the issuing CA to the root's trust hierarchy. The instructions used a different request ID, so I checked the request details before issuing the certificate.

## 4. Start the Issuing CA and Secure the Root

I exported the signed subordinate certificate as `SubCA.p7b`, installed it on `LON-SVR1`, and started Active Directory Certificate Services.

![Contoso-IssuingCA starting Active Directory Certificate Services](images/05-issuing-ca-startup.png)

*The screenshot shows service startup in progress. The process later completed without a reported error; I did not capture a separate running-service screenshot.*

After the subordinate CA was configured, I **shut down `CA-SVR1`**. The issuing CA remained available for regular certificate operations, while the Root CA would only need to be brought online for authorized maintenance.

## 5. Distribute Root CA Trust with Group Policy

To distribute the Root CA certificate to domain computers, I configured the **Default Domain Policy** on `LON-DC1`:

`Computer Configuration → Policies → Windows Settings → Security Settings → Public Key Policies → Trusted Root Certification Authorities`

I imported `RootCA.cer` into that policy.

![Certificate Import Wizard confirming successful Root CA import in Group Policy](images/06-group-policy-root-trust.png)

The Certificate Import Wizard reported **“The import was successful.”** I had added the root certificate to the GPO. The remaining client check would be to refresh policy, inspect the trusted root store, and validate the certificate chain.

---

## Troubleshooting

Three issues came up during the deployment:

| Issue | Investigation and action |
|---|---|
| **Web Enrollment was unavailable** | Checked AD CS role services and found the optional Web Enrollment component missing. Addressed the missing role service separately. |
| **Administrative share access failed** | A connection problem interrupted access to `\\LON-SVR1\C$`. The workflow later continued, but the exact cause was not established. |
| **Request ID differed from the lab instructions** | The instructions referenced ID 2; my environment used ID 3. I verified the actual subordinate request rather than relying on the example ID. |

The share-access problem required checking Windows services and file access alongside the CA settings. Verifying the actual request ID kept the signing step tied to the correct subordinate request.

## Results

| Component | Observed result |
|---|---|
| Offline Root CA | RSA 4096/SHA256 configuration captured |
| CDP and AIA | HTTP extension settings configured |
| Subordinate CA | Certificate issued by `ContosoRootCA` |
| Issuing CA | Service startup completed without a reported error |
| Root CA exposure | `CA-SVR1` shut down after configuration |
| Group Policy trust | Root certificate import succeeded |

The two-tier PKI was configured with an offline Root CA, an issuing CA for regular requests, and a GPO for distributing root trust. CDP and AIA pointed clients to the published certificate and revocation information.

I did not retain independent test results for the HTTP CDP/AIA endpoints or certificate trust on a domain client. The screenshots cover the server and policy configuration.

## Trust and certificate validation

The Root CA signs the issuing CA and remains the trust anchor for certificates issued beneath it. Keeping that root offline limits its exposure while the issuing CA handles regular certificate operations. Group Policy distributes the root certificate, and the HTTP locations make certificate and revocation information available to clients.

The remaining deployment checks are to confirm that clients receive the root certificate, can retrieve the CDP/AIA files, and successfully validate an issued certificate's chain and revocation status. Those checks are needed before treating the configuration as ready for production.

**Technical scope:** Windows Server · AD CS · Two-tier PKI · Certificate Trust · RSA/SHA256 · CDP/CRL · AIA · Group Policy · Infrastructure Troubleshooting

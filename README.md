# PingOne Advanced Identity Cloud — Azure Entra ID Integration Guide

> **Scenario:** Federating Azure Entra ID as a relying party (social/external IdP) for `@c.com` business users in PingOne Advanced Identity Cloud (AIC). On first login, user attributes are mapped from Entra ID and saved to the PingOne identity store. On subsequent logins, PingOne detects the user and redirects directly to Entra ID.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [How the Login Flow Works](#how-the-login-flow-works)
3. [PingOne AIC Configuration](#pingone-aic-configuration)
   - [Step 1 — Enable Social Identity Provider Service](#step-1--enable-social-identity-provider-service)
   - [Step 2 — Add Microsoft Provider](#step-2--add-microsoft-provider)
   - [Step 3 — Store Secret as ESV](#step-3--store-secret-as-esv)
   - [Step 4 — Customize the Normalization Script](#step-4--customize-the-normalization-script)
   - [Step 5 — Build the Journey](#step-5--build-the-journey)
   - [Step 6 — Smart Re-detection (Returning Users)](#step-6--smart-re-detection-returning-users)
4. [Azure Entra ID Configuration](#azure-entra-id-configuration)
   - [Step 1 — App Registration](#step-1--app-registration)
   - [Step 2 — Redirect URI](#step-2--redirect-uri)
   - [Step 3 — Client Secret](#step-3--client-secret)
   - [Step 4 — Token Claims](#step-4--token-claims)
   - [Step 5 — API Permissions](#step-5--api-permissions)
   - [Step 6 — Restrict Access to @c.com Users](#step-6--restrict-access-to-ccom-users)
5. [Attribute Mapping Reference](#attribute-mapping-reference)
6. [Values Exchange Between Both Sides](#values-exchange-between-both-sides)
7. [Journey Node Reference](#journey-node-reference)
8. [Security Considerations](#security-considerations)
9. [Troubleshooting](#troubleshooting)
10. [Complete Configuration Checklist](#complete-configuration-checklist)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PingOne AIC Tenant                           │
│                                                                     │
│  ┌──────────────┐    ┌─────────────────┐    ┌──────────────────┐   │
│  │   Journey    │    │  Social IdP      │    │  Identity Store  │   │
│  │  (Trees)     │───▶│  Service         │    │  (alpha_user)    │   │
│  │              │    │  [Microsoft]     │    │                  │   │
│  └──────────────┘    └────────┬────────┘    └──────────────────┘   │
│                               │                      ▲             │
│                    OIDC Auth Code Flow               │             │
│                               │              Create/Patch user     │
└───────────────────────────────│──────────────────────│─────────────┘
                                │                      │
                                ▼                      │
┌─────────────────────────────────────────────────────────────────────┐
│                     Azure Entra ID Tenant                           │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  App Registration: "PingOne AIC"                             │  │
│  │  • Client ID  • Client Secret  • Redirect URI                │  │
│  │  • Scopes: openid profile email  • Restricted to @c.com      │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  Users: user@c.com (assigned to app via group or direct assignment) │
└─────────────────────────────────────────────────────────────────────┘
```

**Protocol used:** OpenID Connect (OIDC) Authorization Code Flow

**PingOne role:** Service Provider / Relying Party (RP)  
**Entra ID role:** Identity Provider (IdP)

---

## How the Login Flow Works

### First Login (New User)

```
User enters user@c.com
        │
        ▼
Scripted Decision Node
(detect @c.com domain)
        │ @c.com match
        ▼
Select Identity Provider Node
(filter: Microsoft)
        │
        ▼
Social Provider Handler Node
        │
        ├──▶ Redirect to Entra ID login page
        │         │
        │    User authenticates with Entra ID credentials
        │         │
        │    Entra ID returns OIDC authorization code
        │         │
        │    PingOne exchanges code for ID token + claims
        │         │
        ▼         ▼
   Normalization script runs
   (map Entra claims → alpha_user fields)
        │
        ▼
   No Account Exists outcome
        │
        ▼
   Create Object Node
   (provision new alpha_user in AIC store)
   (aliasList populated with Entra sub)
        │
        ▼
      SUCCESS
```

### Subsequent Logins (Returning User)

```
User enters user@c.com
        │
        ▼
Scripted Decision Node
(detect @c.com domain)
        │ @c.com match
        ▼
Check custom_idpHint on user profile
        │ hint = "microsoft" (found)
        ▼
Select Identity Provider Node
(auto-select Microsoft, no prompt)
        │
        ▼
Social Provider Handler Node
        │
        ├──▶ Redirect to Entra ID (with login_hint=email)
        │         │
        │    Entra ID authenticates user (SSO or credentials)
        │         │
        │    Returns ID token
        │         │
        ▼         ▼
   Social Provider Handler
   (aliasList match found)
        │ Account Exists outcome
        ▼
   Patch Object Node
   (update any changed profile attributes)
        │
        ▼
      SUCCESS
```

---

## PingOne AIC Configuration

### Step 1 — Enable Social Identity Provider Service

**Location:** `Native Consoles > Access Management > Services`

1. In the **Services** list, check if **Social Identity Provider Service** is present.
2. If not present: click **+ Add a Service** → select **Social Identity Provider Service** → click **Create**.
3. Ensure the **Enabled** checkbox is checked.
4. Click **Save Changes**.

> **Note:** This service must be enabled at the realm level (Alpha realm for consumer identities, Bravo realm for workforce identities).

---

### Step 2 — Add Microsoft Provider

**Location:** `Services > Social Identity Provider Service > Secondary Configurations tab`

1. Click **+ Add a Secondary Configuration**.
2. Select **Client configuration for Microsoft**.
3. Click **Create**.

Configure the following fields:

| Field | Value |
|---|---|
| **Client ID** | Application (client) ID from Entra ID app registration |
| **Client Secret** | `&{esv.entraid.client.secret}` (ESV placeholder) |
| **Scopes** | `openid profile email` |
| **Auth ID Key** | `sub` |
| **Well-known Endpoint** | `https://login.microsoftonline.com/<TENANT_ID>/v2.0/.well-known/openid-configuration` |
| **Redirect URI** | `https://<your-tenant>.forgeblocks.com/am/oauth2c/OAuthProxy.complete` |
| **Issuer** | `https://login.microsoftonline.com/<TENANT_ID>/v2.0` |

4. Click **Save Changes**.

> **Important:** Copy the **Redirect URI** shown after saving — you will need to register this exact URL in Azure Entra ID (Step 2 of the Entra ID configuration).

---

### Step 3 — Store Secret as ESV

**Location:** `Tenant Settings > Environment Secrets & Variables`

1. Click **+ Add Secret**.
2. Set **Name** to `esv-entraid-client-secret`.
3. Set **Value** to the client secret copied from Entra ID.
4. Click **Save**.
5. Click **Restart Services** to apply the ESV.

> **Security best practice:** Never hardcode the client secret in the Social IdP configuration. Always reference it via ESV placeholder syntax: `&{esv.entraid.client.secret}`.

> **Rotation:** Set a calendar reminder before the secret expiry date in Entra ID. When rotating: update the ESV value → add new secret version → restart services.

---

### Step 4 — Customize the Normalization Script

**Location:** `Native Consoles > Access Management > Scripts > Auth Scripts`

1. Find the script named **normalized-profile-to-managed-user** (type: Social Identity Provider Profile Transformation).
2. Click **Duplicate** and name it `microsoft-profile-normalization`.
3. Replace the script body with the following:

```javascript
/*
 * Microsoft Entra ID → PingOne AIC Profile Normalization Script
 * Maps OIDC claims from Entra ID ID token to alpha_user managed object fields.
 * Script type: Social Identity Provider Profile Transformation (Next Generation)
 */

var frJava = JavaImporter(
    org.forgerock.oauth.clients.oidc.Claim,
    org.forgerock.json.JsonValue
);

// Raw OIDC claims from Entra ID ID token
var rawProfile = social.getRawProfile();

// Build mapped user object
var result = {
    // Core identity fields
    mail:              rawProfile.get("email").asString(),
    givenName:         rawProfile.get("given_name").asString(),
    sn:                rawProfile.get("family_name").asString(),
    displayName:       rawProfile.get("name").asString(),
    userName:          rawProfile.get("email").asString(),  // use email as username

    // Custom Entra ID fields for future matching and audit
    custom_entraOid:   rawProfile.get("oid").asString(),   // stable Entra Object ID
    custom_upn:        rawProfile.get("preferred_username").asString(), // UPN e.g. user@c.com
    custom_idpHint:    "microsoft",                         // flag for smooth re-detection
    custom_entraTenant: rawProfile.get("tid").asString()    // Entra tenant ID for audit
};

// Return the normalized profile
result;
```

4. In the Microsoft Social Identity Provider configuration (Step 2), set the **Transformation Script** field to `microsoft-profile-normalization`.

> **Attribute naming:** Custom attributes in AIC must be prefixed with `custom_`. Ensure these attributes are defined on the `alpha_user` managed object schema before the first login attempt. Go to `Native Consoles > Identity Management > Configure > Managed Objects > Alpha_user > + Add a Property`.

---

### Step 5 — Build the Journey

**Location:** `Journeys > + New Journey` (or duplicate the default Login journey)

Name the journey: `Login-EntraID-ccom`  
Identity Object: `Alpha realm - Users`

#### Journey Node Layout

```
[Start] 
   │
   ▼
[Page Node]
   ├── [Platform Username node]  ← collect email only (no password prompt yet)
   │
   ▼ (username submitted)
[Scripted Decision Node: domain-detect]
   ├── @c.com  ──────────────────────────────────────────────────────────┐
   │                                                                     │
   └── other  ──▶ [Page Node: local login]                              │
                      ├── Platform Username                              │
                      └── Platform Password                             │
                           │                                            │
                           ▼                                            ▼
                   [Data Store Decision]            [Select Identity Provider Node]
                        │                                    │ (filter: Microsoft)
                     True/False                              ▼
                                               [Social Provider Handler Node]
                                                    │            │
                                             Account     No Account
                                             Exists       Exists
                                                │            │
                                                ▼            ▼
                                        [Patch Object]  [Create Object]
                                                │            │
                                                └────┬───────┘
                                                     ▼
                                                 [Success]
```

#### Node Configurations

**Scripted Decision Node — domain-detect**

Script (Next Generation):
```javascript
/*
 * Domain Detection Script
 * Routes @c.com users to Entra ID, all others to local login.
 */
var username = nodeState.get("username");

if (username && username.toLowerCase().endsWith("@c.com")) {
    // Check if this is a known user with an IdP hint stored
    var idpHint = existingSession.getProperty("custom_idpHint");
    if (idpHint === "microsoft") {
        action.goTo("entraIdKnown");  // skip prompt, auto-redirect
    } else {
        action.goTo("entraIdNew");    // new user path
    }
} else {
    action.goTo("local");
}
```

Outcomes: `entraIdKnown`, `entraIdNew`, `local`

**Select Identity Provider Node**

| Setting | Value |
|---|---|
| Filter Enabled Providers | `Microsoft Social Login` |
| Include local authentication | `false` (for the Entra ID path) |
| Client Type | `BROWSER` |

**Social Provider Handler Node**

| Setting | Value |
|---|---|
| Transformation Script | `microsoft-profile-normalization` |
| Client Type | `BROWSER` |
| Identity Resource | `managed/alpha_user` |

**Create Object Node** (first login)

| Setting | Value |
|---|---|
| Identity Resource | `managed/alpha_user` |

**Patch Object Node** (returning user)

| Setting | Value |
|---|---|
| Identity Resource | `managed/alpha_user` |
| Patch as Object | enabled |

---

### Step 6 — Smart Re-detection (Returning Users)

To achieve seamless re-detection and auto-redirect on future logins, add an additional script check at the start of the journey that reads `custom_idpHint` from the user's stored profile.

**Add a Scripted Decision Node before the Page Node:**

```javascript
/*
 * IdP Hint Check Script
 * If the user has previously logged in via Entra ID,
 * their profile will have custom_idpHint = "microsoft".
 * Read the hint from nodeState (populated by Identity Store Decision node)
 * and skip the login page entirely, routing straight to Entra ID.
 */
var idpHint = nodeState.get("objectAttributes.custom_idpHint");

if (idpHint === "microsoft") {
    action.goTo("microsoft");
} else {
    action.goTo("showLogin");
}
```

Outcomes: `microsoft`, `showLogin`

Route `microsoft` directly to the **Select Identity Provider Node** (bypassing the username collection page entirely). This achieves the "smooth detection and redirect" behaviour — returning `@c.com` users never see a login form.

---

## Azure Entra ID Configuration

### Step 1 — App Registration

**Location:** `portal.azure.com > Entra ID > App registrations > New registration`

| Field | Value |
|---|---|
| **Name** | `PingOne AIC` (or your preferred display name) |
| **Supported account types** | Accounts in this organizational directory only (Single tenant) |
| **Redirect URI** | Leave blank — configure in next step |

Click **Register**.

From the **Overview** page, note and save:

| Value | Used in PingOne |
|---|---|
| **Application (client) ID** | Social IdP → Client ID field |
| **Directory (tenant) ID** | Construct well-known endpoint URL |

**Well-known endpoint URL (paste into PingOne):**
```
https://login.microsoftonline.com/<Directory-Tenant-ID>/v2.0/.well-known/openid-configuration
```

---

### Step 2 — Redirect URI

**Location:** App registration > `Authentication > Add a platform > Web`

| Field | Value |
|---|---|
| **Redirect URI** | `https://<your-pingone-tenant>.forgeblocks.com/am/oauth2c/OAuthProxy.complete` |
| **Front-channel logout URL** | `https://<your-pingone-tenant>.forgeblocks.com/am/oauth2/connect/endSession` |
| **Implicit grant — ID tokens** | Leave **unchecked** (use Authorization Code flow only) |
| **Implicit grant — Access tokens** | Leave **unchecked** |

Click **Save**.

> **Critical:** The redirect URI must exactly match (character for character, including trailing slash if present) what PingOne sends in the `redirect_uri` parameter. Copy it from the PingOne Social IdP configuration after Step 2 of the PingOne config.

---

### Step 3 — Client Secret

**Location:** App registration > `Certificates & secrets > New client secret`

| Field | Value |
|---|---|
| **Description** | `PingOne AIC Client Secret` |
| **Expires** | Set per your org's secret rotation policy (max 24 months) |

Click **Add**.

> **IMPORTANT:** Copy the **Value** column immediately. This value is only shown once. Store it directly into the PingOne ESV secret (`esv-entraid-client-secret`) as described in PingOne Step 3.

---

### Step 4 — Token Claims (Optional Claims)

**Location:** App registration > `Token configuration > Add optional claim`

Select **ID token** as the token type, then add the following claims:

| Claim | Purpose | PingOne field |
|---|---|---|
| `email` | User's email address | `mail` |
| `given_name` | First name | `givenName` |
| `family_name` | Last name | `sn` |
| `upn` | User Principal Name (e.g. user@c.com) | `custom_upn` |
| `oid` | Stable Entra Object ID (does not change) | `custom_entraOid` |

When prompted: **"Turn on the Microsoft Graph email permission"** → click **Yes**.

> **Why `oid`?** The `sub` claim in Entra ID is application-scoped and can change if the app is re-registered. The `oid` claim is a stable, tenant-wide user identifier that never changes — safe to store for long-term user matching.

---

### Step 5 — API Permissions

**Location:** App registration > `API permissions > Add a permission > Microsoft Graph > Delegated permissions`

Add the following delegated permissions:

| Permission | Type | Purpose |
|---|---|---|
| `openid` | Delegated | Required for OIDC flow — issues ID token |
| `profile` | Delegated | Returns name, given_name, family_name, picture |
| `email` | Delegated | Returns email address claim |
| `User.Read` | Delegated | Read signed-in user's profile from Microsoft Graph |

After adding all permissions, click:
**Grant admin consent for [your organization]** → confirm **Yes**

> **Why admin consent?** Pre-granting admin consent prevents users from seeing a Microsoft consent screen on their first login. Since this is a controlled integration for `@c.com` business users, admin consent is the appropriate approach.

---

### Step 6 — Restrict Access to @c.com Users

**Location:** `Entra ID > Enterprise applications > [your app] > Properties`

#### Option A — Assignment Required (simplest)

1. Set **Assignment required?** to **Yes**.
2. Click **Save**.
3. Go to **Users and groups > Add user/group**.
4. Add a security group containing all `@c.com` users (e.g. "PingOne-ccom-Users").
5. Click **Assign**.

> Users not in the assigned group will receive an error when attempting to authenticate through PingOne.

#### Option B — Conditional Access Policy (more granular)

**Location:** `Entra ID > Security > Conditional Access > New policy`

```
Policy name:     "PingOne AIC - c.com users only"
Assignments:
  Users:         Include: [PingOne-ccom-Users group]
                 Exclude: [Break-glass admin accounts]
  Target apps:   [PingOne AIC app registration]

Access controls:
  Grant:         Grant access
                 (optionally: Require MFA, Require compliant device)

Enable policy:   On
```

> **Recommendation:** Start with **Report-only** mode to validate the policy scope before enabling it, to avoid accidentally locking out users.

---

## Attribute Mapping Reference

### Entra ID ID Token Claims → PingOne alpha_user Fields

| Entra ID Claim | OIDC Standard? | PingOne IDM Property | PingOne AM Attribute | Notes |
|---|---|---|---|---|
| `sub` | Yes | — | — | Used only for `aliasList` matching; not stored directly |
| `email` | Yes | `mail` | `mail` | User's email address |
| `given_name` | Yes | `givenName` | `givenName` | First name |
| `family_name` | Yes | `sn` | `sn` | Last name / surname |
| `name` | Yes | `displayName` | `cn` | Full display name |
| `preferred_username` | Yes | `userName` | `uid` | Used as the AIC username (UPN format) |
| `oid` | Entra-specific | `custom_entraOid` | `fr-idm-custom-attrs` | Stable Entra Object ID |
| `upn` | Entra-specific (optional claim) | `custom_upn` | `fr-idm-custom-attrs` | User Principal Name |
| `tid` | Entra-specific | `custom_entraTenant` | `fr-idm-custom-attrs` | Entra tenant ID for multi-tenant audit |
| — | — | `custom_idpHint` | `fr-idm-custom-attrs` | Set to `"microsoft"` by normalization script |

> **Note on custom attributes:** All `custom_*` attributes must be pre-created on the `alpha_user` managed object schema in the AIC admin console before the first user login. Navigate to `Native Consoles > Identity Management > Configure > Managed Objects > Alpha_user > + Add a Property` and add each with the prefix `custom_`.

---

## Values Exchange Between Both Sides

### From Entra ID → PingOne AIC

| Value | Where in Entra ID | Where in PingOne AIC |
|---|---|---|
| Application (client) ID | App registration > Overview | Social IdP Service → Client ID |
| Directory (tenant) ID | App registration > Overview | Construct well-known endpoint URL |
| Client secret value | Certificates & secrets > Value | ESV secret `esv-entraid-client-secret` |
| Well-known endpoint | `https://login.microsoftonline.com/<tid>/v2.0/.well-known/openid-configuration` | Social IdP Service → Well-known Endpoint |
| ID token claims | Token configuration | Normalization script field mappings |

### From PingOne AIC → Entra ID

| Value | Where in PingOne AIC | Where in Entra ID |
|---|---|---|
| Redirect URI | Social IdP Service config (shown after save) | App registration > Authentication > Redirect URI |
| Front-channel logout URL | `https://<tenant>.forgeblocks.com/am/oauth2/connect/endSession` | App registration > Authentication > Front-channel logout URL |

---

## Journey Node Reference

| Node | Purpose | Key Configuration |
|---|---|---|
| **Platform Username** | Collect email address | Identifier-first mode |
| **Scripted Decision (domain-detect)** | Route `@c.com` vs other domains | Custom JS, outcomes: `entraIdNew`, `entraIdKnown`, `local` |
| **Scripted Decision (idp-hint-check)** | Auto-redirect returning users | Reads `custom_idpHint` from `objectAttributes` |
| **Select Identity Provider** | Present / select social IdP | Filter: `Microsoft Social Login`; include local: `false` |
| **Social Provider Handler** | OIDC redirect + claim fetch + user lookup | Transformation script: `microsoft-profile-normalization`; Identity resource: `managed/alpha_user` |
| **Create Object** | Provision new user in AIC store (first login) | Identity resource: `managed/alpha_user` |
| **Patch Object** | Update existing user attributes (returning user) | Identity resource: `managed/alpha_user` |
| **Data Store Decision** | Validate local username/password (non-Entra path) | No additional config needed |
| **Success** | Grant authenticated session | — |
| **Failure** | Deny access | — |

---

## Security Considerations

### Secret Management
- Store the Entra ID client secret **only** as an ESV secret — never hardcode it in configuration.
- Rotate secrets before expiry. Set Entra ID secret expiry to maximum 12 months.
- When rotating: update the ESV secret value → add new version → restart AIC services → verify login works → revoke old Entra ID secret version.

### Token Validation
- PingOne AIC automatically validates the Entra ID ID token signature using the JWKS URI from the well-known endpoint.
- The `iss` (issuer) claim is validated against `https://login.microsoftonline.com/<tid>/v2.0`.
- The `aud` (audience) claim is validated against your registered Client ID.

### Access Restriction
- Always enable **Assignment required = Yes** on the Entra ID Enterprise application to prevent unauthorized tenant members from authenticating.
- Use a dedicated security group (`PingOne-ccom-Users`) for assignment — avoid assigning individual users directly.
- Consider a Conditional Access policy requiring MFA for sensitive applications.

### Data Minimization
- Only request the scopes and claims actually needed: `openid profile email` and the optional claims listed above.
- Do not request `offline_access` (refresh tokens) unless your journey requires background token refresh.

### aliasList Integrity
- The `aliasList` on the `alpha_user` object links the AIC account to the Entra ID `sub` claim. Do not allow users to self-modify this field.
- If a user's Entra ID account is deleted and recreated, a new `sub` will be issued and a new AIC account will be created (old one becomes orphaned). Plan a deprovisioning process.

---

## Troubleshooting

### User gets "No account exists" error on every login
**Cause:** The `aliasList` is not being populated or not being matched correctly.  
**Fix:** Check that `Auth ID Key` in the Social IdP configuration is set to `sub`. Verify the normalization script is not overriding `aliasList`. Check `objectAttributes` in the journey debug logs.

### Claims missing from ID token (e.g. email is null)
**Cause:** Optional claims not configured in Entra ID, or Microsoft Graph permissions not granted.  
**Fix:** In Entra ID, go to Token configuration → add optional claim `email`. When prompted, grant the Microsoft Graph `email` permission. Grant admin consent.

### Redirect URI mismatch error from Entra ID
**Cause:** The redirect URI registered in Entra ID does not exactly match what PingOne is sending.  
**Fix:** Copy the Redirect URI exactly from the PingOne Social IdP service configuration page (after saving). Check for trailing slashes, `http` vs `https`, and subdomain differences.

### Users outside @c.com can authenticate
**Cause:** Entra ID app does not have Assignment required = Yes, or the Conditional Access policy scope is too broad.  
**Fix:** Set Assignment required = Yes on the Enterprise application. Verify the security group only contains `@c.com` UPNs.

### custom_idpHint not being read on return visits
**Cause:** The Identity Store Decision node is not placed before the Scripted Decision node reading `objectAttributes`.  
**Fix:** Place the Identity Store Decision node before the Scripted Decision (idp-hint-check) node and ensure "Username as Universal Identifier" is checked in its configuration.

### Session not recognized across browser sessions (user prompted every time)
**Cause:** Entra ID SSO session not being carried through (login_hint not sent).  
**Fix:** Pass `login_hint` in the authorization request to Entra ID. In the Social Provider Handler node, this can be set via the journey's shared state before the node runs: `nodeState.put("loginHint", username)`.

---

## Complete Configuration Checklist

### PingOne AIC

- [ ] Social Identity Provider Service enabled (Alpha realm)
- [ ] Microsoft social provider configured with Client ID and Client Secret (ESV reference)
- [ ] Well-known endpoint URL set to Entra ID tenant endpoint
- [ ] Redirect URI copied from PingOne (for use in Entra ID Step 2)
- [ ] ESV secret `esv-entraid-client-secret` created and services restarted
- [ ] Custom attributes added to `alpha_user` schema: `custom_entraOid`, `custom_upn`, `custom_idpHint`, `custom_entraTenant`
- [ ] Normalization script `microsoft-profile-normalization` created and configured
- [ ] Journey `Login-EntraID-ccom` created with all nodes
- [ ] Domain detection script (Scripted Decision node) configured with outcomes
- [ ] Social Provider Handler node set to `managed/alpha_user` and normalization script
- [ ] Create Object node configured for first-login provisioning
- [ ] Patch Object node configured for returning user profile update
- [ ] IdP Hint Check script configured for smooth re-detection
- [ ] Journey promoted from development → staging → production

### Azure Entra ID

- [ ] App registration created (Single tenant)
- [ ] Application (client) ID copied to PingOne Social IdP Client ID field
- [ ] Directory (tenant) ID used to construct well-known endpoint URL
- [ ] Redirect URI registered: `https://<pingone-tenant>.forgeblocks.com/am/oauth2c/OAuthProxy.complete`
- [ ] Front-channel logout URL registered
- [ ] Implicit grant checkboxes left unchecked
- [ ] Client secret created and value stored in PingOne ESV
- [ ] Optional claims added to ID token: `email`, `given_name`, `family_name`, `upn`, `oid`
- [ ] Microsoft Graph delegated permissions added: `openid`, `profile`, `email`, `User.Read`
- [ ] Admin consent granted for all permissions
- [ ] Assignment required set to Yes on Enterprise application
- [ ] Security group `PingOne-ccom-Users` created with `@c.com` users
- [ ] Group assigned to the Enterprise application
- [ ] (Optional) Conditional Access policy created and tested in Report-only mode first

---

*Last updated: April 2026*  
*Protocol: OIDC Authorization Code Flow*  
*PingOne AIC version: 2025.x (Next Generation scripting)*  
*Azure Entra ID: v2.0 endpoints*

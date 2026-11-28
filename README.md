<p align="center">
  <img src="https://raw.githubusercontent.com/fardinbarashi/psGuiPowerOIDC/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/oidclogo.png" alt="PowerOIDC" width="360">
</p>

<h3 align="center">Test OpenID Connect flows locally from a Windows client</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-7.x%20%7C%205.1-5391FE?logo=powershell&logoColor=white" alt="PowerShell 7.x | 5.1">
  <img src="https://img.shields.io/badge/OpenID%20Connect-OIDC-F78C40?logo=openid&logoColor=white" alt="OpenID Connect">
  <img src="https://img.shields.io/badge/browser-Chrome%20%7C%20Edge%20%7C%20Firefox-4285F4" alt="Chrome | Edge | Firefox">
  <img src="https://img.shields.io/badge/version-3.1%20beta-orange" alt="Version 3.1 beta">
</p>

PowerOIDC is a PowerShell and XAML tool that runs a full 12-step OIDC test from the client machine. It is made for environments where online OIDC tools cannot be used because of network rules, firewalls or customer security policies. Test data stays inside the environment and results can be exported as JSON.

> **Beta.** Browser extensions, an Android IdP app and an IIS IdP app are in progress.

![Configuration](https://raw.githubusercontent.com/fardinbarashi/psGuiPowerOIDC/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/1.jpg)

---

## Contents

| Get started | How-to guides | Reference |
|---|---|---|
| [Features](#features) | [Manual authorization code flow](#manual-authorization-code-flow) | [Test steps](#test-steps) |
| [Requirements](#requirements) | [Browser extensions](#browser-extensions) | [Output](#output) |
| [Quick start](#quick-start) | | [Changelog](#changelog) |

---

## Features

| Feature | What you get |
|---|---|
| **Endpoint checks** | Discovery metadata and JWKS availability |
| **Authorization Code Flow** | URL generation, sign-in, code capture and token exchange |
| **Token inspection** | ID token header and claims, UserInfo |
| **Refresh flow** | Refresh token, refreshed claims and an optional reuse check |
| **Redirect modes** | Manual paste or automatic capture with a local listener |
| **Quick-fill** | Auth0, Google and OAuth.tools test configurations with one click |
| **Export** | Copy or export the results as JSON |

---

## Requirements

| Component | Requirement |
|---|---|
| **OS** | Windows |
| **PowerShell** | PowerShell 7.x (recommended) or Windows PowerShell 5.1 |

---

## Quick start

**1. Download** the repository.

**2. Configure** the client in the GUI or in `Settings/oidcConfig.json`, or click **Auth0**, **Google** or **OAuth.tools** to load test values.

```json
{
  "configclientid": "your-client-id",
  "configclientsecret": "your-client-secret",
  "configissuer": "https://your-issuer.example.com",
  "configredirecturi": "http://localhost:44300/signin-oidc",
  "configscopetext1": "openid profile"
}
```

**3. Start the tool**

```powershell
./powerOIDCv3.1.ps1
```

**4. Run the test**

Open the **Test** tab, click **Start Full Test** and sign in when the browser opens.

![Test view](https://raw.githubusercontent.com/fardinbarashi/psGuiPowerOIDC/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/2.jpg)

**5. Review the results** on the **Results** tab and export them as JSON if needed.

![Results](https://raw.githubusercontent.com/fardinbarashi/psGuiPowerOIDC/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/3.jpg)

---

## How-to guides

### Manual authorization code flow

| Mode | How it works |
|---|---|
| **Manual paste** (default) | PowerOIDC opens the authorization URL. After sign-in, copy the redirected URL from the address bar and paste it into PowerOIDC. No local listener is needed |
| **Automatic capture** | PowerOIDC listens on the redirect URI and captures the code. Requires an `http://localhost:<port>/` redirect URI |

The browser may show an error page after sign-in, for example:

```text
http://localhost:44300/signin-oidc?code=AUTHORIZATION_CODE&state=STATE_VALUE
```

This is expected. PowerOIDC reads `code`, `state`, `error` and `error_description` from the URL and checks that `state` matches.

![Manual authorization flow](https://raw.githubusercontent.com/fardinbarashi/psGuiPowerOIDC/refs/heads/main/githubRepoContentDeleteIfYouWant/IMG/2.1.jpg)

### Browser extensions

Extensions for **Chrome, Edge and Firefox** run the same 12 steps in the browser, with manual and automatic redirect capture and the same quick-fill buttons. See the [Browser extensions](https://github.com/fardinbarashi/psGuiPowerOIDC/tree/main/Browser%20extensions) folder. Web store links are coming.

---

## Reference

### Test steps

| # | Step |
|---|---|
| 1 | Configuration validation |
| 2 | Discovery endpoint |
| 3 | JWKS endpoint |
| 4 | Authorization URL generation |
| 5 | Browser sign-in and code capture |
| 6 | Token exchange |
| 7 | ID token decoding and claim validation |
| 8 | UserInfo endpoint |
| 9 | Refresh token |
| 10 | Refreshed ID token decoding |
| 11 | UserInfo with refreshed access token |
| 12 | Old refresh token reuse |

### Output

Results are kept in memory and shown on the **Results** tab. The JSON export can include discovery and JWKS responses, the token response, ID token header and claims, UserInfo claims and the refreshed results.

> ⚠️ The tool can show client secrets, authorization codes, access tokens, ID tokens, refresh tokens and user claims. Handle screenshots and exports with care.

### Changelog

**3.1**
- Quick-fill buttons for Auth0, Google and OAuth.tools
- Browser extensions for Chrome, Edge and Firefox

**3.0 beta**
- XAML and each function moved to separate files
- Split into UI, Functions, Config and Logs

---

<p align="center">
  Made by <a href="https://www.linkedin.com/in/fardin-barashi-a56310a2/">Fardin Barashi</a> · <a href="LICENSE">License</a>
</p>

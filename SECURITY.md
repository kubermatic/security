# Reporting a security vulnerability

This policy covers all Kubermatic products, open source and Enterprise Edition: Kubermatic Kubernetes Platform (KKP), KubeOne, KubeLB, Kubermatic Virtualization, Kubermatic Developer Platform (KDP), SecureGuard, and the components they use from the `kubermatic` organization.

**Please do not report a vulnerability in a public issue, pull request or discussion.**

## How to report

Use GitHub: **[Report a vulnerability](https://github.com/kubermatic/security/security/advisories/new)**

The form asks for everything we need. Your report is private. Only you and the Kubermatic security team can see it.

If you do not have a GitHub account, send an email to [security@kubermatic.com](mailto:security@kubermatic.com) and use the [email template](#email-template).

Please report one vulnerability per form or email.

## Title

Start with the product, then say what an attacker can do:

`<Product>: <what an attacker can do>`

- Good: `KubeLB: a tenant can delete the Namespace of another tenant`
- Not clear enough: `Security issue in the route controller`

Use these product names: `KKP`, `KubeOne`, `KubeLB`, `KubeV`, `KDP`, `SecureGuard`.

## What to include

| Field | What we need | Required |
|---|---|---|
| Product | The product from the list above | Yes |
| Component | The part of the product, for example "Dashboard API, external cluster import" | Yes |
| Edition | Community Edition, Enterprise Edition or both | Yes |
| Affected releases | One range for each release line, for example "2.31.0 to 2.31.5, 2.30.0 to 2.30.11" | Yes |
| How checked | Reproduced on a running installation, reproduced with a test, or found in the code | Yes |
| Summary | The problem in two or three sentences | Yes |
| Details | The cause, with files, functions or API endpoints | Yes |
| Proof of concept | All steps to reproduce the problem, at least 150 characters | Yes |
| Impact | What an attacker can do, and which access they need for it | Yes |
| Proposed severity | Low, medium, high or critical, or a CVSS 3.1 vector | No |
| Proposed fix | Your idea for a fix. Please do not open a public pull request | No |
| Credit | The name we should use in the published advisory | No |

Please remove real passwords, tokens and customer data from your report.

## Package names

If the GitHub form shows a section "Affected products", add one row for each release line, for example `>= 2.31.0, <= 2.31.5`.

| Product | Ecosystem | Package name |
|---|---|---|
| KKP | Go | `k8c.io/kubermatic/v2` |
| KKP Dashboard and API | Go | `k8c.io/dashboard/v2` |
| KubeOne | Go | `k8c.io/kubeone` |
| KubeLB CE | Go | `k8c.io/kubelb` |
| KubeLB EE | Other | `k8c.io/kubelb-ee` |
| machine-controller | Go | `k8c.io/machine-controller` |
| operating-system-manager | Go | `k8c.io/operating-system-manager` |
| Other products | Other | The name of the product |

## Email template

```text
Subject: <Product>: <what an attacker can do>

Product:
Component:
Edition (CE, EE or both):
Affected releases:
How checked (running installation, test, or code only):

Summary:

Details:

Proof of concept (all steps):

Impact (what can an attacker do, which access do they need):

Proposed severity (optional):
Proposed fix (optional):
Credit (optional, the name for the published advisory):
```

## What happens next

1. We confirm that we received your report.
2. We check the problem and tell you the result. We may change the title and the structure of your report.
3. We prepare the fix in private and release it.
4. We publish a security advisory after the release. We name you as the reporter if you want.

Please keep the details private until we publish the advisory.

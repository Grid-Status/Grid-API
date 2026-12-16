# Security at Grid Status

> [!IMPORTANT]
> **If you find a security vulnerability, please tell us privately. Do not open a public GitHub issue, and do not post details publicly.**

## Supported Versions

Security issues are only fixed in latest releases. Fixes are published in new releases. We do not provide updates for older versions. You can find each version and whether they are supported below.

| Version                | Supported |
| ---------------------- | --------- |
| Current Code in `main` | Yes       |
| Current Release        | Yes       |
| `v0.x.x`               | No        |

If you are self-hosting the API, or running a one-click deploy project, before reporting a security vulnerability, check you are running the most recent release. If the issue is still occuring, please report the vulnerability using the methods outlined below. If you are running a cloud-hosted project, we automatically update your API deployment.

## How to Report

To report a security vulnerability, use either of the following methods.

| Where   | How to Report                                                                                                         |
| ------- | --------------------------------------------------------------------------------------------------------------------- |
| Discord | Join the [Grid Status](https://discord.gg/9ASxAWE3KT/) Discord server, and open a Technical & Billing Support ticket. |
| Email   | Email [henry@thehenry.dev](mailto:henry@thehenry.dev) to privately disclose security vulnerabilities.                 |

When you report a security vulnerability, please include the following:

- The version of Grid API, and whether you are running it self-hosted, on one-click deploy or cloud-hosted.
- What the exact issue is, and what it lets someone do.
- Steps to reproduce the vulnerability, whether theoretical or not.
- Any specific requirements for the vulnerability, such as a specific configuration or a reverse proxy.

## What We Do

Once we receive your report, we do the following:

1. We reproduce the issue and determine how serious it is.
2. We produce a fix for the issue, and test the solution.
3. Once ready, we publish the vulnerability along with the new release.
4. Once the fix is published, we can credit you in the notes of the release, so you get recognition for your work.

We do require adequate time before you publicly disclose the vulnerability to work on a fix.

## Reports out of Scope

If your issue meets any of these requirements, it is determined to be out of scope, and deemed to not be fixed.

- Deployments that run an unsupported version of Grid API.
- Problems caused by missing steps in the README, or missing environment variables.
- Denial of service through number of requests at one time.

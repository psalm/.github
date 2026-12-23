# Security Policy

This policy applies to every repository in the `psalm` organization that does not have its own `SECURITY.md`.
It does not cover [`vimeo/psalm`](https://github.com/vimeo/psalm), which is a separate repository.

## Reporting a Vulnerability

Please do not report security vulnerabilities in public issues, discussions, or pull requests.

1. Open the affected repository on GitHub.
2. Go to the **Security** tab and click **Report a vulnerability**.

If you do not see that button, open a public issue that only asks for a private contact. Do not include any details.

Please include:

1. A description of the vulnerability and its impact.
2. Steps to reproduce it. A minimal code sample in the report is ideal.
   If you need a repository, keep it private and mention it in the report. We will reply with the accounts to invite.
3. The affected versions, or the URL of the affected service.

## What to Expect

The project is maintained by volunteers, so response times vary.
We will discuss the report with you in a private advisory, and publish the advisory once a fix is available.
We will credit you unless you prefer to stay anonymous.

Please do not disclose the vulnerability publicly until a fix has been released.

## Supported Versions

Security fixes go into the latest release, unless the repository states otherwise.

## What Is Not a Vulnerability

Please report these as regular issues in the relevant repository:

* Psalm or a plugin misses a vulnerability in the analyzed code, or reports a false positive.
* Psalm runs code from the project it analyzes. It loads the project's autoloader and plugins by design, so only run it on code you trust. This does not apply to hosted services such as [psalm.dev](https://psalm.dev), where running submitted code would be a vulnerability.

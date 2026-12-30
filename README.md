# AWS-Continuum-lab

A defensive, hands-on introduction to AWS Continuum for the Coffee n Learn
November 2026 newsletter.

## What you'll do

- Connect a GitHub code source to AWS Continuum.
- Configure and run a scan against a repository you control.
- Review the findings and any suggested remediation in context.
- Decide what to investigate further; do not merge changes without review and
  testing.

## Prerequisites

- An AWS account with access to AWS Continuum for code vulnerabilities.
- A GitHub account and a repository you are authorized to connect.
- Permission to create and remove AWS Continuum integrations and environments.

Use a dedicated training repository and grant the integration access only to
that repository. Keep **Automatically deliver remediation patches** disabled
for this lab so the service does not open pull requests or deliver patches
without your review.

## Lab

1. In AWS Continuum, create a GitHub integration by following the
   [getting started guide](https://docs.aws.amazon.com/continuum/latest/userguide/cv-getting-started.html).
   Authorize access only to your training repository.
2. Create an environment that uses this integration and select your training
   repository. Set the scan frequency to **Manual only**.
3. Run a scan, then review the results in the **Findings** and **Issues** tabs.
   For each result, note the affected code, the supplied context, and why the
   finding should or should not be prioritized.
4. Review any suggested remediation. Treat it as a proposal: inspect the
   changes, validate them in your own workflow, and follow your normal review
   process before adopting them.

This repository currently contains only this guide, so scanning it may not
produce useful code-vulnerability findings. Connect a separate training
repository containing code you are authorized to assess for the hands-on
review.

## Clean up

When finished, remove the lab environment and integration if they are no longer
needed, and revoke the integration's GitHub access to the training repository.

## Further reading

- [AWS Continuum: Code vulnerabilities](https://docs.aws.amazon.com/continuum/latest/userguide/code-vulnerabilities.html)
- [Getting started with code vulnerabilities](https://docs.aws.amazon.com/continuum/latest/userguide/cv-getting-started.html)

---
layout: post
title: "A Long-Awaited Feature: GitHub Apps Can Now Trust GitHub Actions Workflows"
date: "2026-12-19"
author: Richard Fan
toc: true
tags: github actions security oidc cicd
---

![GitHub Apps workload federation cover: payments-api exchanges an OIDC token for a one-hour installation token to update payments-gitops](/assets/images/ff551c92-e324-4ac2-b522-d094ecf9aa1d.jpeg)

GitHub recently [announced workload federation support for GitHub Actions workflows](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/){:target="_blank"}, now in public preview.

So what is it? And why does it matter?

## What problem does it solve?

Imagine we have two GitHub repositories: one for the application (`app-repo`) and the other for infrastructure as code (`infra-repo`).

When we publish a new application version, `app-repo` CI creates the new application image, and we need to update `infra-repo` to reference it (e.g., by changing the image tag).

We could either wait for `app-repo` CI to finish and then manually update the image reference in `infra-repo`, or we could ask `app-repo` CI to update `infra-repo`.

If we take the latter route, we have 3 common ways to grant `app-repo` access to update `infra-repo`. All 3 require long-lived credentials:

1. Create a Personal Access Token (PAT) with write permission on `infra-repo`, and let `app-repo` use it

   It's a long-lived credential

2. Create a deploy key with write access on `infra-repo`, and let `app-repo` use it

   It's another long-lived credential

3. Create a GitHub App with write access to repository contents, install it in the GitHub organisation and grant it access to `infra-repo`

   To authenticate as the GitHub App, we need a private key, which is also a long-lived credential

The old GitHub App approach looks like this:

{% raw %}
```yaml
- uses: actions/create-github-app-token@v3
  with:
    client-id: ${{ vars.GITOPS_APP_CLIENT_ID }}
    private-key: ${{ secrets.GITOPS_APP_PRIVATE_KEY }}
```
{% endraw %}

I have been complaining about this limitation for years ([my earlier blog post](https://blog.richardfan.xyz/2024/02/06/when-automation-meets-authentication.html#interesting-github-access-model){:target="_blank"}), and many other developers have also raised the same issue ([GitHub discussion](https://github.com/orgs/community/discussions/27300){:target="_blank"}).

But with this new feature, we can finally achieve such use cases without storing long-lived credentials.

## How does it work?

To showcase how this new feature works, I have created a [demo](https://github.com/richardfan1126-sandbox/gha-trust-policy-demo){:target="_blank"}.

The demo scenario is that we have an API app, `payments-api`, publishing new versions, and an infrastructure repository, `payments-gitops`, holding the production deployment configuration.

The demo workflow uses a manual `workflow_dispatch` trigger. Each run pushes a commit to `payments-gitops` to update the image tag. In a real pipeline, this could run after a new application image is built.

![Sketch comparing a stored deploy key with GitHub Actions OIDC workload federation for cross-repository writes](/assets/images/1b852cf8-5003-49c4-8e10-2092454c4771.jpeg)

### Before workload federation

Without workload federation, we use a deploy key to grant `payments-api` write access to `payments-gitops`:

1. Create a deploy key with write access on `payments-gitops`

2. Save the private key as an Actions secret in `payments-api`

3. The `payments-api` workflow uses the deploy key to clone `payments-gitops` and push commits

The checkout step uses the stored deploy key:

{% raw %}
```yaml
- name: Check out payments-gitops
  uses: actions/checkout@v5
  with:
    repository: richardfan1126-sandbox/payments-gitops
    ssh-key: ${{ secrets.GITOPS_DEPLOY_KEY }}
```
{% endraw %}

### After workload federation

With workload federation, we can grant access to `payments-api` through GitHub App and workload federation policy:

1. Create a private GitHub App with write access to repository contents

2. Install the app on the organisation and grant it access to `payments-gitops`

3. In the GitHub App, create a workload federation policy for the `payments-api` workflow. Match the repository, workflow file and branch, and allow only the trigger events it needs

   ![GitHub App workload federation policy for payments-api, restricted to one workflow file, the main branch and selected events](/assets/images/b283925f-58ee-461b-8e5d-0dac27df27b4.png)

4. In the `payments-api` workflow, grant `id-token: write`. Use `actions/create-github-app-token` v3.5.0 or later to retrieve a short-lived access token

5. Use the access token to clone `payments-gitops` and push a commit with the new image tag

The federated workflow needs `id-token: write` and no private key:

{% raw %}
```yaml
jobs:
  bump:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Get GitHub App token
        id: app-token
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.GITOPS_APP_CLIENT_ID }}
          owner: richardfan1126-sandbox
          repositories: payments-gitops
          permission-contents: write

      - name: Check out payments-gitops
        uses: actions/checkout@v5
        with:
          repository: richardfan1126-sandbox/payments-gitops
          token: ${{ steps.app-token.outputs.token }}
```
{% endraw %}

For production, pin both actions to full commit SHAs.

![Deploy-key commit in payments-gitops by github-actions[bot], updating the payments-api image tag](/assets/images/4572cd8f-0d36-4816-8726-4566f1843d6d.png)

![Workload-federation commit in payments-gitops by payments-gitops-bumper[bot], updating the payments-api image tag](/assets/images/00b45913-6b8c-4a74-a1dc-1dbbbaae03e2.png)

## What should I watch out for?

1. This feature is still in Preview, so it may have breaking change in the future.

2. It only work on GitHub organization, so if the repository is in a personal account, it won't work.

3. The workload federation policy needs to target a specific repo, workflow file and branch, so we cannot do wildcard trust yet.

4. It only support OIDC token issued by GitHub Actions, so we can't use this feature to trust workloads from other issuers yet (e.g., AWS STS).

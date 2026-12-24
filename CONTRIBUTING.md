# Contributing to KitLocal Explore Data

This repository stores the public catalog data for KitLocal Explore (`kitlocal.dev/explore`).

## Repository boundaries

- New Explore resources, updates, fixes, and maintainer claims belong in this repository (`kitlocal-explore-data`).
- Site bugs, feature requests, and UX feedback belong in `kitlocal-community`.
- Security vulnerabilities must be reported privately through GitHub Security Advisories or `contact@kitlocal.dev`.

Never paste API keys, bearer tokens, private keys, or personal contact data into issues, pull requests, or YAML files.

## Submitting a resource

Open an issue using the form that matches the resource type (`01-skill.yml` through `05-other-resource.yml`), or open a pull request that adds a validated YAML file under `resources/<type>/<slug>.yaml`.

To update an existing entry, use `06-update-or-fix.yml` or edit `resources/<type>/<slug>.yaml` on branch `published`.
To claim maintainer ownership, use `07-claim.yml`.

## License of contributions

By opening a pull request or a resource issue you agree that your contribution is published under the [CC BY 4.0 license](LICENSE) of this repository. Submit only text that you wrote or that its license allows you to share, and name that license in the entry.

## Request lifecycle and labels

Every request issue carries the `resource-submission` label, one `type:*` label, one `kind:*` label, and one `status:*` label:

1. `status:submitted`
2. `status:needs-info`
3. `status:source-verification`
4. `status:security-review`
5. `status:editorial-review`
6. `status:accepted`
7. `status:scheduled`
8. `status:published`
9. `status:needs-update`
10. `status:rejected`
11. `status:archived`

The label is the primary status record. KitLocal reads these labels to display public request status on `/explore/requests`.

## Reviewer comment format

Reviewers post structured comments when requesting missing fields or announcing publication so status details stay readable and consistent:

```text
Status: needs-information
Missing: license, install-command
Next: update the issue with source evidence
Reviewer: @maintainer
Updated: 2026-12-18
```

When a resource is published in a snapshot:

```text
Status: published
Resource: /explore/skills/example
Commit: <sha>
Sync: <date>
```

## Review SLA and inactivity policy

- First response target: within 7 days.
- Issues in `status:needs-info` with no response after 30 days are closed automatically with an explanation. Contributors can reopen or comment later with the missing evidence.

## Validating a pull request locally

Run the bundled CLI with Node.js 22 or newer before opening a PR:

```sh
node tools/explore-cli.mjs validate --content .
```

Every `compatibility` claim and `clientConfigs` entry requires an official `evidenceUrl`. Do not invent install commands or mark unknown fields as `no`. Leave uncertain fields as `unknown`.

---
title: "GitHub as Code for the Organization You Already Have"
excerpt: "Terraform can report zero resources to destroy and still revoke someone's GitHub access. github-as-code starts where that risk is highest: inventorying an organization you inherited, importing it, and reaching a plan that changes nothing."
tagline: "Start by preserving the access you inherited"
header:
  overlay_color: "#24292f"
  teaser: /assets/images/github/security/github-security.webp
tags:
  - github
  - iac
  - governance
---

## Overview

Terraform can report `0 to destroy` and still take someone's access away.

Say you inherit a GitHub organization and start writing down who has access to what. One developer has a direct grant on a repository that nobody remembers approving. You know the team should have write access, so you put the team in the new file and move on. The plan looks harmless. But the provider manages a repository's collaborators as [a single resource](https://github.com/integrations/terraform-provider-github/blob/v6.13.0/github/resource_github_repository_collaborators.go), and dropping an individual grant shows up as an update to it. Apply that plan and the repository survives. The developer's access doesn't.

That first plan is why I built [`github-as-code`](https://github.com/christosgalano/github-as-code), an MIT-licensed baseline for governing a GitHub organization through reviewed YAML changes. Terraform manages the resources, OPA checks the rules, and GitHub Actions runs the pipeline. Most of the design effort went into the stretch before any of it is allowed to write to an organization you just inherited.

## One file per thing

Everything lives under `config/`, one YAML file per member, team, repository, or outside collaborator, named after what it describes. A person's file lists their teams. A repository's file lists every grant on it. Adding someone means adding a file, so two people rarely edit the same one.

{% highlight text %}
{% raw %}
config/
├── members/          Organization members and memberships
├── teams/            Teams and organization roles
├── repos/            Repositories, access and settings
├── externals/        External collaborator records
├── org/              Organization settings and rulesets
└── templates/        Starter YAML files

terraform/
├── identity/         Members, teams and role assignments
├── repos/            Repositories and their resources
└── org/              Organization-wide resources
{% endraw %}
{% endhighlight %}

Three Terraform roots read that directory, each with its own state, and each is the only writer of what it owns. `identity` handles membership and teams, `repos` handles repositories and their grants, and `org` handles settings, rulesets, and the Actions policy. Before anything gets planned, JSON Schemas check the shape of every file and the Rego policies check names, ownership, review dates, and references between files.

## What a grant looks like

Here are the relevant fields from one of the repository's fictional test cases.

{% highlight yaml %}
{% raw %}
name: acme-api
team: acme-web-developers
access:
  acme-web-developers: push
users:
  example-dev-1: maintain
{% endraw %}
{% endhighlight %}

The owning team can push, and one developer also holds a direct `maintain` grant. The access policy reads the member and repository files together, so it knows `example-dev-1` is an organization member, and it rejects the grant with `member-has-no-direct-grants`. Members get access through teams. The same `users` field is allowed for an outside collaborator, as long as their record names a reason, an internal owner, and a review date. The syntax of a grant is only half the decision.

Reach is the other half. Say someone asks for write access to one repository. Adding them to an existing team is a one-line diff, and that line can hand them several repositories and an organization role along with the one they asked for. The [access request runbook](https://github.com/christosgalano/github-as-code/blob/main/docs/operations/access-request.md) makes the reviewer check everything that comes with the team, not just the line that changed.

## The first plan should be boring

For an existing organization, the [adoption runbook](https://github.com/christosgalano/github-as-code/blob/main/docs/operations/adopt-the-organisation.md) starts with `scripts/export-org.sh`. It writes `config/` from the live organization, plus a `REPORT.md` of decisions a person still has to make: repositories with no owner team, outside collaborators without a reason or review date, members granted a repository directly. An API can list a direct grant. It can't tell you which team should own the repository or why a vendor still needs access. And if the export can't read a repository's collaborators, unreadable is not the same as empty. Those grants stay out of Terraform until an owner has listed them in full.

Then adoption has a precise finish line. The import plans should show `will be imported` and nothing else: no grant, team, or setting added, changed, or removed. After the last import, the next plan in every root should show no changes at all. Only then do you open a separate pull request for the first deliberate change.

That separation matters for inherited exceptions. An existing direct grant can be carried as [known debt](https://github.com/christosgalano/github-as-code/blob/main/docs/operations/ignore-and-exceptions.md) in `policy/data/`. It still shows up as a warning, and the entry matches the person, the repository, and the permission together, so changing any one of them breaks the match. The pull-request checks reject additions to the debt lists. They only shrink, and the team can watch them shrink.

## Try it without an organization

You can see the policy treat an inherited exception differently from a new one without touching a GitHub organization. The smallest example is a repository name. With Conftest installed, run this against the fictional `bastion` repository.

{% highlight bash %}
{% raw %}
git clone https://github.com/christosgalano/github-as-code.git
cd github-as-code
conftest test --no-color examples/legacy/repos/bastion.yaml \
  --policy policy --data policy/data --namespace github.repository
{% endraw %}
{% endhighlight %}

The naming convention expects lowercase kebab-case with at least two parts, so the check fails.

{% highlight text %}
{% raw %}
FAIL - examples/legacy/repos/bastion.yaml - github.repository - repository "bastion": use lowercase kebab-case with at least two parts, for example shop-frontend

22 tests, 19 passed, 2 warnings, 1 failure, 0 exceptions
{% endraw %}
{% endhighlight %}

Now point the same check at the example legacy list, which contains `bastion`.

{% highlight bash %}
{% raw %}
conftest test --no-color examples/legacy/repos/bastion.yaml \
  --policy policy --data examples/data --namespace github.repository
{% endraw %}
{% endhighlight %}

This time it exits successfully, and the failure turns into a warning.

{% highlight text %}
{% raw %}
WARN - examples/legacy/repos/bastion.yaml - github.repository - repository "bastion": legacy name, exempt from the naming rules; rename it when you can

22 tests, 19 passed, 3 warnings, 0 failures, 0 exceptions
{% endraw %}
{% endhighlight %}

The repository file didn't change. The only difference is whether the policy knows `bastion` predates the convention. To exercise the access case from earlier, run `bash scripts/check-fixtures.sh`, which confirms that every invalid fixture, including the direct member grant, fails on its own rule.

## What the reviewer approves

When you run the template for your own organization, a pull request from a branch in that repository gets a preview of the affected `identity` and `repos` roots, planned with a read-only GitHub App. Pull requests from forks still get the static checks. The `org` root is planned on `main`, where the workflow can use the permissions needed to read organization rulesets.

In the default mode, the deployment approval happens after the merge. The workflow plans again on `main`, stores the binary plan next to the state in S3 or Azure Blob Storage, and records its SHA-256 alongside the commit. The apply fetches exactly that object and doesn't plan again. A missing or changed plan is refused. So when the report says `1 to change`, the reviewer is approving one specific plan, not whatever `main` happens to produce later.

The roots apply in order, which is the same order things depend on each other. Teams have to exist before a repository can grant them access, and repositories have to exist before organization-wide settings can select them. If a later root fails, an earlier one may already have applied. The [pipeline design](https://github.com/christosgalano/github-as-code/blob/main/docs/design/pipeline.md) treats that as normal, so recovery starts with what each root actually did.

## Summary

If you try one part of this, try adoption. Can you account for who already has access, import the organization, and reach a clean plan before you propose a single change? The fictional fixtures show how the rules behave. The adoption runbook is where to start with an organization of your own.

## Resources

- [github-as-code](https://github.com/christosgalano/github-as-code)
- [Example configurations](https://github.com/christosgalano/github-as-code/tree/main/examples)
- [Adopt an existing organization](https://github.com/christosgalano/github-as-code/blob/main/docs/operations/adopt-the-organisation.md)
- [Review and approve a change](https://github.com/christosgalano/github-as-code/blob/main/docs/operations/review-and-approve.md)
- [Terraform GitHub provider](https://github.com/integrations/terraform-provider-github)

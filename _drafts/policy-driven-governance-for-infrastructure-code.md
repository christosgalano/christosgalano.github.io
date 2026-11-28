---
title: "Policy-Driven Governance for Infrastructure Code"
excerpt: "Review stops scaling long before infrastructure does. A walkthrough of the Open Policy Agent template from my workshop: how the policies are organized, tested, enforced with Conftest, and shipped as versioned bundles."
tagline: "A policy is only as good as its error message"
header:
  overlay_color: "#24292f"
  teaser: /assets/images/policy-driven-governance-for-infrastructure-code/opa.webp
tags:
  - azure
  - iac
  - governance
---

<!-- markdownlint-disable-file MD011 MD024 -->

## Overview

A repository named `1payroll` gets rejected. The build has done its job, but the developer still needs to know what to call it instead. Six weeks later, somebody will want to know why the same check accepted another name. Those two questions shaped the Open Policy Agent template I use in my infrastructure governance workshop.

This post walks through that template: why governance by review stops scaling, where OPA fits, how the policy library is organized and tested, and how a rule travels from a pull request to a versioned bundle that other teams consume.

> The workshop is also available as a [YouTube presentation](https://youtu.be/kU1KhvxRynQ). Everything below lives in the [OPA template repository](https://github.com/christosgalano/opa-template-repo): policies, tests, CI workflows, bundle publishing, and GitHub Copilot resources for writing new policies.

## Why review stops scaling

Most organizations don't lack standards. They lack a consistent way to enforce them.

When a handful of people manage a few dozen resources, review works. Somebody notices the storage account without encryption or the network rule that's a little too open. At a few hundred resources across several teams, the same reviewer is skimming. Each team develops its own reading of "secure", one encrypting everything and another missing a resource. Naming and tagging drift, and cost tracking turns into archaeology.

Policy as code moves the check to where the fix is still cheap. Rules live in version control, have tests, and run on every pull request. The developer hears about the problem while the Terraform is still open in their editor, not from an audit three months later.

## Where OPA fits

[Open Policy Agent](https://www.openpolicyagent.org/) is a general-purpose policy engine and a graduated CNCF project. It evaluates structured input, usually JSON, against rules written in Rego. The model is simple. A system asks a question ("does this plan meet our standards?"), supplies the context, and OPA answers based on the policies it has loaded.

![Open Policy Agent overview](/assets/images/policy-driven-governance-for-infrastructure-code/open-policy-agent-overview.webp)

Because almost every tool can emit JSON, OPA can judge almost anything: Terraform plans, Kubernetes manifests, API requests, pipeline definitions. That's the real argument for it over vendor-specific policy systems. One language and one way of testing, across several control points:

- **Pre-deployment**, in CI/CD, against infrastructure and configuration changes
- **Deployment time**, as Kubernetes admission control
- **Request time**, in proxies and API gateways
- **Runtime**, inside applications that need a policy decision close to business logic

![OPA architecture](/assets/images/policy-driven-governance-for-infrastructure-code/opa-architecture.webp)

This post stays with the first of those: checking Terraform plans before anything is deployed.

## Organizing the policy library

The template organizes policies by tool first, then by provider or resource type.

{% highlight text %}
{% raw %}
policy/
├── util/                 # Shared utilities (all tools)
├── terraform/
│   ├── util/             # Tool-specific helpers (tag validation, resource filtering)
│   ├── azuredevops/      # Provider-based grouping
│   │   ├── project/      # Entity policies + tests
│   │   ├── git_repository/
│   │   └── scenarios/    # Combined validations
│   ├── azurerm/
│   └── scenarios/        # Tool-level scenarios
└── arm/
    ├── util/
    ├── resources/        # Direct resource grouping
    └── scenarios/
{% endraw %}
{% endhighlight %}

This mirrors how infrastructure teams think: the tool first, then what it manages. Terraform gets a provider layer (`azuredevops`, `azurerm`) because a single plan can contain several providers. ARM skips that layer since ARM templates are Azure-only. Kubernetes would probably group by API group instead.

File paths map directly to package names.

| Component | File pattern | Package pattern |
| --- | --- | --- |
| Entity policy | `<entity>.rego` | `<tool>.<org-level>.<entity>` |
| Entity test | `<entity>_test.rego` | `<tool>.<org-level>.<entity>_test` |
| Tool utility | `<function>.rego` | `<tool>.util.<function>` |
| Scenario | `<scenario>.rego` | `<tool>.<org-level>.scenarios.<scenario>` |

A policy in `policy/terraform/azuredevops/git_repository/` lives in the package `terraform.azuredevops.git_repository`. No magic, just convention, and it pays off later: the namespace printed in a failed build tells you exactly which folder to open.

![Policy library structure](/assets/images/policy-driven-governance-for-infrastructure-code/policy-library.webp)

## Shared helpers

Helpers keep the entity policies short. The tag helper answers the question almost every governance rule asks eventually.

{% highlight text %}
{% raw %}
package terraform.util.tags

# Extract tags from resource
_tags(resource) := resource.change.after.tags

# Check if tag exists
has_tag(resource, tag_name) if {
    _tags(resource)[tag_name]
}

# Verify all required tags present
has_all_tags(resource, required_tags) if {
    keys := object.keys(_tags(resource))
    missing := required_tags - keys
    missing == set()
}
{% endraw %}
{% endhighlight %}

The resource helper filters a plan down to one resource type.

{% highlight text %}
{% raw %}
package terraform.util.resources

# Return all resources of a given type from the Terraform plan
by_type(type, resources) := [r | some r in resources; r.type == type]
{% endraw %}
{% endhighlight %}

## Writing a policy

Here is the Azure DevOps repository rule that rejected `1payroll`.

{% highlight text %}
{% raw %}
# METADATA
# scope: package
# description: A set of rules to enforce constraints on Azure DevOps Git repositories.
# entrypoint: true
package terraform.azuredevops.git_repository

import data.terraform.util.resources
import input as tfplan

# METADATA
# title: Deny the creation of Azure DevOps repositories with invalid names.
# description: Azure DevOps repository names must be between 4 and 64 characters long, start with a letter, contain only letters, numbers, or hyphens, and not end with a hyphen.
deny contains msg if {
    repositories := resources.by_type("azuredevops_git_repository", tfplan.resource_changes)
    some repository in repositories
    not has_valid_name(repository.change.after.name)
    annotation := rego.metadata.rule()
    msg := annotation.description
}

has_valid_name(name) if {
    regex.match(`^[a-zA-Z][a-zA-Z0-9-]*[a-zA-Z0-9]$`, name)
    count(name) >= 4
    count(name) <= 64
}
{% endraw %}
{% endhighlight %}

Three details are worth copying. The package-level metadata with `entrypoint: true` tells OPA and Conftest that this package is meant to be evaluated. Each `deny` rule carries its own metadata, and its `description` is pulled at runtime with `rego.metadata.rule()`, so the person reading the source and the person reading the failed build see the same sentence. And each rule checks one constraint. When a build fails, you want one reason per line, not a paragraph.

![Repository policy](/assets/images/policy-driven-governance-for-infrastructure-code/repository.webp)

## Testing it

Every policy has a test file next to it. The tests build their variations from one valid baseline instead of repeating fixtures.

{% highlight text %}
{% raw %}
package terraform.azuredevops.git_repository_test

import data.terraform.azuredevops.git_repository as repo

valid_repository := {
    "type": "azuredevops_git_repository",
    "change": {"after": {"name": "Valid-Repository-Name"}},
}

repository_with_name(name) := object.union(valid_repository, {"change": {"after": {"name": name}}})
input_with_name(name) := {"resource_changes": [repository_with_name(name)]}

# Baseline: valid configuration must always pass
test_valid_repository_baseline if {
    count(repo.deny) == 0 with input as {"resource_changes": [valid_repository]}
}

test_repository_name_starts_with_number if {
    count(repo.deny) > 0 with input as input_with_name("1invalid-repo")
}

test_repository_name_ends_with_hyphen if {
    count(repo.deny) > 0 with input as input_with_name("invalid-repo-")
}

# Message validation
test_name_deny_message if {
    expected_msg := "Azure DevOps repository names must be between 4 and 64 characters long, start with a letter, contain only letters, numbers, or hyphens, and not end with a hyphen."
    expected_msg in repo.deny with input as input_with_name("invalid () repository")
}
{% endraw %}
{% endhighlight %}

The baseline test does more work than it seems to. If a refactor breaks the helper so that every input fails, the invalid-name tests keep passing. Only the valid baseline notices.

Run the suite from the repository root. You can test everything, one tool, or a subset, as long as the subset includes its dependencies.

{% highlight bash %}
{% raw %}
git clone https://github.com/christosgalano/opa-template-repo.git
cd opa-template-repo

opa test --verbose policy/
opa test --verbose policy/terraform/
opa test --verbose policy/terraform/util/ policy/terraform/azuredevops/
{% endraw %}
{% endhighlight %}

## Running it against a plan

Conftest is the bridge between OPA and a delivery pipeline. To see the rejection without an Azure DevOps organization or credentials, save this fixture as `repo-plan.json` in the repository root. It's a planned create with just the fields the rule needs.

{% highlight json %}
{% raw %}
{
  "resource_changes": [
    {
      "type": "azuredevops_git_repository",
      "change": {
        "actions": ["create"],
        "after": {"name": "1payroll"}
      }
    }
  ]
}
{% endraw %}
{% endhighlight %}

Evaluate it against the repository policy.

{% highlight bash %}
{% raw %}
conftest test --policy policy/terraform/ \
  --namespace terraform.azuredevops.git_repository repo-plan.json
{% endraw %}
{% endhighlight %}

Conftest exits with status 1 and prints the message from the rule's metadata.

{% highlight text %}
{% raw %}
FAIL - repo-plan.json - terraform.azuredevops.git_repository - Azure DevOps repository names must be between 4 and 64 characters long, start with a letter, contain only letters, numbers, or hyphens, and not end with a hyphen.

1 test, 0 passed, 0 warnings, 1 failure, 0 exceptions
{% endraw %}
{% endhighlight %}

Change the name to `payroll-service` and rerun it to get one passing test. In a pipeline, that exit code is what blocks the pull request, with the same sentence the developer will read.

![Conftest output](/assets/images/policy-driven-governance-for-infrastructure-code/conftest.webp)

The `--namespace` flag earns its place during a rollout. Selecting one namespace lets you introduce one policy at a time and see who would have to change their workflow before it blocks anyone. Once the library is trusted, `--all-namespaces` runs everything.

A fixture tells you the rule works for a create with a known name. Real plans also contain updates, replacements, and deletes. A pure delete has no proposed name under [`change.after`](https://developer.hashicorp.com/terraform/internals/json-format#change-representation), and a create can carry a name that Terraform marks as unknown until apply. Add those cases to the tests and decide what the gate should do with them.

## Scenarios

Some rules are about relationships, not single resources. A project without a repository passes every entity policy and is still wrong. Scenarios combine entity policies and add the cross-resource checks.

{% highlight text %}
{% raw %}
# METADATA
# scope: package
# description: Validates a complete Azure DevOps project with repository and settings.
# entrypoint: true
package terraform.azuredevops.scenarios.complete_project

import data.terraform.azuredevops.git_repository
import data.terraform.azuredevops.project

# Re-export all deny rules from included policies
deny := git_repository.deny | project.deny

# METADATA
# title: Ensure project has at least one repository.
# description: Azure DevOps projects must contain at least one Git repository.
deny contains msg if {
    projects := [r | some r in input.resource_changes; r.type == "azuredevops_project"]
    repos := [r | some r in input.resource_changes; r.type == "azuredevops_git_repository"]
    count(projects) > 0
    count(repos) == 0
    annotation := rego.metadata.rule()
    msg := annotation.description
}
{% endraw %}
{% endhighlight %}

## Shipping the rules

The template has two workflows. The [CI workflow](https://github.com/christosgalano/opa-template-repo/tree/main/.github/workflows) lints with [Regal](https://github.com/StyraInc/regal), runs the OPA tests, and fails the build if coverage drops below 90%. The bundle workflow builds an OPA bundle (a `.tar.gz` of policies, data, and a manifest) and uploads it to Azure Blob Storage using OpenID Connect workload identity federation, so there are no secrets to rotate. It can publish the whole library or a single tool's subtree along with the helpers it depends on.

![Policy repository, bundle publication, and delivery pipeline](/assets/images/policy-driven-governance-for-infrastructure-code/architecture.webp)

Each bundle is built with `--revision` set to the Git commit, and the uploaded blob carries the same revision as metadata. That is what answers the six-weeks-later question. To see it locally, build a bundle and print its manifest.

{% highlight bash %}
{% raw %}
opa build --bundle policy --revision "$(git rev-parse HEAD)" --output bundle.tar.gz
tar -xOzf bundle.tar.gz /.manifest
{% endraw %}
{% endhighlight %}

A blob path that always points to the newest rules makes it easy to stay current. By itself, it gives you no way to recover the rules a pipeline evaluated last month. If you need to replay decisions, record the bundle revision next to the result of the plan check and keep the old bundles around.

## Rolling out gradually

A policy that blocks every pipeline on day one gets a waiver process before it gets a second rule. I roll out in stages.

1. **Report-only**: run the policies and collect violations, block nothing.
2. **Advisory**: show results in CI, still block nothing.
3. **Soft enforcement**: mature, high-value rules start blocking.
4. **Hard enforcement**: every proven rule blocks.

Visibility comes first, then confidence, then control. Keep a clear path for justified exceptions, or people will find unclear ones.

## Writing policies with Copilot

The template ships with GitHub Copilot customization files.

{% highlight text %}
{% raw %}
.github/
├── copilot-instructions.md          # Global context for every conversation
├── instructions/
│   ├── rego.instructions.md         # Coding standards for .rego files
│   └── rego-test.instructions.md    # Coding standards for _test.rego files
├── prompts/
│   ├── create-policy.prompt.md      # Scaffold a new policy + test pair
│   └── review-policies.prompt.md    # Review, lint, and audit policies
└── agents/
    └── opa-expert.agent.md          # OPA specialist persona
{% endraw %}
{% endhighlight %}

The global instructions load into every chat. The file-type instructions apply the Rego conventions whenever you edit a `.rego` or `_test.rego` file, so suggestions follow the house style without you repeating it. `/create-policy` works out the right directory and package name, scaffolds the policy and its test, then runs `opa test` and `regal lint`. `/review-policies` lints, tests, and checks a scope against the repository's checklists. The `opa-expert` agent is for longer sessions and can hand off to a review when you're done.

The point isn't that AI writes your policies. It's that a fork of the template starts with an assistant that already knows the conventions.

## Practices that held up

Keep each policy to one concern. Failures stay readable, and teams can take only the rules they need. Put repeated logic in helpers so a fix lands once. Test the passing cases as carefully as the failing ones, and treat coverage as a floor rather than a goal. Run `regal lint` in a pre-commit hook so style problems never reach CI.

Then review the library on a schedule. A rule for a resource nobody deploys anymore isn't harmless. It's noise, and noise teaches people to stop reading failures.

Once this is in place, the same approach stretches further than naming rules: controls that differ by environment, ownership and tagging standards, cost limits on expensive SKUs, data residency. If it shows up as JSON, OPA can usually evaluate it.

## Summary

Start with one rule that someone has already had to explain in a code review. Give it a message that tells a developer how to fix the change. Test it against the violation and against the fix. Then publish it with a revision, so that when another team asks why the rule fired, you can start from the decision they actually saw.

## Resources

- [OPA template repository](https://github.com/christosgalano/opa-template-repo)
- [Policy-driven governance workshop recording](https://youtu.be/kU1KhvxRynQ)
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs)
- [OPA policy testing](https://www.openpolicyagent.org/docs/policy-testing)
- [OPA bundles](https://www.openpolicyagent.org/docs/management-bundles)
- [OPA Playground](https://play.openpolicyagent.org/)
- [Conftest](https://www.conftest.dev/)
- [Regal](https://github.com/StyraInc/regal)

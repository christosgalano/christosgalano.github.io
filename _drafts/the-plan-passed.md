---
title: "The Plan Passed. The Value Was Unknown."
excerpt: "A Terraform plan passes a cost center check. The apply records an unapproved value. A local reproduction with Conftest shows what happens when the evidence a policy needs arrives at apply time."
tagline: "A check can only prove what it can see"
header:
  overlay_color: "#24292f"
  teaser: /assets/images/policy-driven-governance-for-infrastructure-code/opa.webp
tags:
  - iac
  - governance
  - ci-cd
---

## Overview

The rule is about as exciting as a cost center should be. A workload needs `FIN-042`. Anything else should fail the build. In the example below, Conftest reports one passing test, Terraform applies the plan, and the workload ends up with `UNASSIGNED`.

I used two built-in Terraform resources to reproduce this on a laptop. The interesting part is the line a reviewer would see beside the field in the plan: `(known after apply)`. Terraform preserved that distinction in the JSON. The policy read half of it.

## Put the value out of reach

Create an empty directory with Terraform 1.4 or later, a Rego v1-capable Conftest, and `jq` available. Save this as `main.tf`.

{% highlight hcl %}
{% raw %}
variable "cost_center" {
  type    = string
  default = null
}

resource "terraform_data" "catalog" {
  input = "UNASSIGNED"
}

resource "terraform_data" "workload" {
  input = {
    cost_center = var.cost_center == null ? terraform_data.catalog.output : var.cost_center
  }
}

output "cost_center" {
  value = terraform_data.workload.output.cost_center
}
{% endraw %}
{% endhighlight %}

`terraform_data` comes with Terraform. The first resource stands in for a catalog that supplies the code, and the second records what the workload receives. On the first run, the catalog's `output` is computed during apply, so the workload's `cost_center` is unknown during planning. Passing `var.cost_center` explicitly gives us a known value for comparison later. Everything here stays in local state.

Save the plan and pull out just the two fields that describe what Terraform knows about the workload's input.

{% highlight bash %}
{% raw %}
terraform init
terraform plan -out=demo.tfplan
terraform show -json demo.tfplan > plan.json

jq '.resource_changes[]
    | select(.address == "terraform_data.workload")
    | .change
    | {after: .after.input, after_unknown: .after_unknown.input}' plan.json
{% endraw %}
{% endhighlight %}

On a fresh workspace, the projection looks like this.

{% highlight json %}
{% raw %}
{
  "after": {},
  "after_unknown": {
    "cost_center": true
  }
}
{% endraw %}
{% endhighlight %}

The empty object under `after` holds the parts of the input Terraform already knows. The `true` under `after_unknown` marks the cost center as unresolved. For a human reading the CLI output, those two pieces of information share one line. In the JSON, you have to put them together yourself.

## One passing test

Create a `policy` directory and save this rule as `policy/cost_center.rego`.

{% highlight text %}
{% raw %}
package main

import rego.v1

workload_changes contains change if {
    some resource in input.resource_changes
    resource.address == "terraform_data.workload"
    change := resource.change
    some action in change.actions
    action in {"create", "update"}
}

deny contains "cost_center must be FIN-042" if {
    some change in workload_changes
    change.after.input.cost_center != "FIN-042"
}
{% endraw %}
{% endhighlight %}

The rule looks at creates and updates for the workload in the demo. That also catches replacements, which include a create. It skips a pure delete, where there is no new cost center to inspect.

Run Conftest against the saved JSON, then apply the local demo plan and print the resulting value.

{% highlight bash %}
{% raw %}
conftest test plan.json &&
  terraform apply demo.tfplan &&
  terraform output -raw cost_center
{% endraw %}
{% endhighlight %}

Conftest reported `1 test, 1 passed`. Terraform printed `UNASSIGNED`. The operator in the Rego rule looks like an ordinary inequality, but the lookup on its left side is undefined because the key is absent from `after`. In Rego, that makes the comparison undefined too. The body produces no denial, so Conftest passes the plan.

You could replace the lookup with a default. That would catch the empty field, at the cost of reporting an unresolved value as if someone had omitted it. The operator who has to fix the build needs to know which happened.

## Give unknown its own result

Keep `workload_changes` and replace the original `deny` rule with the following helper and two rules.

{% highlight text %}
{% raw %}
cost_center_unknown(change) if {
    some path in [["input"], ["input", "cost_center"]]
    object.get(change.after_unknown, path, false) == true
}

deny contains "cost_center must be known before apply" if {
    some change in workload_changes
    cost_center_unknown(change)
}

deny contains "cost_center must be FIN-042" if {
    some change in workload_changes
    not cost_center_unknown(change)
    object.get(change.after, ["input", "cost_center"], null) != "FIN-042"
}
{% endraw %}
{% endhighlight %}

The helper checks both the field and its parent. If Terraform marks an entire object unknown, the leaf has no marker of its own. Once we rule out an unknown, `object.get` lets the second rule reject a missing, null, or unapproved value with an ordinary comparison.

Replay the saved plan JSON and generate two more plans with explicit values.

{% highlight bash %}
{% raw %}
conftest test plan.json

terraform plan -var=cost_center=OPS-017 -out=denied.tfplan
terraform show -json denied.tfplan > denied.json
conftest test denied.json

terraform plan -var=cost_center=FIN-042 -out=approved.tfplan
terraform show -json approved.tfplan > approved.json
conftest test approved.json
{% endraw %}
{% endhighlight %}

Run the checks separately if your shell stops on errors. The first two fail on purpose.

| Planned cost center | Conftest result |
| --- | --- |
| Unknown | Fail with `cost_center must be known before apply` |
| `OPS-017` | Fail with `cost_center must be FIN-042` |
| `FIN-042` | Pass |

## Decide when you need proof

For a cost center, I would usually make the value an input to the workload. Someone knows which budget is paying for it before Terraform starts. If the number comes from a catalog, ask whether the catalog can be queried during planning. A data source that depends on a resource being created in the same run may have to wait until apply, which puts you back where you started.

Some values really do arrive late. Say an Azure tag gets its value from a registration made during deployment. If an Azure Policy `deny` assignment covers that resource type, it can still reject the create or update request carrying the wrong tag, because by then the value exists. The catch is timing. Earlier requests in the same Terraform apply may already have succeeded, so a denial at that point can leave you with half a deployment. Know that before you decide to wave an unknown through CI.

The choice belongs to the policy. If a green check is supposed to mean the cost center was verified, an unknown has to stop the run. If it means the value will be verified by a later gate, say which gate. Otherwise, six months from now, the only record of that decision will be a green tick.

## Summary

Start with a policy you already trust. Find the field it reads from `change.after`, then generate a plan in which that particular field says `(known after apply)`. Use a fresh workspace if the value is usually already in state. That test tells you more about what your CI badge means than another fixture with all the fields filled in.

## Resources

- [Terraform plan JSON and the change representation](https://developer.hashicorp.com/terraform/internals/json-format#change-representation)
- [The built-in `terraform_data` resource](https://developer.hashicorp.com/terraform/language/resources/terraform-data)
- [Rego policy language and undefined expressions](https://www.openpolicyagent.org/docs/policy-language)
- [Conftest options and rule outcomes](https://www.conftest.dev/options/)
- [Azure Policy's deny effect](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-deny)
- [My OPA policy template repository](https://github.com/christosgalano/opa-template-repo)

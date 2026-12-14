---
title: >
  Introducing Bylaw: a PowerShell DSL for Azure Policy
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/law-gavel-and-book.jpg"
  teaser: "/content/images/2026/law-gavel-and-book.jpg"
date: '2026-12-13 09:00:00'
tags:
- powershell
- pester
- azure
- azure-policy
- bylaw
---

I recently interviewed for an Azure Cloud Security position at a major UK bank. To prepare for the interview, I was researching [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview), which I had some existing awareness of, but not much experience implementing. I discovered I was more familiar than I had realised, as Azure Policies are written as JSON and bear a lot of similarity to ARM templates, which I've been maintaining for many years. Much like ARM templates, writing Azure Policy as JSON isn't a great experience: there's a lot of syntax and very little readability. The intent of the policy gets buried under braces, quotes and nesting. Microsoft solved this problem for ARM templates with Bicep, but there didn't seem to be an equivalent for Azure Policy.

This got me thinking about whether I could write a PowerShell module to automate the creation of Azure Policy. My initial idea was something like a `New-AzurePolicy` cmdlet, which you'd then give a resource type and conditions to via input parameters. I discussed the idea with Claude, and whether there were any existing tools doing the same thing:

> Short answer: there's a real gap, but it's narrow, and it decides whether the module is worth building.

It pointed me to the native cmdlets that exist within the `Az.Resources` module: `New-AzPolicyDefinition`, `Set-AzPolicyDefinition`, `New-AzPolicySetDefinition`, `New-AzPolicyAssignment` and `New-AzPolicyExemption`. These don't build policies for you though, they handle the lifecycle but still require policy rules in JSON format.

It also highlighted [Enterprise Policy as Code (EPAC)](https://azure.github.io/enterprise-azure-policy-as-code/), which is an open-source project for integrating IaC and managing Azure Policy. It handles deployment planning, export, documentation and CI/CD. It has some helper functions, but doesn't compose rule logic from parameters.

[Bicep](https://learn.microsoft.com/en-us/azure/governance/policy/assign-policy-bicep?tabs=azure-powershell) and [Terraform](https://learn.microsoft.com/en-us/azure/governance/policy/assign-policy-terraform) can also be used to deploy policy, but while you write the policy rule in their own syntax (a Bicep object or HCL passed to `jsonencode()`), it's still the same nested structure as the JSON, just with different punctuation. And there's an [Azure Policy VS Code extension](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/extension-for-vscode) which aids in discovering aliases and evaluation.

While all of this tooling seemed to add value, none of it seemed to make the actual job of authoring policy easier. There are lots of existing templates available however (the [built-in policies](https://github.com/Azure/azure-policy/tree/master/built-in-policies), the [Azure Landing Zones Library](https://github.com/Azure/Azure-Landing-Zones-Library), [Community Policy](https://github.com/Azure/Community-Policy) and [AzPolicyFactory](https://github.com/Azure/AzPolicyFactory) provide hundreds of samples) and I suspect today most people take these and modify them to their specific requirements.

Claude went on to say:

> **Where your idea would add value**
>
> What nobody seems to offer is a typed, validated builder:
>
> - `-ResourceType` with tab completion from the provider list
> - `-Field` with argument completion and validation from Get-AzPolicyAlias for that resource type. Wrong aliases are probably the most common authoring mistake, so this is the strongest feature.
> - Effect validation, e.g. refusing `Modify` on fields that aren't modifiable, or requiring `roleDefinitionIds` for DINE and Modify
> - Automatic `parameters` blocks, such as an `-ParameterizeEffect` switch
>
> **Where it gets hard**
>
> **Expressiveness.** The policy language includes nested `allOf`/`anyOf`/`not`, `count` with `where`, field functions and ARM template expressions. A flat parameter set like `New-AzurePolicy -ResourceType -Condition` only covers simple cases. Once you add nesting, you've built a DSL that's harder to learn than the JSON.
>
> **DeployIfNotExists.** These policies embed a whole ARM template, so parameters can't realistically cover them.
>
> **Workflow fit.** Mature teams keep policy as JSON in Git and deploy through a pipeline, often with EPAC. A cmdlet that deploys straight to Azure works against that.

But it was the mention of a Domain Specific Language (DSL) that piqued my interest:

> What about creating a DSL, that then compiles into policy. I wonder if a simplified way of writing policy could be of interest?

Claude:

> Yes, I think this is a stronger idea than the cmdlet module. Cmdlet parameters stop working once conditions nest. A DSL can handle nesting while still reading cleanly.

It went on to cite Bicep as proof that this approach worked. And we then started to scaffold out what a DSL might look like. The first suggestion was this:

```powershell
policy "deny-storage-public-access" {
  displayName = "Storage accounts must disable public network access"
  mode        = all
  param effect: effect = deny allowed [audit, deny, disabled]

  when resource is Microsoft.Storage/storageAccounts
   and publicNetworkAccess != "Disabled"
  then effect
}
```

Which would compile to around 30 lines of JSON. Immediately I thought we were on to something interesting. A simplified language for expressing Azure Policy that would be easier to write and read.

I suggested we use [Pester](https://pester.dev) as a source of inspiration. PowerShell users are largely familiar with it. We created the following keyword mapping:

| Pester              | Policy DSL                        | Purpose                                              |
| ------------------- | --------------------------------- | ---------------------------------------------------- |
| `Describe`          | `Policy`                          | One policy definition, plus its metadata             |
| `Context`           | `Resource`                        | Scopes to a resource type, so aliases can be short   |
| `BeforeAll` / filters | `When`                          | Applicability conditions (when the policy should evaluate) |
| `It`                | `Require`                         | A named requirement for compliance                   |
| `Should -Be`        | `Must -Be`                        | Assertion on a field                                 |
| n/a                 | `Each`                            | Array conditions (compiles to `count`/`where`)       |
| n/a                 | `Effect`, `Modify`, `Parameter`   | Policy-specific parts                                |

Claude suggested a distinct set of keywords to avoid clashing with Pester. So `Must` felt like a natural alternative to `Should` when defining policy.

It also suggested that authors should describe the **compliant state**. Azure Policy JSON is written as a series of rules stating what must not be true, but with Pester you describe expected behaviour, so we wanted the Policy DSL tool to take the same approach. You describe what should be true (e.g. the minimum TLS for storage is set to TLS 1.2) and the DSL would then *invert* that into the violation logic (using [De Morgan's laws](https://en.wikipedia.org/wiki/De_Morgan%27s_laws)) that Azure Policy expects.

`Must` would then support operators that would be similar to Pester's:

| DSL                  | Policy operator                    | Inverted                |
| -------------------- | ---------------------------------- | ----------------------- |
| `-Be`                | `equals`                           | `notEquals`             |
| `-BeIn`              | `in`                               | `notIn`                 |
| `-BeLike`            | `like`                             | `notLike`               |
| `-Match`             | `match`                            | `notMatch`              |
| `-Contain`           | `contains`                         | `notContains`           |
| `-ContainKey`        | `containsKey`                      | `notContainsKey`        |
| `-Exist`             | `exists: true`                     | `exists: false`         |
| `-BeGreaterThan` etc. | `greater` / `less` / `...OrEquals` | The opposite comparison |
| `-Not`               | Flips any of the above             |                         |

The next example looked like this:

```powershell
# storage-public-access.policy.ps1
Policy 'storage-deny-public-network-access' `
    -DisplayName 'Storage accounts should disable public network access' `
    -Category Storage -Version 1.0.0 {

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny

    Resource 'Microsoft.Storage/storageAccounts' {

        When {
            Field kind | Must -BeIn 'StorageV2', 'BlockBlobStorage'
        }

        Require 'Public network access is disabled' {
            Field publicNetworkAccess | Must -Be 'Disabled'
        }

        Require 'No allow-all IP rules' {
            Each networkAcls.ipRules[*] {
                Field value | Must -Not -Be '0.0.0.0/0'
            }
        }
    }

    Effect (Param Effect)
}
```

And it started to feel like it was really coming together as something people could read and write.

I'm not a fan of backticks in PowerShell scripts, so I suggested we implement a Properties block that would take a hashtable of the required policy properties. For example:

```powershell
Properties @{
    DisplayName = 'Storage accounts should disable public network access'
    Description = 'Denies storage accounts that allow public network access or allow-all IP rules.'
    Category    = 'Storage'
    Version     = '1.0.0'
    Mode        = 'All'
}
```

Because the DSL policy files would be PowerShell scripts, authors would also be able to leverage PowerShell logic (loops, conditions, input variables) to create policy output in a dynamic way if/when required.

At this point I was hooked. All we needed now was to solve the other hard thing: choosing a name.

> Brand-style names tend to stick better than descriptive ones. Pester, Bicep and PSRule all worked because they're short and memorable, with discoverability coming from the module's tags and description.

Claude had a few suggestions, Precept, Edict, Warden, Mandate. Or something more descriptive but less memorable, such as `AzPolicyDsl` or `PSPolicyDsl`.

Ultimately we settled on: Bylaw.

> A rule set by a governing body, which fits Policy. It's short, British in flavour, and has a light Pester-ish feel.

Policy files would be named `*.bylaw.ps1`.

Before we started building in earnest, I wanted to think about whether any design decisions should be made upfront.

We decided to write [Architecture Decision Records](https://adr.github.io/) (ADRs, as conceived by Michael Nygard) for each significant design decision. This proved to be a valuable approach, as we'd consider the "why" as well as the "what" for each major component of the tool, and document any other options that we had dismissed. These would then live with the code, to allow future maintainers to understand why things work the way they do.

The first 10 ADRs for Bylaw are as follows:

| ADR | Decision | Summary |
| --- | -------- | ------- |
| [0001](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0001-record-architecture-decisions.md) | Record architecture decisions as MADR files | Decisions are recorded as MADR 4.0.0 files in `docs/adr/`, versioned and reviewed with the code. A changed decision gets a new ADR rather than an edit to the old one. |
| [0002](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0002-desired-state-semantics.md) | Authors describe the compliant state; the compiler inverts it | You write what a good resource looks like, and Bylaw generates the non-compliant `if` condition. It applies De Morgan's laws and inverts operators instead of wrapping in `not`, so the JSON stays readable. |
| [0003](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0003-requirements-combine-with-and.md) | Require blocks and Must statements combine with AND | A resource is compliant only if it meets every requirement. Either/or requirements need an explicit `AnyOf { }` group. |
| [0004](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0004-strict-missing-field-behaviour.md) | Missing fields fail requirements by default | A resource that doesn't set a property fails the requirement, so policies fail closed. `-IfPresent` lets a missing field pass, and guards are added only where they change the result. |
| [0005](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0005-keyword-scoping.md) | Only `Policy` and the utility cmdlets are exported | Keywords like `Field`, `When` and `Each` exist only inside a `Policy` block, so they don't clash with Pester or other modules. |
| [0006](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0006-intermediate-representation.md) | Keywords build an IR of PowerShell classes | Keywords build an intermediate representation (IR), compiler passes transform it, and emitters write the output. The IR keeps everything as written, which makes decompiling possible. |
| [0007](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0007-compile-only.md) | Bylaw compiles and never deploys | EPAC, Bicep or Terraform handle deployment, so Bylaw needs no credentials and compiles offline. |
| [0008](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0008-bundled-alias-snapshot.md) | Validate aliases offline against a bundled snapshot | Field names are checked against a bundled alias snapshot at build time. This catches misspelled aliases, which Azure would accept but never match. |
| [0009](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0009-deterministic-output.md) | Byte-identical output from a canonical JSON writer | Bylaw's own JSON writer produces identical output on every OS and PowerShell version. This keeps diffs clean and stops EPAC redeploying unchanged definitions. |
| [0010](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0010-definition-name-stability.md) | The definition name comes only from `Policy 'name'` | The name is the definition's identity, so it never comes from the file name or display name. Kebab-case is recommended but not enforced, so imported policies keep their existing names. |

I've been developing Bylaw for the last few weeks, and it has now reached V1. There's a lot more to it than I originally conceived. It now has:

- **Support for every policy effect**, including `Modify`, `Append`, `AuditIfNotExists` and `DeployIfNotExists`. For `DeployIfNotExists`, the deployment template comes from a JSON file or a hashtable, and its parameters are checked.
- **Initiatives (policy sets)**, which are written with an `Initiative` keyword. Each member policy is checked against the definitions in your build, or against a bundled snapshot of the built-in policies.
- **Compile-time validation** that catches mistakes Azure would silently accept: misspelled aliases, unused or undeclared parameters, invalid definition names, and non-modifiable fields used in `Modify`.
- **A restricted mode** for compiling policy files you don't trust. A `.bylaw.ps1` file is a PowerShell script, so building it runs it. In restricted mode, Bylaw checks each file before running it and refuses anything other than Bylaw keywords and literal values.
- **A decompiler**, `ConvertTo-Bylaw`, that turns existing policy JSON into Bylaw files. A semantic comparison then checks that each file compiles back to a rule with the same meaning.
- **A conversion gallery** of Azure's built-in policies, the Community Policy repository and the Azure Landing Zones library, all converted to Bylaw and regenerated at each release.
- **Local behaviour testing**, through `Test-BylawCompliance`, which evaluates a policy against example resources without deploying anything to Azure. `New-BylawTest` can write those tests for you from a policy.
- **Output for EPAC or plain JSON**, written byte for byte the same on every OS, so diffs stay clean and nothing redeploys unless it has changed.
- **An escape hatch**, the `Condition` keyword, for writing a raw policy condition when the language can't express what you need.
- **Documentation**: a versioned documentation site, reference docs generated from the source, and more than 60 ADRs explaining the design decisions.
- **An agent skill**, so AI coding agents can write, fix and convert policies with Bylaw.
- **A [VS Code extension](https://marketplace.visualstudio.com/items?itemName=Bylaw.bylaw)** that shows errors and warnings when you save a file and previews the JSON each policy compiles to. You can also right-click to convert existing policy JSON to Bylaw or to generate behaviour tests, and it adds snippets and keyword highlighting. In a workspace you haven't trusted, it checks files in restricted mode.
- **Argument completion** for keywords, plus `Test-Bylaw`, which checks files without building them and returns each diagnostic as an object.

![Visual Studio Code Bylaw example](/content/images/2026/vscode-bylaw-example.png){: .align-center}

Here's the storage policy from earlier as it's written in Bylaw V1:

```powershell
# storage-deny-public-network-access.bylaw.ps1
Policy 'storage-deny-public-network-access' {

    Properties @{
        DisplayName = 'Storage accounts should disable public network access'
        Description = 'Denies storage accounts that allow public network access or allow-all IP rules.'
        Category    = 'Storage'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny

    Resource 'Microsoft.Storage/storageAccounts' {

        When {
            Field kind | Must -BeIn 'StorageV2', 'BlockBlobStorage'
        }

        Require 'Public network access is disabled' {
            Field publicNetworkAccess | Must -Be 'Disabled'
        }

        Require 'No allow-all IP rules' {
            Each networkAcls.ipRules[*] {
                Field value | Must -Not -Be '0.0.0.0/0'
            }
        }
    }

    Effect (Param Effect)
}
```

Running `Build-Bylaw` compiles it into a policy definition that can be deployed with EPAC, Bicep, Terraform, the Az cmdlets or the portal:

<details markdown="1">
<summary>The compiled JSON</summary>

```json
{
  "name": "storage-deny-public-network-access",
  "properties": {
    "displayName": "Storage accounts should disable public network access",
    "mode": "All",
    "description": "Denies storage accounts that allow public network access or allow-all IP rules.",
    "metadata": {
      "version": "1.0.0",
      "category": "Storage"
    },
    "parameters": {
      "effect": {
        "type": "String",
        "allowedValues": [
          "Audit",
          "Deny",
          "Disabled"
        ],
        "defaultValue": "Deny"
      }
    },
    "policyRule": {
      "if": {
        "allOf": [
          {
            "field": "type",
            "equals": "Microsoft.Storage/storageAccounts"
          },
          {
            "field": "kind",
            "in": [
              "StorageV2",
              "BlockBlobStorage"
            ]
          },
          {
            "anyOf": [
              {
                "field": "Microsoft.Storage/storageAccounts/publicNetworkAccess",
                "notEquals": "Disabled"
              },
              {
                "count": {
                  "field": "Microsoft.Storage/storageAccounts/networkAcls.ipRules[*]",
                  "where": {
                    "field": "Microsoft.Storage/storageAccounts/networkAcls.ipRules[*].value",
                    "equals": "0.0.0.0/0"
                  }
                },
                "greater": 0
              }
            ]
          }
        ]
      },
      "then": {
        "effect": "[parameters('effect')]"
      }
    }
  }
}
```

</details>

The two `Require` blocks have been inverted into a single `anyOf` of violations, `Each` has become a `count` of the IP rules that break the requirement, and the short field names have been expanded to full aliases.

Bylaw is available from the PowerShell Gallery:

```powershell
Install-PSResource -Name Bylaw
```

The full documentation is at:

- [https://bylaw.cloud/](https://bylaw.cloud/)

And the source code here:

- [https://github.com/markwragg/PowerShell-Bylaw](https://github.com/markwragg/PowerShell-Bylaw)

I'm keen to see how it performs in the real world, so if you're developing or maintaining Azure Policy please give it a go and let me know how you get on.

Oh and in case you're wondering about the job interview that started all this? Yeah, I didn't get the job 😂. Still, if they ever need someone to write their Azure Policy in PowerShell, they know where to find me.
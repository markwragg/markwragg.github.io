---
title: >
  Getting started with Bylaw: A PowerShell DSL for authoring Azure Policy
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/bylaw-banner-dark.jpg"
  overlay_filter: 0.3
  teaser: "/content/images/2026/bylaw-banner-dark.jpg"
date: '2026-12-15 09:00:00'
tags:
- powershell
- pester
- azure
- azure-policy
- bylaw
---

For the last few weeks I've been building a tool with Claude, called Bylaw: A PowerShell DSL for authoring Azure Policies. I blogged previously about [how and why I built Bylaw](/bylaw-a-powershell-dsl-for-azure-policy/). In this post I want to help people to understand why it's a useful tool and how to get started with it.

## Prerequisites / Installation

Bylaw requires at least PowerShell 7.2. It doesn't support Windows PowerShell, so if you haven't installed PowerShell 7 yet, follow the [guidance here](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell). PowerShell 7 runs on macOS, Windows and Linux (as does Bylaw).

Once you have PowerShell 7 running, you can install the Bylaw module by running:

```powershell
Install-PSResource Bylaw
```

> If you have PowerShell 7.4 or later that should work out of the box. If you have an earlier version, you can do `Install-Module Bylaw` instead.

I recommend you also have a recent installation of [Pester](https://pester.dev) (the testing framework for PowerShell), which will be useful later. For the testing features of Bylaw, ensure you have Pester version 5 or newer:

```powershell
Install-PSResource Pester
```

Finally, I recommend that you use Visual Studio Code to aid with authoring your Bylaw policies. If you don't have it installed, [you can download VSCode from here](https://code.visualstudio.com/download).

Once you have VSCode installed, I also recommend you install the [Bylaw VSCode Extension](https://marketplace.visualstudio.com/items?itemName=Bylaw.bylaw). You can click the Install link on that page, or search for it within VSCode in the Extensions tab via "Bylaw". Alternatively you can install it via the command-line by executing:

```powershell
code --install-extension Bylaw.bylaw
```

## Getting Started

> Full documentation for Bylaw can be found via its documentation site here: [https://bylaw.cloud/](https://bylaw.cloud/). The site also has its own Getting Started guide.

There are several different ways to get started with Bylaw:

1. If you have some existing Azure Policies written in JSON, you can convert them to Bylaw by executing `ConvertTo-Bylaw`.
2. You can use the VSCode Extension snippets to generate a starter template for you to modify.
3. You could find an existing Azure Policy via the [Policy Gallery](https://bylaw.cloud/gallery/) (there are 3575 to choose from, not counting deprecated ones) and then modify it to your needs.
4. You can write your own policy completely from scratch.
5. You can ask an AI agent to write it for you, using the Bylaw agent skill.

A Bylaw policy is just a PowerShell script file, typically named `*.bylaw.ps1` (which allows the build command to discover it automatically). Once written and saved, a Bylaw policy can be built, along with any other policies in the same folder, by executing:

```powershell
Build-Bylaw -OutputPath ./definitions
```

This validates the Bylaw policy for any issues. If issues are detected, they are output as errors, warnings or information records to the console. If there are no errors, the policy is compiled into its Azure Policy JSON equivalent and written to the output folder. Build again without changing anything and Bylaw tells you the file is unchanged, because its output is byte-identical on every run.

> `Build-Bylaw` supports three output formats, which you can specify via `-Format`:
>
> 1. `PlainJson` (the default) - The standard `{ name, properties }` definition structure for Azure Policy, the same shape Azure publishes its built-in policies in. You can deploy it with `New-AzPolicyDefinition`, the Azure CLI, Bicep or Terraform.
> 2. `Bicep` - [Azure Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview?tabs=bicep) files that deploy the policy definitions, ready for `New-AzManagementGroupDeployment` or `az deployment mg create`.
> 3. `Epac` - [Enterprise Policy as Code](https://azure.github.io/enterprise-azure-policy-as-code/) policy definition files, with the schema EPAC expects.

You can also just execute the PowerShell script directly. This compiles the policy and returns the JSON to the output stream, without writing any files (which can also be done via `Build-Bylaw -PassThru`). This is handy when you just want to see what a policy compiles to.

### Converting an existing Azure Policy

If you already have policies written in JSON, `ConvertTo-Bylaw` will turn them into Bylaw files for you. As an example, here's the built-in policy [Key vaults should have soft delete enabled](https://github.com/Azure/azure-policy/blob/master/built-in-policies/policyDefinitions/Key%20Vault/SoftDeleteMustBeEnabled_Audit.json). This is its policy rule:

```json
"policyRule": {
  "if": {
    "allOf": [
      {
        "field": "type",
        "equals": "Microsoft.KeyVault/vaults"
      },
      {
        "not": {
          "field": "Microsoft.KeyVault/vaults/createMode",
          "equals": "recover"
        }
      },
      {
        "anyOf": [
          {
            "field": "Microsoft.KeyVault/vaults/enableSoftDelete",
            "equals": "false"
          },
          {
            "field": "Microsoft.KeyVault/vaults/enableSoftDelete",
            "exists": "false"
          }
        ]
      }
    ]
  },
  "then": {
    "effect": "[parameters('effect')]"
  }
}
```

Having saved the JSON to a file, we convert it like this:

```powershell
ConvertTo-Bylaw -Path ./SoftDeleteMustBeEnabled_Audit.json -OutputPath ./policies
```

```text
Converted 1 of 1 definition from SoftDeleteMustBeEnabled_Audit.json into policies, in 2.5s.
```

`-Path` also accepts a folder, so you can convert a whole repository of policies in one go. It handles plain JSON definitions, EPAC definition files, or a `properties` object on its own. This is the file it produced:

```powershell
# Converted from SoftDeleteMustBeEnabled_Audit.json by ConvertTo-Bylaw.
Policy '1e66c121-a66a-4b1f-9b83-0fd99bf0fc2d' {

    Properties @{
        DisplayName   = 'Key vaults should have soft delete enabled'
        Description   = 'Deleting a key vault without soft delete enabled permanently deletes all secrets, keys, and certificates stored in the key vault. Accidental deletion of a key vault can lead to permanent data loss. Soft delete allows you to recover an accidentally deleted key vault for a configurable retention period.'
        Version       = '3.1.0'
        Category      = 'Key Vault'
        PolicyVersion = '3.1.0'
        Mode          = 'Indexed'
    }

    Parameter Effect @{
        AllowedValues = @('Audit', 'Deny', 'Disabled')
        Default       = 'Audit'
        DisplayName   = 'Effect'
        Description   = 'Enable or disable the execution of the policy'
    }

    Resource 'Microsoft.KeyVault/vaults' {

        When {
            Field createMode | Must -Not -Be 'recover'
        }

        Require 'enableSoftDelete is not false' {
            Field enableSoftDelete | Must -Not -Be 'false' -IfPresent
        }

        Require 'enableSoftDelete exists' {
            Field enableSoftDelete | Must -Exist
        }
    }

    Effect (Param Effect)
}
```

Note how the violation logic of the JSON (soft delete is `false` *or* doesn't exist) has been turned around into the compliant state: soft delete must not be `false`, and it must exist. The `type` check has become the `Resource` block, and the full aliases have been shortened to their field names.

Conversion isn't just a best guess. `ConvertTo-Bylaw` compiles each file it writes, and compares the result with the original JSON by meaning. If it can't prove the two are equivalent, it doesn't write the file.

A built-in policy's name is its GUID, and the converted file keeps it. If you're using a built-in as a starting point for your own policy, rename it to something meaningful (and update the `Properties` to match).

### Using the VSCode extension

If you have the [VSCode extension](https://marketplace.visualstudio.com/items?itemName=bylaw.bylaw) installed, open a new file, save it as `something.bylaw.ps1` and start typing `bylaw-`. You'll get a list of snippets: `bylaw-policy` gives you a skeleton policy, and there are variations for the more complex effects (`bylaw-policy-modify`, `bylaw-policy-auditifnotexists`, `bylaw-policy-deployifnotexists`), as well as `bylaw-initiative`. Press Tab to move between the parts you need to fill in. The policy's name starts out as the file's name. There are also snippets for each of the individual keywords (`bylaw-require`, `bylaw-each`, `bylaw-count` and so on) for when you're filling in the body of a policy, and `bylaw-test` snippets for writing tests.

![VSCode Bylaw snippets example](/content/images/2026/vscode-bylaw-snippets.png)

Snippets are only part of what the extension does. It also gives you:

- **Errors and warnings as you save.** Each time you open or save a `.bylaw.ps1` file, the extension checks it with `Test-Bylaw`. Problems are underlined in the code and listed in the Problems panel, and each code links to its documentation. You find a mistyped alias or a missing parameter while you're writing, not when you next run a build. **Bylaw: Check Workspace**, from the command palette, checks every file in the project the way a full build does.
- **A live preview of the compiled policy.** The preview button at the top right of a Bylaw file opens the Azure Policy JSON it compiles to alongside it, and the preview updates every time you save. If you deploy with Bicep, **Bylaw: Show Compiled Bicep** shows the Bicep instead. Nothing is written to disk, so you can see exactly what Bylaw is generating without running `Build-Bylaw`.
- **Right-click conversion.** Right-click a policy definition's JSON file in the explorer and choose **Convert to Bylaw** to get the `.bylaw.ps1` equivalent next to it. This does the same as `ConvertTo-Bylaw`. You can select several files at once.
- **Generated tests.** **Create Behaviour Test** in the same menu writes a Pester test file for the policy, using `New-BylawTest` (covered in [Testing your policies](#testing-your-policies) below).
- **Keyword highlighting.** VSCode's PowerShell grammar doesn't colour words like `Policy`, `Require` and `Must`. The extension highlights them the same way your theme colours commands, so the structure of a policy is easy to see.

The snippets and highlighting work on their own. The checks, preview, conversion and test commands need PowerShell 7.2 or later and the Bylaw module, which you installed earlier. If you also have Microsoft's PowerShell extension running with Bylaw imported, Tab completion suggests resource types, field aliases and effects as you type.

![VSCode Bylaw problem example](/content/images/2026/vscode-bylaw-problem.png)

*In the above example, the Effect parameter is defined but not used in the template (it is hard coded to deny). The Bylaw extension highlights this by underlining the parameter and reports the issue in the Problem pane of VSCode.*
{: .text-center}

### Starting from the Policy Gallery

The [Policy Gallery](https://bylaw.cloud/gallery/) contains every one of Azure's built-in policies, plus the Community Policy repository, the Azure Landing Zones library and AzPolicyFactory, already converted to Bylaw. Search it for something close to what you need, and each policy's page shows the original JSON alongside its Bylaw equivalent, so you can copy the Bylaw version straight into your project. It's also a useful way to learn the language, by comparing policies you already know with how they read in Bylaw.

### Writing a policy from scratch

Writing a policy yourself is where Bylaw really earns its keep. Let's write a policy that requires storage accounts to use TLS 1.2. Save the following as `policies/storage-require-tls.bylaw.ps1`:

```powershell
Policy 'storage-require-tls' {

    Properties @{
        DisplayName = 'Storage accounts should require TLS 1.2 or later'
        Description = 'Audits or denies storage accounts that allow TLS versions older than 1.2.'
        Category    = 'Storage'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource 'Microsoft.Storage/storageAccounts' {

        Require 'Minimum TLS version is 1.2' {
            Field minimumTlsVerison | Must -Be 'TLS1_2'
        }
    }

    Effect (Param Effect)
}
```

Going through it a section at a time:

- `Policy` names the definition. This name is the policy's identity in Azure, so pick it carefully and don't change it later.
- `Properties` sets the display name, description and other metadata.
- `Parameter` declares a parameter so that whoever assigns the policy can choose its effect, and `Effect (Param Effect)` uses it.
- `Resource` scopes the policy to a resource type, which is why we can write the short field name `minimumTlsVersion` rather than the full alias `Microsoft.Storage/storageAccounts/minimumTlsVersion`.
- `Require` describes what a **compliant** storage account looks like. We don't have to work out the inverted violation logic that Azure Policy expects; Bylaw does that for us.

You might have spotted that I've misspelt `minimumTlsVersion`. This is one of the easiest mistakes to make with Azure Policy, because Azure will accept the policy and then quietly never match anything. Let's see what happens when we build it:

```powershell
Build-Bylaw ./policies -OutputPath ./definitions
```

![Build-Bylaw reporting a misspelt alias, with a suggested correction](/content/images/2026/bylaw-build-error.png){: .align-center}

Bylaw checks every field against a snapshot of Azure's policy aliases that ships with the module, so it can catch this offline, without needing to log in to Azure. The error tells you the file and line, suggests the alias you probably meant, and links to documentation explaining the error. If you have the VSCode extension installed, you'll see the same error underlined in the editor as soon as you save the file.

If you're not sure what a field is called, you can search the aliases for a resource type with `Get-BylawAlias`:

```powershell
Get-BylawAlias 'Microsoft.Storage/storageAccounts' -Name '*tls*' | Format-Table Field, Alias
```

![Get-BylawAlias listing the TLS aliases for storage accounts](/content/images/2026/bylaw-get-alias.png){: .align-center}

Fix the typo and build again:

![Build-Bylaw building the policy successfully](/content/images/2026/bylaw-build-success.png){: .align-center}

<details markdown="1">
<summary>The compiled JSON</summary>

```json
{
  "name": "storage-require-tls",
  "properties": {
    "displayName": "Storage accounts should require TLS 1.2 or later",
    "mode": "Indexed",
    "description": "Audits or denies storage accounts that allow TLS versions older than 1.2.",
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
        "defaultValue": "Audit"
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
            "field": "Microsoft.Storage/storageAccounts/minimumTlsVersion",
            "notEquals": "TLS1_2"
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

Notice that our requirement that the TLS version must *be* `TLS1_2` has become a `notEquals` in the JSON. Note also that a storage account without `minimumTlsVersion` set at all is non-compliant: Bylaw fails closed on missing fields by default, and you can add `-IfPresent` to a `Must` when a property is optional.

### Using AI to write your policy

Bylaw comes with an [Agent Skill](https://agentskills.io) that teaches AI coding agents how to write, fix and convert Bylaw policies. As well as the language itself, it teaches the agent to build every file it writes with `Build-Bylaw -Restricted -WarningsAsErrors`, fix whatever is reported, and check the policy against example resources before it says it's finished. Because Bylaw validates aliases and parameters at build time, the agent gets the same feedback you would, and a misremembered alias gets caught and fixed rather than making it into your policy.

In Claude Code, you can install it as a plugin:

```text
/plugin marketplace add markwragg/PowerShell-Bylaw
/plugin install bylaw@bylaw
```

Other agents that support Agent Skills can use it too: download [bylaw-skill.zip](https://bylaw.cloud/latest/bylaw-skill.zip) and unzip it into the agent's skills folder.

Then just describe the policy you want, for example "write a Bylaw policy that denies storage accounts that allow TLS versions older than 1.2". The docs site has a page on [Writing Bylaw with AI](https://bylaw.cloud/latest/guide/ai/) that walks through a real session, from the request to the compiled JSON.

## Testing your policies

A clean build means your policy is valid, but not that it does what you intended. Normally the only way to find out is to deploy it to Azure, assign it, and wait for a compliance scan. Bylaw can instead evaluate a policy against example resources locally, using `Test-BylawCompliance`:

```powershell
$policy = Build-Bylaw ./policies/storage-require-tls.bylaw.ps1 -PassThru

$good = @{ type = 'Microsoft.Storage/storageAccounts'; name = 'stgood'; properties = @{ minimumTlsVersion = 'TLS1_2' } }
$bad  = @{ type = 'Microsoft.Storage/storageAccounts'; name = 'stbad';  properties = @{ minimumTlsVersion = 'TLS1_0' } }

$good, $bad | Test-BylawCompliance -Policy $policy | Format-Table Resource, Result, Reason
```

![Test-BylawCompliance showing one compliant and one non-compliant storage account](/content/images/2026/bylaw-test-compliance.png){: .align-center}

The example resources are written in the same shape as Azure Resource Manager returns them, so you can also export real resources from Azure and test against those.

This is where Pester comes in. Rather than writing these checks by hand, you can have Bylaw write a starter set of Pester tests for you:

```powershell
New-BylawTest ./policies/storage-require-tls.bylaw.ps1
```

```text
Wrote 1 test file, with 3 tests, in 2.6s.
```

This creates `storage-require-tls.Tests.ps1` next to the policy:

```powershell
BeforeAll {
    Import-Module Bylaw -Force

    $script:Policy = Build-Bylaw (Join-Path $PSScriptRoot 'storage-require-tls.bylaw.ps1') -PassThru
}

Describe 'Storage accounts should require TLS 1.2 or later' {
    BeforeAll {
        function script:New-StorageAccount {
            # A storage account that complies.
            @{
                type       = 'Microsoft.Storage/storageAccounts'
                name       = 'example'
                location   = 'uksouth'
                properties = @{ minimumTlsVersion = 'TLS1_2' }
            }
        }
    }

    It 'complies' {
        New-StorageAccount | Should -BeCompliantWith $Policy
    }

    It 'is audited when minimumTlsVersion is other-value' {
        $resource = New-StorageAccount
        $resource.properties.minimumTlsVersion = 'other-value'
        $resource | Should -ViolatePolicy $Policy
    }

    It 'doesn''t apply to a virtual network' {
        @{ type = 'Microsoft.Network/virtualNetworks'; name = 'example' } | Should -NotApplyTo $Policy
    }
}
```

Bylaw adds three assertions to Pester: `Should -BeCompliantWith`, `Should -ViolatePolicy` and `Should -NotApplyTo`. The generated tests are a starting point rather than the finished article. They cover a compliant resource, a violation for each field the policy reads and a resource type the policy shouldn't apply to. You'll want to rename them and swap the placeholder values for ones that matter, such as `TLS1_0` and `TLS1_1`, and add any edge cases you care about, such as a storage account with no TLS version set at all.

Run them with `Invoke-Pester`:

```powershell
Invoke-Pester ./policies -Output Detailed
```

![Invoke-Pester running the generated tests, all passing](/content/images/2026/bylaw-pester.png){: .align-center}

`New-BylawTest` also accepts policy definition JSON, so you can write tests for your existing policies before converting them, then run the same tests against the converted versions to show they still behave the same.

## Next steps

With your policies building and tested, you can deploy the output folder using whichever tool you already use: EPAC, Bicep, Terraform, the Az cmdlets or the Azure CLI. Bylaw deliberately never deploys anything itself, so it needs no credentials and fits into an existing pipeline as a build step: run `Build-Bylaw` and `Invoke-Pester` on every pull request, and deploy the output on merge.

There's a lot more that I haven't covered here, including array conditions with `Each` and `Count`, `Modify` and `DeployIfNotExists` effects, initiatives and project settings via `bylaw.json`. The [documentation site](https://bylaw.cloud/) covers all of these, and the source code is on [GitHub](https://github.com/markwragg/PowerShell-Bylaw). If you give Bylaw a try, I'd love to hear how you get on.

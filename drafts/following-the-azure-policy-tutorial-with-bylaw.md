---
title: >
  Following Microsoft's Azure Policy tutorial with Bylaw
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/bylaw-banner.jpg"
  teaser: "/content/images/2026/bylaw-banner.jpg"
date: '2026-12-14 09:00:00'
tags:
- powershell
- azure
- azure-policy
- bylaw
---

Microsoft's [Tutorial: Build policies to enforce compliance](https://learn.microsoft.com/en-us/azure/governance/policy/tutorials/create-and-manage) is a good introduction to Azure Policy. It walks you through creating custom policy definitions and initiatives, assigning them, and dealing with the resources they deny. Like most Azure Policy documentation, all of its examples are written in JSON.

In this post I'm going to follow that tutorial, but translate each of its examples into [Bylaw](https://bylaw.cloud/), my PowerShell DSL for authoring Azure Policy, and work on them from there. If you haven't used Bylaw before, my [getting started post](/getting-started-with-bylaw-for-azure-policy/) covers installing it.

The technique is the same for every example: copy the JSON from the tutorial, paste it into a single-quoted here-string and pipe it to `ConvertTo-Bylaw`. A single-quoted here-string (`@' ... '@`) is ideal for this, because PowerShell treats everything inside it literally, so the `[parameters('...')]` expressions and quotes in the JSON don't need escaping.

Bylaw only authors and compiles policy, it never deploys it. So the parts of the tutorial about assigning policies, checking compliance and adding exclusions are unchanged: you'd still do those in the portal, or with whichever tool you use to deploy. I'll focus on the parts where you write policy.

## Implement a new custom policy

The tutorial's first custom policy denies virtual machines in the (expensive) G series. Here it is, piped to `ConvertTo-Bylaw`:

```powershell
@'
{
    "policyRule": {
        "if": {
            "allOf": [{
                    "field": "type",
                    "equals": "Microsoft.Compute/virtualMachines"
                },
                {
                    "field": "Microsoft.Compute/virtualMachines/sku.name",
                    "like": "Standard_G*"
                }
            ]
        },
        "then": {
            "effect": "deny"
        }
    }
}
'@ | ConvertTo-Bylaw -Name 'require-vm-skus-not-g-series' -OutputPath ./policies
```

The JSON has no `name`, so we give it one with `-Name`. This becomes the policy's definition name in Azure. Bylaw converts it, but warns us about two things:

```text
WARNING: input [ConvertTo-Bylaw] BYL6016
  The definition has no display name, which Bylaw requires, so its display name is 'require-vm-skus-not-g-series', from -Name. Change DisplayName to describe what it requires.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL6xxx/#byl6016

WARNING: input [ConvertTo-Bylaw] BYL6012
  The definition has no mode, so it is converted as Mode = 'Indexed': Azure treats a policy without a mode as Indexed. If it was deployed with New-AzPolicyDefinition, which uses All when the mode is missing, set Mode = 'All' to match.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL6xxx/#byl6012

Converted 1 of 1 definition into policies, in 5.6s.
```

In the tutorial, the display name, description and category are typed into the portal rather than being part of the JSON, so we just need to add them to the `Properties` block. Here's the file with those filled in, using the values from the tutorial:

```powershell
Policy 'require-vm-skus-not-g-series' {

    Properties @{
        DisplayName = 'Require VM SKUs not in the G series'
        Description = 'This policy definition enforces that all virtual machines created in this scope have SKUs other than the G series to reduce cost.'
        Category    = 'Compute'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Resource 'Microsoft.Compute/virtualMachines' {

        Require 'VM SKU is not in the G series' {
            Field sku.name | Must -Not -BeLike 'Standard_G*' -IfPresent
        }
    }

    Effect Deny
}
```

The JSON describes what a *bad* VM looks like (its SKU is like `Standard_G*`), whereas the Bylaw describes what a *good* one looks like: its SKU must not be like `Standard_G*`. The type check has become the `Resource` block, and the full alias has been shortened to `sku.name`.

The converter has also added `-IfPresent`. By default Bylaw treats a missing field as a violation, but in the original JSON a VM without a SKU wouldn't match `like`, so it wouldn't be denied. `-IfPresent` keeps that behaviour, so the Bylaw version means exactly the same as the JSON. This is checked: `ConvertTo-Bylaw` compiles each file it writes and compares the result to the original by meaning, and it won't write a file it can't prove is equivalent.

### Testing it

Before deploying, we can check the policy does what we expect with a couple of example VMs:

```powershell
$policy = Build-Bylaw ./policies/require-vm-skus-not-g-series.bylaw.ps1 -PassThru

$vms = @(
    @{ type = 'Microsoft.Compute/virtualMachines'; name = 'vm-d2s'; properties = @{ hardwareProfile = @{ vmSize = 'Standard_D2s_v5' } } }
    @{ type = 'Microsoft.Compute/virtualMachines'; name = 'vm-g5';  properties = @{ hardwareProfile = @{ vmSize = 'Standard_G5' } } }
)

$vms | Test-BylawCompliance -Policy $policy | Format-Table Resource, Result, Reason
```

```text
Resource Result       Reason
-------- ------       ------
vm-d2s   Compliant    The policy applies, and its if condition is false.
vm-g5    NonCompliant The if condition is true: Azure denies a request that would make it so.
```

Notice that the VM size is set in `properties.hardwareProfile.vmSize`, not `sku.name`. A VM doesn't have a `sku` property at all: the `sku.name` alias is one of Azure's quirks, and actually reads `hardwareProfile.vmSize`. I only found this out because my first test, with a `sku` property, came back as compliant. That's the kind of thing you'd normally only discover after deploying a policy and wondering why it never denies anything.

## Create a policy definition with REST API

The next example is an "Allowed locations" policy, shown as the body of a REST API request:

```powershell
@'
{
    "properties": {
        "parameters": {
            "allowedLocations": {
                "type": "array",
                "metadata": {
                    "description": "The list of locations that can be specified when deploying resources",
                    "strongType": "location",
                    "displayName": "Allowed locations"
                }
            }
        },
        "displayName": "Allowed locations",
        "description": "This policy enables you to restrict the locations your organization can specify when deploying resources.",
        "policyRule": {
            "if": {
                "not": {
                    "field": "location",
                    "in": "[parameters('allowedLocations')]"
                }
            },
            "then": {
                "effect": "deny"
            }
        }
    }
}
'@ | ConvertTo-Bylaw -Name 'allowed-locations' -OutputPath ./policies
```

This one has a display name, so we only get the warning about the mode. Since this is a location policy, `Indexed` is what we want (more on that shortly), so we can leave it. Here's the result:

```powershell
Policy 'allowed-locations' {

    Properties @{
        DisplayName = 'Allowed locations'
        Description = 'This policy enables you to restrict the locations your organization can specify when deploying resources.'
        Mode        = 'Indexed'
    }

    Parameter AllowedLocations @{
        Type        = 'array'
        DisplayName = 'Allowed locations'
        Description = 'The list of locations that can be specified when deploying resources'
        Metadata    = [ordered]@{ strongType = 'location' }
    }

    Resource * {

        Require 'location is one of the AllowedLocations parameter' {
            Field location | Must -BeIn (Param AllowedLocations)
        }
    }

    Effect Deny
}
```

The rule doesn't check the resource type, so it becomes `Resource *`, which applies to every resource type. And the double negative of `not` + `in` has become the much more readable `Must -BeIn`.

This policy is effectively a copy of the built-in [Allowed locations](https://bylaw.cloud/gallery/builtin/e56962a6-4747-49cd-b67b-bf8b01975c4c/) policy, so in practice you'd just use the built-in. We'll do exactly that later, in an initiative.

## Create a policy definition with PowerShell

The PowerShell section of the tutorial creates a policy that denies the cool access tier on blob storage accounts. This time the JSON is only a policy rule (the `if` and `then`), passed inline to `New-AzPolicyDefinition`:

```powershell
$policy = @'
{
    "if": {
        "allOf": [{
                "field": "type",
                "equals": "Microsoft.Storage/storageAccounts"
            },
            {
                "field": "kind",
                "equals": "BlobStorage"
            },
            {
                "field": "Microsoft.Storage/storageAccounts/accessTier",
                "equals": "cool"
            }
        ]
    },
    "then": {
        "effect": "deny"
    }
}
'@

($policy | ConvertTo-Bylaw).Script
```

A policy rule on its own isn't a complete definition, so `ConvertTo-Bylaw` doesn't write a file. If you give it `-OutputPath` it tells you so with a BYL6015 warning. Instead it returns the converted body, which we can see via the result's `Script` property:

```powershell
Resource 'Microsoft.Storage/storageAccounts' {

    When {
        Field kind | Must -Be 'BlobStorage'
    }

    Require 'accessTier is not cool' {
        Field accessTier | Must -Not -Be 'cool' -IfPresent
    }
}

Effect Deny
```

This is a nice example of the difference between `When` and `Require`. The policy only applies to `BlobStorage` accounts, so that condition has become a `When`, which decides whether the policy evaluates a resource at all. The thing we actually care about, the access tier, is the `Require`.

To make it a complete policy, we paste that into a `Policy` block, with the details the tutorial passes to `New-AzPolicyDefinition`:

```powershell
Policy 'deny-cool-tiering' {

    Properties @{
        DisplayName = 'Deny cool access tiering for storage'
        Category    = 'Storage'
        Version     = '1.0.0'
    }

    Resource 'Microsoft.Storage/storageAccounts' {

        When {
            Field kind | Must -Be 'BlobStorage'
        }

        Require 'Access tier is not cool' {
            Field accessTier | Must -Not -Be 'cool' -IfPresent
        }
    }

    Effect Deny
}
```

The tutorial names this policy `denyCoolTiering`. Bylaw recommends kebab-case names, but doesn't enforce them, so if you'd already deployed it under its original name you could keep it.

### A policy with parameters

The tutorial's next example restricts the locations of storage accounts. It's written as two separate strings, `$policy` and `$parameters`, passed to `New-AzPolicyDefinition` via `-Policy` and `-Parameter`. Let's start by converting just the rule, the same way as before:

```powershell
$policy = @'
{
    "if": {
        "allOf": [{
                "field": "type",
                "equals": "Microsoft.Storage/storageAccounts"
            },
            {
                "not": {
                    "field": "location",
                    "in": "[parameters('allowedLocations')]"
                }
            }
        ]
    },
    "then": {
        "effect": "Deny"
    }
}
'@

($policy | ConvertTo-Bylaw).Script
```

And wrap the result in a `Policy` block, saved as `policies/storage-locations.bylaw.ps1`:

```powershell
Policy 'storage-locations' {

    Properties @{
        DisplayName = 'Allowed locations for storage accounts'
        Description = 'Policy to specify locations for storage accounts.'
    }

    Resource 'Microsoft.Storage/storageAccounts' {

        Require 'location is one of the AllowedLocations parameter' {
            Field location | Must -BeIn (Param AllowedLocations)
        }
    }

    Effect Deny
}
```

Now let's build it:

```powershell
Build-Bylaw ./policies -OutputPath ./definitions
```

```text
WARNING: policies\storage-locations.bylaw.ps1:11 [Must] BYL3040
  Mode is All but the rule checks 'location'. Policies on tags or location usually want Mode = 'Indexed', so resources that don't support them aren't evaluated (ADR-0016).
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3040

policies\storage-locations.bylaw.ps1:11 [Param] BYL3020
  Parameter 'AllowedLocations' is used but not declared. Add a Parameter AllowedLocations declaration.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3020

Build-Bylaw: Build failed with 1 error, shown above.
```

The error is expected. The rule uses a parameter that we haven't declared, because the declaration is in the tutorial's other string, `$parameters`. In JSON you'd only find this out when Azure rejects the definition. Bylaw catches it at build time and tells you which line uses the parameter.

To fix it, we can convert the rule and its parameters together. `ConvertTo-Bylaw` accepts a definition's `properties` object on its own, so we can build one around the tutorial's two strings. This time we need a double-quoted here-string, so that `$parameters` and `$policy` are expanded:

```powershell
$parameters = @'
{
    "allowedLocations": {
        "type": "array",
        "metadata": {
            "description": "The list of locations that can be specified when deploying storage accounts.",
            "strongType": "location",
            "displayName": "Allowed locations"
        }
    }
}
'@

@"
{
    "displayName": "Allowed locations for storage accounts",
    "description": "Policy to specify locations for storage accounts.",
    "mode": "All",
    "parameters": $parameters,
    "policyRule": $policy
}
"@ | ConvertTo-Bylaw -Name 'storage-locations' -OutputPath ./policies -Force
```

I've set `mode` to `All` here, because that's what `New-AzPolicyDefinition` uses when you don't specify one, so it's what the tutorial actually deploys. The parameter is now declared, but the warning about the mode remains:

```text
WARNING: input [ConvertTo-Bylaw] BYL6009
  The converted file compiles with a warning at line 20, BYL3040: Mode is All but the rule checks 'location'. Policies on tags or location usually want Mode = 'Indexed', so resources that don't support them aren't evaluated (ADR-0016).
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL6xxx/#byl6009
```

This is Bylaw pointing out a genuine issue with the tutorial's policy. With `Mode = 'All'`, Azure evaluates every resource in scope against a location policy, including resource types that don't have a location. Microsoft's own guidance is to use `Indexed` for policies that check tags or location. So, let's take its advice and change the mode:

```powershell
Policy 'storage-locations' {

    Properties @{
        DisplayName = 'Allowed locations for storage accounts'
        Description = 'Policy to specify locations for storage accounts.'
        Category    = 'Storage'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter AllowedLocations @{
        Type        = 'array'
        DisplayName = 'Allowed locations'
        Description = 'The list of locations that can be specified when deploying storage accounts.'
        Metadata    = [ordered]@{ strongType = 'location' }
    }

    Resource 'Microsoft.Storage/storageAccounts' {

        Require 'Location is one of the allowed locations' {
            Field location | Must -BeIn (Param AllowedLocations)
        }
    }

    Effect Deny
}
```

And now it builds without errors or warnings.

## Create and assign an initiative definition

An initiative (or policy set) groups policies together so they can be assigned as one. The tutorial's PowerShell example creates an initiative from a file called `VMPolicySet.json`, which is an array of built-in policies:

```powershell
New-AzPolicySetDefinition -Name 'VMPolicySetDefinition' -Metadata '{"category":"Virtual Machine"}' -PolicyDefinition C:\VMPolicySet.json
```

To convert it, we wrap the array in a `properties` object, along with the category the tutorial passes via `-Metadata` and a display name, which Bylaw requires:

```powershell
@'
{
  "properties": {
    "displayName": "VM policy set",
    "metadata": { "category": "Virtual Machine" },
    "policyDefinitions": [
        {
            "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/2a0e14a6-b0a6-4fab-991a-187a4f81c498",
            "parameters": {
                "tagName": {
                    "value": "Business Unit"
                },
                "tagValue": {
                    "value": "Finance"
                }
            }
        },
        {
            "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/464dbb85-3d5f-4a1d-bb09-95a9b5dd19cf"
        }
    ]
  }
}
'@ | ConvertTo-Bylaw -Name 'vm-policy-set' -OutputPath ./policies
```

```text
WARNING: input [ConvertTo-Bylaw] BYL6010
  2 member(s) have no policyDefinitionReferenceId, so they are named after their policies: '2a0e14a6-b0a6-4fab-991a-187a4f81c498', '464dbb85-3d5f-4a1d-bb09-95a9b5dd19cf'. Azure generates one for a member without it, so if the initiative is already deployed, set -ReferenceId to the ID Azure gave each member: assignments, exemptions and non-compliance messages refer to members by it.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL6xxx/#byl6010
```

The tutorial doesn't set a reference ID for either member, so Azure would generate them. Reference IDs are how assignments, exemptions and non-compliance messages refer to the members of an initiative, so it's better to choose them yourself than to work with generated IDs. Here's the converted file:

```powershell
Initiative 'vm-policy-set' {

    Properties @{
        DisplayName = 'VM policy set'
        Category    = 'Virtual Machine'
    }

    PolicyDefinition @{
        Id          = '2a0e14a6-b0a6-4fab-991a-187a4f81c498'
        ReferenceId = '2a0e14a6-b0a6-4fab-991a-187a4f81c498'
        Parameters  = [ordered]@{
            tagName  = 'Business Unit'
            tagValue = 'Finance'
        }
    }

    PolicyDefinition -Id '464dbb85-3d5f-4a1d-bb09-95a9b5dd19cf' -ReferenceId '464dbb85-3d5f-4a1d-bb09-95a9b5dd19cf'
}
```

But when we build it, we get something more interesting:

```text
WARNING: policies\vm-policy-set.bylaw.ps1:18 [PolicyDefinition] BYL3132
  PolicyDefinition '464dbb85-3d5f-4a1d-bb09-95a9b5dd19cf' includes built-in policy '[Deprecated]: Require SQL Server version 12.0' (464dbb85-3d5f-4a1d-bb09-95a9b5dd19cf), which is deprecated: Microsoft no longer maintains it. Use the policy that replaces it, often named in its display name, or remove the member.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3132
```

Bylaw ships with a snapshot of all of Azure's built-in policies, so it checks every built-in member of an initiative. Here it tells us the second member is deprecated. Looking at that GUID, I would never have known that it was a policy for SQL Server either, which seems an odd thing to have in a VM policy set!

The first member, by the way, is [Append a tag and its value to resources](https://bylaw.cloud/gallery/builtin/2a0e14a6-b0a6-4fab-991a-187a4f81c498/). Bylaw also checks the parameters you pass to a built-in. Had we misspelt `tagName`, or left out a parameter that has no default, it would have told us, along with the names of the parameters the policy actually has.

So, let's remove the deprecated member and give the other one a meaningful reference ID:

```powershell
Initiative 'vm-policy-set' {

    Properties @{
        DisplayName = 'VM policy set'
        Category    = 'Virtual Machine'
        Version     = '1.0.0'
    }

    PolicyDefinition -Id '2a0e14a6-b0a6-4fab-991a-187a4f81c498' -ReferenceId 'append-business-unit-tag' -Parameters @{
        tagName  = 'Business Unit'
        tagValue = 'Finance'
    }
}
```

### The Get Secure initiative

The portal section of the tutorial creates an initiative called "Get Secure", by selecting built-in policies from a list. There's no JSON to convert for this one, so let's write it in Bylaw directly. I looked up the IDs of each built-in policy in the [Policy Gallery](https://bylaw.cloud/gallery/), and set the parameter values the tutorial uses:

```powershell
Initiative 'get-secure' {

    Properties @{
        DisplayName = 'Get Secure'
        Description = 'This initiative has been created to handle all policy definitions associated with securing resources'
        Category    = 'Security'
        Version     = '1.0.0'
    }

    # Allowed locations
    PolicyDefinition -Id 'e56962a6-4747-49cd-b67b-bf8b01975c4c' -ReferenceId 'allowed-locations' -Parameters @{
        listOfAllowedLocations = @('eastus2')
    }

    # Endpoint protection should be installed on machines
    PolicyDefinition -Id '1f7c564c-0a90-4d44-b7e1-9d456cffaee8' -ReferenceId 'endpoint-protection'

    # Non-internet-facing virtual machines should be protected with network security groups
    PolicyDefinition -Id 'bb91dfba-c30d-4263-9add-9c2384e659a6' -ReferenceId 'nsg-non-internet-facing'

    # Azure Backup should be enabled for Virtual Machines
    PolicyDefinition -Id '013e242c-8828-4970-87b3-ab247555486d' -ReferenceId 'vm-backup'

    # Disk encryption should be applied on virtual machines
    PolicyDefinition -Id '0961003e-5a0a-4549-abde-af6a37f2724d' -ReferenceId 'disk-encryption'

    # Add or replace a tag on resources (twice, with different tags)
    PolicyDefinition -Id '5ffd78d9-436d-4b41-a421-5baa819e3008' -ReferenceId 'tag-env' -Parameters @{
        tagName  = 'Env'
        tagValue = 'Test'
    }
    PolicyDefinition -Id '5ffd78d9-436d-4b41-a421-5baa819e3008' -ReferenceId 'tag-costcenter' -Parameters @{
        tagName  = 'CostCenter'
        tagValue = 'Lab'
    }
}
```

The tutorial adds "Add or replace a tag on resources" twice, with different parameters. In the portal they get generated reference IDs to tell them apart. Here we just name them `tag-env` and `tag-costcenter`.

Let's build it:

```text
WARNING: policies\get-secure.bylaw.ps1:16 [PolicyDefinition] BYL3132
  PolicyDefinition 'endpoint-protection' includes built-in policy '[Deprecated]: Endpoint protection should be installed on your machines' (1f7c564c-0a90-4d44-b7e1-9d456cffaee8), which is deprecated: Microsoft no longer maintains it. Use the policy that replaces it, often named in its display name, or remove the member.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3132

WARNING: policies\get-secure.bylaw.ps1:25 [PolicyDefinition] BYL3132
  PolicyDefinition 'disk-encryption' includes built-in policy '[Deprecated]: Virtual machines should encrypt temp disks, caches, and data flows between Compute and Storage resources' (0961003e-5a0a-4549-abde-af6a37f2724d), which is deprecated: Microsoft no longer maintains it. Use the policy that replaces it, often named in its display name, or remove the member.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3132
```

Two more of the tutorial's policies are deprecated. The disk encryption policy has been replaced by separate policies for Windows and Linux, [Windows virtual machines should enable Azure Disk Encryption or EncryptionAtHost](https://bylaw.cloud/gallery/builtin/3dc5edcd-002d-444c-b216-e123bbfa37c0/) and [Linux virtual machines should enable Azure Disk Encryption or EncryptionAtHost](https://bylaw.cloud/gallery/builtin/ca88aadc-6e2b-416c-9de2-5a0f01d1693f/). There's no direct replacement for the endpoint protection policy, so we'll remove it. The disk encryption entries become:

```powershell
    # Windows and Linux virtual machines should enable Azure Disk Encryption or EncryptionAtHost
    PolicyDefinition -Id '3dc5edcd-002d-444c-b216-e123bbfa37c0' -ReferenceId 'disk-encryption-windows'
    PolicyDefinition -Id 'ca88aadc-6e2b-416c-9de2-5a0f01d1693f' -ReferenceId 'disk-encryption-linux'
```

## Building everything

With all of the tutorial's examples converted and fixed, we can build the whole folder. I've added `-Restricted`, which refuses anything in a policy file other than Bylaw keywords and literal values, and `-WarningsAsErrors`, so that nothing slips through:

```powershell
Build-Bylaw ./policies -OutputPath ./definitions -Restricted -WarningsAsErrors
```

```text
Built 4 policies and 2 initiatives from policies into definitions: 6 written, 0 unchanged, in 5.0s.
```

The `definitions` folder now contains the JSON for each policy and initiative, ready to deploy with `New-AzPolicyDefinition` and `New-AzPolicySetDefinition` as the tutorial does, or with Bicep, Terraform or EPAC. From here the rest of the tutorial (assigning the initiative, checking compliance and adding an exclusion) works exactly as written.

## Summary

Following the tutorial with Bylaw, we:

- converted every JSON example by pasting it into a here-string and piping it to `ConvertTo-Bylaw`;
- got readable policies that describe the compliant state, rather than the conditions for a violation;
- caught an undeclared parameter at build time, rather than when Azure rejected the definition;
- were warned that the storage location policy should use `Indexed` mode;
- found three deprecated built-in policies in the tutorial's two initiatives;
- tested a policy locally, and found out along the way that the VM `sku.name` alias doesn't read a `sku` property at all.

None of this needed an Azure subscription. If you're working through the tutorial yourself, give it a try with Bylaw alongside, and let me know how you get on.

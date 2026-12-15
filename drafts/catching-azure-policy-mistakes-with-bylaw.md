---
title: >
  Catching Azure Policy mistakes before you deploy them, with Bylaw's errors and warnings
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/bylaw-banner-dark-3.jpg"
  overlay_filter: 0.3
  teaser: "/content/images/2026/bylaw-banner-dark-3.jpg"
date: '2026-12-19 09:00:00'
tags:
- powershell
- azure
- azure-policy
- bylaw
---

One of the most frustrating things about writing Azure Policy in JSON is how much of it Azure will accept without complaint. A misspelt alias, a regular expression where Azure expects a match pattern, or a policy mode that means the rule never runs will all deploy successfully. You only find out something is wrong when a compliance scan reports nothing, and that's if you notice at all.

[Bylaw](https://bylaw.cloud/) checks for these mistakes before anything is deployed. In my [getting started post](/getting-started-with-bylaw-for-azure-policy/) I showed it catching a misspelt alias. That's only one of many checks, and in this post I want to work through a series of deliberately broken policies to show what else `Build-Bylaw` and `Test-Bylaw` will catch, and what each error or warning is telling you.

> Every example in this post was run against Bylaw 1.2.0, and the messages are exactly as Bylaw reports them. To save space, I've shortened the `Properties` blocks to one line.

## Build-Bylaw vs Test-Bylaw

Both commands make exactly the same checks. The difference is what they do with the result.

`Build-Bylaw` compiles your policies to JSON. Each problem it finds is written to the console with the file, line, the keyword involved, a `BYL` code and a link to the documentation for that code:

```text
WARNING: 07-regex-match.bylaw.ps1:4 [Must] BYL3013
  -Match pattern '^st[a-z0-9]+$' looks like a regular expression. Azure match patterns are not regex: '#' is a digit, '?' a letter, '.' any character; everything else is literal.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3013

Compiled 1 policy from 07-regex-match.bylaw.ps1, with 1 warning, in 1.1s.
```

An error stops the build. A warning doesn't, unless you add `-WarningsAsErrors` (or set `"warningsAsErrors": true` in `bylaw.json`), which I recommend for any pipeline:

```text
07-regex-match.bylaw.ps1:4 [Must] BYL3013
  -Match pattern '^st[a-z0-9]+$' looks like a regular expression. [...] This is a warning, which fails the build with -WarningsAsErrors.
  See https://bylaw.cloud/1.2/reference/Diagnostics-BYL3xxx/#byl3013

Build failed with 1 error, shown above.
```

`Test-Bylaw` writes no files and doesn't throw. Instead it returns every diagnostic as an object, which makes it the better choice when you want to act on the results, for example to annotate a pull request. It's also what the [VSCode extension](https://marketplace.visualstudio.com/items?itemName=Bylaw.bylaw) runs each time you save a file:

```powershell
Test-Bylaw ./policies/keyvault-purge-protection.bylaw.ps1
```

```text
Severity          : Error
Code              : BYL2001
Message           : Field 'enablePurgeProtect' of 'Microsoft.KeyVault/vaults' is not in the alias snapshot. Did you
                    mean 'enablePurgeProtection'? Use Field <name> -AllowUnknownAlias if the alias is newer than the
                    snapshot, or refresh it with Update-BylawAliasCache.
File              : C:\policies\keyvault-purge-protection.bylaw.ps1
Line              : 4
Column            : 38
Keyword           : Field
HelpUri           : https://bylaw.cloud/1.2/reference/Diagnostics-BYL2xxx/#byl2001
Suppressed        : False
SuppressionReason :
```

If you only want a yes or no answer, `-Quiet` returns `$true` when a build would succeed and `$false` when it would fail. It also honours `-WarningsAsErrors`.

For the rest of this post I'll show each diagnostic in a shorter form: the severity, code and line, then the message.

## Mistakes Azure would happily deploy

These are the ones I think matter most. Each of these policies is valid JSON that Azure would accept, and each of them is wrong.

### A misspelt alias

```powershell
Policy 'keyvault-purge-protection' {
    Properties @{ DisplayName = 'Key vaults should have purge protection enabled'; Category = 'Key Vault'; Version = '1.0.0'; Mode = 'Indexed' }

    Resource 'Microsoft.KeyVault/vaults' {
        Require 'Purge protection is enabled' {
            Field enablePurgeProtect | Must -Be $true
        }
    }

    Effect Audit
}
```

```text
Error BYL2001 (line 4)
Field 'enablePurgeProtect' of 'Microsoft.KeyVault/vaults' is not in the alias snapshot. Did you mean
'enablePurgeProtection'? Use Field <name> -AllowUnknownAlias if the alias is newer than the snapshot, or refresh it
with Update-BylawAliasCache.
```

In JSON, Azure would evaluate a field that never exists, and depending on how the rule was written, it would either flag every key vault or none of them. Bylaw checks every field against a snapshot of Azure's aliases that ships with the module, so this is caught offline. If an alias is genuinely newer than the snapshot, `Update-BylawAliasCache` refreshes it.

The same check applies to the resource type itself:

```powershell
Resource 'Microsoft.Storage/storageAccount' {
```

```text
Error BYL2003 (line 3)
Resource type 'Microsoft.Storage/storageAccount' is not in the alias snapshot (...\Bylaw\1.2.0\Data\aliases.json).
Check the spelling, refresh the snapshot with Update-BylawAliasCache, or use -AllowUnknownAlias.
```

### A policy that never applies

```powershell
Policy 'rg-require-costcenter-tag' {
    Properties @{ DisplayName = 'Resource groups should have a CostCenter tag'; Category = 'Tags'; Version = '1.0.0'; Mode = 'Indexed' }

    Resource 'Microsoft.Resources/subscriptions/resourceGroups' {
        Require 'The tag is present' {
            Field tags | Must -ContainKey 'CostCenter'
        }
    }

    Effect Audit
}
```

```text
Error BYL3043 (line 3)
Mode is Indexed, which never evaluates Microsoft.Resources/subscriptions/resourceGroups, so this policy never applies.
Use Mode = 'All', which evaluates resource groups and subscriptions.
```

This is a classic. `Indexed` mode only evaluates resource types that support tags and location, and resource groups aren't among them. Azure will happily assign this policy, and it will report every resource group as compliant forever.

The reverse is a warning rather than an error. If you check tags with `Mode = 'All'`, Bylaw points out that you'll also be evaluating resource types that don't support tags:

```text
Warning BYL3040 (line 4)
Mode is All but the rule checks 'tags'. Policies on tags or location usually want Mode = 'Indexed', so resources
that don't support them aren't evaluated (ADR-0016).
```

### A regular expression that isn't

```powershell
Resource * {
    Require 'Storage account names start with st' {
        Field name | Must -Match '^st[a-z0-9]+$'
    }
}
```

```text
Warning BYL3013 (line 4)
-Match pattern '^st[a-z0-9]+$' looks like a regular expression. Azure match patterns are not regex: '#' is a digit,
'?' a letter, '.' any character; everything else is literal.
```

Azure Policy's `match` condition looks like it should take a regex, and almost everyone tries one at some point. Azure treats `^st[a-z0-9]+$` as a literal string, so nothing will ever match it.

There's a similar trap with `-ContainText` (Azure's `contains`), which doesn't support wildcards:

```powershell
Field name | Must -Not -ContainText '*prod*'
```

```text
Warning BYL3012 (line 4)
-ContainText value '*prod*' contains '*', which contains looks for literally, not as a wildcard. Use -BeLike for a
wildcard match.
```

### Comparing a value of the wrong type

The alias snapshot records the type of each field, so Bylaw can tell when a comparison doesn't make sense:

```powershell
Require 'HTTPS only' {
    Field supportsHttpsTrafficOnly | Must -BeGreaterThan 0
}
```

```text
Warning BYL3175 (line 5)
-BeGreaterThan orders numbers, text and dates, but the alias snapshot says
'Microsoft.Storage/storageAccounts/supportsHttpsTrafficOnly' is a Boolean, so the comparison is probably a mistake.
```

## Parameter problems

Parameters are where a lot of policies quietly go wrong, because the problem often doesn't show until somebody tries to assign the policy.

### A parameter that's declared but never used

```powershell
Policy 'storage-require-tls' {
    Properties @{ DisplayName = 'Storage accounts should require TLS 1.2'; Category = 'Storage'; Version = '1.0.0'; Mode = 'Indexed' }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource 'Microsoft.Storage/storageAccounts' {
        Require 'Minimum TLS version is 1.2' {
            Field minimumTlsVersion | Must -Be 'TLS1_2'
        }
    }

    Effect Deny
}
```

```text
Warning BYL3029 (line 3)
Parameter 'Effect' is declared but never used.
```

Whoever assigns this policy will see an `Effect` parameter, set it to `Audit`, and still get `Deny`, because the effect is hard-coded. This is the example I showed in the VSCode extension screenshot in the last post.

### A default that isn't allowed

```powershell
Parameter Effect -AllowedValues Audit, Disabled -Default Deny
```

```text
Error BYL3021 (line 3)
Parameter 'Effect' has default "Deny", which is not one of its allowed values, ["Audit", "Disabled"].
```

### A default of the wrong type, and an empty allowed list

```powershell
Parameter Locations -Type Array -AllowedValues @() -Default uksouth
```

```text
Error BYL3027 (line 3)
Parameter 'Locations' is of type Array, but its default "uksouth" is not.

Warning BYL3035 (line 3)
Parameter 'Locations' has an empty -AllowedValues, which allows any value. Remove it, or list the values.
```

## Logic that can't be safely inverted

Bylaw has you describe the *compliant* state, and works out the violation logic that Azure Policy expects for you. Some conditions can't be turned around safely, and rather than guess, Bylaw stops and tells you how to write it instead.

### Array fields outside Each

```powershell
Resource 'Microsoft.Storage/storageAccounts' {
    Require 'No IP rule allows access' {
        Field networkAcls.ipRules[*].action | Must -Not -Be 'Allow'
    }
}
```

```text
Error BYL2005 (line 4)
Field 'networkAcls.ipRules[*].action' uses [*] outside Each. Azure evaluates a [*] field condition for every element,
so it can't be inverted safely. Wrap it in Each, e.g. Each networkAcls.ipRules[*] { Field action | Must ... }, or
count the elements: Count networkAcls.ipRules[*] -Where { Field action | Must ... } | Must -BeGreaterThan 0
(ADR-0032).
```

`[*]` conditions in Azure Policy are notoriously hard to get right, because a condition on `[*]` is true only when it holds for *every* element. Negating one by hand is a common source of bugs. The error even gives you the two ways to rewrite it.

### A short field name with no resource type

```powershell
Resource * {
    Require 'TLS 1.2' {
        Field minimumTlsVersion | Must -Be 'TLS1_2'
    }
}
```

```text
Error BYL2004 (line 4)
Field 'minimumTlsVersion' needs a full alias under Resource *, because there is no resource type to resolve it
against (e.g. 'Microsoft.Storage/storageAccounts/minimumTlsVersion').
```

### Copy and paste leftovers

```powershell
Resource 'Microsoft.Storage/storageAccounts' {
    Require 'TLS' { Field minimumTlsVersion | Must -Be 'TLS1_2' }
}
Resource 'Microsoft.Storage/storageAccounts' {
    Require 'TLS' { Field minimumTlsVersion | Must -Be 'TLS1_2' }
}
```

```text
Warning BYL3167 (line 6)
This Resource block is the same as the one at line 3, so it adds nothing to the rule. Remove it, or change what it
checks.
```

## Modify effects

`Modify` and `DeployIfNotExists` are the hardest effects to get right, because a mistake usually means remediation silently does nothing, or does the wrong thing.

### Forgetting the role

```powershell
Modify {
    Field minimumTlsVersion | AddOrReplace 'TLS1_2'
}
```

```text
Error BYL1032 (line 6)
Modify needs -Role: the role the assignment's managed identity needs to make the change, e.g.
Modify -Role 'Tag Contributor' { ... } (ADR-0022).
```

Bylaw takes a role name and turns it into the `roleDefinitionIds` that Azure needs, using a role snapshot that ships with the module, so you don't have to look up GUIDs.

### Fixing something the policy doesn't check

```powershell
Policy 'tags-require-owner' {
    Properties @{ DisplayName = 'Resources should have an Owner tag'; Category = 'Tags'; Version = '1.0.0'; Mode = 'Indexed' }

    Resource * {
        Require 'Has an owner' { Tag 'Owner' | Must -Exist }
    }

    Modify -Role 'Tag Contributor' {
        Tag 'Environment' | Add 'Unknown'
    }
}
```

```text
Warning BYL3070 (line 7)
Modify changes 'tags['Environment']', but no Require checks it, so a remediated resource still won't be compliant.
Add a Require for 'tags['Environment']'.
```

The policy checks for an `Owner` tag but remediates by adding an `Environment` tag. Remediation tasks would run, succeed, and leave every resource just as non-compliant as before.

### An effect parameter that allows Deny

```powershell
Parameter Effect -AllowedValues Modify, Audit, Deny, Disabled -Default Modify

Resource 'Microsoft.Storage/storageAccounts' {
    Require 'TLS' { Field minimumTlsVersion | Must -Be 'TLS1_2' }
}

Modify -Role 'Storage Account Contributor' -Effect (Param Effect) {
    Field minimumTlsVersion | AddOrReplace 'TLS1_2'
}
```

```text
Warning BYL3076 (line 3)
Effect parameter 'Effect' of a Modify policy allows 'Deny', which ignores the Modify details: an assignment that
chooses it denies every resource that matches the policy rule's if. Remove 'Deny' from -AllowedValues unless that is
intended.

Warning BYL3071 (line 7)
Modify changes 'Microsoft.Storage/storageAccounts/minimumTlsVersion', which isn't a tag, with no -ConflictEffect
(Azure defaults to deny). Azure recommends -ConflictEffect Audit when Modify changes aliases, so requests using API
versions where the property isn't modifiable aren't denied.
```

The second warning is a good example of Bylaw encoding Microsoft's guidance from the docs. Most people writing a `Modify` policy have never heard of `conflictEffect`, and wouldn't find out about it until a deployment was unexpectedly denied.

## Problems across the whole build

Some problems only show up when you look at all of your policies together. These are checked when you build or test a folder, rather than a single file.

### Duplicate names

Two files that define a policy with the same name would overwrite each other on deployment:

```text
Error BYL5020 (storage-https.bylaw.ps1, line 1)
Policy name 'storage-tls' is already used by the policy at C:\policies\storage-tls.bylaw.ps1:1. Policy and
initiative names must be unique across a build, ignoring case.
```

### An initiative member that doesn't exist

```powershell
Initiative 'storage-baseline' {
    Properties @{ DisplayName = 'Storage baseline'; Category = 'Storage'; Version = '1.0.0' }

    PolicyDefinition 'storage-tls' -ReferenceId 'tls'
    PolicyDefinition 'storage-https-only' -ReferenceId 'https'
}
```

```text
Error BYL3120 (line 4)
Initiative 'storage-baseline' includes policy 'storage-https-only', which isn't in this build. For a policy outside
the build, use PolicyDefinition -Id.
```

### A gap in your coverage

This is my favourite check, because it catches a mistake that's easy to make even when you know Azure Policy well:

```powershell
Policy 'network-deny-inbound-from-internet' {
    Properties @{ DisplayName = 'NSGs should not allow inbound traffic from the internet'; Category = 'Network'; Version = '1.0.0'; Mode = 'Indexed' }

    Resource 'Microsoft.Network/networkSecurityGroups' {
        Require 'No rule allows inbound traffic from the internet' {
            Each securityRules[*] -Where {
                Field direction | Must -Be 'Inbound'
                Field access | Must -Be 'Allow'
            } {
                Field sourceAddressPrefix | Must -Not -BeIn '*', 'Internet'
            }
        }
    }

    Effect Deny
}
```

```text
Warning BYL3145 (line 1)
Policy 'network-deny-inbound-from-internet' checks security rules through the security group's securityRules[*], but
a rule can also be created or changed on its own, as a Microsoft.Network/networkSecurityGroups/securityRules
resource, which Azure evaluates only against that type, and no policy in this build checks it. Add a policy for
Microsoft.Network/networkSecurityGroups/securityRules, as the network-deny-inbound-from-internet example does.
```

The policy looks correct, and it will deny a new NSG that contains an open rule. But anyone can add that same rule to an existing NSG with `az network nsg rule create`, and this policy will never see it, because Azure evaluates that request as a `securityRules` resource. There's a matching check (BYL3146) for App Service settings, which have the same problem.

Because these two checks depend on what *isn't* in the build, they're skipped when you test a single file with `-Partial` (which is what the VSCode extension does on save). They run in a full build, or with **Bylaw: Check Workspace**.

## Restricted mode

A `.bylaw.ps1` file is a PowerShell script, and building it runs it. That's powerful, as you can use loops or variables to generate several similar policies. But it also means you shouldn't build files you don't trust. `-Restricted` refuses to run anything that isn't Bylaw's keywords, literals, hashtables, arrays or variables assigned those:

```powershell
$types = 'Microsoft.Storage/storageAccounts', 'Microsoft.KeyVault/vaults'
foreach ($t in $types) {
    Policy "location-$($t.Split('/')[-1])" {
        # ...
    }
}
```

```text
Error BYL1068 (line 2)
Restricted mode doesn't allow a foreach loop, in: foreach ($t in $types) {. A restricted file uses only Bylaw's
keywords, literals, hashtables, arrays, and variables assigned those.
```

The file is checked without being run at all. If you accept policy contributions from outside your team, or have an AI agent writing policies, set `"restricted": true` in `bylaw.json` and it can't be turned off from the command line.

## When you really mean it: suppressing a diagnostic

Sometimes a warning is about something you've done on purpose. You can suppress it with a comment on the line above, but you have to give a reason:

```powershell
# bylaw-suppress BYL3029: Kept so existing assignments that set it still validate.
Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit
```

A suppression without a reason, or one that no longer suppresses anything, is itself reported. `Test-Bylaw -IncludeSuppressed` returns suppressed diagnostics too, with the reason, so you can audit what has been accepted and why. You can also suppress a code for the whole project via the `suppress` setting in `bylaw.json`.

## What it doesn't catch

A clean build means your policy is valid, not that it does what you meant. For example, Bylaw accepted both of these without comment:

```powershell
# TLS1.2 isn't a value Azure uses; it should be TLS1_2.
Field minimumTlsVersion | Must -Be 'TLS1.2'
```

```powershell
# No BlobStorage account can ever be StorageV2, so this policy can never find a violation.
When { Field kind | Must -Be 'BlobStorage' }
Require 'Kind' { Field kind | Must -Be 'StorageV2' }
```

That's what `Test-BylawCompliance` and the Pester assertions are for, which I covered in the [getting started post](/getting-started-with-bylaw-for-azure-policy/#testing-your-policies). A test with one compliant and one non-compliant resource would catch both of these straight away.

## Wrapping up

Every diagnostic has a code and a page on the documentation site explaining what it means and how to fix it. You'll find the full list under [Reference](https://bylaw.cloud/) on the docs site. If you're running Bylaw in a pipeline, I'd recommend:

```powershell
Build-Bylaw ./policies -OutputPath ./definitions -WarningsAsErrors
Invoke-Pester ./policies
```

on every pull request. Between them, these catch the policies that are invalid and the ones that are valid but wrong, before either reaches Azure.

If you come across a mistake that Bylaw doesn't catch but you think it should, please [raise an issue on GitHub](https://github.com/markwragg/PowerShell-Bylaw/issues).

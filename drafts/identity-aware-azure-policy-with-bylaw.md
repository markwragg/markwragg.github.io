---
title: >
  Writing identity-aware Azure Policy with Bylaw
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/bylaw-banner-dark.jpg"
  overlay_filter: 0.3
  teaser: "/content/images/2026/bylaw-banner-dark.jpg"
date: '2026-12-19 09:00:00'
tags:
- powershell
- pester
- azure
- azure-policy
- bylaw
---

In November, Microsoft's Azure Governance team published [Who, not just what: Identity-aware Azure Policy for real-time governance](https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/who-not-just-what-identity-aware-azure-policy-for-real-time-governance/4570015). It describes how Azure Policy rules can now look at *who* is making a request, not just at the resource being requested. You can stop people deleting production databases by hand while still letting your pipeline do it, require step-up authentication before someone creates a role assignment, or only allow deployments that come from approved tooling.

It's a powerful capability, but the syntax is fiddly. In this post I'll take the examples from Microsoft's article and write them with [Bylaw](https://bylaw.cloud/), my PowerShell DSL for authoring Azure Policy. Bylaw already supports identity-aware policy, and it can check the parts of these rules that are easy to get wrong before you deploy them. If you haven't used Bylaw before, my [getting started post](/getting-started-with-bylaw-for-azure-policy/) covers installing it. The examples here use Bylaw 1.2.0.

## How identity-aware policy works

A policy rule can call a function named `requestContext()`. Its `identity` property holds the claims from the caller's access token. You read a claim with `tryGet()`, like this:

```json
"value": "[tryGet(requestContext().identity, 'idtyp')]"
```

Microsoft's article covers four claims:

- `idtyp`: whether the caller is a `user` or an `app`.
- `appid`: the ID of the client application making the request, such as the Azure portal, the Azure CLI or your pipeline's service principal.
- `acrs`: the authentication contexts the caller has satisfied, such as one that requires MFA. This is a comma-separated list, so you need `split()` to test it.
- `http://schemas.microsoft.com/identity/claims/objectidentifier`: the object ID of the user or service principal.

There are some rules you need to know about. Azure accepts these conditions only with certain effects. It evaluates them only when a request is made, so a compliance scan can't use them. The claim names are case sensitive. And a token won't always contain every claim, so the rule has to decide what happens when a claim is missing. None of this is checked when you write the JSON, and some of it isn't checked until a real request arrives.

## The Caller keyword

In Bylaw, you read a claim with the `Caller` keyword and test it with `Must`, the same way you test a resource's field:

```powershell
Caller Type | Must -Be 'user'
```

`Caller` gives friendly names to the claims, so you don't need to remember the exact claim names:

| Bylaw | Claim |
|---|---|
| `Caller Type` | `idtyp` |
| `Caller AppId` | `appid` |
| `Caller ObjectId` | `http://schemas.microsoft.com/identity/claims/objectidentifier` |
| `Caller Issuer` | `iss` |
| `Caller AuthContext` | `acrs` (a list) |
| `Caller AuthMethods` | `http://schemas.microsoft.com/claims/authnmethodsreferences` (a list) |
| `Caller ManagedIdentity` | `xms_mirid` |
| `Caller IpAddress` | `requestContext().clientIpAddress` |

You can read any other claim with `Caller -Claim 'name'`.

Now let's go through Microsoft's examples.

## Example 1: Block manual deletion of SQL servers

The first example stops people deleting SQL servers by hand, while still letting automation delete them. It uses the `DenyAction` effect, which blocks delete requests (and only delete requests, for now). Here it is in Bylaw:

```powershell
Policy 'sql-block-manual-delete' {

    Properties @{
        DisplayName = 'Block manual deletion of SQL servers'
        Description = 'Stops people deleting SQL servers by hand. Deletions must come from automation.'
        Category    = 'SQL'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Resource 'Microsoft.Sql/servers' {

        When {
            Caller Type | Must -Be 'user'
        }
    }

    DenyAction Delete
}
```

`When` decides which requests the policy applies to: here, those made by a user. `DenyAction Delete` then blocks the delete. This compiles to:

```json
"policyRule": {
  "if": {
    "allOf": [
      {
        "field": "type",
        "equals": "Microsoft.Sql/servers"
      },
      {
        "value": "[contains(requestContext().identity, 'idtyp')]",
        "equals": true
      },
      {
        "value": "[tryGet(requestContext().identity, 'idtyp')]",
        "equals": "user"
      }
    ]
  },
  "then": {
    "effect": "DenyAction",
    "details": {
      "actionNames": [
        "delete"
      ]
    }
  }
}
```

Notice the `contains()` condition. Bylaw adds one of these for every claim it tests, so that what happens when a claim is missing is explicit, rather than depending on how `tryGet()` and the operator handle a null. In a `When`, a request without the claim isn't covered by the policy. In a `Require`, which we'll see next, a request without the claim is a violation. Bylaw fails closed by default.

## Example 2: Require step-up authentication for role assignments

The second example denies role assignments unless the caller has satisfied a Conditional Access authentication context, such as one that requires MFA. Microsoft's example uses the context `p1`. Yours will depend on how your tenant's Conditional Access is set up.

```powershell
Policy 'role-assignment-require-mfa' {

    Properties @{
        DisplayName = 'Role assignments require step-up authentication'
        Description = 'Denies role assignments unless the caller satisfied the p1 authentication context.'
        Category    = 'Authorization'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource 'Microsoft.Authorization/roleAssignments' {

        Require 'Caller completed step-up authentication' {
            Caller AuthContext | Must -ContainText 'p1'
        }
    }

    Effect (Param Effect)
}
```

Because `acrs` is a list, Bylaw splits it and tests it for an exact member:

```json
"anyOf": [
  {
    "value": "[contains(requestContext().identity, 'acrs')]",
    "equals": false
  },
  {
    "value": "[contains(split(tryGet(requestContext().identity, 'acrs'), ','), 'p1')]",
    "equals": false
  }
]
```

This means a caller with `acrs` of `p1` or `c2,p1` complies, but one with only `p10` doesn't, and neither does a caller whose token has no `acrs` claim at all.

I've also made the effect a parameter that defaults to `Audit`. Microsoft's article recommends rolling these policies out gradually, auditing first, and a parameterised effect lets you do that without changing the definition.

## Example 3: Only allow approved deployment tools

The third example only allows requests from an approved list of client applications, such as your pipeline's service principal:

```powershell
Policy 'allowed-deployment-tools' {

    Properties @{
        DisplayName = 'Only approved tools can deploy resources'
        Description = 'Denies requests made by any client application that is not on the approved list.'
        Category    = 'General'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter AllowedClientAppIds -Type Array -DisplayName 'Allowed client app IDs' -Description 'The application IDs of the tools that may deploy resources.'
    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource * {

        Require 'Request comes from an approved tool' {
            Caller AppId | Must -BeIn (Param AllowedClientAppIds)
        }
    }

    Effect (Param Effect)
}
```

This reads exactly as you'd describe it: the request must come from an approved tool. If you want requests without an `appid` claim to be allowed, add `-IfPresent` to the `Must`. Without it, they're denied.

## Example 4: Layering identity and resource conditions

This is where Bylaw really helps. Microsoft's fourth example combines an identity condition with a resource condition: a public IP address must be Standard SKU *and* be deployed by an approved tool. In JSON you have to invert that yourself, into "deny if it's not Standard SKU *or* it isn't from an approved tool", and put it in an `anyOf` inside an `allOf`.

In Bylaw, you describe the compliant resource as two separate requirements:

```powershell
Policy 'public-ip-tooling-and-sku' {

    Properties @{
        DisplayName = 'Public IPs must be Standard SKU and deployed by approved tools'
        Description = 'Denies public IP addresses that are not Standard SKU or not deployed by an approved tool.'
        Category    = 'Network'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter AllowedClientAppIds -Type Array -DisplayName 'Allowed client app IDs' -Description 'The application IDs of the tools that may deploy public IPs.'
    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource 'Microsoft.Network/publicIPAddresses' {

        Require 'Deployed by an approved tool' {
            Caller AppId | Must -BeIn (Param AllowedClientAppIds)
        }

        Require 'Standard SKU' {
            Field sku.name | Must -Be 'Standard'
        }
    }

    Effect (Param Effect)
}
```

Bylaw writes the inverted logic for you:

<details markdown="1">
<summary>The compiled policy rule</summary>

```json
"policyRule": {
  "if": {
    "allOf": [
      {
        "field": "type",
        "equals": "Microsoft.Network/publicIPAddresses"
      },
      {
        "anyOf": [
          {
            "value": "[contains(requestContext().identity, 'appid')]",
            "equals": false
          },
          {
            "value": "[tryGet(requestContext().identity, 'appid')]",
            "notIn": "[parameters('allowedClientAppIds')]"
          },
          {
            "field": "Microsoft.Network/publicIPAddresses/sku.name",
            "notEquals": "Standard"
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

</details>

Adding a third requirement later is one more `Require` block, rather than finding the right place in the nested JSON.

## Bonus: Filtering by IP address

Microsoft's article mentions that policies can now also block requests from disallowed IP addresses, but doesn't show the syntax. In Bylaw, it's `Caller IpAddress` with `Must -BeInRange`. This policy only allows changes to SQL servers from the office network:

```powershell
Policy 'sql-deny-outside-office' {

    Properties @{
        DisplayName = 'SQL servers can only be changed from the office network'
        Description = 'Denies changes to SQL servers from IP addresses outside the office range.'
        Category    = 'SQL'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Resource 'Microsoft.Sql/servers' {

        Require 'Request comes from the office network' {
            Caller IpAddress | Must -BeInRange '203.0.113.0/24'
        }
    }

    Effect Deny
}
```

This compiles to Azure's `ipRangeContains()` function. That function fails if the range and the address are different IP families (an IPv4 range and an IPv6 address, say), so Bylaw also adds a check of the address's family before it:

```json
"anyOf": [
  {
    "value": "[contains(requestContext().clientIpAddress, ':')]",
    "equals": true
  },
  {
    "value": "[ipRangeContains('203.0.113.0/24', requestContext().clientIpAddress)]",
    "equals": false
  }
]
```

A request from an IPv6 address is outside an IPv4-only range, so it's denied. If you have IPv6 ranges too, list them alongside the IPv4 ones in `-BeInRange`. IP filtering is in preview, and Azure accepts it only with the `Deny`, `DenyAction` and `AuditAction` effects.

## What Bylaw catches

Identity-aware policy has rules that Azure enforces when you create the definition, and some it doesn't enforce at all. Bylaw checks them when you build, offline.

When you build one of these policies, Bylaw tells you that a compliance scan won't evaluate it. This is an information message rather than an error, so you'll only see it if you add `-InformationAction Continue`, but it's easy to be surprised by:

![Build-Bylaw reporting that a compliance scan won't evaluate an identity-aware policy](/content/images/2026/bylaw-identity-caller-info.png){: .align-center}

If you assume a service principal's `idtyp` is `servicePrincipal`, your policy will never match anything. Azure would accept it without complaint. Bylaw warns you:

![Build-Bylaw warning that a Caller Type of servicePrincipal would never match](/content/images/2026/bylaw-identity-caller-type.png){: .align-center}

If you read a claim yourself with `-Claim` and get its casing wrong, Azure will reject the definition. Bylaw knows the claim names Azure accepts:

![Build-Bylaw warning that Azure would reject the claim name appId](/content/images/2026/bylaw-identity-claim-name.png){: .align-center}

And if you try to use an identity condition with an effect that doesn't support it, such as `Modify` to tag resources that were created by hand, Bylaw stops the build:

![Build-Bylaw failing because Modify can't be used with an identity condition](/content/images/2026/bylaw-identity-modify-effect.png){: .align-center}

There's a similar check for an effect parameter, which fails the build if any of its allowed values would be rejected.

## Testing who makes the request

Because Azure only evaluates these policies when a request is made, the only way to test them in Azure is to make requests as different identities and see what happens. That's slow and awkward, particularly for conditions such as step-up authentication.

`Test-BylawCompliance` can test them offline. Its `-RequestContext` parameter takes the request: the caller's claims under `identity`, and the address under `clientIpAddress`. Here's the public IP policy, tested with a request from the pipeline and one from the Azure portal:

```powershell
$policy = Build-Bylaw ./policies/public-ip-tooling-and-sku.bylaw.ps1 -PassThru
$params = @{ AllowedClientAppIds = @('11111111-1111-1111-1111-111111111111') }

$standard = @{ type = 'Microsoft.Network/publicIPAddresses'; name = 'pip-standard'; sku = @{ name = 'Standard' } }
$basic    = @{ type = 'Microsoft.Network/publicIPAddresses'; name = 'pip-basic';    sku = @{ name = 'Basic' } }

$pipeline = @{ identity = @{ idtyp = 'app';  appid = '11111111-1111-1111-1111-111111111111' } }
$portal   = @{ identity = @{ idtyp = 'user'; appid = 'c44b4083-3bb0-49c1-b47d-974e53cbdf3c' } }

$standard, $basic | Test-BylawCompliance -Policy $policy -Parameters $params -RequestContext $pipeline | Format-Table Resource, Result, Reason
$standard | Test-BylawCompliance -Policy $policy -Parameters $params -RequestContext $portal | Format-Table Resource, Result, Reason
```

![Test-BylawCompliance showing the results for a request from the pipeline and one from the portal](/content/images/2026/bylaw-identity-test-compliance.png){: .align-center}

The pipeline can create a Standard public IP but not a Basic one, and nobody can create one from the portal. If you leave out `-RequestContext`, the result is `Inconclusive` and the reason says the policy needs it, so you can't accidentally test an identity-aware policy without a caller.

`New-BylawTest` understands this too. For an identity-aware policy, the Pester tests it generates include a `New-RequestContext` function and pass `-RequestContext` to each assertion. After renaming the tests and using real values, and adding a test for a token without an `appid` claim, I had this:

```powershell
BeforeAll {
    Import-Module Bylaw -Force

    $script:Policy = Build-Bylaw (Join-Path $PSScriptRoot 'public-ip-tooling-and-sku.bylaw.ps1') -PassThru
}

Describe 'Public IPs must be Standard SKU and deployed by approved tools' {
    BeforeAll {
        $script:PipelineAppId = '11111111-1111-1111-1111-111111111111'
        $script:Parameters = @{ allowedClientAppIds = @($PipelineAppId) }

        function script:New-PublicIPAddress {
            @{
                type     = 'Microsoft.Network/publicIPAddresses'
                name     = 'pip-example'
                location = 'uksouth'
                sku      = @{ name = 'Standard' }
            }
        }

        function script:New-RequestContext {
            # A request from the deployment pipeline's service principal.
            @{ identity = @{ idtyp = 'app'; appid = $PipelineAppId } }
        }
    }

    It 'allows a Standard public IP deployed by the pipeline' {
        New-PublicIPAddress | Should -BeCompliantWith $Policy -Parameters $Parameters -RequestContext (New-RequestContext)
    }

    It 'denies a public IP created in the Azure portal' {
        $request = @{ identity = @{ idtyp = 'user'; appid = 'c44b4083-3bb0-49c1-b47d-974e53cbdf3c' } }
        New-PublicIPAddress | Should -ViolatePolicy $Policy -Parameters $Parameters -RequestContext $request
    }

    It 'denies a request whose token has no appid claim' {
        $request = @{ identity = @{ idtyp = 'user' } }
        New-PublicIPAddress | Should -ViolatePolicy $Policy -Parameters $Parameters -RequestContext $request
    }

    It 'denies a Basic public IP, even from the pipeline' {
        $resource = New-PublicIPAddress
        $resource.sku.name = 'Basic'
        $resource | Should -ViolatePolicy $Policy -Parameters $Parameters -RequestContext (New-RequestContext)
    }

    It 'doesn''t apply to a storage account' {
        @{ type = 'Microsoft.Storage/storageAccounts'; name = 'stexample' } | Should -NotApplyTo $Policy -Parameters $Parameters -RequestContext (New-RequestContext)
    }
}
```

Run them with `Invoke-Pester`:

![Invoke-Pester running the identity-aware policy tests, all passing](/content/images/2026/bylaw-identity-pester.png){: .align-center}

These tests describe who is and isn't allowed to do what, and they run in seconds on every pull request.

## Rolling it out

Microsoft's article spends a good deal of time on rolling these policies out safely: assigning them to a few regions first with resource selectors, overriding the effect to `Audit` before switching it to `Deny`, and using identity-based exemptions to let an incident response group bypass a policy temporarily. These are all features of policy *assignments* and *exemptions* rather than definitions. Bylaw builds definitions and initiatives, and leaves assignments to whatever deployment tool you already use, so you'd follow Microsoft's guidance there unchanged.

What Bylaw does give you is a definition you can trust before you start that rollout. You also still need to check the values themselves: the authentication contexts your Conditional Access policies set and the application IDs of your tools are specific to your tenant, and Bylaw can't know whether `p1` means MFA in your environment.

## Summary

Identity-aware Azure Policy lets you govern who makes a change, not just what the change is. Bylaw lets you write those rules as plainly as you'd describe them, handles missing claims and the inverted logic for you, catches mistakes that Azure would either reject or silently accept, and lets you test the policies against different callers without making a single request to Azure.

The [Bylaw documentation](https://bylaw.cloud/) has the full reference for `Caller`, and Microsoft's [guide to request context identity](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/using-request-context-identity) explains the underlying feature. If you try it, I'd love to hear how you get on.

---
title: >
  10 Azure Policies to reduce the risk and impact of a cyber attack, written in Bylaw
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/bylaw-banner-10-policies.jpg"
  overlay_filter: 0.3
  teaser: "/content/images/2026/bylaw-banner-10-policies.jpg"
tags:
- powershell
- azure
- azure-policy
- bylaw
- security
---

Azure Policy is one of the most effective security controls you have in Azure, because it applies to everything: every portal click, every pipeline and every script, whoever runs it. In this post I want to go through the 10 policies I'd put in place first to make an Azure estate harder to attack, and to limit the damage if an attacker gets in anyway. For each one I'll explain why it matters and show how to write it in [Bylaw](https://bylaw.cloud/).

If you haven't come across Bylaw before, it's a PowerShell DSL for authoring Azure Policy that I've been building. You describe what a *compliant* resource looks like, and Bylaw compiles that to the Azure Policy JSON. My [getting started post](/getting-started-with-bylaw-for-azure-policy/) covers installing it and the basics.

> Microsoft provides built-in policies for most of these, and you can use those instead, or start from them via the [Policy Gallery](https://bylaw.cloud/gallery/). Writing your own means you can combine related checks into one policy, choose your own defaults and test the behaviour locally before you deploy. Every policy in this post builds cleanly with `Build-Bylaw -Restricted -WarningsAsErrors` and has been checked against example resources with `Test-BylawCompliance`.

I've ordered the list roughly along the path an attack takes: first, the policies that close the ways in; then those that limit what a stolen credential is worth; then the ones that make sure you can see an attack happening; and finally the ones that make sure you can recover from it.

## Reducing the attack surface

### 1. Don't expose management ports to the internet

RDP and SSH exposed to the internet are still one of the most common ways in for attackers, through brute-forced or reused passwords and through vulnerabilities in the services themselves. There's rarely a good reason for them to be open: [Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview), a VPN or just-in-time VM access all do the job without leaving the door open.

This policy denies any network security group rule that allows ports 22 or 3389 (or every port) inbound from anywhere. The ports are a parameter, so you can add others, such as WinRM on 5985 and 5986, or database ports like 1433.

```powershell
Policy 'network-deny-management-ports-from-internet' {

    Properties @{
        DisplayName = 'Management ports should not be open to the internet'
        Description = 'Denies network security groups with rules that allow RDP, SSH or any port inbound from the internet.'
        Category    = 'Network'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny
    Parameter BlockedPorts -Type Array -Default '22', '3389', '*' -DisplayName 'Blocked ports'

    Resource 'Microsoft.Network/networkSecurityGroups' {
        Require 'No rule opens a management port to the internet' {
            Each securityRules[*] -Where {
                Field direction | Must -Be 'Inbound'
                Field access | Must -Be 'Allow'
                Field sourceAddressPrefix | Must -BeIn '*', 'Internet', '0.0.0.0/0'
            } {
                Field destinationPortRange | Must -Not -BeIn (Param BlockedPorts)
                Each destinationPortRanges[*] {
                    Element | Must -Not -BeIn (Param BlockedPorts)
                }
            }
        }
    }

    Effect (Param Effect)
}

Policy 'network-deny-management-ports-from-internet-rules' {

    Properties @{
        DisplayName = 'Security rules should not open management ports to the internet'
        Description = 'Denies security rules, created on their own, that allow RDP, SSH or any port inbound from the internet.'
        Category    = 'Network'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny
    Parameter BlockedPorts -Type Array -Default '22', '3389', '*' -DisplayName 'Blocked ports'

    Resource 'Microsoft.Network/networkSecurityGroups/securityRules' {
        When {
            Field direction | Must -Be 'Inbound'
            Field access | Must -Be 'Allow'
            Field sourceAddressPrefix | Must -BeIn '*', 'Internet', '0.0.0.0/0'
        }
        Require 'The rule does not open a management port' {
            Field destinationPortRange | Must -Not -BeIn (Param BlockedPorts) -IfPresent
            Each destinationPortRanges[*] {
                Element | Must -Not -BeIn (Param BlockedPorts)
            }
        }
    }

    Effect (Param Effect)
}
```

There are two policies in this file because security rules can be created as resources in their own right, as well as inside the network security group. Azure evaluates each against its own type, so a policy on the security group alone wouldn't see a rule created on its own. This is easy to miss when writing the JSON by hand, but Bylaw knows about it and warns you (BYL3145) if you only write the first policy.

`Each securityRules[*] -Where { } { }` reads as "for every rule that is an inbound allow from the internet, the destination port must not be one of the blocked ports". The destination can be a single port in `destinationPortRange`, or a list in `destinationPortRanges`, so the policy checks both.

> One limitation to be aware of: this compares port values exactly, so a range such as `3000-4000` that *contains* 3389 isn't caught. Microsoft's built-in policy [Management ports should be closed on your virtual machines](https://www.azadvertizer.net/azpolicyadvertizer/22730e10-96f6-4aac-ad84-9383d35b5917.html) audits the effective rules on each VM instead, and is worth assigning alongside this one.

### 2. Don't put public IP addresses on virtual machines

Even with a tight network security group, a public IP on a VM's network interface is one misconfigured rule away from exposure. Better to make the private network the only way to reach a VM, and put anything that needs to be public behind a load balancer, application gateway or firewall.

```powershell
Policy 'network-deny-nic-public-ip' {

    Properties @{
        DisplayName = 'Network interfaces should not have public IP addresses'
        Description = 'Denies network interfaces with a public IP address, so virtual machines are reached through Bastion, a firewall or a load balancer instead.'
        Category    = 'Network'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny

    Resource 'Microsoft.Network/networkInterfaces' {
        Require 'No IP configuration has a public IP address' {
            Count ipconfigurations[*] -Where {
                Field publicIpAddress.id | Must -Exist
            } | Must -Be 0
        }
    }

    Effect (Param Effect)
}
```

This uses `Count` to say that the number of IP configurations with a public IP address must be 0. You'll likely need an exemption for network virtual appliances and the like, which is better than leaving the policy off.

### 3. Don't let storage accounts be publicly accessible

Storage accounts with anonymous blob access, or that accept connections from any network, are behind a steady stream of data leaks. This policy requires two things: anonymous blob access is turned off, and the account either has public network access disabled, or a firewall that denies by default.

```powershell
Policy 'storage-deny-public-access' {

    Properties @{
        DisplayName = 'Storage accounts should not be publicly accessible'
        Description = 'Denies storage accounts that allow anonymous blob access, or that are reachable from every network.'
        Category    = 'Storage'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny

    Resource 'Microsoft.Storage/storageAccounts' {
        Require 'Anonymous blob access is disabled' {
            Field allowBlobPublicAccess | Must -Be $false
        }
        Require 'Not open to every network' {
            AnyOf {
                Field publicNetworkAccess | Must -Be 'Disabled'
                Field networkAcls.defaultAction | Must -Be 'Deny'
            }
        }
    }

    Effect (Param Effect)
}
```

`AnyOf` gives the alternatives, so an account that uses private endpoints or a firewall allow list both comply. Note that `allowBlobPublicAccess` has no `-IfPresent`. Older storage accounts that don't have the property set at all are non-compliant, which is what we want, as for those accounts the setting defaulted to allowed.

## Limiting what a stolen credential is worth

### 4. Use Microsoft Entra ID for authentication, not keys and local accounts

Access keys, connection strings and local admin accounts are the credentials that end up in source control, config files, and pipeline logs, which is exactly where attackers look. They don't expire, they aren't covered by Conditional Access or MFA, and they don't tell you *who* used them. Turning them off forces everything through Entra ID and managed identities.

This is a good example of where writing your own policy pays off. Rather than four separate policies, one policy can cover several resource types, with a `Resource` block for each:

```powershell
Policy 'general-deny-local-authentication' {

    Properties @{
        DisplayName = 'Services should use Microsoft Entra ID authentication only'
        Description = 'Denies storage accounts, Cosmos DB accounts, Service Bus namespaces and container registries that allow access keys or local admin accounts.'
        Category    = 'Security'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource 'Microsoft.Storage/storageAccounts' {
        Require 'Shared key access is disabled' {
            Field allowSharedKeyAccess | Must -Be $false
        }
    }

    Resource 'Microsoft.DocumentDB/databaseAccounts' {
        Require 'Local authentication is disabled' {
            Field disableLocalAuth | Must -Be $true
        }
    }

    Resource 'Microsoft.ServiceBus/namespaces' {
        Require 'Local authentication is disabled' {
            Field disableLocalAuth | Must -Be $true
        }
    }

    Resource 'Microsoft.ContainerRegistry/registries' {
        Require 'The admin user is disabled' {
            Field adminUserEnabled | Must -Be $false
        }
    }

    Effect (Param Effect)
}
```

The default effect here is `Audit` rather than `Deny`, because turning off shared keys breaks anything that still uses them. Use the compliance results to find those, move them on to managed identities, and then switch the effect to `Deny`. You can extend the same pattern to Event Hubs, Azure AI services, Azure SQL (Entra ID-only authentication) and so on: `Get-BylawAlias '<type>' -Name '*localauth*'` will tell you what each type calls the property.

### 5. Only accept encrypted connections, using TLS 1.2 or later

Unencrypted HTTP and old versions of TLS expose credentials and data to anyone who can see the traffic. This policy covers storage accounts, App Service and Azure SQL:

```powershell
Policy 'general-require-tls' {

    Properties @{
        DisplayName = 'Services should only accept encrypted connections using TLS 1.2 or later'
        Description = 'Denies storage accounts, web apps and SQL servers that accept unencrypted traffic or TLS versions older than 1.2.'
        Category    = 'Security'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny

    Resource 'Microsoft.Storage/storageAccounts' {
        Require 'Only HTTPS traffic' {
            Field supportsHttpsTrafficOnly | Must -Be $true
        }
        Require 'TLS 1.2 or later' {
            Field minimumTlsVersion | Must -BeIn 'TLS1_2', 'TLS1_3'
        }
    }

    Resource 'Microsoft.Web/sites' {
        Require 'Only HTTPS traffic' {
            Field httpsOnly | Must -Be $true
        }
        Require 'TLS 1.2 or later, when the setting is given' {
            Field siteConfig.minTlsVersion | Must -BeIn '1.2', '1.3' -IfPresent
        }
    }

    # The TLS version can also be set through the site's config resource.
    Resource 'Microsoft.Web/sites/config' {
        Require 'TLS 1.2 or later' {
            Field minTlsVersion | Must -BeIn '1.2', '1.3' -IfPresent
        }
    }

    Resource 'Microsoft.Sql/servers' {
        Require 'TLS 1.2 or later' {
            Field minimalTlsVersion | Must -BeIn '1.2', '1.3'
        }
    }

    Effect (Param Effect)
}
```

When I first wrote this, I only checked `siteConfig.minTlsVersion` on the web app, and Bylaw stopped the build with a warning (BYL3146): the TLS version can also be changed through the separate `Microsoft.Web/sites/config` resource, which Azure evaluates as its own type, so a policy on the site alone can be bypassed. Adding the second `Resource` block fixes that. Because `sites/config` doesn't have a location or tags, the policy's mode also needs to be `All` rather than `Indexed`, otherwise Azure won't evaluate it at all.

### 6. Make Key Vaults recoverable, and control access with RBAC

Key Vaults hold the keys to everything else, so they're a target both for theft and for destruction. An attacker (or a ransomware operator) who can delete and purge a vault can take down every service that depends on its secrets, and, if it holds customer-managed encryption keys, make your data unreadable. Purge protection makes a deleted vault recoverable for its retention period, no matter who deleted it.

Requiring Azure RBAC rather than access policies means access to the vault's contents is governed the same way as the rest of Azure, with Privileged Identity Management and Conditional Access, and that someone with Contributor on the vault can't grant themselves access to its secrets.

```powershell
Policy 'key-vault-require-recoverability' {

    Properties @{
        DisplayName = 'Key vaults should have purge protection and use RBAC'
        Description = 'Denies key vaults that could be permanently deleted, or that use access policies instead of Azure RBAC.'
        Category    = 'Key Vault'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny

    Resource 'Microsoft.KeyVault/vaults' {
        When {
            Field createMode | Must -Not -Be 'recover'
        }
        Require 'Soft delete is not turned off' {
            Field enableSoftDelete | Must -Not -Be $false -IfPresent
        }
        Require 'Purge protection is enabled' {
            Field enablePurgeProtection | Must -Be $true
        }
        Require 'Access is controlled with Azure RBAC' {
            Field enableRbacAuthorization | Must -Be $true
        }
    }

    Effect (Param Effect)
}
```

`When` excludes vaults being recovered from a soft delete, and `-IfPresent` on `enableSoftDelete` lets newer vaults that don't set it comply, since soft delete is now always on and can't be disabled.

## Seeing an attack happen

### 7. Send audit logs to a Log Analytics workspace

You can't investigate what you didn't log. Diagnostic settings aren't enabled by default for most resources, so this is a policy that should *fix* the problem rather than just report it, using `DeployIfNotExists`. Here's one for Key Vault's audit logs, which record every access to a secret, key or certificate:

```powershell
Policy 'key-vault-deploy-diagnostics' {

    Properties @{
        DisplayName = 'Key vaults should send audit logs to a Log Analytics workspace'
        Description = 'Deploys a diagnostic setting to key vaults that do not send their audit logs to the given workspace.'
        Category    = 'Key Vault'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues DeployIfNotExists, AuditIfNotExists, Disabled -Default DeployIfNotExists
    Parameter WorkspaceId -Type String -DisplayName 'Log Analytics workspace ID'

    Resource 'Microsoft.KeyVault/vaults'

    DeployIfNotExists 'Microsoft.Insights/diagnosticSettings' -Role 'Log Analytics Contributor', 'Monitoring Contributor' -Effect (Param Effect) {
        Require 'A diagnostic setting sends audit logs to the workspace' {
            Field workspaceId | Must -Be (Param WorkspaceId)
        }

        Deployment -Template ([ordered]@{
                '$schema'      = 'https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#'
                contentVersion = '1.0.0.0'
                parameters     = [ordered]@{
                    vaultName   = @{ type = 'string' }
                    workspaceId = @{ type = 'string' }
                }
                resources      = @(
                    [ordered]@{
                        type       = 'Microsoft.KeyVault/vaults/providers/diagnosticSettings'
                        apiVersion = '2021-05-01-preview'
                        name       = "[concat(parameters('vaultName'), '/Microsoft.Insights/send-to-workspace')]"
                        properties = [ordered]@{
                            workspaceId = "[parameters('workspaceId')]"
                            logs        = @(@{ categoryGroup = 'audit'; enabled = $true })
                        }
                    }
                )
            }) -Parameters ([ordered]@{
                vaultName   = Arm "[field('name')]"
                workspaceId = Param WorkspaceId
            })
    }
}
```

The `Require` inside `DeployIfNotExists` describes the related resource that makes the vault compliant: a diagnostic setting that sends to our workspace. If there isn't one, Azure deploys the template. Bylaw checks the `-Parameters` against the template's parameters when it builds, and works out the role assignments the remediation identity needs from the role names.

You'd want one of these per resource type that matters to you. Alternatively, Microsoft's built-in initiatives for [diagnostic settings to Log Analytics using category groups](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostics-settings-policies-deployifnotexists) cover most resource types, and are a reasonable place to start. Don't forget the subscription's Activity Log too, which records every control plane change, including changes to policy.

### 8. Turn on Microsoft Defender for Cloud

Logs tell you what happened. Defender for Cloud's workload protection plans are what tell you something is happening: malware on a VM, suspicious sign-ins to a storage account, an unusual process on a container. This policy audits subscriptions that don't have the Defender for Servers plan enabled:

```powershell
Policy 'security-audit-defender-for-servers' {

    Properties @{
        DisplayName = 'Microsoft Defender for Servers should be enabled'
        Description = 'Audits subscriptions that do not have the Defender for Servers plan enabled.'
        Category    = 'Security Center'
        Version     = '1.0.0'
        Mode        = 'All'
    }

    Parameter Effect -AllowedValues AuditIfNotExists, Disabled -Default AuditIfNotExists

    Resource 'Microsoft.Resources/subscriptions'

    AuditIfNotExists 'Microsoft.Security/pricings' -Name 'VirtualMachines' -ExistenceScope Subscription -Effect (Param Effect) {
        Require 'The Defender for Servers plan is on the Standard tier' {
            Field pricingTier | Must -Be 'Standard'
        }
    }
}
```

This evaluates the subscription itself, and `AuditIfNotExists` looks for the `VirtualMachines` pricing resource at subscription scope. Copy it for the other plans you use, such as `StorageAccounts`, `KeyVaults`, `SqlServers` or `Containers`. Defender for Cloud also has built-in `DeployIfNotExists` policies to enable each plan, if you'd rather enforce than audit.

## Recovering from an attack

### 9. Make backups immutable

Ransomware operators know that backups are what stops you paying, so deleting or encrypting them is one of the first things they do once they have access. A Recovery Services vault with locked immutability won't let anyone, including an attacker with Owner rights, reduce the retention of backups or delete recovery points before they expire, and soft delete set to "always on" can't be turned off.

```powershell
Policy 'backup-require-immutable-vaults' {

    Properties @{
        DisplayName = 'Backup vaults should be immutable and have soft delete always on'
        Description = 'Audits or denies Recovery Services vaults whose backups an attacker could delete or alter.'
        Category    = 'Backup'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit

    Resource 'Microsoft.RecoveryServices/vaults' {
        Require 'Immutability is locked' {
            Field securitySettings.immutabilitySettings.state | Must -Be 'Locked'
        }
        Require 'Soft delete is always on' {
            Field securitySettings.softDeleteSettings.softDeleteState | Must -Be 'AlwaysON'
        }
    }

    Effect (Param Effect)
}
```

> Locked immutability can't be undone, so this is one where you should plan your retention settings before you switch the effect to `Deny`. The same settings exist on Backup vaults (`Microsoft.DataProtection/backupVaults`), which you can add as a second `Resource` block.

### 10. Prevent the deletion of your logs and backups

Policies 7 to 9 are only useful if an attacker can't delete the workspace or vault outright. Resource locks help, but anyone with Owner rights can remove a lock. A `DenyAction` policy blocks the delete itself:

```powershell
Policy 'security-deny-delete-of-recovery-resources' {

    Properties @{
        DisplayName = 'Log Analytics workspaces and backup vaults should not be deleted'
        Description = 'Blocks deleting the workspaces and vaults that you need to investigate and recover from an attack, and the resource groups that hold them.'
        Category    = 'Security'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Resource 'Microsoft.OperationalInsights/workspaces', 'Microsoft.RecoveryServices/vaults'

    DenyAction Delete -CascadeBehavior Deny
}
```

This is the shortest policy in the post, and it doesn't need a `Require` at all: every Log Analytics workspace and Recovery Services vault in scope is protected. `-CascadeBehavior Deny` also blocks deleting the resource group that contains them, which would otherwise be an easy way around it. When you genuinely need to delete one, create a [policy exemption](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure) for it, which leaves a clear audit trail.

## Putting them together

With the policies written, you can group them into an initiative so they can be assigned together, with a single parameter to switch them all between `Audit` and `Deny`:

```powershell
Initiative 'cyber-resilience-baseline' {

    Properties @{
        DisplayName = 'Cyber resilience baseline'
        Description = 'Policies that reduce the attack surface of an Azure estate, and protect the ability to detect and recover from an attack.'
        Category    = 'Security'
        Version     = '1.0.0'
    }

    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit
    Parameter WorkspaceId -Type String -DisplayName 'Log Analytics workspace ID'

    PolicyDefinition 'network-deny-management-ports-from-internet' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'network-deny-management-ports-from-internet-rules' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'network-deny-nic-public-ip' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'storage-deny-public-access' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'general-deny-local-authentication' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'general-require-tls' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'key-vault-require-recoverability' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'key-vault-deploy-diagnostics' -Parameters @{ workspaceId = (Param WorkspaceId) }
    PolicyDefinition 'security-audit-defender-for-servers'
    PolicyDefinition 'backup-require-immutable-vaults' -Parameters @{ effect = (Param Effect) }
    PolicyDefinition 'security-deny-delete-of-recovery-resources'
}
```

Policies from the same build are referenced by their `Policy` name. Because the initiative needs their full IDs in the JSON, you tell Bylaw where you'll deploy them, either with `-DefinitionScope` or in `bylaw.json`:

```powershell
Build-Bylaw ./policies -OutputPath ./definitions -DefinitionScope '/providers/Microsoft.Management/managementGroups/contoso'
```

I'd assign the initiative at a top-level management group, start with `Audit` to see what's non-compliant, fix or exempt what you find, and then move to `Deny`. It's also well worth writing Pester tests for each policy with `New-BylawTest`, so that when you come to change one, you know you haven't opened a gap.

One thing no policy can protect against is someone with enough rights simply removing the assignment. Keep the number of people with Owner or Resource Policy Contributor at your top-level management group as small as possible, use PIM for those roles, and alert on changes to policy assignments in the Activity Log.

## What I left out

Ten is an arbitrary number, and there are plenty of others that would make a good number 11: allowed locations, requiring private endpoints for PaaS services, disabling public network access on Azure SQL and Cosmos DB, requiring encryption at host on VMs, and auditing for VMs without an endpoint protection or vulnerability assessment solution. Microsoft's [Microsoft cloud security benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview) initiative, which Defender for Cloud assigns by default, is a good source of ideas.

If you've got a policy you'd put on this list instead of one of mine, let me know. And if you try writing any of these in Bylaw, I'd love to hear how you get on. The full documentation is at [bylaw.cloud](https://bylaw.cloud/), and the source is on [GitHub](https://github.com/markwragg/PowerShell-Bylaw).

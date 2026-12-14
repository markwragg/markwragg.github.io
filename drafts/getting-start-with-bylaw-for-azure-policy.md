---
title: >
  Getting started with Bylaw: A PowerShell DSL for authoring Azure Policy
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/bylaw-banner.jpg"
  teaser: "/content/images/2026/bylaw-banner.jpg"
date: '2026-12-13 09:00:00'
tags:
- powershell
- pester
- azure
- azure-policy
- bylaw
---

For the last few weeks I've been building a tool with Claude, called Bylaw: A PowerShell DSL for authoring Azure Policies. I blogged previously about [how and why I built Bylaw](/bylaw-a-powershell-dsl-for-azure-policy/). In this post I want to help people to understand why it's a useful tool and how to get started with it.

## Prerequisites / Installation

Bylaw requires you have at least PowerShell 7.2. It doesn't support Windows PowerShell, so if you haven't installed PowerShell 7 yet, follow the [guidance here](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell?view=powershell-7.6). PowerShell 7 runs on MacOS, Windows and Linux (as does Bylaw).

Once you have PowerShell 7 running, you can install the Bylaw module by running:

```powershell
Install-PSResouce Bylaw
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

> Full documentation for Bylaw can be found via it's documentation site here: [https://bylaw.cloud/](https://bylaw.cloud/). The site also has it's own Getting Started guide.

There are several different ways to get started with Bylaw:

1. If you have some existing Azure Policies written in JSON, you can convert them to Bylaw by executing `ConvertTo-Bylaw`.
2. You can use the VSCode Extension snippets to generate a starter template for you to modify.
3. You could find an existing Azure Policy via the [Policy Gallery](https://bylaw.cloud/gallery/) (there are 3575 to choose from) and then modify it to your needs.
4. You can write your own policy completely from scratch.

A Bylaw policy is just a PowerShell script file, typically named `*.bylaw.ps1` (which allows the build command to discover it automatically. Once written and saved, a Bylaw policy can be built (along with any other policies in the same folder) by executing:

```powershell
Build-Bylaw
```

This validates the Bylaw policy for any issues. If issues are detected, they are output as errors, warnings or information records to the console. If there are no errors, the policy is compiled into it's Azure JSON equivalent.

> `Build-Bylaw` actually supports three output formats, which you can specify via `-Format`:
>
> 1. `PlainJSON` - The standard JSON definition structure for Azure Policy.
> 2. `Bicep` - [Azure Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview?tabs=bicep), Azure's native infrastructure as code language.
> 3. `Epac` - [Enterprise Azure Policy as Code](https://azure.github.io/enterprise-azure-policy-as-code/) policies built as JSON with the expected schema EPAC requires.

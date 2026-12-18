---
title: >
  Publishing release notes with your PowerShell modules
header:
  show_overlay_excerpt: false
  overlay_image: "/content/images/2026/change-log-example.jpg"
  overlay_filter: 0.3
  teaser: "/content/images/2026/change-log-example.jpg"
date: '2026-12-31 09:00:00'
tags:
- powershell
- powershell-gallery
- cicd
- github-actions
excerpt: "When you publish a new version of a PowerShell module, your users need to know what changed. This post shows how to add release notes to your module manifest, where they appear in the PowerShell Gallery and in PowerShell, and how to generate them automatically from your CHANGELOG.md."
---

<!--
  TODO: Intro.
  - The problem: someone runs Update-Module, or sees a new version in the Gallery, and has no idea what changed or whether it breaks them.
  - The module manifest has a ReleaseNotes field built for this, but a lot of modules leave it empty.
  - What this post covers: what the field is, where it shows up, how to set it, and how to automate it from a CHANGELOG.md.
  - Link back to /changelog-driven-deployments/ (2022) as the starting point.
-->

## What are release notes in a PowerShell module?

<!--
  TODO:
  - ReleaseNotes lives in the manifest (.psd1) under PrivateData.PSData, alongside Tags, ProjectUri, LicenseUri etc.
  - It's a free text string. Can be multi-line, can be Markdown-ish (check how the Gallery renders it).
  - Difference between release notes (what changed in *this* version) and a changelog (the whole history).
-->

```powershell
@{
    ModuleVersion = '1.2.0'
    # ...
    PrivateData = @{
        PSData = @{
            Tags         = @('Example')
            ProjectUri   = 'https://github.com/TODO/TODO'
            ReleaseNotes = @'
## [1.2.0] - 2026-12-31

### Added
- TODO

### Fixed
- TODO
'@
        }
    }
}
```

## Where your users will see them

<!--
  TODO: screenshots for each of these.
  - The PowerShell Gallery package page ("Release Notes" section).
  - From PowerShell, before installing:
-->

```powershell
# PowerShellGet v2
Find-Module -Name TODO | Select-Object -ExpandProperty ReleaseNotes

# PSResourceGet
Find-PSResource -Name TODO | Select-Object -ExpandProperty ReleaseNotes
```

<!--
  - After installing:
-->

```powershell
Get-InstalledModule -Name TODO | Select-Object -ExpandProperty ReleaseNotes
(Get-Module -Name TODO -ListAvailable).ReleaseNotes
```

<!--
  TODO: verify each of these returns the field and note any differences (e.g. which ones lose line breaks).
-->

## Adding release notes by hand

<!--
  TODO:
  - New-ModuleManifest -ReleaseNotes for a new module.
  - Update-ModuleManifest -ReleaseNotes (PowerShellGet) / Update-PSModuleManifest -ReleaseNotes (PSResourceGet) for an existing one.
  - Test-ModuleManifest to check it's valid before publishing.
  - Publish-Module / Publish-PSResource and show the result in the Gallery.
-->

```powershell
Update-PSModuleManifest -Path ./TODO/TODO.psd1 -ReleaseNotes 'TODO'
Test-ModuleManifest -Path ./TODO/TODO.psd1 | Select-Object Version, ReleaseNotes
```

## Keeping a CHANGELOG.md

<!--
  TODO:
  - Recommend Keep a Changelog format (https://keepachangelog.com/) with an [Unreleased] section.
  - Short example CHANGELOG.md.
  - Why: one source of truth that also shows on GitHub, rather than writing notes twice.
-->

## Generating release notes from your changelog

<!--
  TODO:
  - Build step that reads the section of CHANGELOG.md for the version being released and writes it into the manifest.
  - Option 1: a small parser (regex between "## [x.y.z]" headings) - include the script.
  - Option 2: the ChangelogManagement module (Get-ChangelogData / Update-Changelog) - check current version and commands.
  - Alternative: just put a link to the CHANGELOG.md in ReleaseNotes. Pros/cons.
-->

```powershell
# TODO: script to extract the current version's section from CHANGELOG.md
```

## Automating it in your pipeline

<!--
  TODO:
  - GitHub Actions workflow: bump version, update manifest ReleaseNotes from CHANGELOG.md, Publish-PSResource with an API key secret.
  - Optionally create a matching GitHub release with the same notes (gh release create v1.2.0 --notes "...").
  - Mention the Azure DevOps equivalent briefly, or link to the 2022 post.
-->

```yaml
# TODO: example GitHub Actions workflow
```

## Tips

<!--
  TODO:
  - Write for users, not for yourself: what changed and what they need to do, not commit messages.
  - Call out breaking changes clearly at the top.
  - Keep notes per-version; don't paste the whole changelog history into every release.
  - Check for any Gallery length limit on ReleaseNotes.
-->

## Wrapping up

<!--
  TODO: short summary and call to action (go add release notes to your modules).
-->

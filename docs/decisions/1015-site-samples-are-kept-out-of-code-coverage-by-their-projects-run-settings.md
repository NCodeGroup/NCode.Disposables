# 1015. Site samples are kept out of code coverage by their project's run settings

- **Status:** Accepted
- **Date:** 2026-12-11
- **Deciders:** NCode.Disposables maintainers
- **Amends:** 1010

## Context

[ADR-1010](1010-site-samples-are-compiled-tests-in-a-project-of-their-own-included-by-key-when-the-site-is-built.md)
keeps the site's samples from counting as coverage of the library, because the coverage minimum is a statement about
the library's own tests. Its decision 7 says the sample project references no coverage collector. Every test project
references Microsoft.NET.Test.Sdk, which brings Microsoft.CodeCoverage, so any run can turn on its `Code Coverage`
collector with `--collect`. `build/dod.ps1` collects `Code Coverage;Format=cobertura` from every test project when the
`coverage_gate` answer in `.copier-answers.yml` is `true` (project-template
[ADR-0026](project-template/0026-tests-gate-coverage-at-the-gold-thresholds-and-a-release-waits-for-them.md)), and
`.template/Test-Coverage.ps1` merges the reports line by line, so a line a sample runs counts as covered. Collected
that way, the samples alone cover 549 of the library's 1188 lines (measured on 2026-12-11).

## Decision

**The sample project's run settings turn Microsoft.CodeCoverage off and exclude every module from it, so no run of
the samples measures the library. This replaces ADR-1010's decision 7; its other decisions hold.**

1. `tests/NCode.Disposables.Site.Tests/NCode.Disposables.Site.Tests.runsettings` declares the `Code Coverage` data
   collector with `enabled="false"`, so a run without `--collect` starts no collector, and excludes the modules that
   match `.*`, so a run that turns it on with `--collect`, as `build/dod.ps1` does, writes a report that measures no
   module.
2. The project file names that file in `RunSettingsFilePath`, so `dotnet test` reads it for the sample project alone,
   run from the solution or from the project, and the library's own test project keeps its coverage.
3. The sample project references no `coverlet.collector`, so a run that collects `XPlat Code Coverage` finds no
   collector there and measures nothing.

## Options considered

- Counting the samples toward coverage, and correcting ADR-1010 to say so. Rejected: ADR-1010's reason holds, and a
  gate that samples inflate checks less of the library's own tests.
- Leaving the sample project out of `build/dod.ps1`'s collection or out of `.template/Test-Coverage.ps1`'s merge.
  Rejected: both are the template's files, which template updates replace.
- Excluding the Microsoft.CodeCoverage package's assets from the sample project. Rejected: it removes part of a
  dependency of Microsoft.NET.Test.Sdk and relies on what VSTest does when a requested collector is missing.
- The sample project's own run settings (chosen): the documented way to configure one project's test run and its
  coverage.

## Consequences

- The library's coverage comes from `tests/NCode.Disposables.Tests` alone, with or without the coverage gate.
- A run that passes run settings of its own with `--settings` replaces this file for the sample project too, and
  then measures the samples.
- A coverage report written for the sample project lists no package.

## References

- `tests/NCode.Disposables.Site.Tests/NCode.Disposables.Site.Tests.runsettings`,
  `tests/NCode.Disposables.Site.Tests/NCode.Disposables.Site.Tests.csproj`, `build/dod.ps1`,
  `.template/Test-Coverage.ps1`
- [ADR-1010](1010-site-samples-are-compiled-tests-in-a-project-of-their-own-included-by-key-when-the-site-is-built.md):
  the site samples, whose decision 7 this record replaces.
- [Configure unit tests by using a .runsettings file](https://learn.microsoft.com/en-us/visualstudio/test/configure-unit-tests-by-using-a-dot-runsettings-file)
- [Customize code coverage analysis](https://learn.microsoft.com/en-us/visualstudio/test/customizing-code-coverage-analysis)
- Issue [#118](https://github.com/NCodeGroup/Disposables/issues/118)

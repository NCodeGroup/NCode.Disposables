# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Package validation compares each package with the published 9.1.0 package.
- The project template is v0.162.0: the repository's `.copier-answers.yml`, `AGENTS.md` Landing section and default-branch workflows are the manifest the template's `tools/Set-RepositoryBaseline.ps1 -Repo NCodeGroup/NCode.Disposables` reads the required checks from, `.template/Update-Project.ps1` ends each update with that command and keeps Copier's clone of the template in a folder of the run's own, CI's `Markdown checks` job leaves out Markdown files under a `vendor/` folder, `.github/workflows/raise-baseline.yml` raises the package validation baseline on the default branch as it is once nuget.org lists a release, so a workflow change merged while it waits no longer gets its push refused, `/run-feedback` and `/run-issues` recommend the merge when a pull request's first review has no finding, `.template/Get-PlanState.ps1` reads a merged pull request that Update branch brought up to date as landed, `/run-epic` takes an epic from open to closed one pass at a time, `/run-issues`, `/run-issues-all-in` and `/run-feedback` open their merge recommendation with `Autopilot: ready to merge at <commit>.`, `/plan-template-update` judges the open follow-up issues against the update and a template update's pull request closes each one it completes, `/plan-template-update` also takes the hunk an open follow-up asks for in a project-owned file once the reason an earlier update deferred it has passed, `/run-epic` runs an epic in another repository, such as the planning repository, and holds a story until its blocker's release is published, Stop the Line leaves Dependabot's update jobs out of the runs it checks on the default branch, `.github/workflows/publish.yml` publishes a release tag whose commit the default branch or a protected release line holds, as `GOVERNANCE.md` and `docs/assurance-case.md` say, and names both when it refuses one, `.github/workflows/code-review.yml` no longer carries the commented cooldown exception for NCode Review v1.7.0, which has aged past three days, `.github/workflows/tag-release.yml` also runs every hour and tags and publishes a release whose push event GitHub never delivered, a release's version carries no prerelease label, a release whose notes are longer than GitHub's 125,000 characters attaches them as a file, `.github/workflows/code-review-auto-merge.yml` turns on auto-merge for the NCode Review pin bump only where the target branch's rules require a status check, Stop the Line also stops on a push workflow that has no run on a merge commit two hours after it landed, as `AGENTS.md`'s Landing section says, a Claude Code cloud session's clone runs `.githooks/pre-push`, `/run-epic` acts in a child session once a person confirms the run there, a dependent issue starts once its blocker's release is published and its plan takes that release first, `.template/Test-MergeGate.ps1 -Merge auto` checks the merge gate as under `merge: auto`, `.template/Update-Project.ps1` asks for no NCode Review approval setup where GitHub refuses the repository's rulesets, and `README.md`'s `## Project` list links `CHANGELOG.md`. ([#103](https://github.com/NCodeGroup/NCode.Disposables/issues/103), [project-template ADR-0068](docs/decisions/project-template/0068-a-repositorys-answers-are-its-manifest-and-the-baseline-needs-only-its-name.md), [project-template ADR-0009](docs/decisions/project-template/0009-new-dependency-versions-wait-a-cooldown.md), [project-template ADR-0042](docs/decisions/project-template/0042-work-is-planned-as-epics-stories-and-plan-steps-on-a-kanban-flow.md), [project-template ADR-0069](docs/decisions/project-template/0069-a-dependabot-update-job-doesnt-stop-the-line.md), [project-template ADR-0070](docs/decisions/project-template/0070-a-story-blocked-by-a-release-starts-once-the-release-is-published.md), [project-template ADR-0074](docs/decisions/project-template/0074-images-publish-from-protected-release-lines-and-only-where-releases-publish-and-their-check-caches-layers.md), [project-template ADR-0075](docs/decisions/project-template/0075-a-releases-version-carries-no-prerelease-label.md), [project-template ADR-0079](docs/decisions/project-template/0079-a-run-epic-worker-acts-once-a-person-confirms-the-run-in-its-session.md), [project-template ADR-0080](docs/decisions/project-template/0080-a-push-workflow-that-doesnt-run-on-a-merge-commit-stops-the-line.md))

## [9.1.0] - 2026-11-30

### Added

- Property tests, with FsCheck and a fixed seed, check for any input that a collection disposes each item once in reverse order and throws what its items threw, that `Create` runs its action once and `CreateRepeatable` on every dispose, that a serial holder disposes each replaced resource once, and that a shared value is released once after its last lease.
- A dev container, `.devcontainer/devcontainer.json` and `.devcontainer/Dockerfile`, installs PowerShell 7 and the .NET SDK and runtimes in a GitHub Codespace or VS Code's Dev Containers, as `CONTRIBUTING.md` says. ([project-template ADR-0062](docs/decisions/project-template/0062-a-projects-dev-container-is-set-up-as-copilots-runner-is.md))
- CI's `Markdown checks` job fails on a relative link or heading anchor in a tracked Markdown file that points nowhere, and `.github/workflows/dependency-review.yml` fails a pull request that adds a dependency with a known vulnerability of moderate severity or above. ([project-template ADR-0064](docs/decisions/project-template/0064-the-merge-gate-keeps-defects-off-the-default-branch-and-is-held-to-that-all-the-time.md))

### Changed

- Package validation compares each package with the published 9.0.0 package.
- `README.md` shows the OpenSSF Best Practices badge of [project 17114](https://www.bestpractices.dev/projects/17114), which has earned the passing level; `GOVERNANCE.md` names the maintainer and the owners, and `ROADMAP.md` states the plans for the next twelve months.
- CodeQL runs through `.github/workflows/codeql.yml`, which analyzes every pull request, one from a fork included, instead of through GitHub's default setup, which skips pull requests from forks. ([ADR-1014](docs/decisions/1014-codeql-runs-through-a-workflow-of-the-repositorys-own-so-it-analyzes-pull-requests-from-forks.md))
- The tests cover every `Create` overload that takes arguments, `Disposable.Shared`, `AsyncDisposable.Shared` and `AsyncDisposable.Aggregate(disposable)`, 97.9% of the statements in all, and `docs/assurance-case.md` names the property tests and the coverage among its evidence.
- NCode Review reviews a pull request from a fork once it is marked ready and never approves it: `.github/workflows/code-review.yml` pins NCodeGroup/code-review v1.7.0 and passes `review-forks: true`, and a clean review approves Dependabot's own pull requests. ([NCodeGroup/code-review#251](https://github.com/NCodeGroup/code-review/issues/251), [project-template ADR-0043](docs/decisions/project-template/0043-ncode-review-reviews-a-forks-ready-pull-request-and-never-approves-it.md), [project-template ADR-0041](docs/decisions/project-template/0041-ncode-review-reviews-and-approves-dependabots-pull-requests.md))
- The project template is v0.145.0: .NET code targets only LTS releases and the build fails on a Standard Term Support target framework, `/decompose-issue` splits an epic into stories, `CONTRIBUTING.md` says a fork's author, not a maintainer, brings its pull request up to date, and `README.md` opens with the header the template renders from `.copier-answers.yml`. ([project-template ADR-0155](docs/decisions/project-template/0155-dotnet-code-targets-only-lts-releases-and-prose-names-no-dotnet-version.md), [project-template ADR-0044](docs/decisions/project-template/0044-a-fork-pull-request-merges-without-a-bypass.md), [project-template ADR-0055](docs/decisions/project-template/0055-a-librarys-readme-header-is-a-template-owned-block.md))
- The contribution policy is `curated`: issues and discussion are welcome, and code is by invitation while the design settles, as `README.md` and `CONTRIBUTING.md` say; `docs/replies.md` holds the replies the maintainers post to people outside the project. ([#100](https://github.com/NCodeGroup/NCode.Disposables/issues/100), [project-template ADR-0052](docs/decisions/project-template/0052-each-repository-states-its-contribution-policy-and-the-baseline-enforces-it.md), [project-template ADR-0058](docs/decisions/project-template/0058-a-projects-contribution-policy-is-cited-from-its-readme.md))
- The project template is v0.153.0: the package readme nuget.org shows opens with the template's package header, `README.md`'s `## Project` list opens with the template's block, and CI's README check, which warned, fails on a gap in the header, the layout or either block. ([project-template ADR-0061](docs/decisions/project-template/0061-a-librarys-package-readmes-and-project-list-are-template-owned-blocks.md))
- Packages are published from the `nuget` environment, which takes release tags only, with no approval after the merge, as `GOVERNANCE.md`, `SECURITY.md`, `docs/architecture.md`, `docs/assurance-case.md` and `.github/workflows/publish.yml` say. ([project-template ADR-0135](docs/decisions/project-template/0135-packages-are-published-from-a-github-release-through-trusted-publishing.md), [project-template ADR-0063](docs/decisions/project-template/0063-the-default-branch-is-always-deployable-and-the-merge-gate-is-the-only-gate.md))
- `AGENTS.md`'s Landing section names the `merge` key and keeps `merge: person`, so a person still merges every pull request. ([project-template ADR-0065](docs/decisions/project-template/0065-under-merge-auto-an-agent-lands-a-clean-pull-request-through-auto-merge.md))

## [9.0.0] - 2026-11-25

### Changed

- **Breaking:** `SharedReference.Create(value, onRelease)` and `AsyncSharedReference.Create(value, onRelease)` throw `ArgumentNullException` for a `null` value or release callback, `SharedReference.Create(value)`, `AsyncSharedReference.Create(value)`, `AsSharedReference()` and `AsAsyncSharedReference()` for a `null` resource, and the `SharedReferenceOwner<T>` and `AsyncSharedReferenceOwner<T>` constructors for a `null` release callback; the owner constructors keep accepting a `null` value. Before, a `null` release callback or resource threw `NullReferenceException` only when the last lease was released, and `Create(value, onRelease)` handed a `null` value to the release callback; pass the value and the release callback to share. ([#89](https://github.com/NCodeGroup/NCode.Disposables/issues/89), [ADR-1008](docs/decisions/1008-a-disposable-that-wraps-a-resource-rejects-a-null-resource.md))
- **Breaking:** The `DisposableCollection` and `AsyncDisposableCollection` constructors, and so the `Collection` and `CollectionIgnoringExceptions` factories of `Disposable` and `AsyncDisposable`, throw `ArgumentException` for an initial collection that holds a `null` item, which `Add` already rejects, instead of keeping it; leave `null` out of the items. ([#89](https://github.com/NCodeGroup/NCode.Disposables/issues/89), [ADR-1008](docs/decisions/1008-a-disposable-that-wraps-a-resource-rejects-a-null-resource.md))
- Package validation compares each package with the published 8.0.1 package.
- `docs/assurance-case.md` states the library's security requirements, its threat model and trust boundary, the secure design principles it applies and the weaknesses it counters, with the tests behind them.

## [8.0.1] - 2026-11-25

### Added

- The documentation site at https://disposables.ncode.io/: a quick start, a picker that finds the disposable for a situation, a guide for each task with its pitfalls, the rules behind them, a behavior reference of every disposable and an API map of every public member. Every C# sample on it is a test that compiles and runs on each pull request. ([ADR-1009](docs/decisions/1009-the-documentation-site-is-narrative-guides-built-by-a-shared-toolchain-outside-this-repository.md), [ADR-1010](docs/decisions/1010-site-samples-are-compiled-tests-in-a-project-of-their-own-included-by-key-when-the-site-is-built.md))

### Changed

- Package validation compares each package with the published 8.0.0 package.
- The package's project website on nuget.org is the documentation site, and both READMEs link to it. ([ADR-1013](docs/decisions/1013-the-documentation-site-is-served-at-disposables-ncode-io.md))

## [8.0.0] - 2026-11-24

### Changed

- **Breaking:** `AsyncDisposable.Adapt`, `AsyncDisposable.AdaptRepeatable` and the `AsyncDisposableAdapter` constructor throw `ArgumentNullException` for a `null` disposable instead of returning an adapter that disposes nothing; pass the resource to adapt. ([#76](https://github.com/NCodeGroup/NCode.Disposables/issues/76), [ADR-1008](docs/decisions/1008-a-disposable-that-wraps-a-resource-rejects-a-null-resource.md))

### Removed

- **Breaking:** `IDisposableAggregate`, `IAsyncDisposableAggregate`, `IDisposableCollection` and `IAsyncDisposableCollection`, obsolete since 7.0.0 (`NCDISP002`), are deleted: use `DisposableAggregate`, `AsyncDisposableAggregate`, `DisposableCollection` and `AsyncDisposableCollection`, which the factories return. ([#69](https://github.com/NCodeGroup/NCode.Disposables/issues/69), [ADR-1005](docs/decisions/1005-disposables-are-concrete-sealed-types-that-report-their-disposal-status.md))
- **Breaking:** The 19 members whose `bool` picks a behavior, obsolete since 7.1.0 (`NCDISP003`), are deleted: `idempotent` on `Disposable.Create`, `AsyncDisposable.Create`, `AsyncDisposable.Adapt` and the `DisposableAction`, `AsyncDisposableAction` and `AsyncDisposableAdapter` constructors, `async` on `Disposable.Context` and the `DisposableContext` constructor, and `ignoreExceptions` on `Disposable.Collection`, `AsyncDisposable.Collection`, the `DisposableCollection` and `AsyncDisposableCollection` constructors, `DisposeAll` and `DisposeAllAsync`. Call the overload without the flag for the default behavior, or `CreateRepeatable`, `AdaptRepeatable`, `PostingContext`, `CollectionIgnoringExceptions`, `DisposeAllIgnoringExceptions()` or `DisposeAllIgnoringExceptionsAsync()` for the other one. ([#75](https://github.com/NCodeGroup/NCode.Disposables/issues/75), [ADR-1007](docs/decisions/1007-behavior-is-chosen-by-a-factory-name-not-a-flag-parameter.md))

## [7.1.0] - 2026-11-24

### Added

- `Disposable.CreateRepeatable`, `AsyncDisposable.CreateRepeatable` and `AsyncDisposable.AdaptRepeatable` run the action or dispose the resource on every call, `Disposable.PostingContext` disposes through the context's `Post`, and `Disposable.CollectionIgnoringExceptions`, `AsyncDisposable.CollectionIgnoringExceptions`, `DisposeAllIgnoringExceptions()` and `DisposeAllIgnoringExceptionsAsync()` ignore the exceptions items throw; the constructors and overloads without a flag, such as `new DisposableAction(action)`, `Disposable.Context(disposable, context)` and `DisposeAll()`, pick the default behavior. ([#68](https://github.com/NCodeGroup/NCode.Disposables/issues/68), [ADR-1007](docs/decisions/1007-behavior-is-chosen-by-a-factory-name-not-a-flag-parameter.md))

### Changed

- The project template is v0.113.3, whose `build/Update-PublicApi.ps1` and `build/dod.ps1` find the projects when they run from a plan's worktree under `.claude/worktrees/`. ([#70](https://github.com/NCodeGroup/NCode.Disposables/issues/70))
- The tests create every mock from one `MockRepository` per test class, which verifies each expected call when the test ends. ([#67](https://github.com/NCodeGroup/NCode.Disposables/issues/67))

### Deprecated

- The `bool` parameters that pick a behavior report `NCDISP003`: `idempotent` on `Disposable.Create`, `AsyncDisposable.Create`, `AsyncDisposable.Adapt` and the `DisposableAction`, `AsyncDisposableAction` and `AsyncDisposableAdapter` constructors, `async` on `Disposable.Context` and the `DisposableContext` constructor, and `ignoreExceptions` on `Disposable.Collection`, `AsyncDisposable.Collection`, the `DisposableCollection` and `AsyncDisposableCollection` constructors, `DisposeAll` and `DisposeAllAsync`. Use the members named for each behavior, because the next major version deletes these overloads. ([#68](https://github.com/NCodeGroup/NCode.Disposables/issues/68), [ADR-1007](docs/decisions/1007-behavior-is-chosen-by-a-factory-name-not-a-flag-parameter.md))

### Fixed

- `Dispose` on a context from `Disposable.PostingContext`, or from `Disposable.Context` with `async: true`, calls `OperationCompleted` and rethrows when the context's `Post` throws, so the context's count of operations stays balanced. ([#71](https://github.com/NCodeGroup/NCode.Disposables/issues/71))

## [7.0.0] - 2026-11-24

### Added

- `DisposableSerial` and `AsyncDisposableSerial`, from `Disposable.Serial` and `AsyncDisposable.Serial`, hold one resource and dispose it when another replaces it. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1004](docs/decisions/1004-a-resource-handed-to-a-disposed-holder-is-disposed.md))
- `DisposableSingleAssignment` and `AsyncDisposableSingleAssignment`, from `Disposable.SingleAssignment` and `AsyncDisposable.SingleAssignment`, take one resource once; a second assignment throws `InvalidOperationException`. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1004](docs/decisions/1004-a-resource-handed-to-a-disposed-holder-is-disposed.md))
- `DisposableGuard<T>` and `AsyncDisposableGuard<T>`, from `Disposable.Guard` and `AsyncDisposable.Guard`, dispose a resource unless `Release()` hands its ownership on. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65))
- `DisposableCancellation` and `AsyncDisposableCancellation`, from `Disposable.Cancellation` and `AsyncDisposable.Cancellation`, cancel a `CancellationTokenSource` when disposed, and dispose one they created. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65))
- `IDisposalStatus.IsDisposed`, which every disposable that keeps state implements, and `DisposableFlag`, from `Disposable.Flag()`, which only records its disposal. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1005](docs/decisions/1005-disposables-are-concrete-sealed-types-that-report-their-disposal-status.md))
- `AsyncDisposable.Create` overloads that pass one to eight arguments to a `Func<…, ValueTask>`, `AsyncDisposable.Context`, which disposes on a `SynchronizationContext` and waits for it, and parameterless `Aggregate()` and `Serial()` factories. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1005](docs/decisions/1005-disposables-are-concrete-sealed-types-that-report-their-disposal-status.md))
- `ValueDisposable<TState>` and `AsyncValueDisposable<TState>`, from `Disposable.CreateValue` and `AsyncDisposable.CreateValue`, run a delegate on dispose without allocating. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1006](docs/decisions/1006-value-disposables-and-lock-scopes-are-non-idempotent-structs.md))
- Lock scopes: `SemaphoreSlim.Lock()` and `LockAsync()`, and `ReaderWriterLockSlim.ReadLock()`, `UpgradeableReadLock()` and `WriteLock()`, return a `ValueDisposable<T>` that releases the lock. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1006](docs/decisions/1006-value-disposables-and-lock-scopes-are-non-idempotent-structs.md))
- `AsyncDisposableAggregate.SetDisposableAsync` and `AsyncDisposableCollection.AddAsync`, which dispose the resource when the holder is already disposed. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1004](docs/decisions/1004-a-resource-handed-to-a-disposed-holder-is-disposed.md))

### Changed

- Package validation compares each package with the published 6.0.0 package.
- Each release is tagged and published as its pull request merges: `.github/workflows/tag-release.yml` signs the tag with gitsign, publishes the GitHub release from the version's changelog section and starts `publish.yml`, which still waits for a maintainer to approve the `nuget` environment. `SECURITY.md` says how to verify a release tag. ([ADR-0016](docs/decisions/project-template/0016-releases-are-tagged-and-published-when-their-pull-request-merges.md))
- **Breaking:** The `Disposable` and `AsyncDisposable` factories return the concrete sealed types, such as `DisposableAction`, `DisposableAggregate` and `DisposableCollection`, so recompile against 7.0.0; a `var` that later takes another `IDisposable` needs the type `IDisposable`. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1005](docs/decisions/1005-disposables-are-concrete-sealed-types-that-report-their-disposal-status.md))
- **Breaking:** A disposed aggregate's `Disposable` property returns `null` instead of throwing `ObjectDisposedException`, and `DisposableAggregate`'s setter disposes the resource it is given; `AsyncDisposableAggregate`'s setter still throws, so call `SetDisposableAsync`. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1004](docs/decisions/1004-a-resource-handed-to-a-disposed-holder-is-disposed.md))
- **Breaking:** `DisposableCollection.Add` on a disposed collection disposes the item instead of keeping it, and `AsyncDisposableCollection.Add` throws `ObjectDisposedException`; call `AddAsync` to dispose the item instead. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1004](docs/decisions/1004-a-resource-handed-to-a-disposed-holder-is-disposed.md))
- `DisposableCollection` and `AsyncDisposableCollection` are safe to use from several threads: every member takes one lock, and enumeration walks a snapshot. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65))
- The library awaits with `ConfigureAwait(false)`, so its continuations never resume on the caller's `SynchronizationContext`, and CA2007 enforces it. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65))

### Deprecated

- `IDisposableAggregate`, `IAsyncDisposableAggregate`, `IDisposableCollection` and `IAsyncDisposableCollection` report `NCDISP002`: use the concrete types, because the next major version deletes the interfaces. ([#65](https://github.com/NCodeGroup/NCode.Disposables/issues/65), [ADR-1005](docs/decisions/1005-disposables-are-concrete-sealed-types-that-report-their-disposal-status.md))

## [6.0.0] - 2026-11-24

### Added

- Public API tracking: each release's public surface is recorded in `PublicAPI.Shipped.txt`, and the changes since the last release in `PublicAPI.Unshipped.txt`, so the build fails on a public API change neither file records.
- Each pack is validated against NCode.Disposables 5.3.0, the last version on nuget.org, through `PackageValidationBaselineVersion`, so a change that would break 5.3.0's public API fails the pack. ([#37](https://github.com/NCodeGroup/NCode.Disposables/issues/37), [ADR-0147](docs/decisions/project-template/0147-packages-are-validated-against-the-last-published-package.md))
- The changelog has a section for every release from 1.0.0 to 5.3.0, from their release notes. ([#27](https://github.com/NCodeGroup/NCode.Disposables/issues/27))
- `src/NCode.Disposables/README.md` is the package readme nuget.org shows: installation, the main samples, and absolute links to the full guide, the API overview, the changelog and the security policy.
- Every C# sample in the READMEs is a compiled test in `tests/NCode.Disposables.Tests/ReadmeSamplesTests.cs` that MarkdownSnippets copies into the READMEs, and `./build/gate.ps1`, which CI and the Landing section's `gate` run, fails when a README differs from its test, then runs `./build/dod.ps1`. ([ADR-1000](docs/decisions/1000-readme-samples-are-compiled-tests-that-markdownsnippets-copies-into-the-readmes.md))
- The `AsAsyncSharedReference()` extension puts an `IAsyncDisposable` behind a reference count and returns its first `AsyncSharedReferenceLease<T>`, also for a type that implements `IDisposable` too, such as a `Stream`. ([#55](https://github.com/NCodeGroup/NCode.Disposables/issues/55), [ADR-1002](docs/decisions/1002-the-async-shared-reference-extension-is-asasyncsharedreference.md))

### Changed

- `AssemblyVersion` is `6.0.0.0` for every 6.x release and moves only with the major version, set by `assemblyVersion` in `version.json`, so a later 6.x assembly replaces an earlier one without a binding redirect.
- `SharedReferenceOwner` throws through `ObjectDisposedException.ThrowIf`; the exception type and object name are unchanged.
- Updated the project from project-template v0.41.0 to v0.61.2: stricter analyzers, shared build settings, a Definition of Done script and CI updates.
- Updated the project from project-template v0.61.2 to v0.112.2: package versions now come from `version.json` through Nerdbank.GitVersioning, the CI workflow checks out the full history and builds a release with `-p:PublicRelease=true`, the Commit attribution check and `commit-msg` hook are gone, and the project gains a code of conduct, governance, roadmap, architecture and assurance documents, a coverage and reproducible-build toolkit, and the Scorecard workflow. ([#28](https://github.com/NCodeGroup/NCode.Disposables/issues/28))
- The solution file is `NCode.Disposables.slnx`, the XML solution format current .NET SDKs create, in place of `NCode.Disposables.sln`, and the ReSharper and Rider settings layer moves with it to `NCode.Disposables.slnx.DotSettings`. `dotnet build` and `dotnet test` at the repository root work as before.
- The package carries its description and tags again: `Directory.Build.props` imports `src/NCode.Disposables/project.props`, and the project files no longer repeat settings the project template makes or reference `Microsoft.SourceLink.GitHub`, which the .NET SDK includes. ([#36](https://github.com/NCodeGroup/NCode.Disposables/issues/36))
- Every C# file starts with the two-line SPDX header, `// Copyright © NCode Group` and `// SPDX-License-Identifier: Apache-2.0`, in place of the `Copyright Preamble` region, Rider's file header matches it, and no file starts with a UTF-8 byte order mark. ([#39](https://github.com/NCodeGroup/NCode.Disposables/issues/39), [#36](https://github.com/NCodeGroup/NCode.Disposables/issues/36), [ADR-0148](docs/decisions/project-template/0148-csharp-is-formatted-in-the-gate-and-files-carry-the-spdx-header.md))
- NCode Review v1.5.0 reviews each pull request and approves a clean one; once the NCode Review Approver's key is stored, that approval meets a required approval. Pull requests the workflow commands open start as drafts (`draft: yes`). ([#38](https://github.com/NCodeGroup/NCode.Disposables/issues/38), [ADR-0036](docs/decisions/project-template/0036-a-required-approval-is-met-by-ncode-reviews-approver-app.md))
- `./build/dod.ps1` checks the C# formatting with CSharpier, the code and project files are formatted with it, and a C# file without the SPDX header fails the build: the project turned on the template's `csharp_format` answer. ([#39](https://github.com/NCodeGroup/NCode.Disposables/issues/39), [ADR-0148](docs/decisions/project-template/0148-csharp-is-formatted-in-the-gate-and-files-carry-the-spdx-header.md))
- Packages reach nuget.org through `.github/workflows/publish.yml`, the project template's publishing workflow, from a published GitHub release: it tests and packs the tagged commit and pushes the packages through nuget.org trusted publishing once a maintainer approves the protected `nuget` environment, so no long-lived NuGet API key is stored. Each release also gets its packages, a signed build provenance file and an SBOM, attached by `release-provenance.yml`, and `raise-baseline.yml` opens the change that raises the package validation baseline. ([#44](https://github.com/NCodeGroup/NCode.Disposables/issues/44), [ADR-0135](docs/decisions/project-template/0135-packages-are-published-from-a-github-release-through-trusted-publishing.md))
- `README.md` is a guide to every type, in the layout of the other NCode Group projects: a tested sample for each disposable, the shared references, the async adapter and the extensions, their errors and edge cases, an API overview, thread safety, and NuGet, CI, target framework, license and OpenSSF Scorecard badges. Its hand-kept release notes are gone; [CHANGELOG.md](CHANGELOG.md) covers every release.
- The package description reads "Building blocks for IDisposable and IAsyncDisposable in .NET", followed by what the library does, without the Markdown backticks nuget.org showed as text.
- Updated the project from project-template v0.112.2 to v0.113.1: Claude Code's project settings no longer ask before a command that mentions `.env` or `secrets/`, the release workflows and the template's scripts accept a version only in ASCII digits after a lowercase `v`, and the template's Best Practices record is ADR-0037, renumbered from ADR-0153.
- `docs/architecture.md` describes the components, the factories, the disposables, the shared references and the extensions, as a diagram and a table. ([#56](https://github.com/NCodeGroup/NCode.Disposables/issues/56))

### Removed

- **Breaking:** `AsyncDisposableExtensions.AsSharedReference()` is deleted: call `AsAsyncSharedReference()` for an `AsyncSharedReferenceLease<T>` that disposes with `DisposeAsync`. `AsSharedReference()` is `DisposableExtensions.AsSharedReference()` alone, so on a type that implements both `IDisposable` and `IAsyncDisposable`, such as a `MemoryStream`, it compiles and returns a `SharedReferenceLease<T>` that disposes with `Dispose`. No release marks it obsolete first: 5.3.0, the last release, ships it without `[Obsolete]`, so code built against 5.3.0 gets no `NCDISP001` warning before the deletion. ([#59](https://github.com/NCodeGroup/NCode.Disposables/issues/59), [#55](https://github.com/NCodeGroup/NCode.Disposables/issues/55), [ADR-1002](docs/decisions/1002-the-async-shared-reference-extension-is-asasyncsharedreference.md))
- **Breaking:** The `net8.0` target framework: the package targets `net10.0` alone, since .NET 8 left Microsoft support on 2026-11-10. Apps on .NET 8 or 9 stay on 5.3.0. ([ADR-1003](docs/decisions/1003-the-package-targets-the-oldest-supported-lts-release.md))
- `.github/workflows/main.yml`: its build and test jobs repeated `ci.yml`'s `build-and-test` on every push and pull request, and `publish.yml` replaces its publish job. ([#43](https://github.com/NCodeGroup/NCode.Disposables/issues/43), [#44](https://github.com/NCodeGroup/NCode.Disposables/issues/44))

### Fixed

- `DisposeAll(ignoreExceptions: true)` ignores the failures of the items disposed after an item that implements only `IAsyncDisposable`; the `InvalidOperationException` for that item is still thrown. ([#53](https://github.com/NCodeGroup/NCode.Disposables/issues/53))
- `Disposable.Collection(...).Dispose()` and `DisposeAll()` dispose an item that implements both `IDisposable` and `IAsyncDisposable`, such as a `Stream` or a `DbConnection`, through `IDisposable.Dispose` instead of throwing `InvalidOperationException`, which `DisposeAll()` throws only for an item that implements `IAsyncDisposable` alone. Its message reads `The collection contains an item that implements IAsyncDisposable but not IDisposable; dispose it with DisposeAllAsync.` ([#54](https://github.com/NCodeGroup/NCode.Disposables/issues/54), [ADR-1001](docs/decisions/1001-synchronous-disposal-disposes-an-item-that-implements-both-interfaces-through-idisposable.md))
- The XML docs of `DisposableCollection` and `AsyncDisposableCollection` say that `Add`, `Remove`, `Clear` and enumeration take no lock, and `Disposable.Collection`'s docs say that several failures are thrown together as an `AggregateException`.

## [5.3.0] - 2026-01-17

### Changed

- Upgraded to .NET 10: the package ships `net10.0` and `net8.0` builds.

## [5.2.1] - 2024-11-29

### Changed

- Collections can hold any object instead of only `IDisposable` or `IAsyncDisposable` instances; items that aren't disposable are skipped.

## [5.1.1] - 2024-11-27

### Changed

- Minor ReSharper code cleanup, with no change in behavior.

## [5.1.0] - 2024-05-16

### Added

- Async shared references can be created without an async call site.

## [5.0.2] - 2024-05-16

### Removed

- More dead code.

## [5.0.1] - 2024-05-15

### Removed

- Dead code.

## [5.0.0] - 2024-05-15

### Changed

- **Breaking:** Shared references and their leases are structs instead of classes; recompile code that uses them.

## [4.4.0] - 2024-05-15

### Changed

- The `idempotent` option is a set of method overloads instead of a parameter.

## [4.3.0] - 2024-05-15

### Added

- The `DisposeAsyncIfAvailable` extension, which disposes an instance asynchronously when it implements `IAsyncDisposable` and synchronously otherwise.
- An `idempotent` option on some methods.

## [4.2.0] - 2024-04-28

### Added

- `AsyncDisposableAdapter`, which adds asynchronous disposal to an existing `IDisposable`, so it works with `await using`.

## [4.1.0] - 2024-04-28

### Added

- Async support: `IAsyncDisposable` counterparts of the disposables and shared references, such as `AsyncDisposable` and `AsyncSharedReference`.

## [4.0.0] - 2024-04-21

### Changed

- **Breaking:** Reverted the 3.1.0 split: `ISharedReference<T>` is one interface again, in place of `ISharedReferenceScope<T>` and `ISharedReferenceProvider<T>`.

## [3.1.0] - 2024-04-20

### Changed

- Split `ISharedReference<T>` into `ISharedReferenceScope<T>` and `ISharedReferenceProvider<T>`.

## [3.0.1] - 2024-04-20

### Changed

- Updated the XML documentation.

## [3.0.0] - 2024-04-20

### Changed

- **Breaking:** Ported to .NET 8.0 (`net8.0`) and refactored the shared reference implementation.

## [2.0.3] - 2017-01-21

### Changed

- Republished 2.0.2 from the same commit, with no code changes.

## [2.0.2] - 2017-01-21

### Changed

- **Breaking:** Ported to .NET Core and .NET Standard: the package targets `netstandard1.1` and `net45`, links the project's URL, and has fewer dependencies.

## [1.0.1] - 2016-02-10

### Added

- `Action` and `Func` overloads of the `Disposable` factory methods.

## [1.0.0] - 2016-01-30

### Added

- Initial release for .NET Framework 4.5.1: `IDisposable` implementations for common resource management patterns, such as actions, aggregates, collections and shared references.

[Unreleased]: https://github.com/NCodeGroup/NCode.Disposables/compare/v9.1.0...HEAD
[9.1.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v9.0.0...v9.1.0
[9.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v8.0.1...v9.0.0
[8.0.1]: https://github.com/NCodeGroup/NCode.Disposables/compare/v8.0.0...v8.0.1
[8.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v7.1.0...v8.0.0
[7.1.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v7.0.0...v7.1.0
[7.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v6.0.0...v7.0.0
[6.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.3.0...v6.0.0
[5.3.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.2.1...v5.3.0
[5.2.1]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.1.1...v5.2.1
[5.1.1]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.1.0...v5.1.1
[5.1.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.0.2...v5.1.0
[5.0.2]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.0.1...v5.0.2
[5.0.1]: https://github.com/NCodeGroup/NCode.Disposables/compare/v5.0.0...v5.0.1
[5.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v4.4.0...v5.0.0
[4.4.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v4.3.0...v4.4.0
[4.3.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v4.2.0...v4.3.0
[4.2.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v4.1.0...v4.2.0
[4.1.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v3.1.0...v4.0.0
[3.1.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v3.0.1...v3.1.0
[3.0.1]: https://github.com/NCodeGroup/NCode.Disposables/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/NCodeGroup/NCode.Disposables/compare/v2.0.3...v3.0.0
[2.0.3]: https://github.com/NCodeGroup/NCode.Disposables/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/NCodeGroup/NCode.Disposables/compare/v1.0.1...v2.0.2
[1.0.1]: https://github.com/NCodeGroup/NCode.Disposables/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/NCodeGroup/NCode.Disposables/releases/tag/v1.0.0

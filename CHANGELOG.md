# Changelog

This file records public changes to UniTest.

The format follows Keep a Changelog, and version numbers follow Semantic Versioning.

## [0.4.3] - 2026-11-25

### Changed

- Integrate the public API hardening branch into main and assign a unique C# package version for repository-local consumers. The latest source and shared conventions are included without overwriting the earlier 0.4.0, 0.4.1, or 0.4.2 distributions.
- Validate this dependency refresh with Release builds and static package checks only; automated tests and public package publication are excluded by request.

- Split the repository into independent C# and TypeScript implementations. TypeScript supports Node.js and browsers and ships as `@blackthunder/unitest`.
- **Breaking (seeded paths):** hash original UTF-16 code units without uppercasing and order candidates by ordinal ID, with generation order for ties. C# and TypeScript now select the same continuous path for the same deterministic scenario and seed. Existing seeds can select a different path after upgrading.

- Update shared conventions to `523bf8c`, refresh convention references, and standardize Markdown filenames, contents lists, and indentation. Preserve indented blank lines in Markdown editor settings.
- **Breaking (0.4.0):** move the runtime namespace and assembly from `UniTest` to `BlackThunder.UniTest`. Keep the package ID `BlackThunder.UniTest` and the `netstandard2.1` target. Consumers must update imports, DLL references, and qualified type names and rebuild; no compatibility wrappers are included.
- **Breaking (0.4.0):** rename `ID` to `Id` on Labs, Nodes, and `ILab`, `DefaultID` to `DefaultId`, and the Run parameter `executionIDs` to `executionIds`. Stored Lab ID strings, replay paths, and JSON fields remain unchanged.
- **Breaking (0.4.0):** correct the misspelled `MissingExpectedException` constructor parameter `expectedExecptionType` to `expectedExceptionType`. Only callers that pass it as a named argument must update.
- **Breaking (0.4.0):** change `Lab` `Id`, `SetMetadata`, `Arranger`, `Actor`, and `Asserter` to init-only properties. Set them through the constructor or an object initializer; assignment after construction no longer compiles, and consumers must rebuild because the former fields are now properties.
- **Breaking (0.4.0):** expose `Lab.MetadataTemplate` as the new `IReadOnlySubjectMetadata` and `Node.Afters` as `IReadOnlyList<Node<TModel>>`, so neither can be changed from outside. `SubjectMetadata` fields become properties, and consumers must rebuild.
- **Breaking (0.4.0):** remove the unused `ProbeException` and make `Project.DividingLine` internal.
- Target .NET 10 for tests and samples and use C# 9 throughout through `Directory.Build.props`. Align project paths, namespaces, constants, accessibility, and formatting with the pinned BlackThunder conventions.
- Make sample command arguments run once with exit code 0 on success or 1 on failure. Preserve interactive recovery after errors, write reports under `SampleOutput`, and avoid automatically opening external windows.
- Reorganize bilingual documentation around overview, implementation responsibilities, and usage. Add 0.4.0 consumer migration guidance and update local package instructions.

### Fixed

- Keep the original stack trace of an unexpected Actor exception in a Lab's `ExecutionException`. Failure reports previously showed only the framework's rethrow location instead of the code that threw.
- **Behavior change:** CompositeLab now requires the actual exception to match the expected type on every layer that declares one. An expectation shared by the original and an extension is no longer reported as missing after the exception occurs, and declaring `Exception` is no longer satisfied by the framework's own `MissingExpectedException` when nothing was thrown. Compositions that passed because only one of several declared types matched now fail with `MissingExpectedException`, which keeps the actual exception as its inner exception. Public signatures are unchanged.
- Correct the multi-state sample's expected charging state for a non-null mount request that subsequently fails rider validation. The existing sample subject stops charging before throwing; the test model now verifies that behavior without changing runtime execution or subject logic.

### Added

- Add UniTest-based coverage for Node, TestCase, CompositeLab, and Project, strengthen existing Model and Lab tests, and organize matching Korean and English test plans and results by module.
- Add sample CLI verification on Windows and Ubuntu for all scenarios, one-shot termination, report output, invalid arguments, interactive input, and recovery after an I/O error.

## [0.3.0] - 2026-10-27

### Changed

- **Behavior change:** `ToUncontinuable` now takes effect after the current Lab's assertions finish. Lab, CompactLab, and CompositeLab run their current assertions, including after an expected exception, and stop only subsequent execution. Existing tests that relied on skipped assertions must review those assertions; public signatures are unchanged.
- **Breaking:** replace XML reports with independent `TestReport` snapshots containing a flat `nodes` array linked by `nodeId` and `parentId`. Replace `Node.Report` with `GetReport()`, `ExportXml` with `ExportJson`, and `GetFailedReports().OuterXml` with `GetFailedReports().ToJson()`. Reports are UTF-8 `.json` files; no XML compatibility API is retained.
- Store model descriptions, execution histories, and exception details as diagnostic values; serialize only after execution completes. `Model.ToString()` failures are recorded separately without losing execution errors or children.
- Preserve ancestor paths in reports for selected subtrees and detached debug nodes. Failure reports retain the full report's node IDs and keep failures and their ancestors, or only the first node when no failures exist.
- Keep `netstandard2.1` with no package dependencies. Reports are written by a built-in JSON writer, so the assembly can still be copied into hosts that do not restore NuGet dependencies, such as Unity. Existing runner output conditions and window-opening behavior remain unchanged.
- `Execute(depth)` and `ExecuteContinuously` now propagate non-cancellation errors that were not recorded on a Node, matching `Execute(ids)`, instead of logging them and returning a partial tree. Failures from `CreateLabs` and Lab execution are still recorded on Nodes and returned. The `Run` helpers log these errors and return `false`.
- Construct the root Node inside each entry point's error handling, so a failing `TModel` constructor propagates through the same path and releases cancellation resources.

### Removed

- **Behavior change:** remove clipboard copying from report export. `Run` and `RunContinuously` no longer copy reports to the clipboard through `clip.exe`, and `ExportJson` no longer has a `copyToClipboard` parameter. `printResult` still opens the saved report folder and file.

### Fixed

- Apply `ToUncontinuable` from any CompositeLab layer after all successful assertions, including flags set during Assert. Assertion failures remain failures and stop remaining assertions.
- Include ID, depth, and status in `Node.ToString()` diagnostics without invoking the Model's `ToString()`.
- Correct the executor's duplicate-execution error message and remove the unused test field warning.
- Allow spaces, Unicode, and punctuation in Lab IDs by storing IDs as JSON values. Reject `/` at Node construction with an argument error because it is reserved for replay paths (F4).
- Preserve completed children when a `CreateLabs` iterator fails (F5), remove shared XML document mutation (R2), and write consistent UTF-8 report bytes (F7).
- Preserve the complete replay path when repeatedly restoring a detached node or appending descendants to it, without modifying the original result.
- Propagate non-cancellation errors from `Execute(ids)`, including unknown Lab IDs, instead of returning a partial result that appears successful. The `Run` helper logs these errors and returns `false`.
- Replace the busy coordinator loop in `Execute(depth)` with cancellation-aware `SemaphoreSlim` notifications for queued work and completed workers, reducing idle CPU usage in both execution modes.
- Publish worker completion only after the worker Task has finished, so the coordinator observes its final state and exceptions before removing it from tracking.
- Wait for all started workers before `Execute(depth)` returns after failure or cancellation, and observe worker faults that occur during shutdown before disposing cancellation resources.
- Request cancellation only once when a runner limit is exceeded while waiting for workers to finish.

### Added

- Add GitHub Actions CI for Windows and Ubuntu on pushes, pull requests, and manual runs: restore, Release build, full NUnit tests, and per-platform TRX artifacts with .NET SDK 9.0.x. Samples are built but not launched; no package publishing is configured.

## [0.2.0] - 2026-10-15

### Added

- Added `ExecutionMode.ThreadPool` and `ExecutionMode.Inline`, selected through protected constructors on `Project<TModel>` and `CompactProject<TModel>` and exposed through a read-only `ExecutionMode` property.
- Added stable `BlackThunder.UniTest` NuGet packaging with MIT licensing, README, and repository metadata for repository-local consumer feeds.

### Fixed

- Made worker cancellation tests control the execution stage before cancelling, removing scheduling races without changing runtime cancellation behavior.

### Changed

- Converted the active library, tests, sample, and documentation to a .NET-only repository layout.
- Added a `netstandard2.1` library project and `net9.0` NUnit test and console sample projects.
- Replaced source-linked sample compilation with a project reference to `src/UniTest/UniTest.csproj`.
- Replaced the `UNITEST_SINGLETHREAD` build symbol with per-project execution mode selection. Existing parameterless construction defaults to `ThreadPool`; `Inline` yields asynchronously and avoids an additional `Task.Run` without guaranteeing a fixed OS thread.
- Updated consumer installation and external NUnit workflows to pin stable package versions instead of referencing a UniTest development checkout.

### Removed

- Removed Unity package metadata, assembly definitions, asset metadata, and the Unity scene sample.

## [0.1.0] - 2026-06-23

### Added

- Packaged UniTest as an embedded Unity package under `Packages/com.blackthunder.unitest`.
- Added package metadata for Unity and Native C# samples.
- Added Korean package documentation under `Documentation~/Wiki.ko`.
- Added English package documentation under `Documentation~/Wiki.en`.

### Changed

- Moved UniTest runtime code from the legacy Assets plugin location to `Runtime`.
- Moved UniTest framework tests from the legacy Assets plugin location to `Tests`.
- Moved Unity and Native C# samples to `Samples~`.
- Added README Git URL installation guidance.

### Fixed

- Corrected the `TestCase.Confineable(...)` out parameter name from `confied` to `confined` before the first release.

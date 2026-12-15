# NuGet Design Document

## Overview

[NuGet](https://learn.microsoft.com/en-us/nuget/what-is-nuget) is the package manager for
.NET. It is integrated into the .NET SDK (`dotnet` CLI) and Visual Studio and is the
standard way to share and consume .NET libraries. Packages are hosted on
[nuget.org](https://www.nuget.org/) by default; private and mirror feeds are common.

### Developer Workflow

1. **Prerequisites**: Developers install the [.NET SDK](https://dotnet.microsoft.com/),
   which ships the `dotnet` CLI with the NuGet client built in. Projects are created with
   `dotnet new`.
2. **Adding dependencies**: Dependencies are declared as
   [`<PackageReference>`](https://learn.microsoft.com/en-us/nuget/consume-packages/package-references-in-project-files)
   items in SDK-style project files (`.csproj`, `.fsproj`, `.vbproj`), usually via
   `dotnet add package <id>`:

   ```xml
   <ItemGroup>
     <PackageReference Include="Serilog.Sinks.Console" Version="5.0.1" />
   </ItemGroup>
   ```

   With [Central Package Management](https://learn.microsoft.com/en-us/nuget/consume-packages/central-package-management)
   (CPM), versions live in a shared `Directory.Packages.props` file instead.
3. **Dependency management**: `dotnet add package`, `dotnet remove package` and
   `dotnet list package` manage dependencies. `dotnet restore` resolves the dependency graph
   and downloads packages.
4. **Build process**: `dotnet build` / `dotnet publish` compile the project. Restore runs
   implicitly as part of these commands unless `--no-restore` is passed.

### How the Package Manager Works

- **Registry model**: Feeds implement the
  [NuGet V3 server API](https://learn.microsoft.com/en-us/nuget/api/overview). Every feed
  exposes a service index (for nuget.org: `https://api.nuget.org/v3/index.json`) listing
  the resources it offers. Feeds are configured in
  [`nuget.config`](https://learn.microsoft.com/en-us/nuget/reference/nuget-config-file)
  files, which are merged hierarchically (project directory upwards, then user and machine
  level).
- **Package identity and versioning**: A package is identified by a case-insensitive,
  case-preserving ID and a
  [NuGet version](https://learn.microsoft.com/en-us/nuget/concepts/package-versioning)
  (SemVer 2.0.0 compatible, may have a fourth numeric segment). A package is a ZIP archive
  with a `.nupkg` extension that contains assemblies, a
  [`.nuspec`](https://learn.microsoft.com/en-us/nuget/reference/nuspec) manifest and
  optional MSBuild `build/` props/targets, analyzers and native assets.
- **Dependency resolution**: The NuGet client resolves the transitive graph per target
  framework (and optionally per runtime identifier) and extracts packages into the
  [global packages folder](https://learn.microsoft.com/en-us/nuget/consume-packages/managing-the-global-packages-and-cache-folders)
  (default `~/.nuget/packages`, overridable with `NUGET_PACKAGES`).
- **Configuration**: Restore is driven by `nuget.config` and by MSBuild
  [restore properties](https://learn.microsoft.com/en-us/nuget/reference/msbuild-targets#restore-properties)
  such as `RestoreConfigFile`, `RestoreSources` and `RestoreLockedMode`.

## Design

### Scope

**In scope:**

- SDK-style projects using `PackageReference`, restored with the `dotnet` CLI.
- The [`packages.lock.json`](https://devblogs.microsoft.com/dotnet/enable-repeatable-package-restores-using-a-lock-file/)
  lockfile, the only input Hermeto parses.
- Packages from nuget.org. Other NuGet V3 feeds are a follow-up (see
  [Network Requirements](#network-requirements)).

**Out of scope:**

- Legacy `packages.config` projects. NuGet in Visual Studio and `nuget.exe` can write a
  `packages.lock.json` for them, but they are .NET Framework-only, are not restored by the
  `dotnet` CLI and have a different on-disk layout (`packages/` folder next to the
  solution). Users are expected to
  [migrate to PackageReference](https://learn.microsoft.com/en-us/nuget/consume-packages/migrate-packages-config-to-package-reference).
- NuGet V2 (OData) feeds.
- The .NET SDK itself, SDK workloads and anything else that is not recorded in the
  lockfile (see [Current Limitations](#current-limitations)).

**Edge cases:**

- **Multi-targeting**: A project targeting several frameworks has one lockfile section
  per target framework. The same package version often appears in several sections and
  must be fetched and reported once.
- **Runtime identifiers**: When `RuntimeIdentifiers` are set, the lockfile gets extra
  sections keyed `<tfm>/<rid>` (e.g. `net8.0/linux-x64`). These sections only list
  packages that differ from the plain `<tfm>` section, so Hermeto must read all sections.
- **Solutions with several projects**: Each project has its own `packages.lock.json`.
  References to other projects appear as entries with `"type": "Project"`.
- **Central Package Management**: CPM projects produce lockfile version 2 and may contain
  `CentralTransitive` entries (transitive packages pinned in `Directory.Packages.props`).
  For fetching they are equivalent to `Transitive`.

### Dependency List Generation

#### Dependency List Toolchain

The lockfile is generated natively by the NuGet client. A project opts in by setting a
property in the project file or in `Directory.Build.props`:

```xml
<PropertyGroup>
  <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
</PropertyGroup>
```

or one-off with `dotnet restore --use-lock-file`. The file is written next to the project
file and is meant to be committed. The feature has been stable since NuGet 4.9 (.NET Core
SDK 2.1.500). `dotnet restore --locked-mode` (or `RestoreLockedMode=true`) makes restore
fail with `NU1004` instead of updating an out-of-date lockfile.

#### Dependency List Format

`packages.lock.json` is a JSON document. Example (version 1, content hashes elided):

```json
{
  "version": 1,
  "dependencies": {
    "net8.0": {
      "Serilog.Sinks.Console": {
        "type": "Direct",
        "requested": "[5.0.1, )",
        "resolved": "5.0.1",
        "contentHash": "<base64-encoded SHA-512>",
        "dependencies": {
          "Serilog": "3.1.1"
        }
      },
      "Serilog": {
        "type": "Transitive",
        "resolved": "3.1.1",
        "contentHash": "<base64-encoded SHA-512>"
      },
      "mylibrary": {
        "type": "Project",
        "dependencies": {
          "Serilog": "[3.1.1, )"
        }
      }
    }
  }
}
```

The key below `dependencies` is a target
[framework moniker](https://learn.microsoft.com/en-us/dotnet/standard/frameworks) (TFM),
optionally suffixed with `/<rid>`. Each entry is keyed by package ID and has these fields:

| Field | Description | Present for |
| ----- | ----------- | ----------- |
| `type` | `Direct`, `Transitive`, `CentralTransitive` or `Project` | All |
| `requested` | Version range from the project file or `Directory.Packages.props` | `Direct`, `CentralTransitive` |
| `resolved` | Exact resolved version (normalized) | All except `Project` |
| `contentHash` | Base64-encoded SHA-512 content hash (see below) | All except `Project` |
| `dependencies` | Map of dependency ID to version (range); omitted when empty | Any |

The top-level `version` field selects the layout:

- `1`: default.
- `2`: projects with Central Package Management enabled. Same layout as `1`, may contain
  `CentralTransitive` entries.
- `3`: present in the current
  [NuGet client source](https://github.com/NuGet/NuGet.Client/blob/dev/src/NuGet.Core/NuGet.ProjectModel/ProjectLockFile/PackagesLockFileFormat.cs)
  and written only when a project defines several target aliases that resolve to the same
  framework. Targets move from `dependencies` to the document root, are keyed by alias
  (optionally `/<rid>`) and carry an explicit `framework` field next to their own
  `dependencies` map.

Hermeto should accept versions 1 and 2 initially and fail with an actionable error for
anything else. Version 3 can be added as a follow-up.

Note that the lockfile does **not** record which feed a package was restored from.

#### Checksum Generation

- **Native checksum support**: Yes. Every package entry has a `contentHash`.
- **Checksum algorithm**: SHA-512, base64-encoded.
- **Checksum source**: Computed by the NuGet client when it extracts the package during
  restore, then recorded in the lockfile.
- **Missing checksum handling**: Not expected for package entries; `Project` entries have
  no artifact to fetch. A package entry without `contentHash` should be rejected as an
  invalid lockfile.

The content hash is **not** always the SHA-512 of the `.nupkg` file
([`PackageArchiveReader.GetContentHash`](https://github.com/NuGet/NuGet.Client/blob/dev/src/NuGet.Core/NuGet.Packaging/PackageArchiveReader.cs)):

- **Unsigned package** (no `.signature.p7s` entry): SHA-512 of the whole file.
- **Signed package**: SHA-512 of the archive as it was *before* the signature was added
  ([`SignedPackageArchiveUtility.GetPackageContentHash`](https://github.com/NuGet/NuGet.Client/blob/dev/src/NuGet.Core/NuGet.Packaging/Signing/Archive/SignedPackageArchiveUtility.cs)).
  The client streams the original bytes and skips the `.signature.p7s` local file entry
  and its central directory header. It also adjusts the fields that change because of
  the removal: local header offsets in the remaining central directory records, plus the
  entry counts, central directory size and offset in the end of central directory record.
  No archive is re-written, so the result is deterministic and can be reproduced in
  Python by parsing the ZIP structures directly.

nuget.org repository-signs every package, so packages downloaded from nuget.org fall
into the second case. Hashing the signature-stripped content keeps the lockfile stable
when nuget.org re-signs packages, e.g. on certificate rotation.

A mismatch between the computed hash and `contentHash` must fail the request, as in
other backends.

### Fetching Content

#### Native vs. Hermeto Fetch

Hermeto must fetch packages itself. `dotnet restore` evaluates the project with MSBuild,
which runs targets and tasks defined by the project and by imported packages, and it may
load NuGet credential provider plugins. Either would be arbitrary code execution during
prefetch.

Downloading a package is a single HTTP GET per `.nupkg` (see
[Network Requirements](#network-requirements)), so no part of the NuGet client is needed.
Hermeto never extracts the archives; it only reads the ZIP structure to verify the hash.

#### Project Structure

A typical project:

```text
project.git/
├── MyApp.sln
├── Directory.Build.props      # optional, may enable RestorePackagesWithLockFile
├── Directory.Packages.props   # optional, Central Package Management
├── nuget.config               # optional, package sources
├── src/MyApp/
│   ├── MyApp.csproj
│   └── packages.lock.json
└── src/MyLibrary/
    ├── MyLibrary.csproj
    └── packages.lock.json
```

The global packages folder populated by `dotnet restore`:

```text
~/.nuget/packages/
└── serilog/
    └── 3.1.1/
        ├── .nupkg.metadata
        ├── serilog.3.1.1.nupkg
        ├── serilog.3.1.1.nupkg.sha512
        ├── serilog.nuspec
        └── lib/...
```

#### File Formats and Metadata

- **Package format**: `.nupkg` (ZIP). Hermeto stores the files unchanged.
- **Naming conventions**: `{lowercase-id}.{lowercase-normalized-version}.nupkg`, the same
  name the flat container API serves.
- **Metadata**: None needed. Hermeto provides a local feed (a directory of `.nupkg`
  files) and lets `dotnet restore` populate the global packages folder at build time,
  rather than re-creating NuGet's internal cache layout and `.nupkg.metadata` files.

#### Network Requirements

- **Service index**: A feed is identified by its service index URL (for nuget.org
  `https://api.nuget.org/v3/index.json`). Hermeto reads it to find the
  `PackageBaseAddress/3.0.0` resource; for nuget.org that is
  `https://api.nuget.org/v3-flatcontainer/`.
- **Package download**: The
  [package base address](https://learn.microsoft.com/en-us/nuget/api/package-base-address-resource)
  (flat container) resource serves
  `GET {base}/{LOWER_ID}/{LOWER_VERSION}/{LOWER_ID}.{LOWER_VERSION}.nupkg`, where the
  version is normalized, lowercased and stripped of SemVer build metadata.
- **Authentication**: None for nuget.org. Private feeds typically use HTTP basic auth or
  API keys and are out of scope for the first iteration.
- **Rate limiting**: nuget.org publishes no hard limits; Hermeto should use its usual
  bounded download concurrency and retry policy.
- **Other feeds and mirrors**: Since the lockfile does not record the source feed, the
  feed has to come from the user. A future input option could take a list of service index
  URLs; reading the project's `nuget.config` is an alternative but brings in
  hierarchical config merging, credentials and
  [package source mapping](https://learn.microsoft.com/en-us/nuget/consume-packages/package-source-mapping).
  Because every package is pinned by `contentHash`, fetching from a different feed cannot
  silently change content, but the SBOM must record the feed actually used.

### Build Environment Config

#### Environment Variables

| Variable Name | Purpose | Example Value | Required |
| ------------- | ------- | ------------- | -------- |
| `RestoreConfigFile` | Makes restore use only the Hermeto-generated `nuget.config` | `${output_dir}/nuget.config` | Yes |
| `RestoreLockedMode` | Makes restore fail instead of re-resolving if the lockfile is out of date | `true` | Yes |

MSBuild exposes environment variables as properties, so both values reach the restore
target for implicit restores in `dotnet build` as well as explicit `dotnet restore`. This
mirrors the `x-maven` backend, which generates `${output_dir}/settings.xml` and points to
it via `MAVEN_ARGS`. The behavior must be confirmed with a prototype; the fallback is to
document `dotnet restore --locked-mode --configfile ${output_dir}/nuget.config`.

`NUGET_PACKAGES` is deliberately not set: the global packages folder must be writable
during the build and the default location works.

#### Configuration Files

Hermeto generates `${output_dir}/nuget.config` (a project file in Hermeto terms, written
by `inject-files`):

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="hermeto" value="${output_dir}/deps/nuget" />
  </packageSources>
  <fallbackPackageFolders>
    <clear />
  </fallbackPackageFolders>
</configuration>
```

`<clear />` drops sources inherited from other config files, so nuget.org cannot be
reached even if the network were available.

Output directory layout:

```text
<output>/
├── deps/
│   └── nuget/
│       ├── serilog.3.1.1.nupkg
│       └── serilog.sinks.console.5.0.1.nupkg
├── nuget.config
└── bom.json
```

#### Build Process Integration

No changes beyond the environment above: `dotnet restore` and `dotnet build` work as
usual in the hermetic build.

## Implementation Notes

The backend starts as experimental with the `x-nuget` type. Proposed input:

```json
{"type": "x-nuget", "path": "src/MyApp"}
```

`path` points to a directory containing `packages.lock.json`; a solution with several
projects uses one entry per project.

### SBOM Generation

Each fetched package becomes a component with:

- **name**: package ID as written in the lockfile.
- **version**: `resolved`.
- **PURL**: `pkg:nuget/Serilog@3.1.1`. The
  [PURL `nuget` type](https://github.com/package-url/purl-spec/blob/main/types/nuget-definition.json)
  defines the name as case-preserving, so the ID is **not** lowercased. Packages fetched
  from a feed other than nuget.org get a `repository_url` qualifier.

`Project` entries are not fetched and are not reported as package components. Components
are grouped under the `hermeto:backend:experimental:x-nuget` annotation like other
experimental backends.

### Current Limitations

- **Missing features**: Only nuget.org is supported initially. Private feeds,
  authentication and lockfile version 3 are follow-ups.
- **Not covered by the lockfile**: Several things the .NET SDK downloads through NuGet are
  absent from `packages.lock.json`. Hermeto cannot prefetch them, so builds that need
  them will fail in a hermetic environment:
  - `PackageDownload` items, used by the SDK for targeting, runtime, apphost and ILLink
    packs (self-contained publish, older TFMs, trimming, AOT).
  - [MSBuild project SDKs](https://learn.microsoft.com/en-us/visualstudio/msbuild/how-to-use-project-sdk)
    resolved from NuGet (e.g. `<Project Sdk="Microsoft.Build.NoTargets/3.7.0">`).
  - .NET workloads.
- **Ecosystem considerations**: The content hash algorithm is defined only by the NuGet
  client source code, so Hermeto has to track changes there. Signed packages that use
  ZIP64 need verification against the client implementation.

## References

- [What is NuGet?](https://learn.microsoft.com/en-us/nuget/what-is-nuget)
- [NuGet server API overview](https://learn.microsoft.com/en-us/nuget/api/overview)
- [Package base address resource](https://learn.microsoft.com/en-us/nuget/api/package-base-address-resource)
- [Enable repeatable package restores using a lock file](https://devblogs.microsoft.com/dotnet/enable-repeatable-package-restores-using-a-lock-file/)
- [PackageReference in project files: locking dependencies](https://learn.microsoft.com/en-us/nuget/consume-packages/package-references-in-project-files#locking-dependencies)
- [NuGet MSBuild restore properties](https://learn.microsoft.com/en-us/nuget/reference/msbuild-targets#restore-properties)
- [nuget.config reference](https://learn.microsoft.com/en-us/nuget/reference/nuget-config-file)
- [Central Package Management](https://learn.microsoft.com/en-us/nuget/consume-packages/central-package-management)
- [Global packages and cache folders](https://learn.microsoft.com/en-us/nuget/consume-packages/managing-the-global-packages-and-cache-folders)
- [PURL type definition: nuget](https://github.com/package-url/purl-spec/blob/main/types/nuget-definition.json)
- [NuGet client source](https://github.com/NuGet/NuGet.Client)

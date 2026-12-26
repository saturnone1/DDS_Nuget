# DDS .NET client

[한국어](README.ko.md) · **English**

> .NET 9 RTI Connext DDS connection/lifecycle core with independently generated C# message modules.

![.NET](https://img.shields.io/badge/.NET-9-512BD4)
![RTI Connext DDS](https://img.shields.io/badge/RTI%20Connext%20DDS-7.3.1-0F6CBD)
![NuGet](https://img.shields.io/badge/package-DdsAmbassador.DDSClient.Core-004880)

The core package is `DdsAmbassador.DDSClient.Core`; schema packages are generated as `DdsAmbassador.Messages.<Module>`. This repository is the `DDS_Nuget/` submodule of [DDSClient](https://github.com/saturnone1/DDSClient): the parent owns the shared XML definitions, code generators, CLI, offline NuGet feeds and detailed documentation, so **build from the parent checkout** — a standalone clone lacks those inputs and the generated message types.

## Features

- Connections, publishers, module and topic definitions, with explicit shutdown state.
- Connection options select message modules, topics, domain and QoS; new schemas become separate packages without rebuilding the core.
- Bounded background cleanup so an unresponsive callback cannot block shutdown indefinitely.
- Internal in-memory transport for tests, plus RTI delivery and performance tests.

## Structure

```mermaid
flowchart TB
  api[core/api<br/>connections · publishers · modules] --> cfg[core/configuration<br/>options · network · QoS]
  api --> tr[core/transport<br/>RTI resources · dispatch · cleanup]
  gen[generated/ + modules/<br/>message-module projects] --> api
  tr --> rti[(RTI Connext DDS 7.3.1)]
  tests[tests/] --> api
```

`core/testing/` holds the in-memory test transport; `tests/` covers lifecycle, delivery, module isolation and transport regressions.

## Build and test

On Windows, use PowerShell 7 with .NET 9, Python and RTI Connext installed:

```powershell
git clone --recurse-submodules https://github.com/saturnone1/DDSClient.git
cd DDSClient
./build.ps1 -Language CSharp -Target Windows -WithTests -WithCli
```

This generates message modules, restores the parent's local NuGet feeds, builds the core and modules, runs the selected tests and writes packages to `DDS_Nuget/artifacts/packages/`.

API usage and deployment: parent [C# guide](https://github.com/saturnone1/DDSClient/blob/main/docs/csharp.md), [configuration guide](https://github.com/saturnone1/DDSClient/blob/main/docs/configuration.md), [build/offline guide](https://github.com/saturnone1/DDSClient/blob/main/docs/build.md).

## Requirements

PowerShell 7, .NET 9 SDK, Python, and RTI Connext DDS 7.3.1. RTI generator/native libraries and a valid runtime license must be supplied separately under their own terms.

## License

No license file is present in this repository, so all rights are reserved by the owner by default. RTI Connext DDS is third-party software under RTI's license.

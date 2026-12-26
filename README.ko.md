# DDS .NET 클라이언트

**한국어** · [English](README.md)

> .NET 9 기반 RTI Connext DDS 연결·수명 관리 코어와, 독립적으로 생성되는 C# 메시지 모듈입니다.

![.NET](https://img.shields.io/badge/.NET-9-512BD4)
![RTI Connext DDS](https://img.shields.io/badge/RTI%20Connext%20DDS-7.3.1-0F6CBD)
![NuGet](https://img.shields.io/badge/package-DdsAmbassador.DDSClient.Core-004880)

코어 패키지는 `DdsAmbassador.DDSClient.Core`, 스키마 패키지는 `DdsAmbassador.Messages.<Module>`로 생성됩니다. 이 저장소는 [DDSClient](https://github.com/saturnone1/DDSClient)의 `DDS_Nuget/` 하위 모듈입니다. 공통 XML 정의·코드 생성기·CLI·오프라인 NuGet 피드·상세 문서는 상위 저장소가 관리하므로 **반드시 상위 저장소 checkout에서 빌드**하십시오. 단독 clone에는 해당 입력과 생성 메시지 타입이 없습니다.

## 주요 기능

- 연결, 퍼블리셔, 모듈·토픽 정의와 명시적 종료 상태.
- 연결 옵션으로 메시지 모듈·토픽·Domain·QoS를 선택하며, 새 스키마는 코어 재빌드 없이 별도 패키지로 생성됩니다.
- 응답 없는 콜백이 종료를 무기한 막지 않도록 시간 제한이 있는 백그라운드 정리.
- 테스트용 내부 인메모리 전송과 RTI 전달·성능 테스트.

## 구조

```mermaid
flowchart TB
  api[core/api<br/>연결 · 퍼블리셔 · 모듈] --> cfg[core/configuration<br/>옵션 · 네트워크 · QoS]
  api --> tr[core/transport<br/>RTI 자원 · 디스패치 · 정리]
  gen[generated/ + modules/<br/>메시지 모듈 프로젝트] --> api
  tr --> rti[(RTI Connext DDS 7.3.1)]
  tests[tests/] --> api
```

`core/testing/`은 인메모리 테스트 전송이며 `tests/`는 수명 주기, 전달, 모듈 격리, 전송 회귀를 검증합니다.

## 빌드와 테스트

Windows에서 PowerShell 7, .NET 9, Python, RTI Connext가 설치되어 있어야 합니다.

```powershell
git clone --recurse-submodules https://github.com/saturnone1/DDSClient.git
cd DDSClient
./build.ps1 -Language CSharp -Target Windows -WithTests -WithCli
```

메시지 모듈 생성, 상위 저장소의 로컬 NuGet 피드 복원, 코어·모듈 빌드, 선택한 테스트 실행 후 패키지를 `DDS_Nuget/artifacts/packages/`에 만듭니다.

사용법·배포: 상위 [C# 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/csharp.md), [설정 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/configuration.md), [빌드·폐쇄망 가이드](https://github.com/saturnone1/DDSClient/blob/main/docs/build.md).

## 요구 환경

PowerShell 7, .NET 9 SDK, Python, RTI Connext DDS 7.3.1. RTI 생성기·네이티브 라이브러리와 런타임 라이선스는 해당 약관에 따라 별도로 준비해야 합니다.

## 라이선스

저장소에 라이선스 파일이 없어 기본적으로 모든 권리가 소유자에게 있습니다. RTI Connext DDS는 RTI 라이선스를 따르는 서드파티 소프트웨어입니다.

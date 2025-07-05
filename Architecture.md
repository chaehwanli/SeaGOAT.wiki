# 시스템 구조 및 설계 (Architecture)

## 개요

본 문서는 [`SeaGOAT`](https://github.com/kantord/SeaGOAT) 원본 프로젝트의 아키텍처를 간단히 요약하고, 본 프로젝트에서 계획하고 있는 기능 확장을 반영한 커스터마이징 구조를 설명합니다.

---

## SeaGOAT 원본 구조 요약

### 목적

SeaGOAT는 로컬 코드 기반의 context를 활용하여 LLM의 응답 정확도를 향상시키는 lightweight Git-aware code assistant입니다.

### 주요 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| `seagoat-agent` | 사용자의 로컬 저장소를 분석하고 LLM 프롬프트를 구성하는 핵심 모듈 |
| `vscode-extension` | VSCode와 연동되는 UI 인터페이스 및 명령어 처리 |
| `pyright` | Python 코드 분석을 위한 Type Checking 도구 (SeaGOAT 내부에서 사용) |
| `local llm client` | LLM API와 통신하여 응답을 받아오는 비동기 HTTP 클라이언트 |
| `code context engine` | 사용자 요청과 관련 있는 코드 snippet을 추출하여 prompt에 포함 |

### 기본 동작 흐름

``` mermaid
graph LR
UP[User Prompt] --> VSCE[VSCode Extension]
VSCE <--> SGA[seagoat-agent]
VSCE --> CCE[Code Context Engine]
SGA --> LLMAPI[LLM API 호출]
CCE --> RCR[Response 생성  <br> 및 반환]
```

## 확장 목표 요약
본 프로젝트는 다음과 같은 기능 확장을 통해 SeaGOAT의 범용성과 실용성을 높이고자 합니다:

- 한국어 지원: 한글 UI 및 메시지 번역
- Bilingual 모드: 한/영 병렬 출력 또는 전환 기능
- Windows 호환성 강화: Windows에서도 개발 환경이 자연스럽게 작동하도록 개선
- Plugin 타입 배포: 기능을 모듈화하여 선택적 사용 및 배포 용이성 확보
- 설정 자동화: 프로젝트 구조 탐지 및 초기 세팅 자동 처리

## 커스터마이징 아키텍처 개요
확장 기능을 반영한 커스터마이징 아키텍처는 다음과 같이 구성됩니다

``` mermaid
flowchart TD
  U[사용자]

  VSC[VSCode Extension]
  EC[Extension Controller]
  AG[SeaGOAT Agent]
  LLM[LLM Client]

  subgraph Extension_Controller
    PL[Plugin Loader <br> 플러그인 동적 로딩]
    LM[Localization Manager <br> 다국어 처리]
    CD[Config Detector <br> 설정 자동화 처리]
  end

  subgraph Agent_Components
    IDX[코드 인덱싱]
    PROMPT[LLM Prompt 구성]
    WIN[Windows / <br>  Linux 호환 처리]
  end

  subgraph UI
    UI1[한국어 /  <br> 영어 UI 출력]
    UI2[명령 전달]
  end

  U --> VSC
  VSC --> UI
  VSC --> EC
  EC --> PL
  EC --> LM
  EC --> CD
  EC --> AG
  AG --> IDX
  AG --> PROMPT
  AG --> WIN
  AG --> LLM
  LLM --> |"OpenAI 또는  <br> Custom LLM 호출"| LLM
```


## 아키텍처 다이어그램
``` mermaid
flowchart TD
  User[사용자]
  UI[VSCode Extension  <br> + Bilingual UI]
  Controller[extension controller  <br>  Localization /  <br> Plugin / Config]
  Agent[SeaGOAT Agent LLM  <br> + Indexer]
  LLM[LLM API]

  User --> UI
  UI --> Controller
  Controller --> Agent
  Agent --> LLM
```

## 핵심 확장 구성 요소 설명
1. Localization Manager

다국어 지원을 위한 메시지 처리 모듈

언어 리소스를 JSON/YAML 등으로 정의

UI 출력 시 선택 언어에 맞춰 표시

2. Bilingual UI

영어/한국어 전환 또는 병렬 출력 모드 지원

사용자 설정에 따라 언어 모드 선택 가능

3. Plugin Loader

새로운 기능을 독립 모듈로 추가 가능하게 함

예: 사용자 프롬프트 전처리, 분석기 추가 등

4. Config Detector

사용자의 프로젝트 구조를 스캔

.git, requirements.txt, package.json 등 감지

자동으로 index 대상 지정 및 설정 적용

5. Windows 지원 모듈

경로 구문, 파일 퍼미션, background 실행 처리 개선

Windows 10 이상에서 에이전트가 안정적으로 실행되도록 조정



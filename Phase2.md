# MCP(Multi Context Protocol) Architecture

## SeaGOAT의 Multi-Context Protocol (MCP) 아키텍처 설계

SeaGOAT를 다중 문맥(Multi-Context)을 인식하는 지능형 검색 도구로 확장하기 위해 **MCP (Multi-Context Protocol)** 아키텍처를 도입합니다. 이 구조는 Git 기반 코드 검색뿐 아니라 IDE 상태, 클립보드, 사용자 설정 등 다양한 입력 소스를 **Context**로 추상화하여 의미 기반 검색의 정확성과 유연성을 향상시킵니다.

---

## 설계 목적

- 단일 저장소 기반 검색 → 다양한 문맥 기반의 검색으로 확장
- Plugin, IDE, 사용자 상태 등에서 발생하는 정보 → 검색 컨텍스트로 반영
- 검색 정확도 향상 + 사용자 맞춤형 검색 경험 제공

---

## MCP 주요 구성 요소

| 구성 요소 | 설명 |
|-----------|------|
| **Context Registry** | context 정의/등록/관리 |
| **BaseContext** | 모든 context의 공통 인터페이스 |
| **GitRepoContext** | Git 파일, 브랜치, 변경사항 등 추상화 |
| **IDEStateContext** | IDE에서 열린 파일, 커서 위치 등 수집 |
| **ClipboardContext** | 클립보드에 복사된 텍스트를 context로 사용 |
| **Plugin Adapter** | IDE Plugin이 context 데이터를 전달하는 인터페이스 |
| **Context Manager** | 여러 context를 종합하여 검색에 넘기는 모듈 |
| **Search Engine** | 의미 기반 검색 수행, context-aware ranking 포함 |
| **Embedding Model** | 쿼리 및 context를 벡터화 (MiniLM 등 사용) |
| **Vector Index** | context 기반 인덱스를 저장하고 검색에 활용 |

---

## 📊 아키텍처 구조도

![MCP Architecture Diagram](![image](https://github.com/user-attachments/assets/1b004326-85e0-451e-a347-b72acb2c9a72))

> ⬆️ SeaGOAT 내부에 MCP 구조를 통합한 아키텍처 흐름을 나타낸 다이어그램

---

## 🛠 프로젝트 디렉터리 구조 예시


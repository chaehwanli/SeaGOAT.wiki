# MCP(Model Context Protocol) Architecture

SeaGOAT에 MCP (Model Context Protocol) Architecture를 적용했을 때의 구조

``` mermaid
classDiagram
    %% Base Context 구조
    class Context {
        +to_embedding(): Tensor
    }

    class GitRepoContext {
    }
    class ProjectConfigContext {
    }
    class IdeClipboardContext {
    }

    Context <|-- GitRepoContext
    Context <|-- ProjectConfigContext
    Context <|-- IdeClipboardContext

    %% ContextBundle: 여러 context를 포함
    class ContextBundle {
        -contexts: List<Context>
        +get_contexts(): List<Context>
    }

    %% Plugin Adapter
    class PluginAdapter {
        +provide_context(): Optional<Context>
    }

    PluginAdapter --> Context

    %% Search Engine
    class SearchEngine {
        +search(query: str, contexts: List<Context>): List<Result>
    }

    SearchEngine --> Context

    %% Embedding Model
    class EmbeddingModel {
        +embed(texts: List<str>): List<Vector>
    }

    SearchEngine --> EmbeddingModel

    %% Indexing 구성 요소
    class VectorIndex {
        +store(vectors: List<Vector>)
        +similarity_search(query_vector: Vector): List<Result>
    }

    SearchEngine --> VectorIndex

    %% 연결
    ContextBundle --> SearchEngine : provides contexts
    PluginAdapter --> ContextBundle : provides context bundle
```

## 주요 Module 요약
|Module | 설명| 
|-- | -- |
|Context | 다양한 유형의 문맥을 추상화하는 기본 클래스 |
|ContextBundle | 여러 개의 context를 묶어 검색 엔진에 전달 |
|PluginAdapter | IDE/환경 플러그인이 제공하는 context 소스 |
|SearchEngine | context-aware 검색을 처리하는 핵심 모듈 |
|EmbeddingModel | 문장 또는 코드 조각을 벡터로 임베딩 |
|VectorIndex | 벡터화된 context 정보를 저장하고 검색 |

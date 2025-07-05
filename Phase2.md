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
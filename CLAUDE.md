# Claude AI Assistant Guide for Mem0 Codebase

**Version:** 1.0
**Last Updated:** 2025-11-17
**Target Audience:** AI Assistants (Claude, GPT-4, etc.)

This document provides comprehensive guidance for AI assistants working with the Mem0 codebase. It covers architecture, conventions, workflows, and best practices specific to this project.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Setup](#development-setup)
4. [Architecture Patterns](#architecture-patterns)
5. [Code Conventions](#code-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [File Location Quick Reference](#file-location-quick-reference)
9. [Integration Points](#integration-points)
10. [Debugging & Troubleshooting](#debugging--troubleshooting)
11. [DO's and DON'Ts](#dos-and-donts)

---

## Project Overview

### What is Mem0?
Mem0 is a **self-improving memory layer for AI assistants and agents**. It provides persistent, intelligent memory across conversations, enabling personalized AI interactions.

### Key Concepts
- **Memory Types**: Semantic (facts), Episodic (events), Procedural (how-to)
- **Session Scoping**: User, Agent, Run, Actor (for group chats)
- **Multi-Layer Storage**: Vector (similarity), Graph (relationships), SQL (history)
- **Provider-Agnostic**: Supports 17+ LLMs, 13+ embedding models, 18+ vector stores

### Technology Stack
- **Backend**: Python 3.9+ (Poetry managed)
- **Frontend**: React (OpenMemory UI)
- **SDK**: TypeScript/JavaScript (pnpm managed)
- **Testing**: pytest, jest
- **Linting**: ruff, isort, prettier
- **Documentation**: Mintlify
- **Databases**: PostgreSQL, Neo4j, Memgraph, Redis, SQLite, Vector DBs

---

## Codebase Structure

### Repository Layout
```
mem0/                           # Monorepo root
│
├── mem0/                       # Python SDK (CORE PACKAGE)
│   ├── memory/                 # Memory implementations
│   │   ├── main.py            # Primary Memory class ⭐ START HERE
│   │   ├── graph_memory.py    # Neo4j graph memory
│   │   ├── memgraph_memory.py # Memgraph temporal graphs
│   │   ├── storage.py         # SQLite history/metadata
│   │   └── telemetry.py       # PostHog analytics
│   │
│   ├── llms/                   # LLM integrations (17 providers)
│   │   ├── base.py            # Abstract LLM base class
│   │   ├── openai.py          # OpenAI (default)
│   │   ├── anthropic.py       # Claude
│   │   ├── gemini.py          # Google Gemini
│   │   ├── aws_bedrock.py     # AWS Bedrock
│   │   └── ...                # 13+ more providers
│   │
│   ├── embeddings/             # Embedding models (13 providers)
│   │   ├── base.py            # Abstract embedder base
│   │   ├── openai.py          # OpenAI embeddings (default)
│   │   └── ...                # 12+ more providers
│   │
│   ├── vector_stores/          # Vector DB integrations (18 providers)
│   │   ├── base.py            # Abstract vector store base
│   │   ├── qdrant.py          # Qdrant (default)
│   │   ├── pinecone.py        # Pinecone
│   │   ├── chroma.py          # ChromaDB
│   │   └── ...                # 15+ more providers
│   │
│   ├── graphs/                 # Graph store integrations
│   │   ├── base.py            # Abstract graph store base
│   │   ├── neo4j.py           # Neo4j driver
│   │   └── memgraph.py        # Memgraph driver
│   │
│   ├── client/                 # REST API client
│   │   └── main.py            # MemoryClient, AsyncMemoryClient
│   │
│   ├── configs/                # Configuration models
│   │   ├── base.py            # MemoryConfig (Pydantic models)
│   │   ├── enums.py           # MemoryType enum
│   │   ├── llms/              # LLM config models
│   │   ├── embedders/         # Embedder config models
│   │   └── vector_stores/     # Vector store config models
│   │
│   ├── proxy/                  # Proxy/telemetry utilities
│   │   └── main.py            # Proxy server implementation
│   │
│   └── utils/                  # Utility functions
│       └── factory.py         # Factory pattern implementations
│
├── mem0-ts/                    # TypeScript SDK
│   ├── src/
│   │   ├── client/            # Cloud API client (mirrors Python)
│   │   ├── oss/               # Open-source implementation
│   │   └── community/         # Community extensions
│   ├── package.json
│   ├── tsup.config.ts         # Build configuration
│   └── jest.config.js         # Test configuration
│
├── server/                     # FastAPI REST API Server
│   ├── main.py                # FastAPI application
│   ├── routers/               # API route handlers
│   └── .env.example           # Environment variable template
│
├── openmemory/                 # Self-Hosted Platform
│   ├── api/                   # Backend FastAPI application
│   │   └── app/
│   ├── ui/                    # React frontend
│   ├── mcp_server/            # Model Context Protocol server
│   └── docker-compose.yml     # Full stack deployment
│
├── tests/                      # Python test suite
│   ├── test_main.py           # Core functionality tests
│   ├── test_memory.py         # Memory operation tests (⚠️ 6 skipped)
│   └── test_proxy.py          # Proxy tests
│
├── examples/                   # Demo applications
│   ├── mem0-demo/             # Full-featured demo
│   ├── multimodal-demo/       # Vision + audio memory
│   └── graph-db-demo/         # Graph memory examples
│
├── cookbooks/                  # Jupyter notebook guides
│   ├── customer-support-chatbot.ipynb
│   └── mem0-autogen.ipynb
│
├── embedchain/                 # Legacy data ingestion (maintained)
│
├── evaluation/                 # Benchmarking & evaluation
│   └── evals.py               # Benchmark scripts
│
├── docs/                       # Mintlify documentation
│
├── vercel-ai-sdk/             # Vercel AI integration
│
├── pyproject.toml             # Python package definition
├── poetry.lock                # Locked dependencies
├── Makefile                   # Build automation commands
└── .github/workflows/         # CI/CD pipelines
    ├── ci.yml                 # Continuous Integration
    └── cd.yml                 # Continuous Deployment
```

### Critical Files to Know

#### Core Implementation
- **`mem0/memory/main.py`** (74KB) - Main Memory class with Add/Search/Update/Delete operations
- **`mem0/configs/base.py`** - MemoryConfig class and configuration system
- **`mem0/utils/factory.py`** - Factory pattern for creating LLM/Embedder/VectorStore instances

#### Entry Points
- **Python SDK**: `from mem0 import Memory`
- **Client SDK**: `from mem0 import MemoryClient`
- **TypeScript SDK**: `import { Memory } from 'mem0ai'`

---

## Development Setup

### Prerequisites
```bash
# Required
Python 3.9+
Node.js 18+
Poetry 1.4.2+
pnpm 10.5.2+

# Optional (for specific features)
Docker & Docker Compose (for OpenMemory)
Neo4j (for graph memory)
PostgreSQL (for pgvector)
Redis (for Redis vector store)
```

### Quick Start
```bash
# Clone repository
git clone https://github.com/mem0ai/mem0.git
cd mem0

# Install Python dependencies (basic)
poetry install

# Install ALL optional dependencies (recommended for development)
make install_all

# Activate poetry shell
poetry shell

# Install pre-commit hooks
pre-commit install

# Run tests
make test
# or
poetry run pytest tests/

# Run linting
make format sort lint
```

### Environment Variables
Create `.env` files in relevant directories:
- `server/.env` - For REST API server
- `openmemory/api/.env` - For OpenMemory backend
- `examples/mem0-demo/.env` - For demo applications

**Critical Variables:**
```bash
# LLM Provider (at least one required)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GROQ_API_KEY=gsk_...

# Vector Store (optional, defaults to in-memory Qdrant)
QDRANT_URL=http://localhost:6333
PINECONE_API_KEY=...

# Graph Database (optional)
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=password

# Telemetry (optional)
POSTHOG_API_KEY=...
```

### Package Management

#### Python (Poetry)
```bash
# Add dependency
poetry add package-name

# Add dev dependency
poetry add --group dev package-name

# Update dependencies
poetry update

# Build package
poetry build
```

#### TypeScript (pnpm)
```bash
cd mem0-ts

# Install dependencies
pnpm install

# Add dependency
pnpm add package-name

# Build
pnpm build

# Test
pnpm test
```

---

## Architecture Patterns

### 1. Factory Pattern (CRITICAL)

The codebase uses factory patterns extensively for creating providers.

**LLM Factory:**
```python
# Location: mem0/utils/factory.py
from mem0.configs.llms.base import BaseLlmConfig
from mem0.llms.base import LLMBase

class LlmFactory:
    @staticmethod
    def create(config: BaseLlmConfig) -> LLMBase:
        """Creates LLM instance based on provider name"""
        # Returns appropriate LLM class instance
```

**Embedder Factory:**
```python
class EmbedderFactory:
    @staticmethod
    def create(config: BaseEmbedderConfig) -> EmbeddingBase:
        """Creates embedder instance based on provider"""
```

**Vector Store Factory:**
```python
class VectorStoreFactory:
    @staticmethod
    def create(config: VectorStoreConfig) -> VectorStoreBase:
        """Creates vector store instance based on provider"""
```

**Usage Pattern:**
```python
# In mem0/memory/main.py
self.llm = LlmFactory.create(config.llm)
self.embedding_model = EmbedderFactory.create(config.embedder)
self.vector_store = VectorStoreFactory.create(config.vector_store)
```

### 2. Abstract Base Classes

All integrations extend abstract base classes:

**LLM Base:**
```python
# mem0/llms/base.py
class LLMBase(ABC):
    @abstractmethod
    def generate_response(self, messages, **kwargs):
        pass
```

**Embedder Base:**
```python
# mem0/embeddings/base.py
class EmbeddingBase(ABC):
    @abstractmethod
    def embed(self, text: str) -> List[float]:
        pass
```

**Vector Store Base:**
```python
# mem0/vector_stores/base.py
class VectorStoreBase(ABC):
    @abstractmethod
    def create_col(self, name, vector_size, distance):
        pass

    @abstractmethod
    def insert(self, name, vectors, payloads, ids):
        pass

    @abstractmethod
    def search(self, name, query, limit, filters):
        pass

    @abstractmethod
    def delete(self, name, vector_id):
        pass

    @abstractmethod
    def update(self, name, vector_id, vector, payload):
        pass

    @abstractmethod
    def get(self, name, vector_id):
        pass

    @abstractmethod
    def list_cols(self):
        pass

    @abstractmethod
    def delete_col(self, name):
        pass

    @abstractmethod
    def col_info(self, name):
        pass
```

### 3. Configuration System (Pydantic v2)

All configurations use Pydantic v2 models:

```python
# mem0/configs/base.py
from pydantic import BaseModel, Field

class MemoryConfig(BaseModel):
    vector_store: VectorStoreConfig
    llm: LlmConfig
    embedder: EmbedderConfig
    history_db_path: str = Field(default="~/.mem0/history.db")
    graph_store: Optional[GraphStoreConfig] = None
    version: str = "v1.1"
    custom_fact_extraction_prompt: Optional[str] = None
    custom_update_memory_prompt: Optional[str] = None
```

**Benefits:**
- Type validation
- Auto-generated JSON schema
- IDE autocomplete
- Runtime validation

### 4. Memory Flow Architecture

```
User Input
    ↓
1. LLM Fact Extraction (config.llm)
    ↓
2. Embedding Generation (config.embedder)
    ↓
3. Vector Storage (config.vector_store)
    ↓
4. [Optional] Graph Relationships (config.graph_store)
    ↓
5. History/Metadata (SQLite)
    ↓
6. Return Memory Objects
```

### 5. Multi-Layer Storage

**Vector Layer** (Primary):
- Semantic similarity search
- Fast nearest neighbor queries
- Providers: Qdrant, Pinecone, Chroma, etc.

**Graph Layer** (Optional):
- Relationship mapping
- Entity connections
- Providers: Neo4j, Memgraph

**SQL Layer** (Always Present):
- History tracking
- Metadata storage
- Provider: SQLite (default)

**Cache Layer** (Optional):
- Redis for caching
- Performance optimization

---

## Code Conventions

### Python Style

#### 1. Formatting
- **Formatter**: ruff (configured in `pyproject.toml`)
- **Import Sorting**: isort
- **Line Length**: 120 characters
- **Indentation**: 4 spaces

```bash
# Format code before committing
make format sort lint
```

#### 2. Naming Conventions
```python
# Classes: PascalCase
class MemoryClient:
    pass

# Functions/Methods: snake_case
def get_all_memories(user_id: str):
    pass

# Constants: UPPER_SNAKE_CASE
DEFAULT_EMBEDDING_MODEL = "text-embedding-3-small"

# Private methods: _leading_underscore
def _internal_helper(self):
    pass
```

#### 3. Type Hints
Always use type hints:
```python
from typing import List, Dict, Optional, Union

def search_memories(
    query: str,
    user_id: Optional[str] = None,
    limit: int = 10,
    filters: Optional[Dict[str, str]] = None
) -> List[Dict[str, any]]:
    """Search memories with filters."""
    pass
```

#### 4. Docstrings
Use Google-style docstrings:
```python
def add_memory(self, messages: List[Dict], user_id: str):
    """Add new memories from conversation messages.

    Args:
        messages: List of message dicts with 'role' and 'content'
        user_id: Unique identifier for the user

    Returns:
        Dict containing added memory information

    Raises:
        ValueError: If messages format is invalid
    """
    pass
```

#### 5. Error Handling
```python
# Use specific exceptions
from mem0.exceptions import MemoryError

try:
    result = self.vector_store.search(query)
except ConnectionError as e:
    logger.error(f"Vector store connection failed: {e}")
    raise MemoryError("Failed to search memories") from e
```

### TypeScript Style

#### 1. Formatting
- **Formatter**: prettier (configured in `.prettierrc`)
- **Linting**: ESLint
- **Indentation**: 2 spaces

#### 2. Type Safety
Always use TypeScript types:
```typescript
interface Memory {
  id: string;
  memory: string;
  user_id?: string;
  agent_id?: string;
  metadata?: Record<string, any>;
}

class MemoryClient {
  async search(
    query: string,
    options?: { user_id?: string; limit?: number }
  ): Promise<Memory[]> {
    // implementation
  }
}
```

### Configuration Files

#### 1. Always Provide Defaults
```python
class VectorStoreConfig(BaseModel):
    provider: str = "qdrant"  # Default provider
    config: Dict = Field(default_factory=dict)
```

#### 2. Validate Early
```python
def __init__(self, config: MemoryConfig):
    if not config.llm:
        raise ValueError("LLM configuration is required")
    self.config = config
```

---

## Testing Guidelines

### Test Structure

#### Python Tests (pytest)
```
tests/
├── test_main.py          # Core Memory class tests
├── test_memory.py        # Memory operations (⚠️ 6 skipped async tests)
├── test_proxy.py         # Proxy functionality
└── conftest.py           # Shared fixtures
```

#### Test Patterns
```python
import pytest
from mem0 import Memory

@pytest.fixture
def memory_instance():
    """Shared memory instance for tests."""
    return Memory()

def test_add_memory(memory_instance):
    """Test adding a new memory."""
    messages = [
        {"role": "user", "content": "I love pizza"},
        {"role": "assistant", "content": "Great! I'll remember that."}
    ]
    result = memory_instance.add(messages, user_id="test_user")

    assert "results" in result
    assert len(result["results"]) > 0

@pytest.mark.asyncio
async def test_async_search():
    """Test async memory search."""
    # ⚠️ Currently skipped - needs implementation
    pass

@pytest.mark.skip(reason="Not implemented")
def test_future_feature():
    """Placeholder for future test."""
    pass
```

### Running Tests

```bash
# All tests
make test
# or
poetry run pytest tests/

# Specific file
poetry run pytest tests/test_main.py

# With coverage
poetry run pytest --cov=mem0 tests/

# Verbose output
poetry run pytest -v tests/

# Stop on first failure
poetry run pytest -x tests/

# Watch mode (requires pytest-watch)
poetry run ptw tests/
```

### Test Coverage Guidelines

1. **Core Operations**: 100% coverage required
   - Add, Search, Update, Delete, Get All

2. **Error Handling**: Test error paths
   - Invalid inputs
   - Connection failures
   - Timeouts

3. **Integration Tests**: Test with real providers (when possible)
   - Use test API keys
   - Clean up resources after tests

4. **Mock External Services**: For unit tests
   ```python
   from unittest.mock import Mock, patch

   @patch('mem0.llms.openai.OpenAI')
   def test_with_mocked_llm(mock_openai):
       mock_openai.return_value.generate.return_value = "response"
       # test code
   ```

### Known Test Issues (As of 2025-11-17)

**Skipped Tests** (need implementation):
- `tests/test_memory.py` - 6 async operation tests
- `embedchain/tests/loaders/test_gmail.py:22` - Gmail loader (import issue)
- `embedchain/tests/embedchain/test_add.py:23` - Sitemap test (performance)

---

## Common Tasks

### Task 1: Adding a New LLM Provider

**Steps:**
1. Create new file in `mem0/llms/`
   ```python
   # mem0/llms/new_provider.py
   from mem0.llms.base import LLMBase

   class NewProviderLLM(LLMBase):
       def __init__(self, config: NewProviderConfig):
           self.config = config
           # Initialize provider client

       def generate_response(self, messages, **kwargs):
           # Implementation
           pass
   ```

2. Create config in `mem0/configs/llms/`
   ```python
   # mem0/configs/llms/new_provider.py
   from pydantic import BaseModel, Field
   from mem0.configs.llms.base import BaseLlmConfig

   class NewProviderConfig(BaseLlmConfig):
       model: str = Field(default="default-model")
       api_key: str
       # other config fields
   ```

3. Register in factory (`mem0/utils/factory.py`)
   ```python
   class LlmFactory:
       @staticmethod
       def create(config):
           if config.provider == "new_provider":
               from mem0.llms.new_provider import NewProviderLLM
               return NewProviderLLM(config.config)
           # ... existing providers
   ```

4. Add tests
   ```python
   # tests/llms/test_new_provider.py
   def test_new_provider_llm():
       config = NewProviderConfig(api_key="test")
       llm = NewProviderLLM(config)
       response = llm.generate_response([{"role": "user", "content": "test"}])
       assert response is not None
   ```

5. Document in `docs/components/llms/`

### Task 2: Adding a New Vector Store

**Steps:**
1. Create implementation extending `VectorStoreBase`
2. Implement all abstract methods: `create_col`, `insert`, `search`, `delete`, `update`, `get`, `list_cols`, `delete_col`, `col_info`
3. Create config model
4. Register in `VectorStoreFactory`
5. Add tests for all operations
6. Document usage

### Task 3: Debugging Memory Issues

**Common Checks:**
```python
# 1. Verify configuration
print(memory.config.dict())

# 2. Check vector store connection
print(memory.vector_store.list_cols())

# 3. Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)

# 4. Inspect embeddings
embedding = memory.embedding_model.embed("test text")
print(f"Embedding dimension: {len(embedding)}")

# 5. Test LLM directly
response = memory.llm.generate_response([{"role": "user", "content": "test"}])
print(response)
```

### Task 4: Running OpenMemory Locally

```bash
cd openmemory

# Set up environment
cp api/.env.example api/.env
# Edit api/.env with your API keys

# Start with Docker Compose
docker-compose up -d

# Access:
# - UI: http://localhost:3000
# - API: http://localhost:8765
# - API Docs: http://localhost:8765/docs
```

### Task 5: Creating a Custom Memory Type

```python
# While MemoryType enum exists, extend functionality:
from mem0.configs.enums import MemoryType

# Use metadata to store custom type
result = memory.add(
    messages,
    user_id="user123",
    metadata={
        "memory_type": "custom_type",
        "importance": "high",
        "tags": ["work", "project_x"]
    }
)

# Search with custom filters
results = memory.search(
    query="project updates",
    user_id="user123",
    filters={"memory_type": "custom_type"}
)
```

---

## File Location Quick Reference

### Need to modify memory operations?
→ `mem0/memory/main.py`

### Need to add/modify LLM provider?
→ `mem0/llms/` + `mem0/configs/llms/` + `mem0/utils/factory.py`

### Need to add/modify embedding provider?
→ `mem0/embeddings/` + `mem0/configs/embedders/` + `mem0/utils/factory.py`

### Need to add/modify vector store?
→ `mem0/vector_stores/` + `mem0/configs/vector_stores/` + `mem0/utils/factory.py`

### Need to modify graph memory?
→ `mem0/memory/graph_memory.py` (Neo4j) or `memgraph_memory.py` (Memgraph)

### Need to modify REST API client?
→ `mem0/client/main.py`

### Need to modify REST API server?
→ `server/main.py`

### Need to modify OpenMemory?
→ `openmemory/api/` (backend) or `openmemory/ui/` (frontend)

### Need to modify TypeScript SDK?
→ `mem0-ts/src/`

### Need to add documentation?
→ `docs/` (add .mdx files)

### Need to modify CI/CD?
→ `.github/workflows/ci.yml` (tests) or `cd.yml` (deployment)

### Need to add examples?
→ `examples/` or `cookbooks/` (for Jupyter notebooks)

---

## Integration Points

### Framework Integrations

#### LangChain
```python
from mem0 import Memory
from langchain.chains import ConversationChain

memory_instance = Memory()

# Use in LangChain workflow
# See: docs/integrations/langchain
```

#### LangGraph
```python
# See: docs/integrations/langgraph
# Customer support bot example
```

#### CrewAI
```python
# See: docs/integrations/crewai
# Multi-agent memory sharing
```

#### AutoGen
```python
# See: cookbooks/mem0-autogen.ipynb
# Multi-agent conversation memory
```

#### Vercel AI SDK
```typescript
// See: vercel-ai-sdk/
import { Memory } from 'mem0ai';

// Integrate with Vercel AI SDK
```

### MCP (Model Context Protocol)

OpenMemory includes an MCP server for Claude integration:
```bash
cd openmemory
docker-compose up mcp_server

# Configure in Claude Desktop config
# See: openmemory/README.md
```

### Database Integrations

**Vector Stores:**
- Qdrant (default, in-memory or server)
- Pinecone (cloud)
- ChromaDB (local)
- Weaviate (local/cloud)
- FAISS (local, CPU-only)
- PgVector (PostgreSQL extension)
- Redis (with vector search)
- Elasticsearch, OpenSearch
- Azure AI Search
- Vertex AI Vector Search
- And more...

**Graph Databases:**
- Neo4j (with APOC plugins)
- Memgraph (temporal graphs)

**SQL Databases:**
- SQLite (default for history)
- PostgreSQL (supported)

---

## Debugging & Troubleshooting

### Common Issues

#### 1. "No API key found"
**Cause**: Missing environment variable or config
**Solution**:
```python
# Option 1: Environment variable
import os
os.environ["OPENAI_API_KEY"] = "sk-..."

# Option 2: Config object
from mem0.configs.llms.openai import OpenAIConfig

config = MemoryConfig(
    llm=OpenAIConfig(api_key="sk-...")
)
```

#### 2. "Vector store connection failed"
**Cause**: Vector store not running or wrong config
**Solution**:
```bash
# For Qdrant (default)
docker run -p 6333:6333 qdrant/qdrant

# Or use in-memory mode (no server needed)
from mem0.configs.vector_stores.qdrant import QdrantConfig

config = MemoryConfig(
    vector_store=QdrantConfig(
        provider="qdrant",
        config={"location": ":memory:"}
    )
)
```

#### 3. "Import error" for optional dependencies
**Cause**: Provider-specific package not installed
**Solution**:
```bash
# Install all providers
make install_all

# Or install specific provider
poetry add pinecone-client  # for Pinecone
poetry add chromadb         # for Chroma
poetry add neo4j           # for Neo4j
```

#### 4. "Embedding dimension mismatch"
**Cause**: Changed embedding model without recreating vector collection
**Solution**:
```python
# Delete and recreate collection
memory.vector_store.delete_col(collection_name)

# Or use different collection name
config = MemoryConfig(
    vector_store=VectorStoreConfig(
        config={"collection_name": "new_collection"}
    )
)
```

#### 5. Tests failing with "Not implemented"
**Cause**: Skipped tests for async operations
**Context**: See UPDATES.md - 6 async tests need implementation
**Action**: These are known TODOs, not your code issue

### Debugging Tools

#### Enable Logging
```python
import logging

# Set to DEBUG for verbose output
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

#### Inspect Memory State
```python
# Check all memories for a user
all_memories = memory.get_all(user_id="user123")
print(f"Total memories: {len(all_memories)}")

# Check history
history = memory.history(memory_id="mem_id_123")
print(history)

# List vector collections
collections = memory.vector_store.list_cols()
print(f"Collections: {collections}")
```

#### Test Individual Components
```python
# Test LLM independently
from mem0.llms.openai import OpenAILLM
from mem0.configs.llms.openai import OpenAIConfig

llm = OpenAILLM(OpenAIConfig(api_key="sk-..."))
response = llm.generate_response([
    {"role": "user", "content": "Hello"}
])
print(response)

# Test embedder independently
from mem0.embeddings.openai import OpenAIEmbedding

embedder = OpenAIEmbedding(config)
embedding = embedder.embed("test text")
print(f"Dimension: {len(embedding)}")
```

---

## DO's and DON'Ts

### ✅ DO

1. **DO use the factory pattern** when creating LLM/Embedder/VectorStore instances
2. **DO extend abstract base classes** when adding new providers
3. **DO use Pydantic models** for all configuration
4. **DO add type hints** to all Python functions
5. **DO write tests** for new functionality
6. **DO run linting** before committing (`make format sort lint`)
7. **DO use the Makefile** for common tasks
8. **DO check existing integrations** before adding new ones
9. **DO document** new features in `docs/`
10. **DO use poetry** for Python dependency management
11. **DO use pnpm** for TypeScript dependency management
12. **DO handle errors gracefully** with try/except
13. **DO log important events** with appropriate log levels
14. **DO clean up resources** in tests (delete test collections)
15. **DO follow the existing code structure** when adding new files

### ❌ DON'T

1. **DON'T install dependencies with pip** - use `poetry add`
2. **DON'T commit without running tests** - CI will fail
3. **DON'T commit without formatting** - pre-commit hooks will catch it
4. **DON'T hardcode API keys** - use environment variables or config
5. **DON'T break abstract base class contracts** - implement all required methods
6. **DON'T modify core memory logic** without discussing impact
7. **DON'T add print statements** for logging - use Python logging module
8. **DON'T commit .env files** - they're gitignored for security
9. **DON'T skip test writing** - test coverage is important
10. **DON'T use deprecated APIs** - check documentation for current best practices
11. **DON'T ignore type hints** - they help catch bugs early
12. **DON'T create new patterns** - follow factory pattern for providers
13. **DON'T mix async and sync** without proper handling
14. **DON'T leave TODO comments** without creating an issue
15. **DON'T push directly to main** - use feature branches and PRs

### ⚠️ BE CAREFUL WITH

1. **Async vs Sync**: Memory class has both sync and async methods - don't mix
2. **Session Scoping**: user_id, agent_id, run_id, actor_id - understand when to use each
3. **Graph Memory**: Requires Neo4j/Memgraph running - optional feature
4. **Embedchain**: Legacy component - maintained but not primary focus
5. **Telemetry**: PostHog tracking enabled - can be disabled in config
6. **Rate Limits**: LLM providers have rate limits - handle gracefully
7. **Vector Dimensions**: Must match across embedding model and vector store
8. **Breaking Changes**: This is a public package - semantic versioning matters

---

## Additional Resources

### Documentation
- **Main Docs**: https://docs.mem0.ai
- **API Reference**: https://docs.mem0.ai/api-reference
- **Quickstart**: https://docs.mem0.ai/quickstart
- **GitHub**: https://github.com/mem0ai/mem0

### Community
- **Discord**: https://mem0.dev/DiG
- **Twitter**: https://x.com/mem0ai
- **Email**: founders@mem0.ai

### Examples
- **Live Demo**: https://mem0.dev/demo
- **Chrome Extension**: Search "mem0" in Chrome Web Store
- **OpenMemory**: https://mem0.dev/openmemory

### Research
- **Paper**: https://mem0.ai/research
- **Benchmarks**: See `evaluation/` directory

---

## Quick Command Reference

```bash
# Development
make install          # Install basic dependencies
make install_all      # Install all optional dependencies
make test            # Run tests
make format          # Format code
make sort            # Sort imports
make lint            # Lint code
make docs            # Run docs server
make build           # Build package
make publish         # Publish to PyPI (maintainers only)
make clean           # Clean build artifacts

# Poetry
poetry shell         # Activate virtual environment
poetry add pkg       # Add dependency
poetry install       # Install from pyproject.toml
poetry update        # Update dependencies
poetry build         # Build distribution

# Testing
pytest tests/                    # Run all tests
pytest tests/test_main.py       # Run specific file
pytest -v                       # Verbose output
pytest -x                       # Stop on first failure
pytest --cov=mem0               # With coverage
pytest -k test_add              # Run tests matching name

# Git
git checkout -b feature/my-feature  # Create branch
git add .                           # Stage changes
git commit -m "feat: description"   # Commit (triggers pre-commit)
git push -u origin feature/my-feature  # Push branch

# Docker (OpenMemory)
docker-compose up -d             # Start services
docker-compose down              # Stop services
docker-compose logs -f           # View logs
docker-compose ps                # List services
```

---

## Changelog

### Version 1.0 (2025-11-17)
- Initial creation of CLAUDE.md
- Comprehensive codebase documentation
- Architecture patterns documented
- Common tasks and workflows added
- Quick reference sections created

---

**End of Guide**

This document should be updated regularly as the codebase evolves. Last reviewed: 2025-11-17

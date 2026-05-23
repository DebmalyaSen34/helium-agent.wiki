# Session-Scoped Long-Term Memory Engine

The system transitions the agent's memory away from persistent, static file storage (`memory.json`) and introduces a high-speed, thread-safe **in-memory SQLite database** with **automatic, context-aware prompt injection**.

---

## 1. Architectural Blueprint

```
+------------------+     (Initializes clean database in RAM)
|     main.py      | ------------------------------------------+
+------------------+                                           |
         |                                                     v
         | (User Query)                               +-----------------+
         v                                            |  SQLite In-Mem  |
+------------------+                                  |    Database     |
|    core/llm.py   | <=== (Auto-Retrieves Context)=== |    (:memory:)   |
+------------------+                                  +-----------------+
         |                                                     ^
         | (Executes ReAct Loop)                               |
         v                                                     |
+------------------+ (Tool calls: remember_fact / retrieve)   |
|   tools/registry | ------------------------------------------+
+------------------+
```

### Core Design Goals
1. **Strict Session Isolation**: Memory resides entirely in-memory (`:memory:`). The database initializes completely empty when the agent boots up ("wakes up") and self-destructs immediately when the Python process terminates ("goes to sleep"). No residual memory bleeds across separate runs.
2. **Zero-Turn Context Auto-Injection**: Rather than forcing the LLM to waste a ReAct execution loop manually querying `retrieve_facts`, the orchestration layer automatically scans the user's prompt, retrieves relevant facts from the database, and injects them directly into the system prompt's context.
3. **Legacy Tool Support**: The agent's existing ReAct tools (`remember_fact` and `retrieve_facts`) remain fully compatible but map directly to the in-memory SQLite tables, yielding microsecond-level access times.

---

## 2. Technical Components

### A. The Thread-Safe Singleton Engine
The system utilizes a thread-safe singleton connection manager, `SessionMemoryManager`, in [tools/memory_ops.py](file:///Users/debmalyasen/developement/jarvis/tools/memory_ops.py) to manage the RAM-based connection across multiple parallel threads (e.g. concurrent speech recognition tasks).

```python
class SessionMemoryManager:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls, *args, **kwargs):
        with cls._lock:
            if cls._instance is None:
                cls._instance = super().__new__(cls)
                cls._instance._initialized = False
            return cls._instance
```

On startup, [main.py](file:///Users/debmalyasen/developement/jarvis/main.py) calls `initialize_session()`, which establishes a clean table schema:

```sql
CREATE TABLE IF NOT EXISTS session_memories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    fact TEXT UNIQUE NOT NULL,
    category TEXT CHECK(category IN ('facts', 'preferences')),
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX IF NOT EXISTS idx_memories_fact ON session_memories(fact);
```

### B. Stopword-Filtered Keyword Search
To retrieve memories relevant to a user's prompt without introducing heavy external NLP dependencies (like SpaCy, which can slow down local operations), the system implements an optimized, case-insensitive keyword retrieval algorithm:
1. Splits the incoming query into individual words.
2. Strips all punctuation and filters out grammatical **stopwords** (e.g. *the, and, for, is, what*).
3. Executes a case-insensitive `LIKE` matching query for each high-value keyword in the SQLite database, ordering results by recency.
4. Deduplicates matching rows and returns a ranked list of relevant facts.

---

## 3. The Auto-Injection Pipeline

Every user prompt entering [core/llm.py](file:///Users/debmalyasen/developement/jarvis/core/llm.py) undergoes automated semantic retrieval in `build_messages(prompt)` before the LLM is queried. 

If keywords in the user query match saved memories, the system automatically formats and appends them to the system prompt's context:

```
=================================== SYSTEM INSTRUCTIONS ===================================
You are Helium, an advanced AI companion...

=== RELEVANT SESSION MEMORIES ===
- My name is Debmalya.
- I prefer dark mode in all my applications.
===========================================================================================
```

### Advantages of Context Injection
- **Zero Latency**: Eliminates the network, reasoning, and token overhead of forcing the model to issue an intermediate `retrieve_facts` tool call.
- **Improved Alignment**: The model immediately formats its very first token response to conform to the retrieved preferences (e.g. producing Python code because the session memory indicates Python is the user's favorite language).

---

## 4. Verification & Testing

The system's behavior and constraints are validated via automated tests in [tests/test_session_memory.py](file:///Users/debmalyasen/developement/jarvis/tests/test_session_memory.py), covering:
- **Clean Boots**: Verifies that new database connections starts strictly empty.
- **Inference & Categorization**: Asserts that `_infer_category` separates standard facts from user preferences.
- **Stopword Filtering**: Ensures common grammatical helper words do not pollute or trigger irrelevant SQL queries.
- **Memory Boundaries**: Confirms that calling `initialize_session()` successfully wipes out all database records, asserting the session-scoped design.
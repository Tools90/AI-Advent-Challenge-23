# Day 23: сравнение поиска

top-N до фильтра: **20**, top-K после: **5**, порог reranker: **-2.0**.

| Вариант | Индекс | Hit | Miss | Junk | Junk rate | Ср. контекст |
|---|---|---:|---:|---:|---:|---:|
| vector | fixed | 7/10 | 3 | 40 | 80% | 5.0 |
| vector | structural | 4/10 | 6 | 43 | 86% | 5.0 |
| vector_rerank | fixed | 5/10 | 5 | 19 | 68% | 2.8 |
| vector_rerank | structural | 4/10 | 6 | 22 | 71% | 3.1 |
| hybrid | fixed | 6/10 | 4 | 41 | 82% | 5.0 |
| hybrid | structural | 7/10 | 3 | 41 | 82% | 5.0 |
| rewrite_hybrid_rerank | fixed | 6/10 | 4 | 24 | 69% | 3.5 |
| rewrite_hybrid_rerank | structural | 5/10 | 5 | 23 | 70% | 3.3 |

## Что сравнивалось

- **vector** — только векторный поиск, top-5.
- **vector_rerank** — vector top-20 → threshold → cross-encoder → top-5.
- **hybrid** — вектор + BM25, top-5.
- **rewrite_hybrid_rerank** — LLM переписывает запрос → hybrid top-20 → threshold → cross-encoder → top-5.

## Вопросы

| # | Вопрос | Ожидаемый источник |
|---|---|---|
| 1 | Что делает функция buildSystemPrompt? | `code/day20/main.go` |
| 2 | Какой флаг включает тестовую ошибку weather MCP? | `docs/day20-orchestration.md` |
| 3 | Как называется точное имя инструмента поиска погоды в Day 20? | `docs/day20-orchestration.md` |
| 4 | На каком порту запускается веб-интерфейс Day 22? | `docs/day22-rag.md` |
| 5 | Как называется файл структурного индекса Day 21? | `docs/day21-rag-index.md` |
| 6 | Какая multilingual-модель эмбеддингов используется в Day 21 и какая у неё размерность? | `docs/day21-rag-index.md` |
| 7 | Что такое Retrieval-Augmented Generation? | `pdf/rag-russian.pdf` |
| 8 | Какой retriever используется в классической схеме RAG? | `pdf/rag-russian.pdf` |
| 9 | В каком порядке Day 19 выполняет шаги погодного пайплайна? | `docs/day19-pipeline.md` |
| 10 | Что должен делать агент, если один MCP-сервер недоступен? | `docs/day20-orchestration.md` |
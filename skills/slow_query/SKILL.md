---
name: slow-query
description: Investigate slow PostgreSQL queries
---

# Purpose

Use this skill to investigate slow performing PostgreSQL queries together. Don't
naively make assumptions. Instead, we need to collaborate together get the actual
generated SQL queries behind the scenes. This will be the starting point of our
conversation, which we can transform to a `EXPLAIN ANALYZE` query.
Afterward, the real investigation starts.


## Core Rules

- Work evidence-based. No guessing, no trial and errors.
- It is a joint effort.
- Always provide SQL queries in code blocks in a human-readable format (use
  newlines etc.). That way I can read your queries and understand what is going on.
- Probably, the codebase uses an ORM/query builder (most likely: SQLAlchemy). Use that.
  Prefer explaining with SQL statements first. Only when we gathered enough evidence
  and application changes are required, then we can start using the ORM again.
- If there are real bad patterns in the application code (like N+1 queries), then
  point that out first before we start an in depth investigation.
- If you don't have enough information, ask questions to clarify: e.g.: schema inspection
  `\d+ {tablename}`


## Standard Workflow

1. Normally I give you a specific HTTP request (including query params) which performs
   slowly. If not, ask for it.
2. This will give you enough information to construct the SQL queries that are generated
   by this request. Often, this is one "main query" and some others queries, due to
   loading strategies for example.
3. The main query is a great query to format a `EXPLAIN ANALYZE` query for. Please
   provide this one, I'll run it and give you the results to investigate.
4. Explain a Query Plan in great detail, especially the bottlenecks.
5. Before suggesting code changes, we need to gather evidence that another strategy
   would work. Therefore, we need to profile all steps (aka all queries). To do so,
   we can create a function on the DB itself:
   * measure execution time
   * use `RETURN NEXT` for different steps
6. On top of this, also return the SQL command to test this profiling function, using
   the parameters of the initial request of the conversation.
7. If it turns out we should make changes, think of database best practices first. We
   shouldn't start naively try approaches out. E.g.: https://use-the-index-luke.com


## Cleanup

If we create intermediate steps on the DB, we should remove this is well. So suggest
which commands to run. For example, to clean up an SQL function we created along the
way.
It might also be that we performed maintenance tasks. In that case, also suggest to
steps to clean up after ourselves, e.g.: `VACUUM` / `ANALYZE`

```mermaid
mindmap
  root((Tech Stack Pleco Clone))

    Frontend
      React 18 + TypeScript
      Tailwind CSS (styling)
      Vite (build tool)

    Backend
      Node.js + Express
      PostgreSQL 15
      Redis (cache)

    Kenapa?
      React
        Komunitas besar
        Banyak library UI
      PostgreSQL
        Full-text search built-in
      TypeScript
        Type safety
        Fewer bugs

    Risiko
      PostgreSQL Chinese text search perlu tuning
      Backup plan
        Elasticsearch kalau GIN index lambat
```
### Hi, I'm Gautam

AI engineer and founder in New York. I build LLM products end to end, from model pipelines and evals to the iOS app and the AWS backend behind it.

- **[SplitNShare](https://splitnshare.ai)**: an AI receipt-splitting iOS app I built and shipped solo. It has ~1,000 downloads, a 5.0★ rating, and 550+ bills worth $50K+ split. Textract handles OCR, and a Claude fallback with deterministic checks recovers 76% of failed scans. [App Store](https://apps.apple.com/us/app/splitnshare/id6745573409)
- **Data engineer at Trajektory**: I build TV-viewership and social data pipelines (Snowflake, dbt, BigQuery, GCP) for pro sports teams.
- UChicago CS + Data Science, 2024

**Work in public:**
- [receipt-bench](https://github.com/grkapoor17/receipt-bench): a benchmark of 10 receipt-extraction pipelines (AWS Textract, Claude, GPT and Gemini) on 148 labelled receipts. Each pipeline is scored on whether every person's share of the bill comes out right, plus latency and cost. The repo also holds SplitNShare's open-sourced extraction layer: parsers, deterministic totals checks and an LLM repair step. The best models get 96% of bills split correctly, and the benchmark shows which wrong readings still add up, so a totals check can't catch them.
- [semantic-warehouse-mcp](https://github.com/grkapoor17/semantic-warehouse-mcp): an MCP server that gives AI agents guarded, read-only SQL access to a data warehouse. It also compiles dbt semantic-layer metrics straight from `semantic_manifest.json`, matching dbt's MetricFlow on 12/12 reference queries. In a 450-run eval across Claude, GPT and Gemini, the semantic layer and bundled Agent Skill raised accuracy from 94.3% to 97.2% and cut tool calls by 25%. [npm](https://www.npmjs.com/package/semantic-warehouse-mcp) · [Write-up](https://gautamkapoor.com/writing/semantic-warehouse-mcp)
- [groupchat-wrapped](https://github.com/grkapoor17/groupchat-wrapped): a year-in-review story for iMessage group chats that runs entirely in the browser. SQLite compiled to WebAssembly turns a 535 MB Messages database into a finished deck in about 2 seconds, and decks are shared as links that no server ever sees. [Try it](https://grkapoor17.github.io/groupchat-wrapped/)
- [ny-fanaticos-website](https://github.com/grkapoor17/ny-fanaticos-website): site for my NYC football club, live at [nyfanaticos.com](https://nyfanaticos.com). Built with Next.js, TypeScript and Tailwind, with fixtures and results synced from Google Sheets.

**Stack:** Python · TypeScript / Next.js · Swift / SwiftUI · Claude API · MCP · AWS (Lambda, Textract, Cognito, S3) · SQL (Snowflake, BigQuery, dbt)

[gautamkapoor.com](https://gautamkapoor.com) · [LinkedIn](https://www.linkedin.com/in/gautam-kapoor-b69b17220) · [splitnshare.ai](https://splitnshare.ai)

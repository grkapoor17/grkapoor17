### Hi, I'm Gautam

Data & AI engineer in New York. I build data systems and the AI that runs on them: pipelines and warehouses, and the LLM agents and evals built on top.

- **Data engineer at Trajektory**: I build the TV-viewership and social data pipelines (Snowflake, dbt, BigQuery, GCP) that pro sports teams use to value their sponsorships, including a 200 TB warehouse migration.
- UChicago CS + Data Science, 2024

**Data systems:**
- [Ballon d'Or leaderboard](https://github.com/grkapoor17/football-analytics): who should win the Ballon d'Or vs. who the jury will pick, rebuilt every night. A pipeline on AWS Step Functions and Lambda pulls 24,000+ matches (top-5 leagues, Champions League and five international tournaments) from API-Football into Databricks behind a data-quality gate, all in Terraform. Databricks SQL ranks players on the award's official criteria against their own position, and a ridge-regression model of how past juries voted puts the real winner in its top 3 for 4 of 5 awards (tested leave-one-award-out). [Live site](https://d3saew43kk3ytz.cloudfront.net)

**AI on the data layer:**
- [semantic-warehouse-mcp](https://github.com/grkapoor17/semantic-warehouse-mcp): an MCP server that gives AI agents guarded, read-only SQL access to a data warehouse. It also compiles dbt semantic-layer metrics straight from `semantic_manifest.json`, matching dbt's MetricFlow on 12/12 reference queries. In a 450-run eval across Claude, GPT and Gemini, the semantic layer and bundled Agent Skill raised accuracy from 94.3% to 97.2% and cut tool calls by 25%. [npm](https://www.npmjs.com/package/semantic-warehouse-mcp) · [Write-up](https://gautamkapoor.com/writing/semantic-warehouse-mcp)
- [receipt-bench](https://github.com/grkapoor17/receipt-bench): a benchmark of 10 receipt-extraction pipelines (AWS Textract, Claude, GPT and Gemini) on 148 labelled receipts. Each pipeline is scored on whether every person's share of the bill comes out right, plus latency and cost. The best models get 96% of bills split correctly, and the benchmark shows which wrong readings still add up, so a totals check can't catch them. [Write-up](https://gautamkapoor.com/writing/receipt-bench)
- **[SplitNShare](https://splitnshare.ai)**: an AI receipt-splitting iOS app I built and shipped solo, with ~1,000 downloads, a 5.0★ rating, and 550+ bills worth $50K+ split. Textract handles OCR, and a Claude fallback with deterministic checks recovers 76% of failed scans, on a serverless AWS backend. [App Store](https://apps.apple.com/us/app/splitnshare/id6745573409)

**Other projects:**
- [groupchat-wrapped](https://github.com/grkapoor17/groupchat-wrapped): a year-in-review story for iMessage group chats that runs entirely in the browser. SQLite compiled to WebAssembly turns a 535 MB Messages database into a finished deck in about 2 seconds, and decks are shared as links that no server ever sees. [Try it](https://grkapoor17.github.io/groupchat-wrapped/)
- [ny-fanaticos-website](https://github.com/grkapoor17/ny-fanaticos-website): site for the NYC football club I captain, live at [nyfanaticos.com](https://nyfanaticos.com). Built with Next.js, TypeScript and Tailwind, with fixtures and results synced from Google Sheets.

**Stack:** Python · SQL (Snowflake, BigQuery, Databricks, dbt, DuckDB) · GCP · AWS (Lambda, Step Functions, S3, CloudFront, Textract, Cognito) · Terraform · Claude API · MCP · TypeScript / Next.js / Vue · Swift / SwiftUI

[gautamkapoor.com](https://gautamkapoor.com) · [LinkedIn](https://www.linkedin.com/in/gautam-kapoor-b69b17220) · [splitnshare.ai](https://splitnshare.ai)

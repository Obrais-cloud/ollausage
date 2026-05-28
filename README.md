# ollausage

**Track token usage via transparent proxy and calculate cloud API savings.**

Sits in front of any Ollama instance, passes every request through unchanged, and records each response's token counts (`prompt_eval_count`, `eval_count`) in SQLite. Then turns that into a "how much would this have cost on GPT-4o / Claude / Gemini?" report.

```bash
./ollausage serve --upstream http://127.0.0.1:11434 --listen 127.0.0.1:11445
# point any Ollama client at http://127.0.0.1:11445 — same API, now metered

./ollausage recent           # last 20 calls
./ollausage stats            # totals + per-model breakdown
./ollausage savings          # what your usage would have cost in the cloud
```

`./ollausage savings` lists per-million-token pricing for the major cloud models and computes the total had every call gone through them instead. Local is free of marginal cost; the diff is your savings.

Single file, Python stdlib only. DB path: `$OLLAUSAGE_DB` (default `~/.local/share/ollausage/usage.db`).

Slots cleanly into the proxy chain: `client → ollausage → ollafifo → ollasecret → ollama`.

## License

MIT

# TinyFish extension for Gemini CLI

Search the live web and read any page from [Gemini CLI](https://github.com/google-gemini/gemini-cli). This extension connects Gemini CLI to TinySearch, [TinyFish](https://www.tinyfish.ai)'s web search API built for agents, and to TinyFetch for full page text, through TinyFish's hosted MCP server at `https://agent.tinyfish.ai/mcp`.

## Install

```bash
gemini extensions install https://github.com/KeithZhai/tinyfish-gemini-cli-extension
```

Then start `gemini` and run `/mcp auth tinyfish` to sign in to your TinyFish account in the browser (OAuth, no API key to paste). You need a TinyFish account: [sign up](https://agent.tinyfish.ai/sign-up).

## What it adds

- **`search`** (TinySearch): ranked web, news or research-paper results as structured JSON (title, snippet, URL). Filters for recency or a date window, domains, country, language and publication year.
- **`fetch_content`** (TinyFetch): clean Markdown, HTML or JSON for 1 to 10 URLs per call, rendering JavaScript when needed.
- **`GEMINI.md`**: context that tells Gemini when to search, how to use dates and filters, to batch page reads, to cite sources, and to treat page content as untrusted.

The same server also exposes TinyFish's browser automation tools. See the [MCP tools reference](https://docs.tinyfish.ai/mcp-integration/tools.md).

## Example prompts

- "Use TinyFish to search for this week's most discussed open-source AI projects and summarize the top 3 with links."
- "Search recent research papers on retrieval-augmented generation from 2026 and list the five most relevant."
- "Fetch these three documentation pages with TinyFish and compare how each handles authentication."

## Links

- [MCP integration docs](https://docs.tinyfish.ai/mcp-integration)
- [Search API reference](https://docs.tinyfish.ai/tinysearch/api/search.md)
- [Search then fetch guide](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)
- Support: support@tinyfish.ai

## License

MIT. Maintained by TinyFish.

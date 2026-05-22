# wordcli

> **AI Word CLI** — generate real, editable `.docx` documents from natural-language prompts. Part of the **OfficeCLI** toolkit.

[![npm](https://img.shields.io/badge/npm-officecli-red?logo=npm)](https://www.npmjs.com/package/officecli)
[![Website](https://img.shields.io/badge/site-officecli.io-1f6feb)](https://officecli.io)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/ezAHMkdG)

---

## What wordcli does

Turn a written prompt into a real Word document from your terminal — no templates, no manual formatting, no Word app required.

```bash
npm install -g officecli

officecli new docx "Product Launch Brief" \
  --prompt "Audience, positioning, key messages, launch timeline, risk register, next steps."
```

Behind the scenes:

- 🧠 Plans headings, sections, and lists from your prompt
- 📤 Writes a real `.docx` you can open in Word, Pages, Google Docs, WPS
- 🔗 Returns a public preview URL when online publishing is configured
- ⚙️ Drives PRDs, RFCs, design docs, launch briefs, release notes, memos, runbooks

## Tools in this org

### 📝 [wordcli/wordcli](https://github.com/wordcli/wordcli) — Word CLI

The full README, command cheatsheet, and advanced configuration live there.

## Sibling document CLIs

wordcli is one of three document generators sharing the same install and prompt-driven workflow:

- 🎞️ [pptcli](https://github.com/pptcli/pptcli) — `officecli new pptx`
- 📊 [excelcli](https://github.com/excelcli/excelcli) — `officecli new xlsx`
- 🧰 [officecli](https://github.com/officecli/officecli) — the unified toolkit (PPTX + XLSX + DOCX + Report + Image)

## Links

- 🌐 Website — [officecli.io](https://officecli.io)
- 📦 npm — [`officecli`](https://www.npmjs.com/package/officecli)
- 💬 Discord — [join](https://discord.gg/ezAHMkdG)
- 🤖 Claude Code plugin — `/plugin install officecli@officecli`

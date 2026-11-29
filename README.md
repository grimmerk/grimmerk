## 👋 Hi, I'm Grimmer Kang [![Linkedin](https://img.shields.io/badge/-LinkedIn-0077b5?style=flat&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/grimmerk/)

Tech Lead at [Fireflies.ai](https://fireflies.ai), building agentic AI systems and LLM architecture for meeting intelligence at scale.

15+ years in software engineering, with a physics background (BS + MS). I've worked across AI, medical imaging, astronomy ([CARTA](https://cartavis.org/), an international C++/JS open-source project at Academia Sinica), IoT, and streaming — primarily in TypeScript, Python, and C/C++.

Beyond code, I've built and led mobile and full-stack engineering teams and introduced Agile practices across organizations.

**Currently into:** LLM agent architecture, RAG systems, context engineering, MCP tooling · Contributor to the [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)

Speaker at Claude Code Workshop Taipei 2026 · Fukuoka Claude Meetup 2026 · [FOSSASIA 2025](https://eventyay.com/e/4c0e0c27/session/9824) · [PyCon TW](https://tw.pycon.org/2021/zh-hant/conference/talk/214) · [PyCon APAC](https://2021.th.pycon.org/pages/speakers) · [COSCUP](https://coscup.org/2021/zh-TW/session/CGDY3P) | [grimmer.io](https://grimmer.io)

## Open-source projects

#### Tools for AI coding agents

1. **[matchapack](https://github.com/grimmerk/matchapack)** — `npm ci`, `npm install` and Yarn 1 with copy-on-write clones: ten git worktrees of a project, one per branch or per AI coding agent, take about the disk space of one, and every `node_modules` is the one plain npm or Yarn would build. macOS and Linux. [crates.io](https://crates.io/crates/matchapack)
2. **[memsaga](https://github.com/grimmerk/memsaga)** — Version control and two-way sync for Claude Code's memory, skills and config: every change is a commit named after the Claude Code session it came from, in a git repository you own, and edits made on GitHub or another machine come back. [memsaga.grimmer.io](https://memsaga.grimmer.io) · [crates.io](https://crates.io/crates/memsaga)
3. **[CodeV](https://github.com/grimmerk/codev)** — macOS app for Claude Code sessions and VS Code/Cursor projects ([more below](#featured)). [Mac App Store](https://apps.apple.com/us/app/switchv/id1663612397) · [GitHub releases](https://github.com/grimmerk/codev/releases/latest)

#### Developer Tools

4. [Visual Studio Code Back and Forward button](https://marketplace.visualstudio.com/items?itemName=grimmer.vscode-back-forward-button) — **80,000+ installs**
5. [termtitle](https://pypi.org/project/termtitle/) — Python CLI to change macOS terminal title. PyPI, 26,000+ downloads

#### Libraries

6. [@firefliesai/schema-forge](https://github.com/firefliesai/schema-forge) — TypeScript classes to JSON Schema, with OpenAI, Anthropic and Google Gemini function calling (tool) formats. Created in the Fireflies.ai org
7. [d4c-queue](https://www.npmjs.com/package/d4c-queue) — TypeScript in-memory task queue. Sync/async, decorators, throttle, concurrency. 100% test coverage. 15,000+ downloads
8. [@d4c/numjs](https://www.npmjs.com/package/@d4c/numjs) — NumPy-like TypeScript lib for browser/Node.js. 20,000+ downloads

#### Medical Imaging

9. [Medical DICOM Image Viewer](https://chrome.google.com/webstore/detail/dicom-image-viewer/ehppmcooahfnlfhhcflpkcjmonkoindc) — Chrome extension + [Web version](https://grimmer.io/dicom-web-viewer/), 3,000+ users. Built with Pyodide (Python in browser) + React. [source](https://github.com/grimmerk/embedded-pydicom-react-viewer)

#### Chrome Extensions

10. [GitHub inline code color editor](https://chrome.google.com/webstore/detail/github-inline-code-color/ancifpojcglbcoilgkpeiphjenigogmb)
11. [Gmail pagination slider](https://chrome.google.com/webstore/detail/gmail-pagination-slider/bcjhpmecgoejigiojamklcbfnfnfgnal)

<details>
<summary><strong>Other notable projects</strong> — AI/ML, full-stack, mobile</summary>

- [alphago-zero-tictactoe-js](https://github.com/grimmerk/alphago-zero-tictactoe-js) — AlphaZero/TensorFlow.js game framework, train or play tic-tac-toe AI in browser
- [AI+Electron face finder](https://github.com/grimmerk/electron-face-finder) — Desktop app using deep learning to find similar faces. Electron + Python WebSocket server + trained NN model
- [search-github-starred](https://github.com/grimmerk/search-github-starred) — Full-text search your GitHub starred repos. React, Go, Elasticsearch, Redis
- [maolife](https://github.com/grimmerk/maolife) — React Native pet respiratory rate tracker (previously published on iOS/Android)

</details>

## Talks

All slides: [slides.grimmer.io](https://slides.grimmer.io/)

1. **Fukuoka | Claude Meetup** (Japan, Nov 29, 2026): Letting Claude clean up its memory without fear (memsaga) — [slide](https://slides.grimmer.io/s/memsaga-fukuoka) (日本語 / English)
2. **Claude Code Workshop** (Taipei, Nov 26, 2026): Git history for CLAUDE.md, memory and skills (memsaga) — [slide](https://slides.grimmer.io/s/memsaga-taipei-2026-11)
3. **FOSSASIA Summit 2025** (Bangkok): [CodeV: Streamlining Developer Workflow with an Open Source VS Code Launcher](https://eventyay.com/e/4c0e0c27/session/9824) — [slide](https://slides.com/grimmer/fossasia-2025-switchv-streamlining-developer-workflow-with-an-open-source-vs-code-launcher) · [video](https://www.youtube.com/watch?v=o5Y29yEV6BA)
4. **PyCon APAC 2021** (Thailand): Use Pyodide to run Python in browsers — rendering medical DICOM files. [slide](https://slides.com/grimmer/pyconapac_pyodide_dicom_viewer) · [video](https://youtu.be/kd4C6KNbHT4)
5. **PyConTW 2021**: Use Pyodide to run Python in browsers — rendering medical DICOM files. [slide](https://slides.com/grimmer/intro_pyodide_medical_dicom_viewer/) · [mandarin video](https://www.youtube.com/watch?v=Wk6sePJb26o)
6. **COSCUP 2021**: Synchronization & concurrency in JavaScript — introducing [d4c-queue](https://www.npmjs.com/package/d4c-queue). [slide](https://slides.com/grimmer/intro_js_ts_task_queuelib_d4c/fullscreen) · [mandarin video](https://www.youtube.com/watch?v=_wxSAEts35w)

## Featured

<table><tr>
<td width="50%" valign="top"><a href="https://github.com/grimmerk/matchapack"><img src="assets/matchapack-icon.png" width="80" alt="matchapack icon: a matcha cake for the shared store, small blocks cloned from it"></a><br>
<strong><a href="https://github.com/grimmerk/matchapack">matchapack</a></strong> — copy-on-write <code>node_modules</code> for npm and Yarn 1: ten git worktrees of a project take about the disk space of one, and every <code>node_modules</code> is the one plain npm or Yarn would build.<br><br>
<a href="https://github.com/grimmerk/matchapack#install">Install</a> · <a href="https://crates.io/crates/matchapack">crates.io</a></td>
<td width="50%" valign="top"><a href="https://github.com/grimmerk/codev"><img src="assets/codev-icon.png" width="80" alt="CodeV app icon"></a><br>
<strong><a href="https://github.com/grimmerk/codev">CodeV</a></strong> — a macOS app for Claude Code sessions: list, search and resume every session, see which ones are working, idle or waiting for you, and jump to the terminal each one runs in. It also switches VS Code and Cursor projects.<br><br>
<a href="https://github.com/grimmerk/codev/releases/latest">Download</a> · <a href="https://apps.apple.com/us/app/switchv/id1663612397">Mac App Store</a> (without sessions) · <a href="https://www.youtube.com/watch?v=o5Y29yEV6BA">FOSSASIA 2025 talk</a></td>
</tr></table>

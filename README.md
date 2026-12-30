<div align="center">
  <img src="https://raw.githubusercontent.com/Cagrik34/Cagrik34/main/github_banner.jpg" alt="Çağrı Giray Keşan (Cagri Giray Kesan), Full-Stack & AI Engineer" width="100%" />

  <h1>Çağrı Giray Keşan</h1>

  <h3>Full-Stack & AI Engineer</h3>

  <p>
    Building end-to-end software systems at the intersection of modern web development, applied AI, and software architecture.<br/>
    Focused on hybrid RAG, local-first AI systems, developer tooling, and engineering automation.
  </p>

  <p>Based in Istanbul, Türkiye · Open-Source Contributor</p>
</div>

## Tech Stack

<div>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" title="React" alt="React" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" title="TypeScript" alt="TypeScript" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nextjs/nextjs-original.svg" title="Next.js" alt="Next.js" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" title="Python" alt="Python" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" title="FastAPI" alt="FastAPI" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" title="Node.js" alt="Node.js" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlite/sqlite-original.svg" title="SQLite" alt="SQLite" width="40" height="40"/>&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" title="Docker" alt="Docker" width="40" height="40"/>&nbsp;
</div>

## GitHub Stats

<p align="center">
  <a href="https://github.com/Cagrik34"><img src="https://github-readme-stats-anuraghazra1.vercel.app/api?username=Cagrik34&count_private=true&show_icons=true&include_all_commits=true&title_color=e6f1ff&text_color=bcd0e6&icon_color=4aa8ff&bg_color=0a0f1a&border_color=e6f1ff&border_radius=8" alt="GitHub Stats" width="390" /></a>
  <a href="https://github.com/Cagrik34"><img src="https://my-streak-stats-psi.vercel.app/?user=Cagrik34&timezone=Europe/Istanbul&background=0a0f1a&border=e6f1ff&stroke=30363D&ring=FF8C00&fire=FF8C00&currStreakNum=FF8C00&currStreakLabel=FF8C00&sideNums=38BDF8&sideLabels=38BDF8&dates=94A3B8&border_radius=8" alt="GitHub Streak" width="390" /></a>
</p>

## Open-Source Contributions

Independent contributions merged into the official Microsoft and Google open-source repositories.

| Repository | Pull Request | Contribution |
| :--- | :--- | :--- |
| [microsoft/PhiCookBook](https://github.com/microsoft/PhiCookBook) | [#571](https://github.com/microsoft/PhiCookBook/pull/571) · Merged | Local hybrid RAG reference implementation using SQLite FTS5 (BM25), dense retrieval, Reciprocal Rank Fusion, grounded citations, and Phi-4-mini through Microsoft Foundry Local SDK. |
| [google-gemini/cookbook](https://github.com/google-gemini/cookbook) | [#1347](https://github.com/google-gemini/cookbook/pull/1347) · Merged | Hybrid RAG reference implementation combining SQLite FTS5 (BM25), Gemini embeddings, Reciprocal Rank Fusion, and grounded answer synthesis. |

I am proud to have contributed to Microsoft's PhiCookBook and Google's Gemini Cookbook, both meaningful milestones in my open-source engineering journey.

## Selected Projects

### [Zenith AI | Local-First Full-Stack RAG Assistant](https://github.com/Cagrik34/microsoft-foundry-local-rag-assistant)

`Python` · `FastAPI` · `React` · `TypeScript` · `Foundry Local SDK` · `SQLite FTS5` · `Docker`

An open-source, privacy-focused full-stack Retrieval-Augmented Generation (RAG) assistant initially developed during the Microsoft Türkiye AI Innovators Summer Program and independently extended beyond the program.

- On-device inference using Phi-4-mini and Qwen3 embedding models.
- Hybrid retrieval combining SQLite FTS5 (BM25), dense embeddings, and Reciprocal Rank Fusion (RRF).
- Modular React frontend and asynchronous FastAPI backend with real-time SSE streaming.
- Structure-aware document ingestion, grounded citations, and interactive source references.
- Automated evaluation workflows for retrieval quality, faithfulness, groundedness, and response reliability.
- Offline speech recognition using faster-whisper and text-to-speech capabilities.

[Repository](https://github.com/Cagrik34/microsoft-foundry-local-rag-assistant)

### [Hybrid RAG Issue & PR Assistant | GitHub Action](https://github.com/Cagrik34/hybrid-rag-action)

`Node.js 24` · `GitHub Actions` · `GitHub Models` · `BM25` · `RRF` · `@vercel/ncc`

An open-source GitHub Action for repository-aware issue and pull request automation, published on GitHub Marketplace.

- Combines Okapi BM25 with deterministic token and bigram feature-vector retrieval using cosine similarity.
- Applies Reciprocal Rank Fusion to combine retrieval rankings.
- Uses structure-aware Markdown chunking and repository line-range citations.
- Integrates GitHub Models inference with an observable deterministic fallback.
- Executes natively on Node.js 24 through a standalone bundled distribution.
- Includes prompt-injection defense boundaries, dependency auditing, and CI-enforced bundle synchronization.
- Provides Python reference integrations for LangChain, LlamaIndex, Dify, Haystack, and  [GitHub Marketplace](https://github.com/marketplace/actions/hybrid-rag-issue-pr-assistant)

### [Zenith Istanbul | 3D Software Architecture Visualizer & CI Gatekeeper](https://github.com/Cagrik34/zenith-istanbul)

`JavaScript` · `Node.js` · `Three.js` · `WebGL` · `Graph Theory` · `CI/CD`

An open-source, local-first software architecture visualization and static code analysis tool inspired by the urban topology of Istanbul.

- Transforms JavaScript and TypeScript codebase dependencies into interactive 3D visualizations.
- Detects circular dependencies using an iterative implementation of Tarjan's Strongly Connected Components (SCC) algorithm.
- Includes architectural boundary validation and security-oriented static analysis.
- Provides headless command-line validation and standalone HTML reporting for CI/CD workflows.
- Uses locally bundled resources to support offline execution.

[Repository](https://github.com/Cagrik34/zenith-istanbul) · [Live Demo](https://cagrik34.github.io/zenith-istanbul/)

### [Zenith Nexus | Local-First Developer Intelligence Platform](https://github.com/Cagrik34/zenith-nexus)

`React` · `TypeScript` · `Vite` · `Web Workers` · `SQLite FTS5` · `WebAssembly` · `Vitest`

An open-source, browser-native developer intelligence platform combining codebase analysis, knowledge management, and developer utilities.

- **RepoSense:** Codebase dependency analysis and interactive topology visualization.
- **MindVault:** Local technical note and code snippet management using SQLite FTS5 and BM25.
- **DevForge:** JSON-to-TypeScript and Zod generation, cURL-to-Fetch translation, and WebAssembly-based execution.
- Browser-native computation, modular frontend architecture, error boundaries, and automated testing.

[Repository](https://github.com/Cagrik34/zenith-nexus) · [Live Demo](https://cagrik34.github.io/zenith-nexus/)

### [Zenith Atlas | Local-First Quantitative Analytics Platform](https://github.com/Cagrik34/zenith-atlas)

`React` · `TypeScript` · `Vite` · `Web Workers` · `IndexedDB` · `Canvas API` · `PWA`

An open-source, browser-native quantitative financial analytics platform designed around client-side computation and local data storage.

- Quantitative portfolio analysis using Black-Litterman allocation, Hierarchical Risk Parity (HRP), and Monte Carlo simulation.
- Modular portfolio risk assessment, macroeconomic analysis, and financial data processing.
- Interactive financial visualization using Canvas-based rendering and Squarified Treemaps.
- Web Worker-based computation, client-side PDF reporting, and automated testing.

[Repository](https://github.com/Cagrik34/zenith-atlas) · [Live Demo](https://cagrik34.github.io/zenith-atlas/)

### Additional Projects

- [Real-Time Facial Expression Classification | CNN & OpenCV](https://github.com/Cagrik34/RealTime-Face-Emotion-Recognition): Computer vision, Python, TensorFlow/Keras, OpenCV, Tkinter, and SQLite.

## Technical Writing

Exploring hybrid retrieval architectures, lexical and semantic search, information retrieval, rank fusion, and infrastructure trade-offs in applied AI systems.

- [Medium: Hybrid RAG with SQLite FTS5 and Reciprocal Rank Fusion](https://medium.com/@cagrigiraykesan/i-ditched-cloud-vector-databases-for-sqlite-fts5-and-my-rag-pipeline-got-10x-better-05b79764adad)
- [DEV Community: I Ditched Cloud Vector Databases for SQLite FTS5](https://dev.to/cagrik34/i-ditched-cloud-vector-databases-for-sqlite-fts5-and-my-rag-pipeline-got-10x-better-759)

## Engineering Focus

- **Full-Stack Engineering:** React, Next.js, TypeScript, Python, FastAPI, Node.js, and REST APIs.
- **Applied AI & Information Retrieval:** Hybrid RAG, BM25, dense embeddings, Reciprocal Rank Fusion, on-device inference, grounded citations, and AI evaluation.
- **Software Architecture:** Local-first systems, static code analysis, dependency graphs, and architectural validation.
- **Developer Tooling & Automation:** GitHub Actions, CI/CD, Docker, automated testing, and open-source development.

My engineering approach emphasizes reliability, performance, privacy, maintainability, and verifiable software behavior.

## Contact

For professional inquiries, technical discussions, and open-source collaborations, feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/cagrigiraykesan).

<p align="left">
  <a href="https://www.linkedin.com/in/cagrigiraykesan">LinkedIn</a> &bull;
  <a href="https://medium.com/@cagrigiraykesan">Medium</a> &bull;
  <a href="https://dev.to/cagrik34">DEV Community</a>
</p>

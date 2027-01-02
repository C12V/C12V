<div align="center">

# Carlos (`C12V`)

**Engenheiro de Software | Software Engineer**  
Sistemas (C++20, Vulkan, AVX2), Criptografia & Verificação (Python 3), Backend (Java/Spring) e Aplicações Web Offline-First

[Portal Interativo (c12v.github.io)](https://c12v.github.io/) · [LinkedIn](https://www.linkedin.com/in/carlos-moura-75588b2b6/) · [Português](#português) · [English](#english)

</div>

---

## Português

### Sobre
Engenheiro de Software focado em algoritmos de fronteira (SOTA), motores de sistemas em C++20 sem dependências externas, verificação estática e criptografia pós-quântica em Python 3, e aplicações web 100% offline com hardening de segurança para Vercel e GitHub Pages.

### Tecnologias
`C++20` · `Vulkan` · `SPIR-V` · `AVX2` · `ESP32` · `TinyML` · `Three.js` · `Python 3` · `Java` · `Spring Boot` · `SQLite` · `HTML5` · `CSS3` · `JavaScript` · `WebCrypto` · `WebAudio` · `Vercel`

### Pesquisa Aplicada, SOTA & Invenções (2024–2026)
| Projeto | Stack | Destaque Técnico | Links |
| --- | --- | --- | --- |
| **Sol no Apê** | JS / Canvas | Simulador solar, térmico (`kWh/m²d`), reflexo no monitor e luz de plantas (`DLI`) dentro do apartamento: astronomia **NREL SPA**, ray-tracing 2.5D com varanda/prédio vizinho e radiosidade difusa (`Apache-2.0`). | [Código](https://github.com/C12V/sol-no-ape) · [Abrir app](https://sol-no-ape.vercel.app) |
| **Perícia de Mídia Local** | JS / WebAudio | Laboratório zero-upload anti-golpe: detector de cortes em áudio via **ENF 60 Hz** da rede elétrica + fase de Hilbert, **JPEG Ghosts** (Farid), **DCT Benford** e **Copy-Move** (`Apache-2.0`). | [Código](https://github.com/C12V/pericia-midia-local) · [Abrir app](https://pericia-midia-local.vercel.app) |
| **FFX Vulkan Neural Upscaler** | C++20 / Vulkan | Upscaling temporal neural com emissor SPIR-V nativo (zero dependências), ABI C FSR 3.1.2, 9 passes em VRAM (`DP4a`/`FP16`/`FP32`), zero-copy `VkImage`/`VkBuffer` (`1080p ~10.6 ms`, `+0.53 dB` OOD). | [Repositório](https://github.com/C12V/ffx-vulkan-neural-upscaler) |
| **Plano Doc Studio** | JS / Canvas | Scanner SOTA no navegador (zero upload): Homografia Hartley DLT, proporção Zhang & He, Guided Filter $O(N)$, Sauvola integral $O(1)$, scrubber binário EXIF/GPS e PDF 1.4 multipágina. | [Código](https://github.com/C12V/plano-doc-studio) · [Abrir app](https://plano-doc-studio.vercel.app) |
| **Faro Search** | C++20 / AVX2 | Buscador local híbrido sem dependências: Deflate/PDF/DOCX/ODT/EPUB nativos, StreamVByte AVX2 (`22,15 GB/s`), Block-Max WAND exato (`149 µs` p50), SymSpell e UI HTTP loopback. | [Repositório](https://github.com/C12V/faro-search) |
| **RaBitQ HNSW** | C++20 / AVX2 | Extended $B$-bit RaBitQ (SIGMOD 2025), FWHT $O(D\log D)$, IVF k-means++ e AVX2 FastScan (`0.9195` Recall@10 sem rerank em `0.94 MiB`, `10.3k QPS`). | [Repositório](https://github.com/C12V/rabitq-hnsw-cpp) |
| **BitNet b1.58 Engine** | C++20 / AVX2 | Treinamento STE QAT + inferência ternária 1.58-bit (`SubLN`, `ReLU²`, `I2_S`/`Base3`, kernels `vpshufb` TL1 com zero multiplicadores a `3.070 tok/s`). | [Repositório](https://github.com/C12V/bitnet-158-cpp) |
| **ML-KEM FIPS 203 & X-Wing** | Python 3 | Implementação pura validada byte a byte nos KATs oficiais **NIST ACVP FIPS 203** (512/768/1024), **RFC 7748 X25519**, **IETF X-Wing** e cofre streaming `MLKMV2`. | [Repositório](https://github.com/C12V/mlkem-fips203-py) |
| **Trace What-If C++** | C++20 | Caminho crítico contrafactual por diagrama de Hasse, efeito sombra, Hedged Requests, Monte Carlo, parser SAX (OTLP/Jaeger/Zipkin), DDSketch e $C_{\text{arrival}}$ (`1,28M spans/s`). | [Repositório](https://github.com/C12V/trace-whatif-cpp) |
| **SQL Isolation Prover** | Python 3 | Provador estático de Write Skew, Phantom, Lost Update e Deadlock via Static DSG, Bellman-Ford Difference Logic, CTEs, perfis de SGBD e reprodutor `threading.Barrier`. | [Repositório](https://github.com/C12V/sql-iso-prover) |
| **Eg-walker Studio** | JS / SVG | Estúdio interativo do algoritmo local-first **Eg-walker** (EuroSys 2025) com 3 peers online/offline, DAG causal SVG e fuzz de convergência. | [Código](https://github.com/C12V/egwalker-studio) · [Abrir app](https://egwalker-studio.vercel.app) |
| **E-Graph EqSat Studio** | JS / SVG | Superotimizador de compilador baseado em **E-Graphs & Equality Saturation** com hashcons, congruence closure, extração por custo e grafo SVG. | [Código](https://github.com/C12V/egraph-eqsat-studio) · [Abrir app](https://egraph-eqsat-studio.vercel.app) |
| **RedactProof PNG** | JS / WebCrypto | Tarja seletiva criptograficamente verificável em **PNG único** (codec RGB-8 canônico, chunk `mkPr`, Salted Quadtree Merkle, ECDSA P-256 e re-tarjamento A→B→C). | [Código](https://github.com/C12V/redact-proof-png) · [Abrir app](https://redact-proof-png.vercel.app) |
| **Vocal Formant Lab** | JS / WebAudio | Micro-acústica vocal ao vivo: YIN Pitch, Jitter/Shimmer/HNR (Boersma/Hann), formantes LPC (Levinson-Durbin/Durand-Kerner) e trapézio vocálico PT-BR/EN. | [Código](https://github.com/C12V/vocal-formant-lab) · [Abrir app](https://vocal-formant-lab.vercel.app) |
| **Passa na Porta?** | JS / Canvas | Planejador de movimento de móveis em $SE(2)$ no navegador: EDT exato (Felzenszwalb-Huttenlocher), SAT, A* em espaço de configuração, problema do sofá e auditoria NBR 9050 / ADA. | [Código](https://github.com/C12V/passa-na-porta) · [Abrir app](https://passa-na-porta.vercel.app) |
| **RoboIA — ESP32 Explorer** | C++ / JS | Simulador 3D Three.js com agente DQN RL, exportador Sim-to-Real TinyML (`PROGMEM`, zero heap) para ESP32 RoboCore Vespa, RoboARM 4-DOF e suíte E2E de 10 níveis (`Apache-2.0`). | [Repositório](https://github.com/C12V/RoboIAESP32) |

### Aplicações Web — Uso Diário (Offline-First, Vercel & GitHub Pages)
| Projeto | O que faz | Links |
| --- | --- | --- |
| **Portal Interativo C12V** | Catálogo pesquisável e filtrável de todos os projetos com links diretos para demos ao vivo. | [Código](https://github.com/C12V/C12V.github.io) · [Abrir portal](https://c12v.github.io/) |
| **Racha Conta** | Divisor de despesas de viagem/churrasco que calcula o menor número de transferências PIX em centavos inteiros. | [Código](https://github.com/C12V/racha-conta-web) · [Abrir app](https://racha-conta-web-zv18.vercel.app) |
| **Simula SAC & Price** | Comparador visual de financiamentos SAC vs Price com amortização extra e gráficos SVG de economia de juros. | [Código](https://github.com/C12V/simula-sac-price) · [Abrir app](https://simula-sac-price.vercel.app) |
| **Radar de Assinaturas** | Painel de custo anual de assinaturas com simulador de cortes e alertas `.ics` de renovação. | [Código](https://github.com/C12V/radar-assinaturas) · [Abrir app](https://radar-assinaturas-zv18.vercel.app) |
| **MemoCards SM-2** | Flashcards offline com algoritmo real de repetição espaçada SuperMemo-2 e importação/exportação CSV. | [Código](https://github.com/C12V/memo-cards-sm2) · [Abrir app](https://memo-cards-sm2-zv18.vercel.app) |
| **Cardápio & Mercado** | Planejador semanal de refeições que soma ingredientes repetidos e agrupa a lista por corredor. | [Código](https://github.com/C12V/cardapio-mercado) · [Abrir app](https://cardapio-mercado-zv18.vercel.app) |
| **Caderno de Receitas** | Livro de receitas offline com escalonamento em frações culinárias, modo cozinha e timers Web Audio. | [Código](https://github.com/C12V/caderno-receitas-pro) · [Abrir app](https://caderno-receitas-pro-zv18.vercel.app) |
| **Foco & Som Ambiente** | Mixer procedural de sons (chuva, vento, ruído marrom, lareira) via Web Audio API e cronômetro de foco. | [Código](https://github.com/C12V/foco-som-ambiente) · [Abrir app](https://foco-som-ambiente-zv18.vercel.app) |
| **Casa & Carro** | Organizador de garantias, revisões por data/km, vacinas e manutenções com exportação `.ics`. | [Código](https://github.com/C12V/casa-carro-alertas) · [Abrir app](https://casa-carro-alertas-zv18.vercel.app) |
| **Roteiro de Viagem** | Itinerário dia a dia, checklist de mala inteligente por clima, orçamento e guia imprimível. | [Código](https://github.com/C12V/roteiro-viagem) · [Abrir app](https://roteiro-viagem-zv18.vercel.app) |
| **Estante & Leitura** | Estante visual SVG, previsão de término por ritmo de páginas, heatmap anual e caderno de citações. | [Código](https://github.com/C12V/estante-leitura) · [Abrir app](https://estante-leitura-zv18.vercel.app) |
| **Estante de Jogos** | Estante física interativa de jogos (Steam, Epic & GOG) com lombadas proporcionais, roleta do backlog, manual do jogador e consultor offline / Gemini BYOK. | [Código](https://github.com/C12V/estante-jogos) · [Abrir app](https://estante-jogos.vercel.app) |
| **Conversor Esperto** | Conversor em linguagem natural PT-BR com densidades culinárias, consumo e tamanhos BR/US/EU. | [Código](https://github.com/C12V/conversor-esperto) · [Abrir app](https://conversor-esperto.vercel.app) |
| **Currículo Pronto** | Editor de currículo compatível com ATS, 100% local, com 3 modelos e exportação PDF em A4. | [Código](https://github.com/C12V/curriculo-pronto) · [Abrir app](https://curriculo-pronto-zv18.vercel.app) |
| **Finanças Pessoais PWA** | Controle financeiro offline com orçamentos, metas, gráficos SVG e exportação CSV/JSON. | [Código](https://github.com/C12V/financas-pessoais-pwa) · [Abrir app](https://financas-pessoais-pwa-two.vercel.app) |
| **Ficha de Anamnese Veterinária** | Formulário web responsivo e pronto para impressão para registro de anamnese clínica veterinária. | [Código](https://github.com/C12V/Testee) · [Abrir app](https://c12v.github.io/Testee/) |

### Engenharia & Sistemas (C++20)
| Projeto | Descrição | Link |
| --- | --- | --- |
| **CDC Dedup** | Backup incremental com Content-Defined Chunking (FastCDC), SHA-256 próprio e garbage collection. | [Repositório](https://github.com/C12V/cdc-dedup) |
| **Benchstat CLI** | Benchmark estatístico de comandos com warmup, p50/p95/p99, Bootstrap CI e teste Mann-Whitney U. | [Repositório](https://github.com/C12V/benchstat-cpp) |
| **LogDrain CLI** | Extrator streaming de templates de log (algoritmo Drain) com detecção de anomalias Welford/EWMA. | [Repositório](https://github.com/C12V/logdrain-cli) |
| **CSV Duck** | Processador analítico CLI para CSVs grandes com inferência de tipos, GROUP BY, Hash Join e HyperLogLog. | [Repositório](https://github.com/C12V/csv-duck) |
| **Dir Sync Delta** | Gerador e aplicador de patches binários estilo Rsync (rolling Adler-32 + SHA-256) para arquivos grandes. | [Repositório](https://github.com/C12V/dir-sync-delta) |
| **JSON Struct Diff** | Diff semântico estrutural de JSON com pareamento de arrays por chave, filtros e RFC 6902 JSON Patch. | [Repositório](https://github.com/C12V/json-struct-diff) |
| **Secret Entropy Scan** | Scanner multithread de vazamento de segredos com Aho-Corasick, entropia de Shannon e saída SARIF 2.1.0. | [Repositório](https://github.com/C12V/secret-entropy-scan) |
| **Merkle Audit** | Auditor de integridade de diretórios/releases com Árvore de Merkle SHA-256, diff e provas O(log N). | [Repositório](https://github.com/C12V/merkle-audit) |
| **FastGrep C++** | Busca multi-thread em código-fonte com Boyer-Moore-Horspool, regex, contexto e saída JSON. | [Repositório](https://github.com/C12V/fastgrep-cpp) |

### Ferramentas Backend, DevTools & Dados (Python 3 & Web)
| Projeto | Stack | Descrição | Links |
| --- | --- | --- | --- |
| **VCR HTTP Proxy** | Python 3 | Proxy HTTP local para gravar APIs em cassetes sanitizados, reproduzir offline e injetar falhas. | [Repositório](https://github.com/C12V/vcr-http-proxy) |
| **OpenAPI Mock Serve** | Python 3 | Servidor mock OpenAPI 3.0 com validação 422 por campo, geração tipada e relatório de cobertura. | [Repositório](https://github.com/C12V/openapi-mock-serve) |
| **SQLite ERD Doc** | Python 3 | Introspecção de bancos SQLite com auditoria de índices/FKs e geração de ERD em Mermaid e SVG. | [Repositório](https://github.com/C12V/sqlite-erd-doc) |
| **SQL Migration Lint** | Python 3 | Linter de migrações SQL contra operações destrutivas com dry-run sequencial em SQLite in-memory. | [Repositório](https://github.com/C12V/sql-mig-lint) |
| **Py Arch Guard** | Python 3 | Auditor de arquitetura via AST que detecta ciclos de import (Tarjan), mede Ca/Ce e valida camadas. | [Repositório](https://github.com/C12V/py-arch-guard) |
| **Env Contract CLI** | Python 3 | Validador de contratos `.env` com checagem de tipos, entropia de segredos, drift e scan no código. | [Repositório](https://github.com/C12V/env-contract-cli) |
| **Git Changelog Gen** | Python 3 | Gerador de CHANGELOG SemVer por Conventional Commits + análise de hotspots e acoplamento temporal. | [Repositório](https://github.com/C12V/git-changelog-gen) |
| **TaskFlow API** | Python 3 / SQLite | API REST Kanban sem dependências externas com autenticação PBKDF2/HMAC e painel web integrado. | [Repositório](https://github.com/C12V/taskflow-api) |
| **DevPulse CLI** | Python 3 | Auditoria de saúde de repositórios Git: métricas de código, atividade e relatórios HTML/Markdown. | [Repositório](https://github.com/C12V/devpulse-cli) |
| **SQL Explain Viz** | JS / SVG | Visualizador SVG de planos EXPLAIN (PostgreSQL JSON e SQLite) com gargalos e modo Antes vs Depois. | [Código](https://github.com/C12V/sql-explain-viz) · [Abrir app](https://sql-explain-viz.vercel.app) |
| **Diff & Merge Studio** | JS / SVG | Diff Myers por linha/palavra, resolução clicável de merge 3-way e exportação de patch unificado. | [Código](https://github.com/C12V/diff-merge-studio) · [Abrir app](https://diff-merge-studio.vercel.app) |
| **Regex Railroad Lab** | JS / SVG | Debugger offline de regex com diagrama railroad SVG, detector de ReDoS e suíte de testes. | [Código](https://github.com/C12V/regex-railroad-lab) · [Abrir app](https://regex-railroad-lab.vercel.app) |
| **Algoritmo Viz** | JS / Canvas | Visualizador interativo de Pathfinding (A*, Dijkstra, BFS, DFS) e algoritmos de ordenação. | [Código](https://github.com/C12V/algoritmo-viz) · [Abrir app](https://algoritmo-viz.vercel.app) |

### Java, Spring Boot & Estudos Web
| Projeto | Descrição | Stack | Link |
| --- | --- | --- | --- |
| **TMDB Movie Search** | Pesquisa de filmes com autocomplete via backend usando a API do TMDB sem expor chaves no navegador. | Java 17, Spring Boot, Thymeleaf, Bootstrap | [Repositório](https://github.com/C12V/tmdb-movie-search) |
| **Spring Boot Web Starter** | Base estruturada de aplicação web com Thymeleaf, Spring Data JPA e H2 em memória. | Java 17, Spring Boot, JPA, H2, Maven | [Repositório](https://github.com/C12V/spring-boot-web-starter) |
| **Front-end — Projetos e Estudos** | Interfaces e exercícios nas frentes Pelos & Patas, Fisioterapia Digital e aplicações web. | HTML5, CSS3, JavaScript | [Repositório](https://github.com/C12V/frontend-projetos-estudos) |

### Contato
- Portal: [c12v.github.io](https://c12v.github.io/)
- GitHub: [@C12V](https://github.com/C12V)
- LinkedIn: [carlos-moura-75588b2b6](https://www.linkedin.com/in/carlos-moura-75588b2b6/)

---

## English

### About
Software Engineer building frontier SOTA systems in zero-dependency C++20/AVX2, post-quantum cryptography and static verification in Python 3, embedded TinyML robotics, Java/Spring backends, and security-hardened offline-first web apps (Vercel & GitHub Pages).

### Tech Stack
`C++20` · `Vulkan` · `SPIR-V` · `AVX2` · `ESP32` · `TinyML` · `Three.js` · `Python 3` · `Java` · `Spring Boot` · `SQLite` · `HTML5` · `CSS3` · `JavaScript` · `WebCrypto` · `WebAudio` · `Vercel`

### Applied Research, SOTA & Original Systems (2024–2026)
| Project | Stack | Technical Highlight | Links |
| --- | --- | --- | --- |
| **Sol no Apê** | JS / Canvas | Indoor apartment sunlight, thermal gain (`kWh/m²d`), monitor glare, and plant-light (`DLI`) simulator: **NREL SPA** astronomy, 2.5D overhang/neighbor ray-tracing, and 2-bounce diffuse radiosity (`Apache-2.0`). | [Code](https://github.com/C12V/sol-no-ape) · [Live app](https://sol-no-ape.vercel.app) |
| **Perícia de Mídia Local** | JS / WebAudio | Zero-upload physical media forensics lab: **60 Hz ENF** Brazil power-grid audio splice detection via Hilbert phase, **JPEG Ghosts** (Farid), **8×8 DCT Benford's Law**, and **Copy-Move** clustering (`Apache-2.0`). | [Code](https://github.com/C12V/pericia-midia-local) · [Live app](https://pericia-midia-local.vercel.app) |
| **FFX Vulkan Neural Upscaler** | C++20 / Vulkan | Vulkan-first multi-precision neural temporal upscaler with native zero-dependency SPIR-V emission, FSR 3.1.2 C ABI, 9-pass VRAM pipeline (`DP4a`/`FP16`/`FP32`), and zero-copy `VkImage`/`VkBuffer` (`1080p ~10.6 ms`, `+0.53 dB` OOD). | [Repository](https://github.com/C12V/ffx-vulkan-neural-upscaler) |
| **Plano Doc Studio** | JS / Canvas | Zero-upload browser document scanner: Hartley DLT homography, Zhang & He aspect-ratio recovery, Guided Filter $O(N)$, Integral Sauvola $O(1)$, binary EXIF/GPS scrubber, and pure-JS multi-page PDF 1.4. | [Code](https://github.com/C12V/plano-doc-studio) · [Live app](https://plano-doc-studio.vercel.app) |
| **Faro Search** | C++20 / AVX2 | Zero-dependency local hybrid search engine: native Deflate/PDF/DOCX/ODT/EPUB extractors, AVX2 StreamVByte (`22.15 GB/s`), exact Block-Max WAND (`149 µs` p50), SymSpell, and loopback HTTP UI. | [Repository](https://github.com/C12V/faro-search) |
| **RaBitQ HNSW** | C++20 / AVX2 | Extended $B$-bit RaBitQ (SIGMOD 2025), FWHT $O(D\log D)$, IVF k-means++, and AVX2 FastScan (`0.9195` Recall@10 no-rerank in `0.94 MiB`, `10.3k QPS`). | [Repository](https://github.com/C12V/rabitq-hnsw-cpp) |
| **BitNet b1.58 Engine** | C++20 / AVX2 | STE QAT trainer + ternary 1.58-bit inference (`SubLN`, `ReLU²`, `I2_S`/`Base3`, zero-multiplier `vpshufb` TL1 kernels at `3,070 tok/s`). | [Repository](https://github.com/C12V/bitnet-158-cpp) |
| **ML-KEM FIPS 203 & X-Wing** | Python 3 | Pure implementation verified byte-for-byte against official **NIST ACVP FIPS 203** (512/768/1024), **RFC 7748 X25519**, and **IETF X-Wing** KATs + streaming `MLKMV2` vault. | [Repository](https://github.com/C12V/mlkem-fips203-py) |
| **Trace What-If C++** | C++20 | Counterfactual critical-path engine via Hasse poset DAG, shadow effects, Hedged Requests, Monte Carlo, SAX parser (OTLP/Jaeger/Zipkin), DDSketch, and $C_{\text{arrival}}$ (`1.28M spans/s`). | [Repository](https://github.com/C12V/trace-whatif-cpp) |
| **SQL Isolation Prover** | Python 3 | Static prover for Write Skew, Phantom, Lost Update, and Deadlock via Static DSG, Bellman-Ford difference logic, CTEs, DBMS profiles, and `threading.Barrier` reproducer. | [Repository](https://github.com/C12V/sql-iso-prover) |
| **Eg-walker Studio** | JS / SVG | Interactive studio for the local-first **Eg-walker** algorithm (EuroSys 2025) with 3 online/offline peers, causal SVG DAG, and convergence fuzzing. | [Code](https://github.com/C12V/egwalker-studio) · [Live app](https://egwalker-studio.vercel.app) |
| **E-Graph EqSat Studio** | JS / SVG | Compiler superoptimizer based on **E-Graphs & Equality Saturation** with hashconsing, congruence closure, cost-based extraction, and SVG graph visualization. | [Code](https://github.com/C12V/egraph-eqsat-studio) · [Live app](https://egraph-eqsat-studio.vercel.app) |
| **RedactProof PNG** | JS / WebCrypto | Cryptographically verifiable selective redaction in a **single PNG** (canonical RGB-8 codec, `mkPr` chunk, Salted Quadtree Merkle, ECDSA P-256, and transitive A→B→C re-redaction). | [Code](https://github.com/C12V/redact-proof-png) · [Live app](https://redact-proof-png.vercel.app) |
| **Vocal Formant Lab** | JS / WebAudio | Live vocal micro-acoustics: YIN pitch, Jitter/Shimmer/HNR (Boersma/Hann), LPC formants (Levinson-Durbin/Durand-Kerner), and PT-BR/EN vowel trapezoid. | [Code](https://github.com/C12V/vocal-formant-lab) · [Live app](https://vocal-formant-lab.vercel.app) |
| **Passa na Porta?** | JS / Canvas | Browser-based $SE(2)$ furniture motion planner: exact EDT (Felzenszwalb-Huttenlocher), SAT, configuration-space A*, moving-sofa problem, and NBR 9050 / ADA accessibility audit. | [Code](https://github.com/C12V/passa-na-porta) · [Live app](https://passa-na-porta.vercel.app) |
| **RoboIA — ESP32 Explorer** | C++ / JS | 3D Three.js simulator with DQN RL agent, zero-heap `PROGMEM` Sim-to-Real TinyML exporter for ESP32 RoboCore Vespa, 4-DOF RoboARM firmware, and 10-tier E2E test suite (`Apache-2.0`). | [Repository](https://github.com/C12V/RoboIAESP32) |

### Web Applications — Daily Use (Offline-First, Vercel & GitHub Pages)
| Project | Description | Links |
| --- | --- | --- |
| **Interactive Portal C12V** | Searchable and filterable catalog of all projects with direct links to live demos. | [Code](https://github.com/C12V/C12V.github.io) · [Open portal](https://c12v.github.io/) |
| **Racha Conta** | Group expense splitter that computes the minimum number of PIX transfers using integer cents. | [Code](https://github.com/C12V/racha-conta-web) · [Live app](https://racha-conta-web-zv18.vercel.app) |
| **Simula SAC & Price** | Visual mortgage comparator (SAC vs Price) with extra amortization and SVG interest-savings charts. | [Code](https://github.com/C12V/simula-sac-price) · [Live app](https://simula-sac-price.vercel.app) |
| **Radar de Assinaturas** | Annual subscription cost dashboard with cut simulator and `.ics` renewal alerts. | [Code](https://github.com/C12V/radar-assinaturas) · [Live app](https://radar-assinaturas-zv18.vercel.app) |
| **MemoCards SM-2** | Offline flashcards powered by the SuperMemo-2 spaced-repetition algorithm with CSV import/export. | [Code](https://github.com/C12V/memo-cards-sm2) · [Live app](https://memo-cards-sm2-zv18.vercel.app) |
| **Cardápio & Mercado** | Weekly meal planner that merges repeated ingredients and groups shopping lists by aisle. | [Code](https://github.com/C12V/cardapio-mercado) · [Live app](https://cardapio-mercado-zv18.vercel.app) |
| **Caderno de Receitas** | Offline recipe book with culinary fraction scaling, kitchen mode, and Web Audio timers. | [Code](https://github.com/C12V/caderno-receitas-pro) · [Live app](https://caderno-receitas-pro-zv18.vercel.app) |
| **Foco & Som Ambiente** | Procedural ambient sound mixer (rain, wind, brown noise, fireplace) via Web Audio API with focus timer. | [Code](https://github.com/C12V/foco-som-ambiente) · [Live app](https://foco-som-ambiente-zv18.vercel.app) |
| **Casa & Carro** | Warranties, mileage/date maintenance schedules, vaccines, and `.ics` reminder export. | [Code](https://github.com/C12V/casa-carro-alertas) · [Live app](https://casa-carro-alertas-zv18.vercel.app) |
| **Roteiro de Viagem** | Day-by-day itinerary, weather-aware packing checklist, budget tracker, and printable guide. | [Code](https://github.com/C12V/roteiro-viagem) · [Live app](https://roteiro-viagem-zv18.vercel.app) |
| **Estante & Leitura** | Visual SVG bookshelf, reading-pace ETA forecast, annual heatmap, and quote notebook. | [Code](https://github.com/C12V/estante-leitura) · [Live app](https://estante-leitura-zv18.vercel.app) |
| **Estante de Jogos** | Interactive physical game shelf (Steam, Epic & GOG) with proportional spines, backlog roulette, player manual, and offline/Gemini BYOK advisor. | [Code](https://github.com/C12V/estante-jogos) · [Live app](https://estante-jogos.vercel.app) |
| **Conversor Esperto** | Natural-language PT-BR unit converter with culinary densities, fuel economy, and BR/US/EU sizes. | [Code](https://github.com/C12V/conversor-esperto) · [Live app](https://conversor-esperto.vercel.app) |
| **Currículo Pronto** | 100% local ATS-friendly resume editor with 3 templates and A4 PDF export. | [Code](https://github.com/C12V/curriculo-pronto) · [Live app](https://curriculo-pronto-zv18.vercel.app) |
| **Finanças Pessoais PWA** | Offline personal finance tracker with budgets, goals, SVG charts, and CSV/JSON export. | [Code](https://github.com/C12V/financas-pessoais-pwa) · [Live app](https://financas-pessoais-pwa-two.vercel.app) |
| **Veterinary Anamnesis Form** | Responsive, print-ready web form for recording veterinary clinical anamnesis data. | [Code](https://github.com/C12V/Testee) · [Live app](https://c12v.github.io/Testee/) |

### Systems & Engineering (C++20)
| Project | Description | Link |
| --- | --- | --- |
| **CDC Dedup** | Incremental backup CLI using Content-Defined Chunking (FastCDC), custom SHA-256, and garbage collection. | [Repository](https://github.com/C12V/cdc-dedup) |
| **Benchstat CLI** | Statistical command benchmark tool with warmup, p50/p95/p99, Bootstrap CI, and Mann-Whitney U test. | [Repository](https://github.com/C12V/benchstat-cpp) |
| **LogDrain CLI** | Streaming log template extractor (Drain algorithm) with Welford/EWMA anomaly detection. | [Repository](https://github.com/C12V/logdrain-cli) |
| **CSV Duck** | Analytical CLI processor for large CSVs with type inference, GROUP BY, Hash Join, and HyperLogLog. | [Repository](https://github.com/C12V/csv-duck) |
| **Dir Sync Delta** | Rsync-style binary delta patch generator and applier (rolling Adler-32 + SHA-256) for large files. | [Repository](https://github.com/C12V/dir-sync-delta) |
| **JSON Struct Diff** | Structural semantic JSON diff with keyed array pairing, filters, and RFC 6902 JSON Patch output. | [Repository](https://github.com/C12V/json-struct-diff) |
| **Secret Entropy Scan** | Multi-threaded secret leak scanner with Aho-Corasick, Shannon entropy, and SARIF 2.1.0 output. | [Repository](https://github.com/C12V/secret-entropy-scan) |
| **Merkle Audit** | Directory/release integrity auditor using SHA-256 Merkle Trees, diffs, and O(log N) inclusion proofs. | [Repository](https://github.com/C12V/merkle-audit) |
| **FastGrep C++** | Multi-threaded source code search with Boyer-Moore-Horspool, regex, context lines, and JSON output. | [Repository](https://github.com/C12V/fastgrep-cpp) |

### Backend, DevTools & Data Tools (Python 3 & Web)
| Project | Stack | Description | Links |
| --- | --- | --- | --- |
| **VCR HTTP Proxy** | Python 3 | Local HTTP proxy for recording APIs into sanitized cassettes, offline replay, and fault injection. | [Repository](https://github.com/C12V/vcr-http-proxy) |
| **OpenAPI Mock Serve** | Python 3 | OpenAPI 3.0 mock server with per-field 422 validation, typed payload generation, and coverage report. | [Repository](https://github.com/C12V/openapi-mock-serve) |
| **SQLite ERD Doc** | Python 3 | SQLite schema introspection with index/FK audit and Mermaid/SVG ERD generation. | [Repository](https://github.com/C12V/sqlite-erd-doc) |
| **SQL Migration Lint** | Python 3 | SQL migration linter catching destructive operations with sequential in-memory SQLite dry-runs. | [Repository](https://github.com/C12V/sql-mig-lint) |
| **Py Arch Guard** | Python 3 | AST-based architecture auditor detecting import cycles (Tarjan), measuring Ca/Ce, and enforcing layers. | [Repository](https://github.com/C12V/py-arch-guard) |
| **Env Contract CLI** | Python 3 | `.env` contract validator with type checks, secret entropy analysis, drift checks, and code scanning. | [Repository](https://github.com/C12V/env-contract-cli) |
| **Git Changelog Gen** | Python 3 | SemVer CHANGELOG generator from Conventional Commits with hotspot and temporal coupling analysis. | [Repository](https://github.com/C12V/git-changelog-gen) |
| **TaskFlow API** | Python 3 / SQLite | Zero-dependency Kanban REST API with PBKDF2/HMAC authentication and integrated web dashboard. | [Repository](https://github.com/C12V/taskflow-api) |
| **DevPulse CLI** | Python 3 | Git repository health auditor with code metrics, activity stats, and HTML/Markdown reports. | [Repository](https://github.com/C12V/devpulse-cli) |
| **SQL Explain Viz** | JS / SVG | Interactive SVG visualizer for EXPLAIN plans (PostgreSQL JSON & SQLite) with bottleneck highlights and Before vs After mode. | [Code](https://github.com/C12V/sql-explain-viz) · [Live app](https://sql-explain-viz.vercel.app) |
| **Diff & Merge Studio** | JS / SVG | Myers line/word diff, clickable 3-way merge conflict resolution, and unified patch export. | [Code](https://github.com/C12V/diff-merge-studio) · [Live app](https://diff-merge-studio.vercel.app) |
| **Regex Railroad Lab** | JS / SVG | Offline regex debugger with SVG railroad diagrams, ReDoS detector, and test suite. | [Code](https://github.com/C12V/regex-railroad-lab) · [Live app](https://regex-railroad-lab.vercel.app) |
| **Algoritmo Viz** | JS / Canvas | Interactive visualizer for pathfinding (A*, Dijkstra, BFS, DFS) and sorting algorithms. | [Code](https://github.com/C12V/algoritmo-viz) · [Live app](https://algoritmo-viz.vercel.app) |

### Java, Spring Boot & Web Studies
| Project | Description | Stack | Link |
| --- | --- | --- | --- |
| **TMDB Movie Search** | Movie search web app with backend-proxied autocomplete powered by the TMDB API (no client-side key exposure). | Java 17, Spring Boot, Thymeleaf, Bootstrap | [Repository](https://github.com/C12V/tmdb-movie-search) |
| **Spring Boot Web Starter** | Structured starter web application with Thymeleaf, Spring Data JPA, and in-memory H2 database. | Java 17, Spring Boot, JPA, H2, Maven | [Repository](https://github.com/C12V/spring-boot-web-starter) |
| **Front-end Projects & Studies** | Organized UI prototypes and web exercises covering Pelos & Patas, Digital Physiotherapy, and vanilla web apps. | HTML5, CSS3, JavaScript | [Repository](https://github.com/C12V/frontend-projetos-estudos) |

### Contact
- Portal: [c12v.github.io](https://c12v.github.io/) · GitHub: [@C12V](https://github.com/C12V) · LinkedIn: [carlos-moura-75588b2b6](https://www.linkedin.com/in/carlos-moura-75588b2b6/)


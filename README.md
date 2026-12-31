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
`C++20` · `Vulkan` · `SPIR-V` · `AVX2` · `Python 3` · `Java` · `Spring Boot` · `SQLite` · `HTML5` · `CSS3` · `JavaScript` · `WebCrypto` · `WebAudio` · `Vercel`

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
Software Engineer building frontier SOTA systems in zero-dependency C++20/AVX2, post-quantum cryptography and static verification in Python 3, Java/Spring backends, and security-hardened offline-first web apps (Vercel & GitHub Pages).

### Frontier SOTA & Original Systems
- **[sol-no-ape](https://github.com/C12V/sol-no-ape)** ([Live App](https://sol-no-ape.vercel.app)): Indoor apartment sunlight, thermal gain (`kWh/m²d`), monitor glare, and plant-light (`DLI`) simulator (NREL SPA astronomy, 2.5D overhang/neighbor ray-tracing, 2-bounce diffuse radiosity, `Apache-2.0`).
- **[pericia-midia-local](https://github.com/C12V/pericia-midia-local)** ([Live App](https://pericia-midia-local.vercel.app)): Zero-upload physical media forensics lab (60 Hz Brazil ENF audio splice detection via Hilbert phase, Hany Farid JPEG Ghosts, 8×8 DCT Benford's Law, Copy-Move shift-vector clustering, `Apache-2.0`).
- **[ffx-vulkan-neural-upscaler](https://github.com/C12V/ffx-vulkan-neural-upscaler):** Vulkan-first multi-precision neural temporal upscaler (`Vulkan-DP4a` / `FP16` / `FP32`) with in-memory SPIR-V emission, FSR 3.1.2 C ABI, 9-pass VRAM pipeline, and zero-copy `VkImage`/`VkBuffer` support (`1080p ~10.6 ms`, `+0.53 dB` OOD).
- **[plano-doc-studio](https://github.com/C12V/plano-doc-studio)** ([Live App](https://plano-doc-studio.vercel.app)): Zero-upload browser document scanner (Hartley DLT homography, Zhang & He aspect-ratio recovery, $O(N)$ Guided Filter, $O(1)$ Integral Sauvola, binary EXIF/GPS scrubber, pure-JS multi-page PDF 1.4).
- **[faro-search](https://github.com/C12V/faro-search):** Zero-dependency C++20/AVX2 local hybrid search engine (native RFC 1951 Deflate/PDF/DOCX/ODT/EPUB extractors, `22.15 GB/s` AVX2 StreamVByte, exact 128-doc Block-Max WAND, SymSpell, RRF, embedded loopback HTTP/1.1 UI).
- **[rabitq-hnsw-cpp](https://github.com/C12V/rabitq-hnsw-cpp):** SIGMOD 2025 Extended $B$-bit RaBitQ + FWHT + IVF k-means++ + AVX2 FastScan (`0.9195` Recall@10 no-rerank in `0.94 MiB`, `10.3k QPS`).
- **[bitnet-158-cpp](https://github.com/C12V/bitnet-158-cpp):** BitNet b1.58 STE QAT trainer + zero-multiplier AVX2 `vpshufb` TL1 inference (`3,070 tok/s`).
- **[mlkem-fips203-py](https://github.com/C12V/mlkem-fips203-py):** Pure Python 3 NIST FIPS 203 ML-KEM + RFC 7748 X25519 + IETF X-Wing hybrid (verified byte-for-byte against official ACVP & CFRG KATs) + streaming `MLKMV2` vault.
- **[trace-whatif-cpp](https://github.com/C12V/trace-whatif-cpp):** Counterfactual p99 critical-path engine (Hasse poset DAG, hedged requests, Monte Carlo, OTLP/Jaeger/Zipkin SAX parser, `1.28M spans/s`).
- **[sql-iso-prover](https://github.com/C12V/sql-iso-prover):** Static DSG SQL isolation anomaly prover (Write Skew, Phantom, Lost Update, N-cycle Deadlock, Bellman-Ford difference logic, live `threading.Barrier` reproducer).
- **Interactive Web Studios:** [Eg-walker Studio](https://egwalker-studio.vercel.app) · [E-Graph EqSat Studio](https://egraph-eqsat-studio.vercel.app) · [RedactProof PNG](https://redact-proof-png.vercel.app) · [Vocal Formant Lab](https://vocal-formant-lab.vercel.app) · [Passa na Porta? (SE(2) Motion Planner)](https://passa-na-porta.vercel.app) · [Full Portfolio Portal](https://c12v.github.io/)

### Contact
- Portal: [c12v.github.io](https://c12v.github.io/) · GitHub: [@C12V](https://github.com/C12V) · LinkedIn: [carlos-moura-75588b2b6](https://www.linkedin.com/in/carlos-moura-75588b2b6/)

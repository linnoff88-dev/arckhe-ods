# arckhe-ODS — ARCKHÉ AI

> Tradução para português do README original. [English](README.md)

<div align="center">

# ODS

**Sistema de implantação da Osmantic**

<p align="center">
  <a href="https://osmantic.com" target="_blank" rel="noopener noreferrer">
    <img src="ods/docs/images/osmantic-lockup.png" alt="Osmantic" width="800">
  </a>
</p>

**Transforme seu PC, Mac ou computador Linux em um servidor de IA privado.**

A configuração de servidores de IA e homelabs está rapidamente se tornando um problema resolvido. Deveria ser assim para todos.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Osmantic/ODS)](https://github.com/Osmantic/arckhe-ODS/stargazers)
[![Release](https://img.shields.io/github/v/release/Osmantic/ODS)](https://github.com/Osmantic/arckhe-ODS/releases)

[![Watch the demo](https://img.shields.io/badge/Demo-Watch%20on%20YouTube-red?logo=youtube)](https://youtu.be/nO8xFNHX-HA)

</div>

## ðŸ“– Guia de uso

Guia completo (página de destino + passo a passo): **https://linnoff88-dev.github.io/arckhe-ODS/guia/**

O ODS instala e conecta tudo o que você precisa para executar IA localmente, para que você não precise montar o Ollama, o Open WebUI, o n8n, o ComfyUI e as ferramentas de privacidade manualmente:

- **Local model inference** â€” run open models on your own hardware - **ChatGPT-style web UI** â€” talk to your models from any browser - **Control dashboard** â€” manage models, services, setup, GPU status, and extensions from one place - **Voice, agents, and workflows** â€” build automations that can listen, speak, call tools, and get work done - **RAG and search** â€” connect local documents, private search, and retrieval workflows - **Image generation** â€” run local image tools without sending prompts to a hosted API - **Privacy and ops** â€” keep service auth, secrets, observability, and diagnostics in one local stack

Não é necessária a nuvem. Não são necessárias assinaturas. Seus prompts e dados ficam no seu computador, a menos que você escolha o contrário. Os modos de API em nuvem e híbrido são opcionais quando você quiser usá-los.

**Validação de versão:** as alterações operacionais são verificadas com uma frota de nível de versão e um laboratório de distribuição: bootstrap sem pré-requisitos, novas instalações, fluxos de produtos, recursos de modelo completo, recuperação do ciclo de vida e o estágio final de aprovação do usuário (User Green). Consulte [Validação de versão](ods/docs/RELEASE_VALIDATION.md) para saber o que uma execução verde comprova.

**Layout do repositório:** a raiz do repositório contém o README público, os instaladores, a política de segurança, os workflows do GitHub e os documentos de coordenação do projeto. O
`ods/` directory is the product runtime: services, installer phases,
criar sobreposições, painel, CLI, testes e documentos do operador.

**Uso estável:** `v2.5.3` é a versão estável atual. `main` evolui rapidamente; use-a para desenvolvimento ativo e candidatos à validação. Para forks, appliances, laboratórios ou instalações semelhantes à produção, fixe uma versão com tag ou um commit auditado e guarde seu próprio comprovante de validação. As correções de patches estáveis são lançadas em
`release/2.5.x` before being merged forward. See
[Canais de lançamento](ods/docs/RELEASE_CHANNELS.md), [Confiança do instalador](ods/docs/INSTALLER_TRUST.md) e [Possibilidade de fork](ods/docs/FORKABILITY.md).

## Get Started

Linux e macOS:

```bash
curl -fsSL https://install.osmantic.com/ods.sh | bash
```

O endpoint hospedado atua como proxy do bootstrap atual do repositório `main`. As mesclagens revisadas chegam a ele automaticamente após a atualização do cache de borda. `ODS_REF` seleciona um checkout de repositório compatível. Consulte [Confiança do instalador](ods/docs/INSTALLER_TRUST.md) para inspecionar o script ou instalar uma versão estável ou um commit auditado manualmente.

Os usuários do Windows devem usar o instalador do PowerShell mostrado abaixo ou seguir o [Guia de início rápido do Windows](ods/docs/WINDOWS-QUICKSTART.md).

Após a instalação, abra **http://localhost:3000** e comece a conversar.

> **API endpoint:** Linux Docker installs expose llama-server on **http://localhost:11434** by default (`OLLAMA_PORT`) while containers use `llama-server:8080`. macOS native Metal and Windows native/Lemonade paths use **http://localhost:8080** unless overridden. Open WebUI stays on **http://localhost:3000**.

> **No GPU?** ODS also runs in cloud mode â€” same full stack, powered by OpenAI/Anthropic/Together APIs instead of local inference:
> ```bash
> ./install.sh --cloud
> ```

> **Port conflicts?** Every port is configurable via environment variables. See [`.env.example`](ods/.env.example) for the full list, or override at install time:
> ```bash
> WEBUI_PORT=9090 ./install.sh
> ```

**É a sua primeira vez aqui?** Leia o [Guia Amigável](ods/docs/HOW-ODS-SERVER-WORKS.md) ou [ouça a versão em áudio](https://open.spotify.com/episode/40MvqJ41bC8cEgvUyOyE3K) — um passo a passo completo sobre o que é o ODS, como ele funciona e como personalizá-lo. Não é necessário ter conhecimento técnico.

---

## At A Glance

| Question | Answer |
|----------|--------|
| **What is it?** | A local AI server stack for your own hardware, with a one-command Linux/macOS installer and a PowerShell installer for Windows. |
| **Who is it for?** | People who want private AI at home, in a lab, or on a workstation without hand-wiring a dozen services. |
| **What do I get?** | Local inference, Open WebUI chat, a control dashboard, voice, agents, workflows, RAG, search, image generation, privacy tools, observability, and developer tools. |
| **What does it run on?** | Linux, Windows with WSL2/Docker Desktop, and macOS Apple Silicon. |
| **Is cloud required?** | No. Local mode is the default; cloud and hybrid API modes are optional. |

| If you know... | ODS adds... |
|----------------|----------------------|
| **Ollama / llama.cpp** | The surrounding server stack: chat, dashboard, voice, RAG, workflows, agents, privacy, and service management. |
| **Open WebUI** | A full installer and control plane around Open WebUI, plus pre-wired local services. |
| **AnythingLLM** | Broader local AI appliance behavior beyond RAG: inference, chat, voice, workflows, image generation, and ops. |
| **n8n self-hosted AI starter kits** | Workflow automation as one part of a larger private AI server. |

---

> **Current Platform Support**
>
> | Platform | Status |
> |----------|--------|
> | **Linux** (NVIDIA + AMD + Intel Arc) | **Supported** â€” install and run today |
> | **Windows** (NVIDIA + AMD) | **Supported** â€” install and run today |
> | **macOS** (Apple Silicon) | **Supported** â€” install and run today |
>
> **Tested Linux distros:** Ubuntu 24.04/22.04, Debian 12, Linux Mint 21.3, Fedora 41+, Rocky Linux 9, Arch Linux, Manjaro, CachyOS, and openSUSE Tumbleweed. Other distros using apt, dnf, pacman, or zypper should also work â€” [open an issue](https://github.com/Osmantic/arckhe-ODS/issues) if yours doesn't.
>
> **Release validation:** Operational changes run through a release-grade gate
> that covers zero-prereq bootstrap, clean installs, product behavior,
> full-model capabilities, lifecycle recovery, and User Green. See
> [Release Validation](ods/docs/RELEASE_VALIDATION.md) and the
> [Validation Matrix](ods/docs/VALIDATION-MATRIX.md).
>
> **Windows:** Requires Docker Desktop with WSL2 backend. NVIDIA GPUs use Docker GPU passthrough; AMD Strix Halo runs through the platform-specific accelerated path documented in the Windows installer and support matrix.
>
> **macOS:** Requires Apple Silicon (M1+) and Docker Desktop. llama-server runs natively with Metal GPU acceleration; all other services run in Docker.
>
> See the [Support Matrix](ods/docs/SUPPORT-MATRIX.md) for supported
> platform claims and the [Validation Matrix](ods/docs/VALIDATION-MATRIX.md)
> for the layered test surface used to test those claims.

---

## Why ODS?

Algumas poucas empresas controlam a grande maioria do tráfego global de IA — e, com isso, seus dados, seus custos e seu tempo de atividade. Cada consulta que você envia a um provedor centralizado é business intelligence que não pertence a você, executada em uma infraestrutura que você não controla, com preços estabelecidos em termos que você não pode negociar.

Se a IA está se tornando uma infraestrutura essencial, ela não deve ser alugada. A auto-hospedagem de IA local deve ser um direito humano soberano, não uma escolha de carreira.

Porque executar sua própria IA não deveria exigir um diploma em Ciência da Computação e um fim de semana depurando drivers CUDA. No momento, configurar uma IA local significa juntar uma dúzia de projetos, escrever configurações do Docker do zero e rezar para que tudo se comunique. A maioria das pessoas desiste e volta a pagar pela OpenAI.

Criamos o ODS para que você não precise fazer isso.

- **Um comando** â€” detecta sua GPU, escolhe o modelo certo, gera credenciais, inicia tudo - **Conversando em menos de 2 minutos** â€” o modo bootstrap oferece um modelo funcional instantaneamente enquanto seu modelo completo é baixado em segundo plano - **Pilha de serviços completa, pré-configurada** â€” chat, agentes, voz, fluxos de trabalho, busca, RAG, geração de imagens, ferramentas de privacidade, observabilidade e ferramentas para desenvolvedores.
Todos se comunicam entre si prontos para uso – **Totalmente personalizável** – cada serviço é uma extensão. Coloque em uma pasta, execute `ods enable` e pronto

<details>
<summary><b>Manual install (Linux)</b></summary>

```bash
git clone https://github.com/Osmantic/ODS.git
cd arckhe-ODS/ods
./install.sh
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

Requer o [Docker Desktop](https://www.docker.com/products/docker-desktop/) com o back-end do WSL2 ativado. **Instale o Docker Desktop primeiro e verifique se ele está em execução antes de começar.**

Abra uma sessão normal do **PowerShell** e execute:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
git clone https://github.com/Osmantic/ODS.git
cd ODS
.\install.ps1
```

> The `Set-ExecutionPolicy` command allows the installer script to run in the current session. It does not change your system-wide policy.
> Running as Administrator is not recommended for the installer because user-level paths such as `.opencode`, `data/`, and `.env` can be created with admin-owned permissions.

O instalador detecta sua GPU, escolhe o modelo certo, gera credenciais, inicia todos os serviços e cria um atalho na área de trabalho para o painel. Gerencie com `.\ods\installers\windows\ods.ps1 status`.

</details>

<details>
<summary><b>macOS (Apple Silicon)</b></summary>

Requer Apple Silicon (M1+) e [Docker Desktop](https://www.docker.com/products/docker-desktop/). **Instale o Docker Desktop primeiro e verifique se ele está em execução antes de começar.**

```bash
git clone https://github.com/Osmantic/ODS.git
cd arckhe-ODS/ods
./install.sh
```

O instalador detecta o seu chip, escolhe o modelo certo para a sua memória unificada, inicia o llama-server nativamente com aceleração Metal e inicia todos os outros serviços no Docker. Gerencie com `./ods-macos.sh status`.

Consulte o [Início rápido do macOS](ods/docs/MACOS-QUICKSTART.md) para obter mais detalhes.

</details>

---

## What's In The Box

### Chat & Inference
- **Open WebUI** â€” full-featured chat interface with conversation history, web search, document upload, and [30+ languages](https://docs.openwebui.com) - **llama-server** â€” high-performance LLM inference with continuous batching, auto-selected for your GPU; Linux Docker host API defaults to `localhost:11434`, native macOS/Windows paths use `localhost:8080`, and container API runs on `8080` - **LiteLLM** â€” API gateway supporting local/cloud/hybrid modes - **TEI Embeddings** â€” text embedding service for RAG and search workflows

### Voice
- **Whisper** – fala para texto - **Kokoro** – texto para fala

### Agents & Automation
- **Hermes Agent** â€” default local-first autonomous/browser agent with memory, skills, and a magic-link-gated proxy - **OpenClaw** â€” deprecated legacy autonomous agent, still opt-in during the migration window - **n8n** â€” workflow automation with 400+ integrations (Slack, email, databases, APIs) - **APE** â€” Agent Policy Engine for auditing and governing autonomous tool calls - **OpenCode** â€” browser-based AI coding assistant wired to the local stack - **Memory Shepherd** â€” host/systemd helper for agent memory lifecycle management

### Knowledge & Search
– **Qdrant** – banco de dados vetorial para geração aumentada por recuperação (RAG) – **SearXNG** – busca na Web auto-hospedada (sem rastreamento) – **Perplexica** – mecanismo de pesquisa profunda – **Brave Search** – integração opcional paga com a API do Brave Search

### Creative
- **ComfyUI** — geração de imagens baseada em nós

### Privacy & Ops
- **Privacy Shield** — Proxy de limpeza de IIP para chamadas de API - **Painel** — Métricas de GPU em tempo real, integridade do serviço, gerenciamento de modelos - **API do painel** — Integridade do serviço, configuração, status, métricas e API de gerenciamento por trás do painel - **Token Spy** — Monitor de uso de tokens para tráfego de LLM local e por proxy - **Langfuse** — Observabilidade e rastreamento de LLM opcionais

---

## Hardware Auto-Detection

O instalador detecta sua GPU e, primeiro, atribui um nível de hardware determinístico. O Linux e o macOS, em seguida, executam o seletor de catálogo versionado (`ods/scripts/select-model.py`), enquanto o Windows usa o seletor de catálogo do PowerShell em `ods/installers/windows/lib/tier-map.ps1`; ambos leem `ods/config/model-library.json` para escolher o melhor GGUF instalável para o envelope de memória detectado.
A escolha final é gravada em `.env` como `LLM_MODEL`, `GGUF_FILE`, `MAX_CONTEXT` e `MODEL_RECOMMENDATION_*`.

`MODEL_PROFILE=qwen` is the default non-Gemma catalog profile, so the effective pick can be Qwen, Phi, or DeepSeek depending on what fits best. `MODEL_PROFILE=gemma4` forces Gemma 4 where available, and `MODEL_PROFILE=auto` uses Gemma 4 on NVIDIA, Apple Silicon, and Intel Arc tiers. Override tier selection with `./install.sh --tier 3`; override the model family with `MODEL_PROFILE=gemma4 ./install.sh` or `MODEL_PROFILE=auto ./install.sh`.

Quando o Hermes está ativado, que é o caminho padrão do agente, os instaladores mantêm o modelo de inicialização da primeira execução em um limite de contexto de 64K e elevam o contexto completo do modelo local para 128K quando o modelo selecionado o suporta. Isso evita o mínimo rígido de 64K do Hermes, preservando a experiência de primeiro chat em menos de 2 minutos.
Os exemplos abaixo são resultados atuais do seletor de catálogo para conjuntos de hardware comuns; as instalações exatas podem variar de acordo com a VRAM/RAM detectada, a arquitetura do host, os downloads existentes ou as substituições explícitas de perfil. A taxa de transferência ainda precisa de um benchmark local após a primeira inicialização.

### NVIDIA

| Tier / envelope | Current default catalog pick | Context | Example hardware |
|------|--------------|---------|--------------|
| 0 / 8 GB CPU fallback | Qwen3.5 2B (Q4_K_M) | 8K | Low-RAM CPU-only |
| 1 / 8 GB discrete VRAM | Qwen3.5 9B (Q4_K_M) | 32K | RTX 4060, RTX 3060 12GB |
| 2 / 12 GB discrete VRAM | Phi-4 14B (Q4_K_M) | 16K | RTX 4070-class cards |
| 3 / 24 GB discrete VRAM | Qwen3.5 27B (Q4_K_M) | 32K | RTX 4090, A6000 |
| 4 / 48 GB discrete VRAM | DeepSeek R1 Distill Llama 70B (Q4_K_M) | 32K | A6000 Ada, L40S |
| NV_ULTRA / 90+ GB amd64 discrete VRAM | Qwen3 Coder Next (Q4_K_M) | 128K | Multi-GPU A100/H100 |
| NV_ULTRA / 90+ GB arm64 unified memory | Qwen3.6 35B-A3B (UD-Q4_K_M) | 128K | DGX Spark / GB10-class hosts |

### AMD Strix Halo (Unified Memory)

| Tier / envelope | Current default catalog pick | Context | Hardware |
|------|--------------|---------|----------|
| SH_COMPACT / 64 GB unified RAM | Qwen3.6 35B-A3B (UD-Q4_K_M) | 128K | Ryzen AI MAX+ 395 (64GB) |
| SH_LARGE / 96 GB unified RAM | DeepSeek R1 Distill Llama 70B (Q4_K_M) | 32K | Ryzen AI MAX+ 395 (96GB) |
| SH_LARGE / 124 GB unified RAM | Qwen3.6 35B-A3B (UD-Q4_K_M) | 128K | Ryzen AI MAX+ 395 (128GB class) |

O seletor desvia os hosts de memória unificada do Qwen3 Coder Next quando esse modelo seria selecionado, porque a política atual do repositório documenta problemas de correção nesses back-ends.

### Apple Silicon (Unified Memory, Metal)

| Tier / envelope | Current default catalog pick | Context | Example hardware |
|------|--------------|---------|-----------------|
| 0 / 8 GB unified RAM | Phi-4 Mini (Q4_K_M) | 128K | M1/M2 base (8GB) |
| 1 / 16 GB unified RAM | Qwen3.5 9B (Q4_K_M) | 32K | M4 Mac Mini (16GB) |
| 2 / 32 GB unified RAM | Phi-4 14B (Q4_K_M) | 16K | M4 Pro Mac Mini, M3 Max MacBook Pro |
| 3 / 48 GB unified RAM | Qwen3.5 27B (Q4_K_M) | 32K | M4 Pro (48GB), M2 Max (48GB) |
| 4 / 64+ GB unified RAM | Qwen3.6 35B-A3B (UD-Q4_K_M) | 128K | M2 Ultra Mac Studio, M4 Max (64GB+) |

### Intel Arc (Linux, SYCL)

| Tier / envelope | Current default catalog pick | Context | Example hardware |
|------|--------------|---------|------------------|
| ARC_LITE / 6 GB discrete VRAM | Phi-4 Mini (Q4_K_M) | 128K | Arc A380 |
| ARC_LITE / 8 GB discrete VRAM | Qwen3.5 9B (Q4_K_M) | 32K | Arc A750 |
| ARC / 16 GB discrete VRAM | Phi-4 14B (Q4_K_M) | 16K | Arc A770 16GB, newer Arc GPUs |

Os níveis de perfil do Gemma 4 permanecem nos mapas de níveis do instalador: E2B no hardware básico, E4B no hardware intermediário, 26B-A4B no hardware profissional e 31B no hardware grande/ultra.

---

## Bootstrap Mode

Sem espera por downloads grandes. O ODS usa o modo bootstrap por padrão:

1. Baixa um modelo minúsculo de 1,5 bilhão em menos de um minuto 2. Você começa a conversar imediatamente 3. O modelo completo é baixado em segundo plano 4. Troca imediata para o modelo completo quando ele estiver pronto — sem tempo de inatividade

O modelo de bootstrap começa com uma janela de contexto de 64K para que o Hermes possa funcionar durante a primeira sessão. Depois que o download em segundo plano termina, o ODS muda para o modelo completo e restaura o destino de contexto do Hermes/modelo completo.

Pular o bootstrap: `./install.sh --no-bootstrap`

---

## Switching Models

O instalador escolhe um modelo para o seu hardware, mas você pode alterá-lo a qualquer momento:

```bash
ods model current              # What's running now?
ods model list                 # Show all available tiers
ods model swap T3              # Switch to a different tier
```

Se o novo modelo ainda não tiver sido baixado, faça o pré-carregamento dele primeiro:

```bash
./scripts/pre-download.sh --tier 3    # Download before switching
ods model swap T3                    # Then swap (restarts llama-server)
```

Já tem um GGUF que deseja usar? Solte o arquivo `.gguf` único aqui
`data/models/`, then open Dashboard -> Models and load the local entry. For
instalações mais antigas ou manutenção sem interface, atualize `GGUF_FILE` e `LLM_MODEL` em
`.env`, then restart with the CLI:

```bash
ods restart llm
```

Ou reinicie o contêiner diretamente a partir do diretório `ods` instalado:

```bash
docker compose restart llama-server
```

A reversão é automática — se um novo modelo não carregar, o ODS reverte para o seu modelo anterior.

---

## Extensibility

O ODS foi projetado para ser modificado. Cada serviço é uma extensão — uma pasta com um `manifest.yaml` e um `compose.yaml`. O painel, a CLI, as verificações de integridade e a pilha do Compose detectam as extensões automaticamente.

```
extensions/services/
  my-service/
    manifest.yaml      # Metadata: name, port, health endpoint, GPU backends
    compose.yaml       # Docker Compose fragment (auto-merged into the stack)
```

```bash
ods enable my-service     # Enable it
ods disable my-service    # Disable it
ods list                  # See everything
```

O próprio instalador é modular — 19 módulos de biblioteca, um registro de serviços compartilhados e 13 fases ordenadas. Deseja adicionar uma camada de hardware, trocar um modelo padrão ou pular uma fase? Comece com o mapa da arquitetura do instalador para atualizar os escritores do Linux, macOS, Windows, upgrade e host-agent juntos.

[Guia completo de extensões](ods/docs/EXTENSIONS.md) | [Arquitetura do instalador](ods/docs/INSTALLER-ARCHITECTURE.md)

---

## ods-cli

A CLI `ods` gerencia toda a sua pilha:

```bash
ods status                # Health checks + GPU status
ods list                  # All services and their state
ods logs llm              # Tail logs (aliases: llm, stt, tts)
ods restart [service]     # Restart one or all services
ods start / stop          # Start or stop the stack

ods mode cloud            # Switch to cloud APIs via LiteLLM
ods mode local            # Switch back to local inference
ods mode hybrid           # Local primary, cloud fallback

ods model swap T3         # Switch to a different hardware tier
ods enable n8n            # Enable an extension
ods disable whisper       # Disable one

ods config show           # View .env (secrets masked)
ods preset save gaming    # Snapshot current config
ods preset load gaming    # Restore it
```

---

## How It Compares

Outras ferramentas levam você até certo ponto. O ODS leva você até o fim.

| | ODS | Ollama + Open WebUI | LocalAI |
|---|:---:|:---:|:---:|
| **Scope** | Full AI stack â€” inference to agents to workflows | LLM + chat | LLM only |
| One-command install | Everything, auto-configured | LLM + chat only | LLM only |
| Hardware auto-detect + model selection | NVIDIA + AMD Strix Halo + Apple Silicon + Intel Arc + CPU/cloud fallback | No | No |
| AMD APU unified memory support | Platform-specific accelerated backend, selected by installer | Partial (Vulkan) | No |
| Autonomous AI agents | Hermes Agent default; OpenClaw legacy opt-in | No | No |
| Workflow automation | n8n (400+ integrations) | No | No |
| Voice (STT + TTS) | Whisper + Kokoro | No | No |
| Image generation | ComfyUI | No | No |
| RAG pipeline | Qdrant + embeddings | No | No |
| Extension system | Manifest-based, hot-pluggable | No | No |
| Multi-GPU | Yes (NVIDIA) | Partial | Partial |

---

## Documentation

| | |
|---|---|
| [Quickstart](ods/QUICKSTART.md) | Step-by-step install guide with troubleshooting |
| [Docs Index](ods/docs/README.md) | Maintained map for operators, contributors, and reviewers |
| [Build On ODS](ods/docs/BUILD-ON-ODS-SERVER.md) | Forking, custom editions, extension templates, and downstream validation |
| [Forkability](ods/docs/FORKABILITY.md) | How to fork, audit, customize, and independently operate ODS |
| [Maintainer Runbook](ods/docs/MAINTAINER_RUNBOOK.md) | Release, rollback, validation, and operator continuity guidance for maintainers and forks |
| [High-Risk Change Map](ods/docs/HIGH_RISK_CHANGE_MAP.md) | Which changes require focused checks, fleet validation, or release-grade gates |
| [Headless Setup](ods/docs/HEADLESS-SETUP.md) | QR onboarding, first-boot setup, AP mode, mDNS, and local agent access |
| [Support Matrix](ods/docs/SUPPORT-MATRIX.md) | Current platform and GPU support status |
| [Release Validation](ods/docs/RELEASE_VALIDATION.md) | User Green gates and the release-grade fleet/distro validation policy |
| [Validation Matrix](ods/docs/VALIDATION-MATRIX.md) | Sanitized CI, distro lab, and real-hardware fleet release-readiness evidence |
| [Validation Reproducibility](ods/docs/VALIDATION_REPRODUCIBILITY.md) | How forks and operators can reproduce the validation story on their own hardware |
| [Offline And Mirroring](ods/docs/OFFLINE_AND_MIRRORING.md) | Pinning, mirroring, and preserving release artifacts for independent operation |
| [Installer Trust](ods/docs/INSTALLER_TRUST.md) | Inspect-first install paths, ref pinning, and current provenance limits |
| [Model Management](ods/docs/MODEL-MANAGEMENT.md) | Curated and Hugging Face GGUF discovery, verified imports, switching, and recovery |
| [Hardware Guide](ods/docs/HARDWARE-GUIDE.md) | What to buy, tier recommendations |
| [FAQ](ods/FAQ.md) | Common questions and configuration |
| [Extensions](ods/docs/EXTENSIONS.md) | How to add custom services |
| [Installer Architecture](ods/docs/INSTALLER-ARCHITECTURE.md) | Modular installer deep dive |
| [Installer Phase Contracts](ods/docs/INSTALLER_PHASE_CONTRACTS.md) | Phase ownership, idempotency, failure modes, and validation expectations |
| [Compose Resolver Contracts](ods/docs/COMPOSE_RESOLVER_CONTRACTS.md) | Rules for compose layers, extensions, backends, ports, and mode overlays |
| [Changelog](ods/CHANGELOG.md) | Version history and release notes |
| [Contributing](CONTRIBUTING.md) | How to contribute |

---

## Contributors And Recognition

O ODS é desenvolvido por um grupo crescente de colaboradores em instaladores, suporte a GPU, painel, segurança, extensões, documentação e validação de versões. O README mantém o foco na visão geral do produto; os créditos detalhados, os agradecimentos aos projetos originais e o histórico de colaboradores estão em [CONTRIBUTORS.md](CONTRIBUTORS.md).

A ODS foi reconhecida pela comunidade local de IA e desenvolvedores, incluindo o reconhecimento como Desenvolvedor em Destaque da AMD, a seleção como vencedora do Desafio de Desenvolvedores Lemonade da AMD de maio de 2026 e uma participação no [(Co)nnect: Philly's AI Ecosystem Summit](https://luma.com/xdwih64h) na Pennovation Works.

---

## License

Apache 2.0 — Use, modifique, distribua. Consulte [LICENÇA](LICENSE).

---

<div align="center">

*Criado pela [Osmantic](https://github.com/Osmantic) e pela crescente resistência que se recusa a alugar o que deveria ser de propriedade.*

</div>

---

Projeto  - ARCKHÉe
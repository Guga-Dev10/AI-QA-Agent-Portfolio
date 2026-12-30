# 🤖 AI QA Agent: Autonomous Test Engineering

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Python-2EAD33?logo=playwright&logoColor=white)
![Behave](https://img.shields.io/badge/BDD-Behave%20%2B%20Gherkin-23D96C?logo=cucumber&logoColor=white)
![Locust](https://img.shields.io/badge/Load%20Test-Locust-1D7A3E)

Portfólio técnico que implementa **Agentes Autônomos de Quality Assurance** com a arquitetura **ReAct** (Reasoning + Acting). A ideia não é só gerar código de teste: é simular um engenheiro de QA virtual que lê requisitos, escreve scripts de automação, executa no terminal e **corrige o próprio código (Self-Healing)** a partir dos logs de falha, sem intervenção humana.

O repositório tem **3 módulos progressivos**, e cada um evolui as capacidades do anterior.

## 📑 Sumário
- [Módulos](#-módulos)
- [Arquitetura](#-arquitetura-do-sistema)
- [Ciclo de vida do agente (ReAct)](#️-o-ciclo-de-vida-do-agente-react-flow)
- [Decisões de engenharia](#️-decisões-de-engenharia-trade-offs)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Como rodar](#️-como-rodar)
- [Segurança](#️-segurança-e-boas-práticas-devsecops)
- [Limitações conhecidas](#️-estado-atual--limitações-conhecidas)

## 📦 Módulos

| Módulo | O que o agente faz | Novidade em relação ao anterior |
|---|---|---|
| **01-PrimeirosPassos** | Roda um script Playwright e se auto-corrige até passar | Loop básico de self-healing |
| **02-EsquadraoMultimodal** | Tira screenshots, analisa a imagem, gera teste E2E e roda teste de carga | Visão (multimodal) + Locust |
| **03-EsquadraoBDD** | Mantém cenários Gherkin, implementa os steps e roda a suíte BDD | BDD real com Behave (UI + API) |

### 01-PrimeirosPassos
Agente básico de self-healing: roda um script Playwright (`teste_Alvo.py`) via terminal e, se ele falhar, lê o erro, reescreve o arquivo e executa de novo até passar. O módulo também traz `teste_Web.py`, um teste Playwright simples (abre o navegador em modo headless e valida o título), usado como referência.

### 02-EsquadraoMultimodal
Evolui o agente com **capacidade multimodal**: além de rodar comandos, ele tira screenshots com Playwright e **envia a imagem para o próprio Gemini analisar**, gera um script de teste E2E (`teste_saucedemo.py`) e dispara testes de carga com **Locust**, consolidando tudo em um relatório único. As imagens `example_domain.png` e `saucedemo_login.png` são exemplos de evidências capturadas pelo agente.

### 03-EsquadraoBDD (núcleo do projeto)
Agente orientado a **BDD real**: gera e mantém cenários **Gherkin** (`.feature`, escritos em português com `# language: pt`), implementa os *step definitions* em Python com **Behave + Playwright** e cobre três frentes de teste:

| Feature | Alvo | Cenários | Evidência |
|---|---|---|---|
| `login.feature` | [SauceDemo](https://www.saucedemo.com/) (UI) | Login válido e senha incorreta | Screenshot da tela logada |
| `form_auth.feature` | [The Internet / Herokuapp](https://the-internet.herokuapp.com/login) (UI) | Credenciais válidas e inválidas | `reports/auth_sucesso.png` e `reports/auth_falha.png` |
| `api_users.feature` | [JSONPlaceholder](https://jsonplaceholder.typicode.com/) (API) | `GET /users` (200) e `POST /users` (201) | `reports/api_evidence.json` |

Ao final, o agente roda `behave`, aplica self-healing nas falhas e compila um relatório executivo (`reports/relatorio_executivo.md`).

## 📐 Arquitetura do Sistema
O projeto separa o "cérebro" que toma decisões da execução dos testes, mas os dois vivem em **Python**, sem camada em outra linguagem:

- **Orquestração e lógica (o cérebro):** Python + SDK `google-genai`, com *function calling* nativo para o modelo decidir qual ferramenta acionar.
- **LLM (o motor cognitivo):** Google Gemini (`gemini-flash-latest`, via API), com `temperature` baixa para respostas mais determinísticas.
- **Execução dos testes (as mãos):** Playwright (Python, `sync_playwright`) para UI, `requests` para API, **Behave** como runner BDD e **Locust** para carga.
- **Ferramentas (Tool Use):** funções Python simples e auditáveis que o modelo pode chamar:

| Ferramenta | Módulos | O que faz |
|---|:---:|---|
| `executar_comando_terminal` | 01, 02, 03 | Executa um comando e devolve stdout/stderr |
| `salvar_cenarios_em_arquivo` | 01 | Salva cenários de teste gerados em JSON |
| `salvar_codigo_arquivo` | 02, 03 | Cria ou reescreve um arquivo de código |
| `ler_arquivo` / `listar_diretorio` | 02, 03 | Lê código e navega pelas pastas para investigar falhas |
| `tirar_screenshot_web` | 02 | Captura a página com Playwright |
| `criar_e_executar_load_test` | 02 | Gera um `locustfile.py` e roda o teste de carga |

## ⚙️ O Ciclo de Vida do Agente (ReAct Flow)

```text
 ┌─────────────┐    ┌─────────────┐    ┌──────────────┐
 │  Thought    │ ─▶ │   Action    │ ─▶ │ Observation  │
 │ (analisa a  │    │ (chama uma  │    │ (lê stdout,  │
 │  instrução) │    │ ferramenta) │    │  stderr, img)│
 └─────────────┘    └─────────────┘    └──────┬───────┘
        ▲                                     │
        │          falhou? corrige o código   │
        └───────────── (Self-Healing) ◀───────┘
                     passou? gera o relatório final
```

1. **Thought:** o agente analisa a instrução, a user story ou o arquivo `.feature`.
2. **Action:** aciona uma ferramenta (gerar/ler código, rodar comando, tirar screenshot).
3. **Observation:** recebe de volta o log de execução (stdout/stderr) e, no módulo 02, a própria imagem capturada.
4. **Feedback loop (Self-Healing):** se houver falha, lê o código envolvido, reescreve o trecho problemático e repete o ciclo até tudo passar; então entrega o relatório final.

## ⚖️ Decisões de Engenharia (Trade-offs)
- **Python para o agente:** pouquíssimo *boilerplate*, o que permite iterar rápido no ciclo de raciocínio da IA.
- **Playwright em vez de Selenium:** o *auto-wait* reduz *flaky tests* causados por lentidão de rede e dá à IA um feedback mais determinístico, essencial para ela não entrar em loops falsos de correção.
- **Behave + Gherkin (módulo 03):** aproxima o agente do fluxo real de um time de QA, em que cenários de negócio em linguagem natural guiam o que a automação precisa cobrir.

## 📁 Estrutura do Repositório
```text
AI-QA-Agent-Portfolio/
├── 01-PrimeirosPassos/
│   ├── main.py               # Agente: loop de self-healing
│   ├── tools.py              # Ferramentas expostas ao modelo
│   ├── teste_Alvo.py         # Script que o agente executa e corrige
│   └── teste_Web.py          # Teste Playwright de referência
├── 02-EsquadraoMultimodal/
│   ├── main.py               # Agente multimodal (screenshot + Locust)
│   ├── src/tools.py
│   ├── teste_saucedemo.py    # Teste E2E gerado pelo agente
│   └── *.png                 # Evidências capturadas
├── 03-EsquadraoBDD/
│   ├── main.py               # Agente BDD
│   ├── src/tools.py
│   └── features/
│       ├── *.feature         # Cenários Gherkin (UI e API)
│       ├── environment.py    # Hooks do Behave
│       └── steps/            # Step definitions (Playwright e requests)
└── README.md
```

## ▶️ Como rodar

**Pré-requisitos:** Python 3 e uma chave de API do [Google AI Studio](https://aistudio.google.com/).

```bash
# 1. Criar e ativar um ambiente virtual
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux/macOS

# 2. Instalar as dependências
pip install google-genai python-dotenv playwright requests behave locust
playwright install chromium
```

Crie um arquivo `.env` (na raiz do repositório ou dentro do módulo) com:
```env
GEMINI_API_KEY=sua_chave_aqui
```

Execute o agente **de dentro da pasta do módulo**, porque as ferramentas e o `behave` usam caminhos relativos (`features/`, `reports/`):
```bash
cd 03-EsquadraoBDD
python main.py
```

Para rodar só a suíte BDD, sem o agente e sem gastar chamadas à API:
```bash
cd 03-EsquadraoBDD
behave                                # todas as features
behave features/api_users.feature     # só os testes de API
```

## 🛡️ Segurança e Boas Práticas (DevSecOps)
- **Gerenciamento de segredos:** a chave `GEMINI_API_KEY` fica em variável de ambiente carregada via `.env` (`python-dotenv`), nunca no código-fonte.
- **Controle de versão limpo:** o `.gitignore` exclui ambientes virtuais, cache do Python, o `.env` e artefatos gerados em runtime (`reports/`, `locustfile.py`, screenshots, JSONs).
- **Atenção:** o agente executa comandos no terminal por conta própria. Rode-o em um ambiente isolado (venv, container ou VM) e revise as instruções antes de apontá-lo para outros alvos.

## ⚠️ Estado atual / limitações conhecidas
- O agente é **acoplado ao Gemini** (`google-genai`): trocar de provedor exige reescrever a inicialização do cliente e o mapeamento das *tools*, não é só trocar uma variável de ambiente.
- Não há suíte de testes automatizados para o código dos próprios agentes: a validação é feita pelos logs de execução e pelos relatórios em `reports/`.
- Ainda não existe um `requirements.txt` versionado; as dependências estão listadas na seção [Como rodar](#️-como-rodar).

---
*Desenvolvido e mantido por Gustavo Pereira de Moraes Souza.*

# 🤖 AI QA Agent - Autonomous Test Engineering

## 🎯 Visão Geral
Este projeto é um portfólio técnico que implementa **Agentes Autônomos de Quality Assurance (QA)** usando a arquitetura **ReAct** (Reasoning + Acting). O objetivo não é apenas gerar código de teste, mas simular um engenheiro de QA virtual capaz de ler requisitos, escrever scripts de automação, executá-los no terminal e corrigir o próprio código (**Self-Healing**) com base nos logs de falha, sem intervenção humana.

O repositório é dividido em **3 módulos progressivos**, cada um evoluindo as capacidades do agente anterior.

## 📦 Módulos

### 01-PrimeirosPassos
Agente básico de self-healing: roda um script Playwright (`teste_Alvo.py`) via terminal e, se ele falhar, lê o erro, reescreve o arquivo e executa de novo até passar. O módulo também traz `teste_Web.py`, um teste Playwright simples (abrir o navegador em modo headless e validar o título), usado como referência.

### 02-EsquadraoMultimodal
Evolui o agente com **capacidade multimodal**: além de rodar comandos, ele tira screenshots com Playwright e **envia a imagem para o próprio Gemini analisar**, gera um script de teste E2E (`teste_saucedemo.py`) e dispara testes de carga com **Locust**, consolidando tudo em um relatório único.

### 03-EsquadraoBDD (núcleo do projeto)
Agente orientado a **BDD real**: gera e mantém cenários **Gherkin** (`.feature`), implementa os *step definitions* em Python com **Behave + Playwright**, e cobre três frentes de teste:
- **UI - SauceDemo** (`login.feature`): login com credenciais válidas/inválidas.
- **UI - Herokuapp** (`form_auth.feature`): autenticação via formulário, com evidência em screenshot (`reports/`).
- **API - JSONPlaceholder** (`api_users.feature`): requisições GET/POST via `requests`, validando status code e corpo da resposta, com trilha de evidência em `reports/api_evidence.json`.

Ao final, o próprio agente é instruído a rodar `behave`, aplicar self-healing nas falhas e compilar um relatório executivo (`reports/relatorio_executivo.md`).

## 📐 Arquitetura do Sistema
O projeto separa o "cérebro" de tomada de decisão da execução dos testes, mas ambos vivem em **Python** — não há camada em outra linguagem:

- **Orquestração e Lógica (o cérebro):** Python + `google-genai` SDK, com *function calling* nativo para o modelo decidir qual ferramenta acionar.
- **LLM Engine (o motor cognitivo):** Google Gemini (`gemini-flash-latest`, via API).
- **Execução dos testes (as mãos):** Playwright (Python, `sync_playwright`) para UI, `requests` para API, **Behave** como runner BDD, e **Locust** para testes de carga.
- **Ferramentas (Tool Use):** funções Python simples e auditáveis que o modelo pode chamar — `salvar_codigo_arquivo`, `executar_comando_terminal`, `ler_arquivo`, `listar_diretorio`, além de `tirar_screenshot_web` e `criar_e_executar_load_test` no módulo 02.

## ⚙️ O Ciclo de Vida do Agente (ReAct Flow)
1. **Thought:** o agente analisa a instrução/user story ou o arquivo `.feature`.
2. **Action:** aciona uma ferramenta (gerar/ler código, rodar comando de terminal, tirar screenshot).
3. **Observation:** recebe de volta o log de execução (stdout/stderr) — e, no módulo 02, a própria imagem capturada.
4. **Feedback Loop (Self-Healing):** se houver falha, o agente lê o código-fonte envolvido, reescreve o trecho problemático e repete o ciclo até a aprovação total, entregando então um relatório final.

## ⚖️ Decisões de Engenharia (Trade-offs)
- **Python para o agente:** redução extrema de *boilerplate*, permitindo iterar o ciclo de raciocínio da IA com pouca sobrecarga estrutural.
- **Playwright vs. Selenium:** eliminação de *flaky tests* causados por lentidão de rede, dando à IA um feedback determinístico — essencial para ela não entrar em loops falsos de correção.
- **Behave + Gherkin (módulo 03):** aproxima o agente do fluxo real de um time de QA, onde os cenários de negócio (em português, no formato Gherkin) guiam o que a automação precisa cobrir.

## 🛡️ Segurança e Boas Práticas (DevSecOps)
- **Gerenciamento de segredos:** a chave da API (`GEMINI_API_KEY`) fica em variável de ambiente carregada via `.env` (`python-dotenv`), nunca no código-fonte.
- **Controle de versão limpo:** o `.gitignore` exclui ambientes virtuais (`venv/`), cache do Python, artefatos gerados em runtime (screenshots, `locustfile.py`, `reports/`) e o próprio `.env`.

## ▶️ Como rodar
Cada módulo é independente e depende de:

```bash
pip install google-genai python-dotenv playwright requests behave locust
playwright install chromium
```

Crie um arquivo `.env` na raiz do módulo com:
```
GEMINI_API_KEY=sua_chave_aqui
```

E execute o agente do módulo desejado:
```bash
python 03-EsquadraoBDD/main.py
```

## ⚠️ Estado atual / limitações conhecidas
- O agente é **acoplado ao Gemini** (`google-genai`): trocar de provedor exigiria reescrever a inicialização do cliente e o mapeamento de *tools*, não é hoje uma troca de variável de ambiente.
- Não há suíte de testes automatizados para o próprio código dos agentes — a validação é feita observando os logs de execução e os relatórios gerados em `reports/`.

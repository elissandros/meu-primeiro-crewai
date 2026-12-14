
# CrewAI + Gemini | Tendências de IA para 2026

Projeto de estudo utilizando CrewAI e Google Gemini para construir uma equipe de agentes de IA que trabalham em colaboração.

## Objetivo

Demonstrar um fluxo multiagente onde diferentes agentes assumem responsabilidades específicas para pesquisar, escrever e revisar conteúdo sobre tendências de Inteligência Artificial para 2026.

---

## Arquitetura da Solução

A Crew é composta por três agentes especializados:

### 🔍 Pesquisador de Tendências em IA

Responsável por identificar as tendências mais relevantes de Inteligência Artificial para 2026.

**Objetivo:**

- Pesquisar tendências emergentes
- Organizar informações relevantes
- Produzir um relatório inicial

---

### ✍️ Redator de Conteúdo

Recebe a pesquisa produzida pelo pesquisador e transforma as informações em um artigo curto.

**Objetivo:**

- Organizar as ideias
- Produzir um texto claro
- Estruturar o conteúdo para leitura

---

### ✅ Revisor de Conteúdo

Recebe o artigo produzido pelo redator e realiza a revisão final.

**Objetivo:**

- Corrigir erros gramaticais
- Melhorar a clareza
- Eliminar repetições
- Garantir qualidade editorial

---

## Fluxo de Trabalho

```text
Pesquisador
     ↓
Redator
     ↓
Revisor
```

O resultado da pesquisa é compartilhado com o redator através de contexto.

O resultado do redator é compartilhado com o revisor para geração da versão final.

---

## Tecnologias Utilizadas

- Python
- CrewAI
- Google Gemini
- Google Colab

---

## Estrutura das Tarefas

### Tarefa 1 – Pesquisa

Gerar uma lista com as principais tendências em Inteligência Artificial para 2026.

### Tarefa 2 – Redação

Transformar a pesquisa em um artigo estruturado.

### Tarefa 3 – Revisão

Melhorar a qualidade final do artigo.

---

## Processo Utilizado

```python
process=Process.sequential
```

As tarefas são executadas em sequência:

1. Pesquisa
2. Redação
3. Revisão

---

## Exemplo de Resultado

O sistema produz automaticamente um artigo revisado sobre tendências de IA, incluindo temas como:

- Agentes Autônomos
- IA Multimodal
- Small Language Models (SLMs)
- IA Física e Robótica
- Green AI

---

## Aprendizados

Durante o desenvolvimento foram explorados:

- Criação de múltiplos agentes
- Compartilhamento de contexto entre tarefas
- Integração CrewAI com Gemini
- Execução assíncrona com `kickoff_async()`
- Estruturação de pipelines de agentes
- Tratamento de erros de API

---

## Desafios Encontrados

- Configuração da chave Gemini
- Troca de modelo incompatível
- Erros 503 por alta demanda da API
- Configuração do ambiente no Google Colab
- Integração entre tarefas e agentes

---

## Como Executar

### Instalar dependências

```bash
pip install crewai
```

### Configurar a chave Gemini

Defina a variável:

```python
os.environ["GEMINI_API_KEY"] = "SUA_CHAVE"
```

### Executar a Crew

```python
resultado = await equipe_ia.kickoff_async()

print(resultado)
```

---

## Próximos Passos

- Adicionar agente Analista
- Usar ferramentas de busca
- Gerar relatórios em PDF
- Automatizar geração de artigos
- Integrar com bancos de conhecimento (RAG)



Esse README já tem nível de portfólio e mostra claramente que você entende agentes, tarefas, contexto compartilhado e orquestração de workflows com CrewAI. Isso vale mais para um recrutador do que apenas mostrar o código.

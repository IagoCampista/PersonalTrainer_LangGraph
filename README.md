# AI Fitness Coach

## 📝 Descrição

O **AI Fitness Coach** é um agente de IA projetado para atuar como um personal trainer virtual. Ele cria planos de treino de musculação personalizados e detalhados com base nas informações e objetivos fornecidos pelo usuário.

O projeto utiliza uma arquitetura moderna de agentes com RAG (Retrieval-Augmented Generation) para basear suas recomendações em uma base de conhecimento específica sobre exercícios e teoria do treinamento, garantindo respostas mais precisas e menos "alucinadas".

### ✨ Funcionalidades

-   **Coleta de Dados Interativa:** O agente pergunta ativamente ao usuário sua idade, peso, frequência de treinos e objetivo.
-   **Geração de Plano Personalizado:** Cria um plano de treino completo, dividido em semanas e dias, com exercícios, séries, repetições e dicas de execução.
-   **Busca na Web:** Realiza pesquisas em tempo real para obter as melhores e mais recentes estratégias de treino relacionadas ao objetivo do usuário.
-   **Resumo de Estratégias:** Resume as descobertas da web em um parágrafo conciso e informativo.
-   **Cálculos Fisiológicos:** Estima a Taxa Metabólica Basal (TMB) e o Gasto Calórico Diário Total (TDEE) do usuário.
-   **Base de Conhecimento RAG:** Utiliza uma base de conhecimento vetorial no Pinecone para garantir que as sugestões de exercícios sejam baseadas em informações pré-definidas e confiáveis.
-   **Arquitetura Modular com LangGraph:** O fluxo de trabalho do agente é orquestrado de forma clara e modular, permitindo fácil expansão e manutenção.

---

## 🏗️ Arquitetura

O agente é construído usando o framework **LangGraph** para definir um fluxo de trabalho em grafo, onde cada "nó" representa uma etapa do processo de raciocínio do agente.

1.  **Coleta de Dados (`collect_data`):** Interage com o usuário para obter os dados iniciais.
2.  **Busca na Web (`web_search`):** Usa o DuckDuckGo para pesquisar estratégias de treino.
3.  **Resumo (`summarize_web_search`):** Usa um LLM para resumir os resultados da busca.
4.  **Cálculos (`math_calc`):** Executa a ferramenta para calcular TMB e TDEE.
5.  **Consulta RAG (`rag_query`):** Busca na base de conhecimento vetorial (Pinecone) por exercícios e teorias relevantes.
6.  **Geração do Plano (`generate_plan`):** Um nó final que consolida todas as informações coletadas e gera o plano de treino detalhado em Markdown.

---

## 🚀 Guia de Instalação e Execução

Siga este passo a passo para configurar e executar o projeto em sua máquina local.

### Pré-requisitos

-   **Conda** (ou Anaconda/Miniconda) instalado para gerenciamento de ambientes.
-   **Git** para clonar o repositório.

### Passo 1: Clonar o Repositório

Abra seu terminal e clone o repositório para a sua máquina.

```bash
git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
cd seu-repositorio
```

### Passo 2: Configurar o Ambiente Conda

Vamos criar um ambiente virtual isolado para instalar as dependências do projeto, garantindo que não haja conflitos com outras instalações Python em sua máquina.

```bash
# Criar o ambiente chamado "ai-agent" com Python 3.11
conda create --name ai-agent python=3.11 -y

# Ativar o ambiente recém-criado
conda activate ai-agent
```

### Passo 3: Instalar as Bibliotecas Necessárias

Com o ambiente ativado, instale todas as bibliotecas Python necessárias com o seguinte comando:

pip install -r requirements.txt

### Passo 4: Configurar as Variáveis de Ambiente

O projeto precisa de chaves de API para se conectar aos serviços da Groq e do Pinecone.

1.  Crie um arquivo chamado `.env` na pasta raiz do projeto.
2.  Abra o arquivo `.env` e adicione as seguintes chaves, substituindo os valores pelos seus:

    ```env
    # Obtenha sua chave de API no console da Groq: [https://console.groq.com/keys](https://console.groq.com/keys)
    GROQ_API_KEY="gsk_sua_chave_aqui"

    # Obtenha sua chave de API no console do Pinecone: [https://app.pinecone.io/](https://app.pinecone.io/)
    PINECONE_API_KEY="sua_chave_pinecone_aqui"

    # Defina um nome para o seu índice no Pinecone.
    # OBS: Você precisa criar este índice no painel do Pinecone com a dimensão 384 (para o modelo all-MiniLM-L6-v2).
    PINECONE_INDEX_NAME="ai-fitness-coach"
    ```

### Passo 5: Preparar a Base de Conhecimento (RAG)

1.  Na pasta raiz do projeto, há um diretório chamado `data_rag`.
2.  Dentro do direório, já existe 2 arquivos com informações sobre esxercícios que são usadas como base de conhecimento do aggente. Se preferir, adicione informações para complemetar a base de conhecimento. São essas informações que são adicionadas ao banco de dados vetorial para consulta. (Pinecone)

    **Exemplo de estrutura de pastas:**
    ```
    /
    |-- AI_Fitness_Coach.ipynb
    |-- .env
    |-- data_rag/
    |   |-- supino_reto.txt
    |   |-- agachamento_livre.txt
    |   |-- teoria_hipertrofia.txt
    |   `-- ...
    `-- README.md
    ```

### Passo 6: Executar o Notebook

1.  Com o ambiente `ai-agent` ainda ativado no terminal, neste caso, ative o kernel do ai-agent no vscode

3.  Execute as células do notebook em ordem, de cima para baixo.
    - As primeiras células irão limpar seu índice no Pinecone e preenchê-lo com os dados da sua pasta `data_rag`.
    - A última célula iniciará o agente. A interface de coleta de dados aparecerá no topo do VS Code (ou no terminal, dependendo de onde você está rodando), aguardando suas respostas para idade, peso, etc.

4.  Após fornecer todas as informações, o agente executará todo o fluxo e, ao final, exibirá o resumo da pesquisa e o plano de treino completo na saída da célula. O plano também será salvo em um arquivo `plano_de_treino.md`.
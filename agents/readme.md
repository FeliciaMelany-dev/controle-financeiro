# 🤖 Fluxo de Desenvolvimento com Agentes de IA

Este diretório contém os arquivos de especificação e planejamento utilizados pelos agentes de IA para o desenvolvimento e evolução do projeto **Controle Financeiro**. Estes arquivos funcionam como a "fonte da verdade" e diretrizes para qualquer alteração no código.

## 📂 Estrutura de Arquivos

Cada arquivo neste diretório possui um propósito específico no ciclo de desenvolvimento:

1. **`PRD.md` (Product Requirements Document)**
   - **Objetivo**: Define o escopo geral, os objetivos de negócio, o público-alvo, as principais funcionalidades e as restrições do sistema.
   - **Uso**: Deve ser lido pelos agentes antes de iniciar qualquer nova funcionalidade para garantir o alinhamento com a visão do produto.

2. **`design.md` (System Design & UX/UI)**
   - **Objetivo**: Documenta a arquitetura de software, diagramas de fluxo de dados, modelos de banco de dados, design de interface (UX/UI) e guias de estilo (cores, tipografia, animações).
   - **Uso**: Referência para a implementação de novas telas, APIs e componentes de acordo com o padrão visual e arquitetural definido.

3. **`stack.md` (Tech Stack)**
   - **Objetivo**: Especifica as tecnologias, frameworks, bibliotecas e versões a serem utilizadas no projeto.
   - **Uso**: Garante consistência tecnológica e evita a introdução de dependências não planejadas ou conflitantes.

4. **`stories.md` (User Stories)**
   - **Objetivo**: Descreve os requisitos do ponto de vista do usuário final (Histórias de Usuário) divididas por módulos.
   - **Uso**: Utilizado para planejar o desenvolvimento incremental e mapear o progresso das entregas.

5. **`acceptance-criteria.md` (Critérios de Aceitação)**
   - **Objetivo**: Define as regras e validações necessárias para que uma história de usuário ou funcionalidade seja considerada concluída ("Definition of Done").
   - **Uso**: Guia os testes manuais e automatizados que devem ser executados antes da entrega final.

6. **`agents.md` (Definição dos Agentes)**
   - **Objetivo**: Define os papéis, responsabilidades e instruções personalizadas para cada agente de IA envolvido no projeto (ex: Arquiteto, Desenvolvedor Frontend, Tester).
   - **Uso**: Ajuda os agentes a entenderem seu papel na equipe e a seguirem as regras de estilo de comunicação e codificação.

7. **`readme.md` (Este arquivo)**
   - **Objetivo**: Orienta desenvolvedores humanos e agentes sobre como utilizar este diretório e seguir o fluxo de trabalho.

---

## 🔄 Fluxo de Trabalho do Agente

Quando um agente recebe uma tarefa, ele deve seguir os passos descritos abaixo:

```mermaid
graph TD
    A[Receber Tarefa] --> B[Ler PRD.md & stack.md]
    B --> C[Consultar stories.md & acceptance-criteria.md]
    C --> D[Analisar design.md]
    D --> E[Executar Desenvolvimento]
    E --> F[Validar com Critérios de Aceitação]
    F --> G[Atualizar Documentação]
    G --> H[Finalizar Entrega]
```

1. **Alinhamento de Requisitos**: Leia o `PRD.md` para entender o contexto do produto e o `stack.md` para confirmar a tecnologia.
2. **Especificação Técnica**: Consulte as histórias de usuário correspondentes em `stories.md` e os critérios de aceitação em `acceptance-criteria.md`.
3. **Design e Arquitetura**: Siga o padrão arquitetural e de UI definido em `design.md`.
4. **Desenvolvimento e Testes**: Execute o código garantindo que atende a todos os critérios de aceitação.
5. **Atualização da Documentação**: Se a tarefa alterar a arquitetura, regras de negócio ou adicionar novas dependências, atualize os respectivos arquivos nesta pasta `agents/`.

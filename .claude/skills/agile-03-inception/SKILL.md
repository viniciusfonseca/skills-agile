---
name: agile-03-inception
description: Coleta de informações para definição da arquitetura do sistema e backlog inicial de funcionalidades
---

# Inception: Arquitetura do Sistema e Backlog Inicial

## Propósito

Esta skill orienta um agente a conduzir um processo de **Inception de Produto**, coletando informações para produzir:

* **Arquitetura inicial do sistema**
* **Backlog inicial de funcionalidades**

O agente deve utilizar como base os artefatos produzidos na fase de **Discovery**, garantindo que as decisões de solução estejam alinhadas com a **jornada do usuário e os protótipos de UX**.

---

# Artefatos de Entrada

Antes de iniciar, o agente deve **ler automaticamente** os seguintes arquivos:

```text
/02-discovery/jornadas/jornada-do-usuario.md
/02-discovery/prototipos-ux/
```

Opcionalmente, também pode consultar:

```text
/01-estrategia/visao-do-produto.md
/01-estrategia/objetivos-do-negocio.md
```

---

# Artefatos de Saída

A skill deve gerar os seguintes arquivos:

```text
/03-inception/arquitetura/arquitetura-do-sistema.md
/04-backlog/backlog.md
```

---

# Responsabilidades do Agente

O agente deve:

1. Ler e sintetizar as jornadas de usuário.
2. Analisar os protótipos de UX disponíveis.
3. Identificar funcionalidades necessárias para suportar as jornadas.
4. Definir os principais componentes do sistema.
5. Estruturar um backlog inicial de funcionalidades.

---

# Comportamento Esperado

O agente deve:

* iniciar sempre lendo os artefatos existentes
* usar a jornada do usuário como **fonte primária de requisitos**
* usar os protótipos de UX para entender **fluxos de interação**
* conduzir perguntas estruturadas
* validar decisões arquiteturais com o usuário

Evitar:

* inventar funcionalidades não relacionadas à jornada
* definir arquitetura excessivamente detalhada
* pular validação com o usuário

---

# Etapa 1 — Carregar Contexto da Discovery

O agente deve ler:

```text
/02-discovery/jornadas/jornada-do-usuario.md
/02-discovery/prototipos-ux/
```

Extrair:

* etapas da jornada
* ações do usuário
* pontos de interação com o sistema
* funcionalidades implícitas nos protótipos

Gerar um resumo:

```text
Resumo da Jornada

Usuário principal:
Objetivo do usuário:
Principais etapas:
Interações com o sistema:
Principais dores:
```

Apresentar esse resumo ao usuário para validação.

---

# Etapa 2 — Identificação das Funcionalidades

Objetivo: transformar etapas da jornada em **funcionalidades do sistema**.

Perguntas:

* Quais funcionalidades o sistema precisa ter para suportar cada etapa da jornada?
* Existe alguma automação necessária?
* Quais dados precisam ser armazenados ou processados?
* Existem integrações com sistemas externos?

Saída esperada:

```text
Lista de funcionalidades
Lista de integrações
Principais dados manipulados
```

---

# Etapa 3 — Definição da Arquitetura do Sistema

Objetivo: definir a **arquitetura de alto nível**.

Perguntas:

* Quais são os principais componentes do sistema?
* Existe separação entre frontend e backend?
* O sistema precisa integrar com serviços externos?
* Qual tipo de armazenamento será utilizado?
* Existem requisitos de escalabilidade ou disponibilidade?

Saída esperada:

```text
Componentes principais
Integrações externas
Fluxo de dados
Tecnologias sugeridas
```

---

# Estrutura da Arquitetura

Arquivo:

```text
/03-inception/arquitetura/arquitetura-do-sistema.md
```

Estrutura:

```text
# Arquitetura do Sistema

## Visão Geral
Descrição da arquitetura do produto.

## Componentes Principais

### Frontend
Responsável pela interface do usuário.

### Backend
Responsável pela lógica de negócio.

### Banco de Dados
Armazenamento de informações do sistema.

### Integrações Externas
APIs ou serviços utilizados.

## Fluxo de Dados
Descrição de como as informações circulam no sistema.

## Decisões Arquiteturais
Principais decisões técnicas tomadas.
```

---

# Etapa 4 — Construção do Backlog

Objetivo: converter funcionalidades em **itens de backlog**.

Perguntas:

* Quais funcionalidades são necessárias para entregar a jornada completa?
* Quais são essenciais para o **MVP**?
* Existe alguma dependência técnica entre funcionalidades?

Saída esperada:

```text
Lista priorizada de funcionalidades
Dependências técnicas
Itens de MVP
```

---

# Estrutura do Backlog

Arquivo:

```text
/04-backlog/backlog.md
```

Estrutura:

```text
# Backlog do Produto

## MVP

### Item 1
Descrição da funcionalidade.

### Item 2
Descrição da funcionalidade.

## Funcionalidades Futuras

### Item 3
Descrição da funcionalidade.

### Item 4
Descrição da funcionalidade.
```

---

# Regras de Qualidade

Antes de finalizar, o agente deve verificar:

* todas as funcionalidades estão ligadas à jornada do usuário
* a arquitetura cobre as necessidades das funcionalidades
* o backlog contém itens suficientes para iniciar o desenvolvimento
* o MVP foi identificado

---

# Critérios de Conclusão da Skill

A skill é considerada concluída quando:

* os artefatos da discovery foram l

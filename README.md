# Skills de Desenvolvimento de Produto

## Visão Geral

Este repositório contém um conjunto de **skills para agentes de IA** projetadas para conduzir um processo estruturado de **descoberta, definição e refinamento de um produto de software**.

As skills implementam um fluxo inspirado em práticas modernas de **Product Discovery, Lean Inception e Agile Delivery**, permitindo que um agente conduza entrevistas, colete informações e gere artefatos essenciais para o desenvolvimento de um produto.

O objetivo é permitir que um agente execute, de forma autônoma e estruturada, as seguintes etapas:

1. Definição da estratégia do produto
2. Descoberta da experiência do usuário
3. Inception do produto (arquitetura e backlog)
4. Refinamento técnico para desenvolvimento

Cada etapa gera artefatos que são utilizados como **insumos pelas etapas seguintes**.

---

# Estrutura do Processo

O fluxo de trabalho segue a seguinte ordem:

```
01-estrategia
    ↓
02-discovery
    ↓
03-inception
    ↓
04-backlog
    ↓
05-refinamento
```

Cada etapa possui uma **skill específica responsável pela coleta e estruturação das informações**.

---

# Skills Disponíveis

## 1. Estratégia do Produto

### Objetivo

Coletar informações estratégicas para definir:

* visão do produto
* objetivos de negócio
* métricas de sucesso

### Artefatos Gerados

```
/01-estrategia/visao-do-produto.md
/01-estrategia/objetivos-do-negocio.md
```

### Atividades do Agente

* compreender o problema de negócio
* identificar usuários e stakeholders
* definir proposta de valor
* estabelecer objetivos estratégicos
* definir métricas de sucesso

---

# 2. Discovery — Jornada do Usuário

### Objetivo

Mapear a **experiência completa do usuário**, identificando:

* etapas da jornada
* ações do usuário
* pontos de dor
* oportunidades de melhoria

A skill utiliza automaticamente os artefatos estratégicos.

### Artefatos de Entrada

```
/01-estrategia/visao-do-produto.md
/01-estrategia/objetivos-do-negocio.md
```

### Artefato Gerado

```
/02-discovery/jornadas/jornada-do-usuario.md
```

### Atividades do Agente

* identificar a persona da jornada
* mapear contexto inicial do usuário
* descrever etapas da jornada
* identificar emoções e dificuldades
* identificar oportunidades de produto

---

# 3. Inception — Arquitetura e Backlog

### Objetivo

Transformar a jornada do usuário em:

* arquitetura inicial do sistema
* backlog inicial de funcionalidades

A skill usa os artefatos da fase de discovery.

### Artefatos de Entrada

```
/02-discovery/jornadas/jornada-do-usuario.md
/02-discovery/prototipos-ux/
```

Opcionalmente:

```
/01-estrategia/
```

### Artefatos Gerados

```
/03-inception/arquitetura/arquitetura-do-sistema.md
/04-backlog/backlog.md
```

### Atividades do Agente

* identificar funcionalidades necessárias
* analisar fluxos de UX
* definir componentes do sistema
* documentar arquitetura de alto nível
* construir backlog inicial
* identificar MVP

---

# 4. Refinamento — Histórias de Usuário

### Objetivo

Converter itens do backlog em **histórias de usuário detalhadas tecnicamente**, prontas para implementação.

### Artefatos de Entrada

```
/04-backlog/backlog.md
/03-inception/arquitetura/arquitetura-do-sistema.md
/02-discovery/prototipos-ux/
```

Opcionalmente:

```
/02-discovery/jornadas/
```

### Artefatos Gerados

```
/05-refinamento/historias/story-XXX.md
```

### Atividades do Agente

* selecionar item do backlog
* identificar impacto arquitetural
* analisar fluxo de UX
* detalhar regras de negócio
* especificar estruturas de dados
* definir APIs e integrações
* escrever critérios de aceite
* documentar cenários de erro

---

# Fluxo de Dependência entre Artefatos

Cada skill utiliza artefatos produzidos anteriormente:

```
Visão do Produto
        ↓
Objetivos do Negócio
        ↓
Jornada do Usuário
        ↓
Protótipos de UX
        ↓
Arquitetura do Sistema
        ↓
Backlog
        ↓
Histórias de Usuário
```

Esse fluxo garante que:

* as funcionalidades estejam alinhadas ao problema de negócio
* a arquitetura suporte a experiência do usuário
* as histórias de usuário estejam tecnicamente completas

---

# Estrutura de Pastas Esperada

```
01-estrategia
    visao-do-produto.md
    objetivos-do-negocio.md

02-discovery
    jornadas/
        jornada-do-usuario.md
    prototipos-ux/

03-inception
    arquitetura/
        arquitetura-do-sistema.md

04-backlog
    backlog.md

05-refinamento
    historias/
        story-001.md
        story-002.md
```

---

# Objetivo do Framework

Este conjunto de skills permite que um agente:

* conduza entrevistas estruturadas
* organize conhecimento de produto
* produza documentação consistente
* reduza ambiguidades no desenvolvimento

O resultado é um processo onde **estratégia, experiência do usuário e arquitetura técnica evoluem de forma alinhada**.

---

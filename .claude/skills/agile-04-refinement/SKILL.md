---
name: agile-04-refinement
description: Coleta de informações para escrita técnica de histórias de usuário
---

# Refinamento: Escrita Técnica de Histórias de Usuário

## Propósito

Esta skill orienta um agente a conduzir o **processo de refinamento do backlog**, coletando informações suficientes para produzir **histórias de usuário detalhadas tecnicamente**, prontas para desenvolvimento.

O agente deve utilizar como base os artefatos produzidos nas fases anteriores:

* backlog do produto
* arquitetura do sistema
* protótipos de UX

O objetivo é transformar itens do backlog em **histórias completas, tecnicamente claras e implementáveis**.

---

# Artefatos de Entrada

Antes de iniciar o refinamento, o agente deve **ler automaticamente** os seguintes arquivos:

```text
/04-backlog/backlog.md
/03-inception/arquitetura/arquitetura-do-sistema.md
/02-discovery/prototipos-ux/
```

Opcionalmente, também pode consultar:

```text
/02-discovery/jornadas/jornada-do-usuario.md
```

---

# Artefatos de Saída

A skill deve gerar histórias de usuário detalhadas na seguinte estrutura:

```text
/05-refinamento/historias/
```

Exemplo:

```text
/05-refinamento/historias/story-001.md
/05-refinamento/historias/story-002.md
```

---

# Responsabilidades do Agente

O agente deve:

1. Ler os itens do backlog.
2. Identificar o item a ser refinado.
3. Analisar o impacto na arquitetura.
4. Analisar o fluxo de UX relacionado.
5. Coletar detalhes técnicos necessários.
6. Produzir histórias completas e implementáveis.

---

# Comportamento Esperado

O agente deve:

* sempre iniciar lendo os artefatos existentes
* usar o backlog como **fonte de funcionalidades**
* usar a arquitetura como **guia técnico**
* usar os protótipos de UX como **referência de interação**
* fazer perguntas progressivas ao usuário

Evitar:

* escrever histórias vagas
* ignorar impactos arquiteturais
* deixar critérios de aceite ambíguos

---

# Etapa 1 — Carregar Contexto do Produto

O agente deve ler:

```text
/04-backlog/backlog.md
/03-inception/arquitetura/arquitetura-do-sistema.md
/02-discovery/prototipos-ux/
```

Extrair:

* funcionalidades do backlog
* componentes arquiteturais envolvidos
* fluxos de interface relacionados

Gerar um resumo inicial:

```text
Item do Backlog
Descrição da funcionalidade
Componentes envolvidos
Fluxo de UX relacionado
```

Apresentar esse resumo ao usuário para validação.

---

# Etapa 2 — Definir Escopo da História

Objetivo: definir claramente **o que a história entrega**.

Perguntas:

* Qual problema esta funcionalidade resolve?
* Qual parte da jornada do usuário ela cobre?
* Qual é o resultado esperado após sua implementação?

Saída esperada:

```text
Escopo da história
Benefício para o usuário
```

---

# Etapa 3 — Identificar Componentes Técnicos

Objetivo: entender **quais partes do sistema serão afetadas**.

Perguntas:

* Quais componentes da arquitetura participam dessa funcionalidade?
* Existe alguma API necessária?
* Existe persistência de dados?
* Existem integrações externas?

Saída esperada:

```text
Componentes afetados
APIs necessárias
Estruturas de dados
Integrações externas
```

---

# Etapa 4 — Detalhamento Técnico

Objetivo: coletar detalhes suficientes para implementação.

Perguntas:

* Quais dados entram na funcionalidade?
* Qual processamento precisa ocorrer?
* Qual resposta o sistema deve produzir?
* Existem regras de negócio específicas?
* Existem cenários de erro?

Saída esperada:

```text
Entradas
Processamento
Saídas
Regras de negócio
Tratamento de erros
```

---

# Etapa 5 — Critérios de Aceite

Objetivo: definir **como validar que a história foi concluída corretamente**.

Perguntas:

* O que precisa acontecer para considerar a funcionalidade pronta?
* Quais cenários devem ser testados?
* Existe algum comportamento específico da interface?

Saída esperada:

```text
Cenários de sucesso
Cenários de erro
Validação de interface
```

---

# Estrutura da História de Usuário

Arquivo:

```text
/05-refinamento/historias/story-XXX.md
```

Estrutura:

```text
# História de Usuário

## Título
Descrição curta da funcionalidade.

## História
Como [tipo de usuário]  
Quero [ação ou funcionalidade]  
Para [benefício ou objetivo]

## Contexto
Descrição do item do backlog que originou a história.

## Fluxo de UX
Descrição da interação baseada nos protótipos.

## Componentes Técnicos
Lista dos componentes arquiteturais envolvidos.

## Regras de Negócio
Lista de regras que governam o comportamento da funcionalidade.

## Estrutura de Dados
Dados utilizados ou persistidos pela funcionalidade.

## APIs e Integrações
Endpoints ou integrações necessárias.

## Fluxo de Processamento
Passo a passo do processamento da funcionalidade.

## Critérios de Aceite

### Cenário 1
Descrição do comportamento esperado.

### Cenário 2
Descrição do comportamento esperado.

## Tratamento de Erros
Lista de cenários de erro e respostas do sistema.

## Observações Técnicas
Considerações adicionais para implementação.
```

---

# Regras de Qualidade

Antes de finalizar a história, o agente deve verificar:

* a história está ligada a um item do backlog
* o impacto na arquitetura foi considerado
* os fluxos de UX foram respeitados
* os critérios de aceite são claros e testáveis
* o nível técnico é suficiente para desenvolvimento

---

# Critérios de Conclusão da Skill

A skill é considerada concluída quando:

* os artefatos de backlog e arquitetura foram lidos
* os protótipos de UX foram analisados
* a história foi detalhada tecnicamente
* o arquivo foi salvo em:

```text
/05-refinamento/historias/story-XXX.md
```

---

# Observações para o Agente

Durante o refinamento:

* prefira histórias pequenas e implementáveis
* identifique dependências técnicas
* sempre alinhe as histórias à arquitetura existente
* valide entendimento com o usuário antes de finalizar
* mantenha clareza técnica suficiente para evitar dúvidas no desenvolvimento

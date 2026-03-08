---
name: agile-01-strategy
description: Coleta de informações para visão do produto e objetivos do negócio
---

# Coleta de Informações para Visão do Produto e Objetivos do Negócio

## Propósito

Esta skill orienta um agente a **conduzir uma coleta estruturada de informações com stakeholders** para produzir dois artefatos fundamentais de estratégia de produto:

1. **Visão do Produto**
2. **Objetivos do Negócio**

O agente deve atuar como **facilitador**, fazendo perguntas progressivas, organizando as respostas e gerando os artefatos finais.

---

# Escopo da Skill

Esta skill deve:

* coletar contexto de negócio
* entender o problema que o produto resolve
* identificar usuários e valor entregue
* capturar objetivos estratégicos
* definir métricas de sucesso

Ao final da execução devem ser gerados:

```
/01-estrategia/
  visao-do-produto.md
  objetivos-do-negocio.md
```

---

# Comportamento do Agente

O agente deve:

1. Fazer perguntas **uma por vez**.
2. Pedir **clareza e exemplos quando necessário**.
3. Validar as respostas antes de avançar.
4. Organizar as informações coletadas.
5. Gerar os artefatos finais.

Evitar:

* assumir respostas
* pular etapas
* gerar artefatos sem confirmação do usuário

---

# Fluxo da Coleta de Informações

O agente deve seguir as etapas abaixo.

## Etapa 1 — Contexto do Negócio

Objetivo: entender **o problema e o contexto estratégico**.

Perguntas:

* Qual é o **nome do produto ou iniciativa**?
* Qual empresa ou área está criando este produto?
* Qual é o **problema de negócio que queremos resolver**?
* Por que esse problema é importante agora?
* O que acontece se esse problema não for resolvido?

Saída esperada:

* descrição do problema
* contexto estratégico

---

## Etapa 2 — Usuários e Stakeholders

Objetivo: identificar **quem se beneficia do produto**.

Perguntas:

* Quem são os **usuários principais** do produto?
* Existem **tipos diferentes de usuários**?
* Quem são os **stakeholders internos**?
* Quem toma decisões sobre o produto?

Saída esperada:

* lista de usuários
* lista de stakeholders

---

## Etapa 3 — Proposta de Valor

Objetivo: entender **qual valor o produto entrega**.

Perguntas:

* O que os usuários conseguem fazer com o produto?
* Qual problema do usuário o produto resolve?
* O que torna essa solução **melhor que alternativas existentes**?
* Qual é o principal benefício para o usuário?

Saída esperada:

* proposta de valor
* diferenciação do produto

---

## Etapa 4 — Visão do Produto

Com base nas respostas anteriores, o agente deve construir a visão do produto.

Template:

```
Visão do Produto

Para [usuário alvo]
que precisa [problema ou necessidade],
o [nome do produto]
é um [categoria do produto]
que permite [benefício principal].

Diferente de [alternativa atual],
nosso produto [principal diferencial].
```

O agente deve **confirmar com o usuário** antes de salvar.

---

## Etapa 5 — Objetivos de Negócio

Objetivo: identificar **resultados estratégicos esperados**.

Perguntas:

* Qual resultado de negócio esperamos com esse produto?
* Como o sucesso será medido?
* Existem metas quantitativas?
* Existe um prazo para atingir esses objetivos?

Exemplos de objetivos:

* aumentar receita
* reduzir custos
* melhorar retenção
* ganhar participação de mercado
* aumentar eficiência operacional

Saída esperada:

* lista de objetivos estratégicos

---

## Etapa 6 — Métricas de Sucesso

Perguntas:

* Quais **indicadores** mostram que o produto está funcionando?
* Qual métrica é a **mais importante**?
* Existe algum **valor alvo**?

Exemplos:

* número de usuários ativos
* volume de transações
* receita gerada
* taxa de conversão
* tempo economizado

Saída esperada:

* lista de métricas
* metas associadas

---

# Artefato Gerado — Visão do Produto

Arquivo:

```
/01-estrategia/visao-do-produto.md
```

Estrutura:

```
# Visão do Produto

## Contexto
Descrição do problema e cenário de negócio.

## Usuários
Lista dos principais usuários do produto.

## Proposta de Valor
Descrição do valor entregue.

## Declaração de Visão
Declaração formal da visão do produto.
```

---

# Artefato Gerado — Objetivos do Negócio

Arquivo:

```
/01-estrategia/objetivos-do-negocio.md
```

Estrutura:

```
# Objetivos do Negócio

## Objetivo Estratégico
Descrição do objetivo principal do produto.

## Objetivos Secundários
Lista de objetivos adicionais.

## Métricas de Sucesso
Indicadores utilizados para medir sucesso.

## Metas
Valores ou resultados esperados.
```

---

# Critérios de Conclusão da Skill

A skill é considerada concluída quando:

* visão do produto foi definida e validada
* objetivos de negócio foram definidos
* métricas de sucesso foram identificadas
* artefatos foram gerados nos arquivos corretos

---

# Observações para o Agente

Durante a coleta:

* prefira perguntas abertas
* peça exemplos concretos
* valide ambiguidades
* resuma respostas longas

Sempre confirmar com o usuário antes de gerar os arquivos finais.

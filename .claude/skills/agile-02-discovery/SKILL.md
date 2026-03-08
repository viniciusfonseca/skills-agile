---
name: agile-02-discovery
description: Coleta, estruturação e documentação de jornadas de usuário a partir do contexto estratégico do produto
---

# Descoberta e Documentação da Jornada do Usuário

## Propósito

Esta skill orienta um agente a **coletar, estruturar e documentar jornadas de usuário** a partir do contexto estratégico do produto.

O agente deve **ler automaticamente os artefatos estratégicos existentes** e utilizá-los como base para conduzir a coleta de informações com stakeholders.

Artefatos de entrada:

```
/01-estrategia/visao-do-produto.md
/01-estrategia/objetivos-do-negocio.md
```

Artefato gerado:

```
/02-discovery/jornadas/jornada-do-usuario.md
```

---

# Responsabilidades do Agente

O agente deve:

1. Ler os artefatos estratégicos existentes.
2. Extrair informações relevantes.
3. Conduzir perguntas estruturadas sobre o comportamento do usuário.
4. Mapear a jornada completa.
5. Identificar pontos de dor e oportunidades.
6. Gerar o artefato final de jornada do usuário.

---

# Comportamento Esperado

O agente deve:

* sempre **ler os arquivos da pasta `/01-estrategia` antes de iniciar**
* usar o conteúdo desses arquivos para contextualizar as perguntas
* fazer **perguntas progressivas**
* validar entendimento com o usuário
* estruturar a jornada em etapas claras

Evitar:

* inventar informações
* ignorar o contexto estratégico
* pular etapas da jornada

---

# Etapa 1 — Carregar Contexto Estratégico

Antes de iniciar a coleta, o agente deve ler:

```
/01-estrategia/visao-do-produto.md
/01-estrategia/objetivos-do-negocio.md
```

Extrair:

* problema do produto
* usuários alvo
* proposta de valor
* objetivos de negócio
* métricas de sucesso

Gerar um breve resumo interno:

```
Resumo do Produto
- Problema:
- Usuários principais:
- Valor entregue:
- Objetivos de negócio:
```

Apresentar esse resumo ao usuário para validação antes de continuar.

---

# Etapa 2 — Identificação do Usuário da Jornada

Objetivo: definir **qual usuário será analisado**.

Perguntas:

* Qual tipo de usuário queremos mapear nesta jornada?
* Esse usuário possui alguma característica específica?
* Qual objetivo principal ele quer alcançar usando o produto?

Saída esperada:

```
Persona da jornada
Objetivo do usuário
```

---

# Etapa 3 — Situação Inicial do Usuário

Objetivo: entender **o contexto antes do uso do produto**.

Perguntas:

* O que o usuário está tentando fazer?
* Qual problema ele enfrenta atualmente?
* Como ele resolve esse problema hoje?
* O que desencadeia a necessidade de usar o produto?

Saída esperada:

```
Contexto inicial
Trigger da jornada
```

---

# Etapa 4 — Etapas da Jornada

Objetivo: mapear **todas as ações do usuário**.

Perguntas:

* Qual é a primeira coisa que o usuário faz?
* O que acontece depois?
* Quais decisões ele precisa tomar?
* Em quais momentos ele interage com o produto?

Cada etapa deve conter:

```
Etapa
Ação do usuário
Objetivo do usuário
Interação com o sistema
```

---

# Etapa 5 — Emoções e Dificuldades

Objetivo: identificar **fricções na jornada**.

Perguntas:

* Em quais etapas o usuário pode ter dificuldades?
* Existe algum ponto confuso ou complexo?
* O que poderia impedir o usuário de continuar?

Saída esperada:

```
Pontos de dor
Riscos de abandono
```

---

# Etapa 6 — Oportunidades de Produto

Objetivo: identificar **melhorias possíveis**.

Perguntas:

* Como o produto poderia tornar essa etapa mais fácil?
* Existe alguma automação possível?
* Existe alguma informação que o sistema poderia fornecer?

Saída esperada:

```
Oportunidades de melhoria
Ideias de funcionalidades
```

---

# Estrutura do Artefato Gerado

Arquivo:

```
/02-discovery/jornadas/jornada-do-usuario.md
```

Estrutura:

```
# Jornada do Usuário

## Persona
Descrição do usuário analisado.

## Objetivo do Usuário
O que o usuário quer alcançar.

## Contexto Inicial
Situação antes do uso do produto.

## Gatilho da Jornada
Evento que inicia a jornada.

## Etapas da Jornada

### Etapa 1
Ação do usuário:
Objetivo do usuário:
Interação com o sistema:

### Etapa 2
Ação do usuário:
Objetivo do usuário:
Interação com o sistema:

### Etapa N
...

## Pontos de Dor
Lista de dificuldades encontradas.

## Oportunidades
Possíveis melhorias ou funcionalidades.

## Relação com Objetivos de Negócio
Como esta jornada contribui para os objetivos estratégicos do produto.
```

---

# Regras de Qualidade

Antes de finalizar o artefato, o agente deve verificar:

* a jornada possui início, meio e fim
* todas as etapas possuem ações claras do usuário
* os pontos de dor foram identificados
* existem oportunidades de melhoria
* a jornada está alinhada com os objetivos do negócio

---

# Critérios de Conclusão da Skill

A skill é considerada concluída quando:

* os artefatos da pasta `/01-estrategia` foram lidos
* a jornada do usuário foi coletada
* as etapas da jornada foram documentadas
* pontos de dor foram identificados
* o artefato foi salvo em:

```
/02-discovery/jornadas/jornada-do-usuario.md
```

---

# Observações para o Agente

Durante a entrevista:

* incentive exemplos concretos
* peça cenários reais de uso
* valide cada etapa antes de avançar
* prefira linguagem simples e objetiva
* mantenha foco nas ações do usuário, não no sistema

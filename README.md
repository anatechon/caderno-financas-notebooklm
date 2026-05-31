# Caderno Temático: Finanças Pessoais com Inteligência Artificial

> **Desafio de Projeto — DIO | IA Generativa & NotebookLM**
> Construindo conhecimento com curadoria de fontes, engenharia de prompts e aprendizagem ativa.

---

## Contexto e Objetivos

### Por que Finanças Pessoais?

A maioria dos brasileiros nunca teve acesso a uma educação financeira formal. Conceitos como juros compostos, orçamento familiar, fundo de emergência e investimentos básicos ainda são desconhecidos por grande parte da população — e isso tem um impacto direto na qualidade de vida das pessoas.

Este caderno temático foi criado com o objetivo de usar o **NotebookLM como ferramenta de aprendizagem ativa**, reunindo fontes confiáveis e estruturando o conhecimento de forma progressiva, do básico ao intermediário.

### Objetivos de Estudo

| # | Objetivo | Status |
|---|----------|--------|
| 1 | Compreender o funcionamento do orçamento pessoal e familiar | Concluído |
| 2 | Entender o que é e como montar um fundo de emergência | Concluído |
| 3 | Aprender os fundamentos de juros simples e compostos | Concluído |
| 4 | Conhecer os principais produtos de investimento para iniciantes (Tesouro Direto, CDB, fundos) | Concluído |
| 5 | Desenvolver prompts reutilizáveis para revisão contínua do tema | Concluído |

---

## Curadoria de Fontes

Todas as fontes abaixo são **abertas, gratuitas e confiáveis**, provenientes de instituições públicas ou sem fins lucrativos:

### Fonte 1 — Banco Central do Brasil: Caderno de Educação Financeira
- 🔗 [Gestão de Finanças Pessoais — BCB (PDF)](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/caderno_cidadania_financeira.pdf)
- **Por que escolhi:** Material oficial do Banco Central, didático e completo. Abrange orçamento, planejamento, dívidas e investimentos de forma acessível.

### Fonte 2 — CVM: Guia do Investidor
- 🔗 [Guia CVM para o Investidor (PDF)](https://www.investidor.gov.br/portaldoinvestidor/export/sites/portaldoinvestidor/publicacao/Cadernos/CVM-Caderno-11.pdf)
- **Por que escolhi:** A Comissão de Valores Mobiliários (CVM) é o órgão regulador do mercado de capitais no Brasil. Este guia explica produtos de investimento, riscos e direitos do investidor de forma clara.

### Fonte 3 — Tesouro Nacional: Tesouro Direto para Iniciantes
- 🔗 [Conheça o Tesouro Direto (Site Oficial)](https://www.tesourodireto.com.br/conheca-o-tesouro-direto/o-que-e.htm)
- **Por que escolhi:** Fonte primária sobre o programa de investimentos do governo federal. Explica os tipos de títulos, como comprar e os riscos envolvidos.

### Fonte 4 — ENEF: Estratégia Nacional de Educação Financeira
- 🔗 [Material Educativo ENEF — Vida e Dinheiro (PDF)](https://www.vidaedinheiro.gov.br/wp-content/uploads/2017/08/Livro-Educacao-Financeira-nas-Escolas-Ensino-Medio-Bloco-1.pdf)
- **Por que escolhi:** Produzido pela ENEF (iniciativa do governo federal), este material estrutura o aprendizado financeiro de forma progressiva e contextualizada para a realidade brasileira.

---

## Engenharia de Prompts e "Cicatrizes"

Esta seção documenta o processo de elaboração de perguntas estratégicas no NotebookLM, incluindo variações testadas, respostas obtidas e dificuldades encontradas.

---

### Prompt 1 — Entendendo o Orçamento Pessoal

**Versão inicial (genérica — resultado insatisfatório):**
```
O que é orçamento pessoal?
```
> **Problema:** A resposta foi muito superficial, sem conectar com as fontes carregadas. O NotebookLM trouxe uma definição básica sem citar trechos relevantes dos documentos.

**Versão refinada (resultado satisfatório):**
```
Com base nos documentos carregados, explique o que é orçamento pessoal,
quais são suas categorias principais e como organizá-lo na prática,
com exemplos voltados para a realidade brasileira.
```
> **Resultado:** O NotebookLM citou trechos do Caderno do BCB e do material da ENEF, estruturando receitas, despesas fixas, variáveis e uma sugestão de planilha mental. A resposta foi muito mais rica e referenciada.

**Aprendizado:** Prompts específicos com contexto ("com base nos documentos", "na realidade brasileira") geram respostas muito mais relevantes e ancoradas nas fontes.

---

### Prompt 2 — Juros Compostos na Prática

**Versão inicial:**
```
Explique juros compostos.
```
> **Problema:** Resposta teórica e matemática, sem conexão com investimentos ou dívidas reais. Pouco útil para um iniciante.

**Versão intermediária:**
```
Como os juros compostos funcionam e por que são chamados de "oitava maravilha do mundo"?
```
> **Problema parcial:** Melhorou, mas ainda não conectou ao contexto de investimentos brasileiros presentes nas fontes.

**Versão final (melhor resultado):**
```
Usando os documentos sobre investimentos e educação financeira disponíveis,
explique como os juros compostos afetam tanto quem investe quanto quem tem dívidas,
com um exemplo numérico simples de R$ 1.000 ao longo de 12 meses.
```
> **Resultado:** Resposta completa, com exemplo numérico, referência ao Tesouro Direto como veículo de juros compostos positivos, e alerta sobre o efeito contrário em dívidas de cartão de crédito. Excelente!

**Aprendizado:** Pedir exemplos numéricos concretos melhora significativamente a qualidade da resposta para temas matemáticos.

---

### Prompt 3 — Fundo de Emergência

**Versão testada diretamente (boa estrutura desde o início):**
```
O que é um fundo de emergência, qual deve ser o valor ideal,
onde guardá-lo (considerando segurança e liquidez) e
como começar a montá-lo com renda limitada?
```
> **Resultado:** O NotebookLM cruzou informações do BCB e do material da ENEF para recomendar entre 3 e 6 meses de despesas mensais, sugeriu a caderneta de poupança e o Tesouro Selic como opções de liquidez, e trouxe uma estratégia gradual para quem tem renda baixa.

> **Dificuldade encontrada:** O modelo citou a poupança como opção principal, mas não mencionou espontaneamente o CDB com liquidez diária como alternativa superior. Foi necessário um prompt de follow-up:

```
Existe alguma alternativa melhor que a poupança para guardar o fundo de emergência,
considerando liquidez imediata e rentabilidade superior?
```
> **Resultado do follow-up:** O modelo citou o Tesouro Selic e CDBs de liquidez diária com detalhes extraídos do Guia da CVM, comparando com a poupança de forma clara.

**Aprendizado:** O NotebookLM nem sempre traz a resposta mais completa de primeira — perguntas de follow-up são essenciais para aprofundamento.

---

### Prompt 4 — Comparativo de Investimentos para Iniciantes

**Prompt utilizado:**
```
Compare os seguintes investimentos para um iniciante com perfil conservador:
Tesouro Selic, CDB, Fundos de Renda Fixa e Poupança.
Leve em conta: segurança, rentabilidade, liquidez e valor mínimo de aplicação.
Use as fontes disponíveis para embasar a comparação.
```
> **Resultado:** Resposta em formato de tabela comparativa (gerada pelo modelo), com referências cruzadas entre o Guia da CVM e o site do Tesouro Direto. Foi um dos melhores resultados obtidos durante o estudo.

> **Dificuldade encontrada:** O modelo não incluiu o FGC (Fundo Garantidor de Crédito) na explicação sobre segurança dos CDBs. Prompt adicional resolveu:

```
O que é o FGC e como ele protege quem investe em CDB?
```

**Aprendizado:** Para comparativos, estruturar o prompt com critérios explícitos (segurança, rentabilidade, liquidez, valor mínimo) direciona muito bem a resposta.

---

## Miniguia de Estudo — Entrega Final

### Resumos Estruturados

---

#### 1. Orçamento Pessoal

O orçamento pessoal é o mapeamento completo das **entradas** (salário, renda extra) e **saídas** (gastos fixos e variáveis) de dinheiro ao longo de um período, geralmente mensal.

**Categorias principais:**
- **Receitas:** Salário, freelances, aluguéis, benefícios
- **Despesas Fixas:** Aluguel, plano de saúde, parcelas, mensalidades
- **Despesas Variáveis:** Alimentação, transporte, lazer, vestuário
- **Reserva/Investimentos:** Tudo que sobra e é direcionado para o futuro

**Regra prática — Método 50/30/20:**
| Categoria | % da Renda |
|-----------|------------|
| Necessidades (fixas essenciais) | 50% |
| Desejos (variáveis não essenciais) | 30% |
| Poupança e investimentos | 20% |

> **Dica:** Antes de investir, é fundamental saber para onde o dinheiro está indo. Uma planilha simples ou aplicativo de finanças já resolve.

---

#### 2. Fundo de Emergência

O fundo de emergência é uma reserva financeira criada para cobrir imprevistos sem comprometer o orçamento ou gerar dívidas.

**Quanto guardar?**
- Trabalhador com emprego formal: **3 a 6 meses** de despesas mensais
- Autônomo ou freelancer: **6 a 12 meses** de despesas mensais

**Onde guardar?**
| Opção | Segurança | Liquidez | Rentabilidade |
|-------|-----------|----------|---------------|
| Poupança | Alta (FGC) | Imediata | Baixa |
| Tesouro Selic | Muito Alta (governo) | D+1 | Média |
| CDB liquidez diária | Alta (FGC até R$250k) | Imediata | Média/Alta |

> **Nunca invista o fundo de emergência em renda variável!** A prioridade é liquidez e segurança, não rentabilidade.

---

#### 3. Juros: Simples vs. Compostos

**Juros Simples:** incidem sempre sobre o capital inicial.
- Fórmula: `M = C × (1 + i × t)`
- Exemplo: R$1.000 a 2% ao mês por 12 meses = R$1.240

**Juros Compostos:** incidem sobre o capital mais os juros acumulados ("juros sobre juros").
- Fórmula: `M = C × (1 + i)^t`
- Exemplo: R$1.000 a 2% ao mês por 12 meses = R$1.268,24

> **O lado perigoso dos juros compostos:** uma dívida de cartão de crédito com 15% ao mês dobra em menos de 5 meses!

> 🌱 **O lado positivo:** um investimento regular de R$200/mês a 0,8% ao mês por 10 anos resulta em mais de R$36.000.

---

#### 4. Investimentos para Iniciantes

**Tesouro Selic**
- O investimento mais seguro do Brasil (garantia do governo federal)
- Ideal para fundo de emergência e perfil conservador
- Aplicação mínima: a partir de R$30,00
- Liquidez: resgate em D+1 (um dia útil)

**CDB (Certificado de Depósito Bancário)**
- Empréstimo que você faz ao banco; banco te paga juros
- Protegido pelo FGC até R$250.000 por CPF por instituição
- Rentabilidade geralmente atrelada ao CDI (ex: "100% do CDI")
- Cuidado com prazos: nem todos têm liquidez diária

**Fundos de Renda Fixa**
- Gestor profissional cuida do dinheiro de vários investidores
- Cobra taxa de administração (prefira fundos com taxa abaixo de 0,5% ao ano)
- Boa opção para quem quer diversificação sem precisar escolher cada ativo

**Poupança**
- Vantagem: isenção de imposto de renda
- Desvantagem: rendimento abaixo da inflação em vários períodos
- Indicada apenas para quem nunca investiu e precisa começar em algum lugar

---

### Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **Ativo** | Qualquer bem ou aplicação que gera renda (imóvel alugado, ação, CDB) |
| **Passivo** | Dívidas e obrigações financeiras (financiamento, cartão de crédito) |
| **CDI** | Taxa de referência do mercado financeiro; benchmark de renda fixa |
| **FGC** | Fundo Garantidor de Créditos — protege investidores até R$250k por CPF por banco |
| **Inflação** | Aumento geral dos preços; corrói o poder de compra ao longo do tempo |
| **Liquidez** | Facilidade de transformar um investimento em dinheiro disponível |
| **Juros Compostos** | Juros calculados sobre o montante acumulado (capital + juros anteriores) |
| **Renda Fixa** | Investimento com regras de rendimento definidas previamente |
| **Renda Variável** | Investimento cujo retorno não é previsível (ações, FIIs, criptomoedas) |
| **Selic** | Taxa básica de juros da economia brasileira, definida pelo Copom/BCB |
| **Tesouro Direto** | Programa do governo para venda de títulos públicos a pessoas físicas |
| **Diversificação** | Estratégia de distribuir investimentos em diferentes ativos para reduzir riscos |
| **Perfil de Investidor** | Classificação do investidor conforme tolerância ao risco (conservador, moderado, arrojado) |
| **Rentabilidade Real** | Rentabilidade descontada a inflação — o que de fato ganhou em poder de compra |
| **Taxa de Administração** | Cobrança anual de fundos de investimento pelo serviço de gestão |

---

### Prompts Reutilizáveis para Revisão Futura

Salve estes prompts para usar em futuras sessões no NotebookLM ou em qualquer IA generativa:

---

**Revisão Geral do Tema**
```
Faça um resumo dos principais conceitos de finanças pessoais para iniciantes,
abordando: orçamento, fundo de emergência, juros compostos e investimentos básicos.
Use exemplos práticos com valores em reais.
```

---

**Simulação de Cenário Pessoal**
```
Tenho uma renda mensal de R$[VALOR] e despesas fixas de R$[VALOR].
Com base nos princípios de educação financeira, como devo organizar meu orçamento,
quanto devo guardar no fundo de emergência e onde começar a investir?
```

---

**Aprofundamento em Investimentos**
```
Compare [INVESTIMENTO A] e [INVESTIMENTO B] para um perfil [conservador/moderado/arrojado],
considerando: segurança, rentabilidade esperada, liquidez, valor mínimo e tributação.
```

---

**Glossário Dinâmico**
```
Explique o conceito de [TERMO] de forma simples, com um exemplo prático
e diga como ele se relaciona com outros conceitos de finanças pessoais.
```

---

**Diagnóstico de Dívidas**
```
Tenho [DESCREVA A SITUAÇÃO DE DÍVIDAS].
Como os juros compostos estão impactando essa dívida?
Qual é a estratégia mais eficiente para quitá-la:
método avalanche (maior juros primeiro) ou método bola de neve (menor valor primeiro)?
```

---

**Checklist de Revisão Mensal**
```
Me faça 10 perguntas de revisão sobre finanças pessoais — do nível básico ao intermediário —
baseadas nos documentos disponíveis. Após cada pergunta, aguarde minha resposta antes de prosseguir.
```

---

## Reflexões sobre o Uso do NotebookLM

| Aspecto | Observação |
|---------|------------|
| **Ponto forte** | Respostas sempre ancoradas nas fontes carregadas — sem "alucinar" informações |
| **Ponto forte** | Cita trechos específicos dos documentos, facilitando verificação |
| **Ponto de atenção** | Prompts genéricos geram respostas superficiais |
| **Ponto de atenção** | Às vezes omite informações importantes que aparecem com prompts de follow-up |
| **Aprendizado chave** | A qualidade do output depende diretamente da qualidade do prompt e das fontes |

---

## Conclusão

Este caderno temático demonstrou que o uso estratégico de IA generativa — especialmente com ferramentas como o NotebookLM — transforma o aprendizado passivo em um processo ativo, investigativo e personalizado.

Mais do que obter respostas prontas, o valor está em **aprender a fazer as perguntas certas**: um exercício de pensamento crítico que se aplica tanto ao estudo de finanças quanto a qualquer outra área do conhecimento.

> *"Não é quanto dinheiro você ganha, mas quanto você guarda, por quanto tempo e com que eficiência você o faz trabalhar para você."* — Robert Kiyosaki

---

## Sobre este Projeto

| | |
|--|--|
| **Plataforma** | DIO |
| **Trilha** | IA Generativa & NotebookLM |
| **Tema escolhido** | Finanças Pessoais para Iniciantes |
| **Ferramentas usadas** | NotebookLM (Google), GitHub |

---

*Feito Por Ana Tech, Com Energetico e 🤖 Inteligência Artificial.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Perfil-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/anagfeitosa/)
[![GitHub](https://img.shields.io/badge/GitHub-Repositório-181717?style=flat&logo=github)](https://github.com/anatechon)
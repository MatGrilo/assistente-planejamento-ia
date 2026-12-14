# 🧭 Planejar com IA

**Um assistente de planejamento que transforma qualquer objetivo em plano e acompanha esse plano semana a semana.** Ele tem duas partes: um Planner no Notion, com cinco bases de dados ligadas entre si, e seis habilidades que ensinam a IA cada etapa do método, para não repetir prompts a cada conversa.

> Projeto final da trilha de planejamento com IA. Todos os dados deste repositório são **fictícios**. O caso de demonstração é a Bruna, uma analista administrativa inventada que quer passar na certificação PL-300 (Power BI).

<!-- 📸 Print sugerido: docs/img/01-planner.png (página "Planejar com IA" com o Painel de Objetivos). Adicione a imagem aqui depois de salvar o arquivo. -->

## Sumário

1. [O problema e o diferencial](#1-o-problema-e-o-diferencial)
2. [Recursos do Notion e do ChatGPT](#2-recursos-do-notion-e-do-chatgpt)
3. [Instruções aplicadas](#3-instruções-aplicadas)
4. [Estrutura do Planner](#4-estrutura-do-planner)
5. [As habilidades](#5-as-habilidades)
6. [Demonstração: Bruna e a PL-300](#6-demonstração-bruna-e-a-pl-300)
7. [Decisões e refinamentos](#7-decisões-e-refinamentos)
8. [Como usar](#8-como-usar)
9. [Próximos passos](#9-próximos-passos)

---

## 1. O problema e o diferencial

**O problema.** Planos pessoais costumam falhar por três motivos: o objetivo é vago ("estudar Power BI"), o plano não cabe no tempo real da semana e ninguém revisa quando a vida atrapalha. Usar IA para planejar ajuda, mas cada conversa começa do zero: é preciso colar o contexto e repetir as mesmas instruções.

**O que o assistente faz.** Ele leva um objetivo do "quero" até o check-in semanal, em seis etapas:

```mermaid
flowchart LR
    A[1. Esclarecer<br/>objetivo] --> B[2. Plano<br/>de ação]
    B --> C[3. Adaptar<br/>à rotina]
    C --> D[4. Antecipar<br/>obstáculos]
    D --> E[5. Revisar<br/>progresso]
    E -- ajustes --> B
    E -- semana seguinte --> E
    F[6. Destravar<br/>tarefa] -.-> B
    E -. ação parada .-> F
```

**O diferencial.**

| | |
|---|---|
| **Cabe no tempo** | Toda habilidade faz a conta de horas: capacidade, folga de 20% e esforço. Se o plano não cabe, a IA diz e oferece saídas (cortar, simplificar, mudar o prazo) em vez de esconder. |
| **Painel e IA usam a mesma régua** | A fórmula "Saúde do plano" no Notion e o diagnóstico da habilidade de revisão usam o mesmo critério (🟢 até −10 pontos, 🟡 até −25, 🔴 abaixo). |
| **Aprende com o histórico** | A revisão corrige as estimativas pelo ritmo real: se as tarefas estão levando 24% mais tempo, a projeção já considera isso. |
| **Plano B antes do problema** | Cada obstáculo tem um sinal de alerta observável e uma alternativa "se... então...". |
| **Escrito uma vez, usado em qualquer IA** | As habilidades estão no formato `SKILL.md` (Agent Skills), aceito pelo Notion, pelo ChatGPT e pelo Claude. |
| **Feito para o limite gratuito** | As habilidades fazem todas as perguntas numa só mensagem e entregam a resposta completa de uma vez, para gastar pouco do limite de IA do Notion gratuito. |

## 2. Recursos do Notion e do ChatGPT

| Ferramenta | Recurso | Por que usei |
|---|---|---|
| Notion | **Bases de dados** | Cada etapa do método vira uma base com propriedades fixas, que a IA consegue ler e preencher sem ambiguidade. |
| Notion | **Relações de mão dupla** | Ligam ações, blocos de rotina, obstáculos e check-ins ao objetivo, e as ações aos blocos e aos obstáculos. A IA navega por elas para ter o contexto completo. |
| Notion | **Fórmulas 2.0** | Progresso, tempo decorrido, saúde do plano, risco e aderência são calculados sozinhos. A fórmula de Progresso lê o Status das ações direto pela relação, sem rollup. |
| Notion | **Visualizações** | Painel em galeria, quadro por status, linha do tempo, tabela de atrasadas, ranking de riscos e gráfico de horas. |
| Notion | **Notion Agent + Skills** | Cada habilidade é uma página marcada como Skill, com descrição que diz quando usar. Aparece no menu `/` do chat e pode ser escolhida automaticamente pelo agente. |
| Notion | **Instruções do Notion Agent** | Regras que valem para todas as habilidades (idioma, formato de datas, confirmar antes de gravar). |
| ChatGPT | **Skills** (Plugins → aba Skills) | Os mesmos `SKILL.md` podem ser enviados com "Upload from your computer". Hoje o recurso está disponível nos planos Business, Enterprise, Healthcare e Edu. |
| ChatGPT | **Projetos com instruções** | Alternativa para quem não tem Skills: um Projeto "Planejar com IA" com as instruções gerais e os `SKILL.md` como arquivos. |
| Claude | **Notion MCP** | Usado para montar o Planner e para executar as habilidades lendo o Planner real (ver a demonstração). |

## 3. Instruções aplicadas

O texto completo está em [`instrucoes/instrucoes-gerais.md`](instrucoes/instrucoes-gerais.md) e também como página no Planner. Em resumo:

- ler a página do objetivo e as páginas ligadas antes de responder;
- nunca inventar dados sobre a pessoa; o que faltar, perguntar ou marcar "a confirmar";
- no máximo cinco perguntas, todas na mesma mensagem;
- mostrar o que vai criar ou alterar e só gravar depois da confirmação;
- respeitar as horas por semana e dizer com clareza quando o plano não cabe;
- datas em DD/MM/AAAA, semana de segunda a domingo, horas em decimal;
- terminar cada resposta indicando a próxima habilidade do método.

Cada habilidade segue a mesma estrutura: **resultado**, **entradas** (onde buscar no Planner), **passo a passo** com regras de decisão, **formato da resposta**, **como gravar no Planner** e **regras**.

## 4. Estrutura do Planner

```mermaid
erDiagram
    OBJETIVOS ||--o{ PLANO_DE_ACAO : "se divide em"
    OBJETIVOS ||--o{ ROTINA : "acontece em"
    OBJETIVOS ||--o{ OBSTACULOS : "pode sofrer"
    OBJETIVOS ||--o{ ACOMPANHAMENTO : "é revisado em"
    ROTINA }o--o{ PLANO_DE_ACAO : "executa"
    OBSTACULOS }o--o{ PLANO_DE_ACAO : "afeta"
    ACOMPANHAMENTO }o--o{ OBSTACULOS : "registra"
```

| Base | Uma página por | Propriedades que mais ajudam |
|---|---|---|
| 🎯 **Objetivos** | objetivo | Prazo, Horas por semana, Indicador de sucesso, **Progresso**, **Tempo decorrido**, **Saúde do plano**, Semanas restantes |
| ✅ **Plano de Ação** | ação ou marco | Semana, Prazo, Esforço (h), Status, Critério de pronto, Bloco de rotina, **Atrasada** |
| 🗓️ **Rotina** | bloco fixo da semana | Dias, Início, Duração, Energia, Gatilho, Versão mínima, **Horas na semana** |
| ⚠️ **Obstáculos** | obstáculo | Probabilidade, Impacto, **Risco**, **Nível**, Sinal de alerta, Plano B, Ações afetadas |
| 📈 **Acompanhamento** | check-in semanal | Horas planejadas e realizadas, **Aderência**, Energia, O que travou, Obstáculos ocorridos |

As propriedades em negrito são fórmulas. Tipos, fórmulas e visualizações estão detalhados em [`planner/estrutura.md`](planner/estrutura.md), e os dados fictícios estão em [`planner/csv/`](planner/csv/), prontos para importar.

<!-- 📸 Prints sugeridos: docs/img/02-plano-quadro.png (Plano de Ação em quadro) e docs/img/03-obstaculos.png (visualização Riscos). -->

## 5. As habilidades

| # | Nome | Descrição (quando usar) | O que faz | Grava em |
|---|---|---|---|---|
| 1 | [`esclarecer-objetivo`](habilidades/esclarecer-objetivo/SKILL.md) | Meta ainda solta: "quero aprender...", "quero abrir..." | Pergunta o que falta, separa resultado de atividade, escreve o objetivo com prazo e checa a viabilidade em horas | 🎯 Objetivos |
| 2 | [`criar-plano-de-acao`](habilidades/criar-plano-de-acao/SKILL.md) | "Monta o plano", "por onde começo" | Calcula capacidade e folga, planeja de trás para frente em marcos e ações de até 6 h, com vitória rápida na semana 1 | ✅ Plano de Ação |
| 3 | [`adaptar-a-rotina`](habilidades/adaptar-a-rotina/SKILL.md) | "Quando eu faço isso?" | Casa o tipo de esforço com a energia de cada janela e cria blocos com gatilho e versão mínima | 🗓️ Rotina |
| 4 | [`antecipar-obstaculos`](habilidades/antecipar-obstaculos/SKILL.md) | Antes de períodos difíceis, "e se eu não conseguir?" | Varre seis categorias, pontua o risco, define sinal de alerta e plano B, faz um pré-mortem e ajusta o plano | ⚠️ Obstáculos |
| 5 | [`revisar-progresso`](habilidades/revisar-progresso/SKILL.md) | Fim da semana, "estou atrasado?" | Placar, diagnóstico, correção da estimativa pelo histórico, projeção, até 3 ajustes e a próxima semana | 📈 Acompanhamento |
| 6 | [`destravar-tarefa`](habilidades/destravar-tarefa/SKILL.md) ✨ | "Travei em...", ação parada há mais de uma semana | Identifica o tipo de bloqueio e quebra a ação em micro-passos de até 25 min, com o primeiro para fazer agora | ✅ Plano de Ação |

✨ A habilidade 6 cobre uma etapa que a Trilha não tem: o momento em que uma ação para de andar.

## 6. Demonstração: Bruna e a PL-300

**O caso.** Bruna (fictícia) é analista administrativa numa distribuidora, domina Excel e nunca usou Power BI. Ela tem cerca de 7 horas por semana, trabalha das 8h às 17h30 e enfrenta horas extras no fechamento do mês. Começou em 02/11/2026.

A seção 6.8 traz um teste real no chat do Notion Agent, com prints. As seções 6.1 a 6.7 são trechos gerados executando cada habilidade sobre o Planner de exemplo. As habilidades 1 a 4 mostram o planejamento feito na semana 0. As habilidades 5 e 6 mostram a revisão no fim da semana 6 (13/12/2026), com o Planner no estado em que está no repositório.

<!-- 📸 Para cada habilidade, adicione o print da resposta no chat do Notion Agent: docs/img/04-esclarecer.png ... docs/img/09-destravar.png -->

### 6.1 `/esclarecer-objetivo`

**Pedido**
> /esclarecer-objetivo Quero tirar a certificação de Power BI para conseguir migrar para a área de dados. Consigo umas 7 horas por semana.

**Resposta (primeira rodada: só o que faltava)**
> 1. Qual certificação exatamente? (ex.: PL-300, Power BI Data Analyst Associate)
> 2. Até quando você quer fazer a prova? (ex.: final de janeiro)
> 3. O que você já sabe hoje? (ex.: Excel avançado, nunca usei Power BI)
> 4. O que costuma tomar seu tempo fora do normal? (ex.: fechamento do mês, viagens)

**Resposta (depois das respostas da Bruna, trecho)**

> ### 🎯 Objetivo
> **Passar na PL-300 (Power BI) até 23/01/2027**
>
> | Critério | | Observação |
> |---|---|---|
> | Específico | ✅ | Certificação nomeada; "estudar Power BI" virou resultado |
> | Mensurável | ✅ | Aprovação (700 de 1000) e link do dashboard no LinkedIn |
> | Alcançável | ✅ | Esforço estimado ~60 h ÷ capacidade de 84 h (12 semanas × 7 h) = 71% |
> | Relevante | ✅ | A certificação e o dashboard são evidências para a vaga de analista de dados |
> | Temporal | ✅ | 23/01/2027 |
>
> **Ponto de atenção:** o fechamento mensal cai em duas semanas do plano. Vale tratar em /antecipar-obstaculos.

### 6.2 `/criar-plano-de-acao`

**Resposta (trecho)**

> | Capacidade total | Folga (20%) | Capacidade útil | Esforço planejado | Ações | Marcos |
> |---|---|---|---|---|---|
> | 84 h | 16,8 h | 67,2 h | 61,5 h | 20 | 7 |
>
> | Semana | Marco | Como provar |
> |---|---|---|
> | 1 | Simulado diagnóstico | Nota por domínio registrada |
> | 3 | Modelo estrela da base de vendas | 1 fato e 4 dimensões com cardinalidade correta |
> | 6 | Modelo com 15 medidas validadas | Medidas conferidas contra o Excel |
> | 8 | Dashboard de portfólio publicado | Link no Power BI Service |
> | 11 | Simulado 2 com 80% ou mais | Nota registrada |
> | 12 | Prova PL-300 | Prova realizada |
>
> **Vitória rápida da semana 1:** instalar o Power BI Desktop (1 h). **Compromisso cedo:** agendar a prova na semana 3.
>
> **Riscos percebidos:** DAX é a parte mais difícil e cai nas semanas 4 a 6; semanas 8 e 9 coincidem com Natal e Ano-Novo.

### 6.3 `/adaptar-a-rotina`

**Resposta (trecho)**

> | Dia | Horário | Bloco | Tipo | Gatilho | Versão mínima |
> |---|---|---|---|---|---|
> | Seg | 19:30 (90 min) | Teoria (Learn) | profundo | Depois do jantar, notebook aberto na mesa da sala | Ler 1 unidade (15 min) |
> | Qua | 19:30 (90 min) | Prática no Power BI | prático | Arquivo .pbix deixado aberto antes de sair do trabalho | 1 exercício (15 min) |
> | Sex | 07:00 (45 min) | Revisão rápida | leve | Depois do café, antes do e-mail | 10 flashcards (10 min) |
> | Sáb | 09:00 (180 min) | Bloco profundo | profundo | Café às 8h30, celular no modo foco às 9h | 1 h no marco |
> | Dom | 18:00 (30 min) | Check-in semanal | revisão | Alarme às 18h com o Planner aberto | Registrar horas (5 min) |
>
> **Total:** 7,25 h por semana (meta: 7 h). Terça, quinta e domingo de dia ficam livres.

### 6.4 `/antecipar-obstaculos`

**Resposta (trecho)**

> | Obstáculo | P | I | Risco | Sinal de alerta | Plano B |
> |---|---|---|---|---|---|
> | Horas extras no fechamento mensal | 3 | 3 | 🔴 9 | Calendário do fechamento divulgado | Seg e qua viram versão mínima; sábado até 13h |
> | Festas de fim de ano | 3 | 2 | 🔴 6 | Viagem confirmada para 24/12 e 31/12 | Meta cai para 3 h, só teoria leve, nenhum marco |
> | Travar em DAX | 2 | 3 | 🔴 6 | Mais de 40 min no mesmo exercício | Anotar a dúvida, pular, levar ao fórum e ao sábado |
> | Cansaço depois do trabalho | 2 | 2 | 🟡 4 | Chegar depois das 19h | Só a versão mínima e dormir no horário |
>
> **Pré-mortem:** a causa mais provável de falha é o fechamento de fim de novembro coincidir com o início do DAX (semanas 4 e 5). É a parte mais difícil do plano caindo nas semanas com menos tempo. Se o DAX atrasar, o atraso empurra o resto para as festas.
>
> | Ação | Hoje | Sugestão | Por quê |
> |---|---|---|---|
> | Dashboard de portfólio (6 h) | Semana 8 | Semana 10 | Marco pesado na semana do Natal |
> | Trilha gerenciar e proteger | Semana 9, 4 h | Semana 8, 3 h (só teoria) | Teoria leve cabe nas 3 h de festa |
> | Simulados e revisão | Semanas 10 e 11 | Semanas 11 e 12 | Abrir espaço para o dashboard |
>
> Esforço total passa de 61,5 h para 60,5 h. A semana 12 fica com 7 h (100%) ⚠️: sem folga na última semana.

### 6.5 `/revisar-progresso` (fim da semana 6)

**Pedido**
> /revisar-progresso Fechei a semana com 4 h. A inteligência de tempo do DAX está pela metade.

**Resposta**

> ### Placar da semana 6
> | Indicador | Valor |
> |---|---|
> | Progresso (ações) | 7 de 20 (35%) |
> | Tempo decorrido | 42 de 82 dias (51%) |
> | Horas na semana | 4 / 7 h (57%) |
> | Horas acumuladas | 28,5 / 42 h (68%) |
> | Ações atrasadas | 4: agendar a prova, DAX de inteligência de tempo, 30 exercícios de DAX, marco das 15 medidas |
> | Esforço restante | 37,5 h estimadas, ~46,5 h corrigidas |
>
> ### Diagnóstico: 🟡 Atenção
> O progresso está 16 pontos atrás do tempo. Duas causas aparecem nos dados: o fechamento mensal derrubou as semanas 4 e 5 para 3 h cada, e o esforço foi subestimado. Você gastou 28,5 h para concluir 23 h de trabalho estimado, um fator de 1,24.
>
> ### Projeção
> | Cenário | Capacidade restante | Termina em |
> |---|---|---|
> | Plano atual (festas com 3 h) | 34 h | Não fecha: faltam ~12,5 h |
> | Ritmo das últimas 3 semanas (3,3 h) | ~3,3 h por semana | Meados de março |
>
> ### Ajustes propostos
> | # | Ajuste | Antes | Depois | Efeito |
> |---|---|---|---|---|
> | 1 | Simplificar | 30 exercícios, dashboard de 6 h, revisão de erros de 3 h | 15 exercícios focados em tempo, dashboard de 1 página (4 h), revisão de 2 h | −5 h estimadas (−6,2 h corrigidas) |
> | 2 | Sábado estendido | 9h às 12h | 9h às 13h nas semanas 7 e 10 | +2 h |
> | 3 | Data da prova | 23/01/2027 | 06/02/2027 | +2 semanas (+14 h) |
>
> **Conta depois dos ajustes:** ~40 h de esforço corrigido contra 50 h de capacidade, com 10 h de folga (20%). A prova ainda não foi agendada, então mudar a data agora não custa nada.
>
> **Regra de decisão:** agende a prova para 06/02 até domingo, 20/12. Se a semana 7 fechar com menos de 6 h, rode esta revisão de novo antes de pagar.
>
> ### Próxima semana (14/12 a 20/12, meta de 8 h)
> | Prioridade | Bloco | Esforço |
> |---|---|---|
> | 1. Concluir DAX de inteligência de tempo | Seg + início de Qua | 2,5 h |
> | 2. 15 exercícios de DAX | Resto de Qua + Sex | 2,5 h |
> | 3. Marco: 15 medidas validadas | Sáb 9h às 13h | 2,5 h |
> | Agendar a prova | Dom, no check-in | 0,5 h |
>
> Versão mínima da semana: 15 min nos dias de bloco e o check-in de domingo.
>
> **Vitória:** a base está pronta. Power Query, modelo estrela e DAX básico foram concluídos, e a semana 6 já teve mais horas que as duas anteriores.
>
> **Pergunta para pensar:** o que fez a inteligência de tempo travar: falta de exemplo, de tempo ou de um modelo de dados preparado?
>
> A ação de inteligência de tempo está parada há duas semanas: vale rodar /destravar-tarefa.

### 6.6 `/destravar-tarefa`

**Pedido**
> /destravar-tarefa Abro o Power BI, as medidas de acumulado dão o mesmo valor em todos os meses e eu desisto.

**Resposta**

> ### Diagnóstico
> Tipo B (falta de conhecimento), com causa técnica provável: funções de inteligência de tempo precisam de uma tabela de datas contínua, marcada como tabela de datas e ligada à tabela de vendas. Sem ela, ou usando a data da tabela de vendas no visual, o acumulado não funciona.
>
> ### Micro-passos
> - [ ] (5 min) Abrir o .pbix e conferir, no modo Modelo, se existe uma tabela de datas ligada a `Vendas`.
> - [ ] (20 min) Criar `Calendário = CALENDARAUTO()`, marcar como tabela de datas e relacionar `Calendário[Date]` 1:N com a data do pedido em `Vendas`.
> - [ ] (15 min) Criar `Total Vendas = SUM(Vendas[Valor])`.
> - [ ] (15 min) Criar `Vendas YTD = TOTALYTD([Total Vendas], 'Calendário'[Date])` e testar numa matriz com ano e mês **da tabela Calendário**.
> - [ ] (20 min) Criar `Vendas Ano Anterior = CALCULATE([Total Vendas], SAMEPERIODLASTYEAR('Calendário'[Date]))`.
> - [ ] (15 min) Criar `Variação % = DIVIDE([Total Vendas] - [Vendas Ano Anterior], [Vendas Ano Anterior])`.
> - [ ] (10 min) Conferir dois meses contra o Excel e anotar no Planner o que ainda não ficou claro.
>
> ### Comece agora
> Abra o .pbix e olhe o modo Modelo. São 5 minutos.
>
> ### Se travar de novo
> Poste no fórum: "Minha medida TOTALYTD retorna o mesmo valor em todas as linhas. Tenho a tabela Calendário marcada como tabela de datas e ligada 1:N a Vendas. Na matriz uso Ano e Mês da Calendário. O que pode estar errado?"
>
> | Bloco | Micro-passos |
> |---|---|
> | Seg 14/12 | 1 a 4 (55 min) |
> | Qua 16/12 | 5 a 7 (45 min) |

### 6.7 As habilidades servem para outro objetivo?

Para checar se o método não ficou preso ao caso da Bruna, a habilidade 1 foi aplicada a um objetivo de negócio, também fictício:

> **Pedido:** "Quero começar a vender marmitas saudáveis no meu bairro, tenho umas 10 horas por semana."
>
> **Objetivo proposto:** Vender 40 marmitas por semana para clientes do bairro até 30/06/2027.
>
> | Critério | | Observação |
> |---|---|---|
> | Mensurável | ✅ | 40 marmitas por semana, por 4 semanas seguidas |
> | Alcançável | ⚠️ | Falta saber se há cozinha adequada e as exigências sanitárias locais. Marcado "a confirmar", com indicação de consultar a vigilância sanitária do município. |

### 6.8 Teste no Notion Agent: uma semana de viagem

Teste feito no chat do Notion Agent, encadeando duas habilidades sobre o Planner da Bruna. A pergunta: o que acontece se ela viajar e perder a semana 2?

**1. `antecipar-obstaculos`**: "me fale uma alternativa considerando que eu irei viajar e ficarei uma semana fora sem conseguir estudar"

![Resposta da habilidade antecipar-obstaculos no Notion Agent](docs/img/10-teste-antecipar-viagem.png)

**2. `adaptar-a-rotina`**: "adapte a rotina considerando esse ajuste". O agente percebeu que o caso da Bruna está marcado como fictício e perguntou qual rotina usar.

![Pergunta da habilidade adaptar-a-rotina](docs/img/11-teste-adaptar-pergunta.png)

**3. Resposta**: "da bruna, ela perderá a segunda semana de estudo"

![Rotina adaptada, parte 1](docs/img/12-teste-adaptar-rotina-1.png)

![Rotina adaptada, parte 2](docs/img/13-teste-adaptar-rotina-2.png)

![Rotina adaptada, parte 3](docs/img/14-teste-adaptar-rotina-3.png)

**O que funcionou**

- A habilidade notou que a semana 2 já tinha passado e tratou a resposta como **simulação**, sem alterar os registros.
- Manteve os blocos e a meta de horas (6h45 de estudo + 30 min de check-in, dentro dos 10% de margem).
- Redistribuiu as ações das semanas 3 e 4 sem passar de 6h45 por semana e empurrou o excedente de DAX para a semana 5, em vez de comprimir tudo.
- Pediu confirmação antes de gravar no Planner.

**O que precisou de ajuste**

| Problema observado | Ajuste feito na habilidade |
|---|---|
| `antecipar-obstaculos` respondeu só com um plano B genérico: sem data, sem ações afetadas e sem conta de horas | Nova seção "Quando o pedido é sobre um obstáculo específico": localizar a semana, listar as ações afetadas, comparar as horas perdidas com a folga e mover cada ação para uma semana definida |
| `adaptar-a-rotina` pediu horários e prazo, que já estavam no Planner | Nova seção "Antes de perguntar": ler prazo, horas e blocos no Planner e perguntar só o que for ambíguo |
| Sugeriu adiar a prova uma semana sem checar a folga. Pela conta, a perda de 7 h cabe: a capacidade cai de 76 h para 69 h (já contando as festas) contra 60,5 h de esforço, sobrando 8,5 h de folga (12%) | Nova seção "Quando a mudança vem de um obstáculo": conferir a folga antes de sugerir novo prazo |

**Reteste depois do ajuste.** Mesmo pedido para o `antecipar-obstaculos`, num chat novo:

![Reteste: pergunta de data e plano](docs/img/15-reteste-antecipar-1.png)

![Reteste: obstáculo e ações afetadas](docs/img/16-reteste-antecipar-2.png)

![Reteste: ajustes por semana](docs/img/17-reteste-antecipar-3.png)

![Reteste: conta da folga e prevenção](docs/img/18-reteste-antecipar-4.png)

| | Antes | Depois |
|---|---|---|
| Data do obstáculo | Não perguntou | Perguntou a data e qual plano usar, numa só mensagem |
| Ações afetadas | Nenhuma | Limpar as 3 bases e trilha de modelagem: 6 h a redistribuir |
| Risco | Não calculou | 3 × 2 = 6 |
| Redistribuição | "Redistribuir entre as semanas seguintes" | Semana a semana, até 7 h por semana, com o efeito cascata até o DAX |
| Prazo | "Vale ajustá-lo também" | Fez a conta da folga e concluiu que não precisa mudar |
| Ressalva | Nenhuma | Apontou que as semanas 4 e 5 caem no fechamento mensal |

Duas falhas ainda apareceram no reteste:

| Problema | Ajuste |
|---|---|
| A folga de 10h30 considerou 6h30 de estudo em todas as semanas, mas as semanas 8 e 9 (festas) já têm meta reduzida no Planner. Descontando as festas, a folga real é de cerca de 2h30: dá para absorver a viagem, mas o plano fica quase sem margem | Na conta da folga, descontar as semanas com obstáculos já registrados |
| O sinal de alerta foi "chegada da semana da viagem", que já é o próprio problema | Exigir um sinal que apareça antes, como a passagem comprada |

## 7. Decisões e refinamentos

| Onde | Decisão | Por quê |
|---|---|---|
| Todas | Perguntas numa única mensagem, no máximo cinco | Economiza o limite de IA do Notion gratuito |
| Todas | Mostrar antes de gravar | Evita páginas duplicadas no Planner |
| `esclarecer-objetivo` | Reescrever atividade como resultado | "Estudar Power BI" não tem fim; "passar na PL-300" tem |
| `criar-plano-de-acao` | Folga de 20% no total do plano, não em cada semana | Ao aplicar no caso, folga semanal deixava semanas cheias marcadas como estouradas sem motivo |
| `adaptar-a-rotina` | Versão mínima em todo bloco | Nas semanas de fechamento da Bruna, a versão mínima manteve o contato com o conteúdo |
| `antecipar-obstaculos` | Conferir as datas do plano contra feriados e festas | No caso, o marco do dashboard caía na semana do Natal |
| `revisar-progresso` | Fator de correção pelo histórico | Ao aplicar no caso, a projeção sem correção dizia que o plano fechava; com o fator de 1,24, faltavam 12,5 h |
| `antecipar-obstaculos` | Obstáculo pontual exige a conta de horas e as ações afetadas | No teste do Notion Agent (6.8), a resposta veio só com um plano B genérico |
| `antecipar-obstaculos` | Descontar semanas com obstáculos já registrados na conta da folga; sinal de alerta tem de vir antes do problema | No reteste (6.8), a folga saiu otimista (10h30 em vez de ~2h30) e o sinal foi o próprio problema |
| `adaptar-a-rotina` | Ler o Planner antes de perguntar; conferir a folga antes de mudar o prazo | No teste do Notion Agent (6.8), pediu dados que já estavam no Planner e sugeriu adiar a prova sem precisar |
| Planner | Progresso como fórmula lendo a relação | O rollup "porcentagem por grupo" não deixava escolher o grupo Concluída pela API; a fórmula funciona igual em qualquer plano |

## 8. Como usar

**No Notion**
1. Importe os CSVs de [`planner/csv/`](planner/csv/) dentro de uma página (Importar → CSV) e converta as colunas de ligação em Relação, como descrito em [`planner/estrutura.md`](planner/estrutura.md). Cole as fórmulas.
2. Em Biblioteca → Skills, use **Upload skill** com cada pasta de [`habilidades/`](habilidades/) (ou o `.zip` correspondente em [`dist/`](dist/)).
3. Cole as [instruções gerais](instrucoes/instrucoes-gerais.md) nas instruções do Notion Agent.
4. No chat do Notion Agent, digite `/` e escolha a habilidade.

**No ChatGPT**
1. Em Plugins → Skills → Create → Upload from your computer, envie os `.zip` de [`dist/`](dist/).
2. Sem acesso a Skills, crie um Projeto "Planejar com IA", cole as instruções gerais e anexe os `SKILL.md`.

## 9. Próximos passos

- Revisão semanal agendada que roda `revisar-progresso` todo domingo às 18h (tarefa agendada no ChatGPT ou Custom Agent no Notion).
- Blocos da 🗓️ Rotina exportados para o Google Agenda.
- ChatGPT conectado ao Planner pelo app do Notion, sem copiar e colar.

---

## Estrutura do repositório

```
assistente-planejamento-ia/
├── README.md
├── habilidades/
│   ├── esclarecer-objetivo/SKILL.md
│   ├── criar-plano-de-acao/SKILL.md
│   ├── adaptar-a-rotina/SKILL.md
│   ├── antecipar-obstaculos/SKILL.md
│   ├── revisar-progresso/SKILL.md
│   └── destravar-tarefa/SKILL.md
├── dist/                      # cada habilidade em .zip, para upload
├── docs/img/                  # prints do teste no Notion Agent
├── instrucoes/
│   └── instrucoes-gerais.md
└── planner/
    ├── estrutura.md
    └── csv/                   # dados fictícios para importar no Notion
```

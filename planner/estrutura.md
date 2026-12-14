# Estrutura do Planner

O Planner tem uma página principal, **🧭 Planejar com IA**, com cinco bases de dados ligadas por relações. Os arquivos da pasta [`csv/`](csv/) trazem a estrutura com os dados fictícios do caso de demonstração e podem ser importados direto no Notion.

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

Todas as relações são de mão dupla: ao ligar uma ação a um objetivo, o objetivo passa a listar a ação automaticamente.

## 🎯 Objetivos

Uma página por objetivo. É a base que as outras quatro apontam.

| Propriedade | Tipo | Para que serve |
|---|---|---|
| Nome | Título | O objetivo em uma frase, com resultado e prazo |
| Categoria | Seleção | Estudo, Carreira, Negócio, Saúde, Pessoal |
| Por quê | Texto | O motivo. É o que a revisão usa para reanimar quando a motivação cai |
| Resultado esperado | Texto | O que existe no mundo quando o objetivo termina |
| Indicador de sucesso | Texto | Como saber, sem discussão, que deu certo |
| Data de início / Prazo | Data | Base do cálculo de tempo decorrido |
| Status | Status | Rascunho (a fazer) · Ativo, Pausado (em andamento) · Concluído, Abandonado (concluído) |
| Horas por semana | Número | Capacidade que o plano e a rotina respeitam |
| Ponto de partida | Texto | O que a pessoa já sabe ou já tem |
| Restrições | Texto | Tempo, dinheiro, trabalho, dependências |
| Ações, Rotina, Obstáculos, Check-ins | Relação | Lado de volta das relações das outras bases |
| Progresso | Fórmula | % de ações concluídas (0 a 100) |
| Tempo decorrido | Fórmula | % do prazo que já passou (0 a 100) |
| Saúde do plano | Fórmula | 🟢 No ritmo · 🟡 Atenção · 🔴 Atrasado |
| Semanas restantes | Fórmula | Semanas até o prazo |

**Fórmulas (Notion Formulas 2.0)**

Progresso (lê o Status das ações direto pela relação, sem rollup):
```
if(empty(prop("Ações")), 0,
  round(prop("Ações").filter(current.prop("Status") == "Concluída").length()
    / prop("Ações").length() * 100))
```

Tempo decorrido:
```
if(empty(prop("Data de início")) or empty(prop("Prazo")), 0,
  round(min(1, max(0,
    dateBetween(now(), prop("Data de início"), "days") /
    dateBetween(prop("Prazo"), prop("Data de início"), "days"))) * 100))
```

Saúde do plano:
```
if(prop("Status") != "Ativo", "—",
  if(prop("Progresso") >= prop("Tempo decorrido") - 10, "🟢 No ritmo",
    if(prop("Progresso") >= prop("Tempo decorrido") - 25, "🟡 Atenção", "🔴 Atrasado")))
```

Semanas restantes:
```
if(empty(prop("Prazo")), 0, max(0, dateBetween(prop("Prazo"), now(), "weeks")))
```

A régua da saúde do plano é a mesma que a habilidade `revisar-progresso` usa no diagnóstico, para o painel e a IA nunca discordarem.

## ✅ Plano de Ação

Uma página por ação ou marco.

| Propriedade | Tipo | Para que serve |
|---|---|---|
| Ação | Título | Verbo no infinitivo + objeto concreto |
| Objetivo | Relação → Objetivos | A que objetivo pertence |
| Fase | Seleção | Agrupa marcos e ações (1. Base, 2. Modelar...) |
| Tipo | Seleção | Marco (entregável que prova avanço) ou Tarefa |
| Semana | Número | Semana do plano em que a ação entra |
| Prazo | Data | Último dia da semana planejada |
| Esforço (h) | Número | Estimativa em horas, de 0,5 em 0,5 |
| Prioridade | Seleção | Alta, Média, Baixa |
| Status | Status | A fazer · Em andamento, Bloqueada · Concluída |
| Critério de pronto | Texto | Como saber que acabou |
| Bloco de rotina | Relação → Rotina | Em que bloco da semana ela é feita |
| Obstáculos | Relação → Obstáculos | Riscos que afetam a ação |
| Atrasada | Fórmula | Marca ações com prazo vencido e não concluídas |

Atrasada:
```
prop("Status") != "Concluída" and not empty(prop("Prazo")) and prop("Prazo") < today()
```

## 🗓️ Rotina

Uma página por bloco fixo da semana.

| Propriedade | Tipo | Para que serve |
|---|---|---|
| Bloco | Título | Dia + uso do bloco |
| Objetivo | Relação → Objetivos | |
| Dias | Seleção múltipla | Dias em que o bloco se repete |
| Início | Texto | Horário fixo (ex.: 19:30) |
| Duração (min) | Número | |
| Energia | Seleção | Alta, Média, Baixa. Define que tipo de ação cabe ali |
| Uso do bloco | Texto | Teoria, prática, marco, revisão |
| Gatilho | Texto | "Depois de X, faço Y em Z" |
| Versão mínima | Texto | O que fazer em 10 a 15 min quando o dia dá errado |
| Ativo | Caixa de seleção | |
| Ações | Relação → Plano de Ação | Lado de volta de "Bloco de rotina" |
| Horas na semana | Fórmula | Soma que a revisão compara com a meta |

Horas na semana:
```
prop("Duração (min)") * length(prop("Dias")) / 60
```

## ⚠️ Obstáculos

| Propriedade | Tipo | Para que serve |
|---|---|---|
| Obstáculo | Título | |
| Objetivo | Relação → Objetivos | |
| Categoria | Seleção | Tempo, Energia, Conhecimento, Dinheiro, Motivação, Externo |
| Probabilidade / Impacto | Número (1 a 3) | |
| Risco | Fórmula | Probabilidade × Impacto |
| Nível | Fórmula | 🔴 Alto (6+), 🟡 Médio (4 e 5), 🟢 Baixo |
| Sinal de alerta | Texto | O que aparece **antes** do problema acontecer |
| Plano B (se... então...) | Texto | Alternativa concreta, com quando e onde |
| Ações afetadas | Relação → Plano de Ação | |
| Status | Seleção | Monitorando, Aconteceu, Resolvido |

```
prop("Probabilidade") * prop("Impacto")
```
```
if(prop("Risco") >= 6, "🔴 Alto", if(prop("Risco") >= 4, "🟡 Médio", "🟢 Baixo"))
```

## 📈 Acompanhamento

Uma página por check-in semanal.

| Propriedade | Tipo | Para que serve |
|---|---|---|
| Check-in | Título | "Semana N (dd/mm a dd/mm)" |
| Objetivo | Relação → Objetivos | |
| Início da semana | Data | |
| Horas planejadas / realizadas | Número | |
| Aderência | Fórmula | Realizadas ÷ planejadas, em % |
| Ações concluídas | Número | Concluídas na semana |
| Energia | Número (1 a 5) | |
| O que funcionou / O que travou | Texto | |
| Obstáculos ocorridos | Relação → Obstáculos | |
| Ajustes para a próxima semana | Texto | |
| Confiança no prazo | Seleção | 🟢 🟡 🔴 |

```
if(prop("Horas planejadas") > 0, round(prop("Horas realizadas") / prop("Horas planejadas") * 100), 0)
```

## Visualizações

| Base | Visualização | Configuração |
|---|---|---|
| Objetivos | Painel (galeria) | Cartão com Saúde do plano, Progresso, Tempo decorrido e Semanas restantes |
| Plano de Ação | Quadro | Agrupado por Status |
| Plano de Ação | Atrasadas | Tabela; Prazo antes de hoje e Status diferente de Concluída |
| Plano de Ação | Linha do tempo | Por Prazo |
| Obstáculos | Riscos | Tabela ordenada por Risco, decrescente |
| Acompanhamento | Horas por semana | Gráfico de colunas com as horas realizadas em cada check-in |

## Como importar os CSVs

1. Crie a página **🧭 Planejar com IA**.
2. Dentro dela, use **Importar → CSV** para cada arquivo da pasta `csv/`, começando por `objetivos.csv`.
3. Converta as colunas de ligação em **Relação** (o Notion tenta casar os textos com os títulos da base de destino; confira depois):
   - `Objetivo` (em todas as bases) → 🎯 Objetivos, com "mostrar em Objetivos" ligado;
   - `Bloco de rotina` (Plano de Ação) → 🗓️ Rotina;
   - `Ações afetadas` (Obstáculos) → ✅ Plano de Ação;
   - `Obstáculos ocorridos` (Acompanhamento) → ⚠️ Obstáculos.
4. Converta `Status` em propriedade do tipo **Status** e arraste as opções para os grupos indicados acima.
5. Cole as fórmulas desta página.

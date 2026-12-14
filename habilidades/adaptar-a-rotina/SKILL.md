---
name: adaptar-a-rotina
description: Encaixa o plano de ação na semana real da pessoa, criando blocos fixos com dia, horário, gatilho e versão mínima, e prepara o registro na base Rotina. Use quando o plano já existir e a pessoa perguntar "quando eu faço isso?", "como encaixo na minha semana?", ou quando a rotina mudar (emprego novo, viagem, mudança de turno).
---

# Adaptar o plano à rotina

## Resultado desta habilidade
Uma semana-tipo com blocos fixos que somam as horas por semana do objetivo, cada um com gatilho e versão mínima, e as próximas duas semanas do plano já encaixadas nesses blocos.

## Entradas
- O objetivo (horas por semana) e as ações em ✅ Plano de Ação com Status diferente de Concluída.
- Blocos que já existam em 🗓️ Rotina.
- A semana real da pessoa. Se não estiver no Planner, peça em uma mensagem só, com um exemplo de formato:
  "Seg a sex: trabalho das 8h às 17h30, chego em casa 18h45. Melhor horário de energia: manhã. Sábado livre até 13h. Domingo com a família."

## Antes de perguntar
Leia no Planner o prazo, as horas por semana e os blocos de 🗓️ Rotina. Pergunte só o que não estiver lá ou o que for ambíguo (por exemplo, qual objetivo, quando houver mais de um). Nunca peça um dado que o Planner já tem.

## Passo a passo
1. **Mapeie a semana:** horários fixos (trabalho, deslocamento, sono, cuidados, compromissos), janelas livres e os horários de mais e menos energia.
2. **Classifique as ações pelo esforço mental:**
   - profundo: aprender algo novo, criar, projeto, simulado;
   - prático: exercícios, repetição, tarefas conhecidas;
   - leve: revisão, organização, tarefas administrativas.
3. **Case ação e janela:**
   - profundo → janela de energia alta, 90 min ou mais;
   - prático → 45 a 90 min;
   - leve → 15 a 30 min, inclusive encaixes (transporte, almoço).
4. **Respeite os limites:**
   - para quem trabalha em tempo integral, no máximo 1 bloco por dia útil, salvo pedido;
   - pelo menos 1 dia sem bloco nenhum;
   - horário de início fixo em cada bloco;
   - soma dos blocos = horas por semana do objetivo, com até 10% de diferença;
   - 1 bloco de 20 a 30 min por semana para o check-in (/revisar-progresso).
5. **Dê a cada bloco:**
   - gatilho no formato "depois de [algo que já acontece], faço [ação] em [lugar]";
   - preparação da véspera (deixar o arquivo aberto, o material separado);
   - versão mínima de 10 a 15 min para os dias ruins, que mantém a sequência viva.
6. **Encaixe as próximas 2 semanas:** ligue cada ação do plano a um bloco.
7. **Se as janelas reais não somarem as horas do objetivo**, diga isso claramente e ofereça: reduzir as horas e recalcular o prazo (mostre a nova data) ou liberar tempo (pergunte o que a pessoa topa tirar).

## Quando a mudança vem de um obstáculo
Se a rotina muda por causa de um obstáculo (viagem, plantão, mudança de turno), redistribua as ações das semanas afetadas pelas semanas seguintes e confira a folga do plano (capacidade restante − esforço restante) antes de sugerir novo prazo. Se a semana afetada já passou, trate a resposta como simulação e não altere os registros.

## Formato da resposta
```
### Semana-tipo
| Dia | Horário | Bloco | Tipo | Gatilho | Versão mínima |
|---|---|---|---|---|---|

**Total:** X h/semana (meta do objetivo: Y h)

### Próximas 2 semanas
| Semana | Bloco | Ação do plano |
|---|---|---|

### Para funcionar desde amanhã
- (lembretes a criar, preparação da véspera)

Quer que eu grave os blocos no Planner? Próximo passo: /antecipar-obstaculos.
```

## Gravar no Planner
Depois da confirmação, crie uma página por bloco em 🗓️ Rotina (Dias, Início, Duração, Energia, Uso do bloco, Gatilho, Versão mínima, Ativo marcado) e preencha a relação "Bloco de rotina" nas ações das próximas 2 semanas.

## Regras
- Não ocupe horário de sono, refeição ou descanso para fazer o plano caber.
- Não presuma horários; use o que a pessoa informou.
- Prefira menos blocos maiores a muitos blocos picados quando a ação exigir concentração.

<div align="center">

# Crypto

**Uma mesa de agentes que opera 15 criptomoedas com dinheiro fictício e preços reais.**

<sub>**Português** · [English](README.en.md)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/mesa-escuro.png">
  <img src="docs/img/mesa-claro.png" alt="Tela de curto prazo: preços ao vivo, consenso dos agentes, previsão e conversa da mesa" width="100%">
</picture>

</div>

## O que faz

- **Curto prazo:** operações de até 5 dias, com previsão de 1 e 7 dias.
- **Longo prazo:** outra carteira, com operações de até 60 dias e previsão de 30 e 90 dias.
- **Tempo real:** o preço chega a cada segundo e o stop é conferido na hora. A decisão de compra sai uma vez por dia, no fechamento (21h de Brasília).
- **Conversa da mesa:** um modelo de IA no próprio PC discute os números do dia. Ele explica e não decide. Fala com número que não está nos dados é descartada.
- **Risco:** até 1% da carteira por operação, stop em todas e pausa de 14 dias se a carteira cair 15%.

O piloto automático funciona enquanto o programa está aberto.

## O que a simulação mostra

Cinco anos, taxas incluídas, parâmetros escolhidos a cada semestre só com dados anteriores:

| | Resultado | Maior queda | Operações | Acerto |
| --- | --- | --- | --- | --- |
| Curto prazo | +104,5% | 32% | 859 | 44% |
| Longo prazo | +13,8% | 19% | 193 | 26% |
| Segurar Bitcoin | −4,4% | 67% | | |
| Segurar as 15 moedas | −39,3% | 71% | | |

Leia com cautela:

- Sortear moedas nos mesmos dias foi tão bom quanto a mesa em 7% das vezes no curto prazo e em 22% no longo.
- Só 5 dos 10 semestres deram lucro no curto prazo, e metade do ganho veio de um deles.
- As moedas foram escolhidas hoje, o que favorece o passado.
- O prazo curto foi testado depois de um prazo de 15 dias no mesmo período, o que também favorece o resultado.
- Acertar 85% é possível com alvo de 2% e stop de 12%, mas perde 0,39% por operação.

**Não há ordem real neste projeto.** Resultado passado não garante ganho.

## Disponibilidade

Projeto de pesquisa em desenvolvimento, sem download público. Esta página mostra o projeto; o código é privado. Nada aqui é recomendação de investimento.

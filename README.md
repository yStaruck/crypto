<div align="center">

# Crypto

**Plataforma de trading com IA que acompanha cerca de 390 criptomoedas em tempo real, em construção para operar capital real com risco controlado.**

<sub>**Português** · [English](README.en.md)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/mesa-escuro.png">
  <img src="docs/img/mesa-claro.png" alt="Tela Moedas: lista com preços ao vivo, força, situação e o plano da mesa para a moeda escolhida" width="100%">
</picture>

</div>

## O que faz

- **Lista ampla:** cerca de 390 criptomoedas com preço em tempo real, inclusive memecoins, com busca e filtros. A lista acompanha a bolsa sozinha.
- **Curto prazo:** operações de até 7 dias, com previsão de 1 e 7 dias.
- **Longo prazo:** outra carteira, com operações de até 180 dias e previsão de 30 e 90 dias.
- **Compras só nas maiores:** a mesa avalia todas, mas só compra entre as 20 mais negociadas dos últimos 90 dias.
- **Agente de dúvidas:** responde em linguagem simples com um guia próprio e a IA do seu PC. Perguntas sobre lucro, risco e "devo comprar?" recebem só texto revisado.
- **Conversa dos agentes:** a IA explica os números do dia e não decide. Fala com número que não está nos dados é descartada.
- **Risco:** cerca de 1% da carteira por operação, stop em todas e pausa de 14 dias se a carteira cair 15%.

O piloto automático funciona enquanto o programa está aberto. A decisão de compra sai uma vez por dia, às 21h de Brasília.

## O que a simulação mostra

**A mesa ainda não ganha de forma confiável.** Foram cinco anos, com taxas e com as moedas que saíram da bolsa. Os parâmetros de cada semestre vieram só de dados anteriores:

| | Resultado | Maior queda | Operações | Acerto |
| --- | --- | --- | --- | --- |
| Curto prazo | −17,4% | 36% | 760 | 39% |
| Longo prazo | −4,8% | 21% | 164 | 26% |
| Segurar Bitcoin | −4,4% | 67% | | |
| Segurar todas as moedas | −80,8% | 82% | | |

- Sortear moedas nos mesmos dias foi tão bom quanto a mesa em 70% das vezes no curto prazo e em 44% no longo. Para liberar dinheiro real, esse número precisa ficar abaixo de 5%.
- Um estudo anterior mostrava +104,5% no curto prazo. Ele usava 15 moedas escolhidas hoje, ou seja, só as que sobreviveram.
- Sem o limite das 20 mais negociadas, o curto prazo perdia 37,0%. O limite entrou depois desse resultado, então a confirmação precisa vir da simulação ao vivo.
- Acertar 85% é possível com alvo de 2% e stop de 12%, mas perde 0,76% por operação.

**A operação com capital real só abre quando a estratégia passar em todos os critérios acima.** Até lá, o sistema não envia ordens. Resultado passado não garante ganho.

## Disponibilidade

Projeto de pesquisa em desenvolvimento, sem download público. Esta página mostra o projeto; o código é privado. Nada aqui é recomendação de investimento.

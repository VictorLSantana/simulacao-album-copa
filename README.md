# ⚽ Simulador do Álbum da Copa 2026

Quanto custa completar o álbum da Copa? Este projeto responde com uma simulação em Python (método de Monte Carlo), estimando quantos pacotes são necessários e quanto a troca de figurinhas reduz o gasto.

## Parâmetros

| Parâmetro | Valor |
|---|---|
| Figurinhas no álbum | 980 |
| Figurinhas por pacote | 7 |
| Preço do pacote | R$ 7,00 |
| Colecionadores simulados | 1.000 |

## Como funciona

1. Cada colecionador compra pacotes com figurinhas aleatórias até completar o álbum.
2. No cenário com troca, ele troca figurinhas com uma outra pessoa.
3. A distribuição do número de pacotes é exibida em histogramas.

O código usa programação orientada a objetos (POO) para representar o álbum e as trocas entre colecionadores.

## 📊 Resultados

| Métrica | Sem troca | Com troca |
|---|---|---|
| Média | 1.047 pacotes (R$ 7.326) | 685 pacotes (R$ 4.796) |
| Mediana | 1.010 pacotes (R$ 7.070) | 667 pacotes (R$ 4.669) |
| Melhor caso | 673 pacotes (R$ 4.711) | 498 pacotes (R$ 3.486) |
| Pior caso | 2.079 pacotes (R$ 14.553) | 1.156 pacotes (R$ 8.092) |

**Trocar com apenas uma pessoa reduz o gasto médio em cerca de R$ 2.500, uma economia de quase 35%.**

Como a simulação é aleatória, os valores podem variar um pouco a cada execução.


## 💡 Próximos passos

- Simular grupos maiores de troca.
- Testar outros preços e tamanhos de álbum.

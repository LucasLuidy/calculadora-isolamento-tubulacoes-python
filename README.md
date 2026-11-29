# Calculadora de isolamento em tubulações

Programa de console em **Python** que calcula a transferência de calor máxima admissível, a resistência térmica necessária e a espessura do isolamento de uma tubulação. O menu libera as opções conforme os cálculos anteriores são concluídos e exibe os resultados disponíveis.

### Sobre a atividade

Este projeto foi desenvolvido em **2023** para a disciplina de **Algoritmos e Estruturas de Dados I**, no **IFNMG Campus Salinas**. A atividade propunha uma calculadora de isolamento térmico em tubulações para praticar estruturas de repetição e decisão, com um menu que muda conforme os cálculos já realizados.

A entrega pedia um fluxograma e implementações em **C** e **Python**, usando as equações de superfícies cilíndricas fornecidas no material da atividade. Este repositório contém a versão em Python.

### Como funciona

Os cálculos são feitos nesta ordem:

1. **Transferência de calor máxima admissível:** usa a vazão mássica, o comprimento da tubulação e o aumento máximo admissível de temperatura. O calor específico da água é fixado no código em `4190 J/(kg·°C)`.
2. **Resistência térmica necessária:** usa as temperaturas do ambiente e do fluido, junto com a transferência de calor calculada na etapa anterior.
3. **Espessura do isolante:** usa o diâmetro externo da tubulação, a condutividade térmica do material e a resistência térmica já calculada.

| Etapa concluída | Opções de cálculo disponíveis |
| --- | --- |
| Nenhuma | Transferência de calor. |
| Transferência de calor | Transferência de calor e resistência térmica. |
| Resistência térmica ou espessura | Os três cálculos. |

A opção **4** encerra o programa e fica disponível desde o início. Se você recalcular a transferência de calor, será necessário calcular novamente a resistência e a espessura. Se recalcular apenas a resistência, será necessário refazer o cálculo da espessura.

### Como executar

Com o **Python 3** instalado, execute os comandos abaixo no terminal. O programa usa apenas a biblioteca padrão, incluindo o módulo `math` para o cálculo da exponencial.

```bash
git clone https://github.com/LucasLuidy/calculadora-isolamento-tubulacoes-python.git
cd calculadora-isolamento-tubulacoes-python
python3 main.py
```

### Exemplo de uso

Selecione as opções **1**, **2** e **3**, nessa ordem, e informe os valores da tabela. Use ponto para separar as casas decimais.

| Opção | Dado | Unidade | Valor |
| --- | --- | --- | --- |
| 1 | Vazão mássica | kg/s | `0.1` |
| 1 | Comprimento da tubulação | m | `100` |
| 1 | Aumento máximo admissível de temperatura | °C | `1` |
| 2 | Temperatura do ambiente | °C | `25` |
| 2 | Temperatura do fluido | °C | `5` |
| 3 | Diâmetro externo da tubulação | m | `0.05` |
| 3 | Condutividade térmica do isolante | W/(m·K) | `0.035` |

Após os três cálculos, os resultados exibidos junto ao menu são:

```text
Transferência de calor máxima admissível: 4.19 (W/m)
Resistência térmica necessária: 4.77 (K/W)
Espessura do isolante: 0.05 (m)
```

O exemplo reproduz as mensagens da versão atual. A unidade da resistência térmica aparece como `K/W` no programa, mas o enunciado pede `K·m/W`. Essa indicação ainda precisa ser corrigida no código.

### O que foi praticado

- Repetição com `while` para manter o menu em execução até a escolha de saída.
- Condições com `if` e `elif` para selecionar os cálculos e verificar suas dependências.
- Variáveis booleanas para controlar as opções disponíveis e os resultados exibidos.
- Leitura de valores numéricos com `input` e `float`.
- Uso de `math.exp` no cálculo da espessura do isolante.

### Limitações da versão atual

O programa não trata entradas em texto nos campos numéricos nem verifica se os valores permitem realizar os cálculos. Comprimento igual a zero ou transferência de calor igual a zero podem provocar divisão por zero. Dependendo das entradas, o cálculo também pode produzir valores negativos ou uma exponencial grande demais para ser representada.

Algumas perguntas não mostram as unidades das medidas; use as indicadas na tabela. O cálculo da espessura usa `3.14` como aproximação de pi, e os resultados são exibidos com duas casas decimais. Por isso, espessuras pequenas podem aparecer como `0.00 m`.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=ffdd54)](https://github.com/LucasLuidy?tab=repositories&language=python)

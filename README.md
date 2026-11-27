# Engenharia elétrica em Python

Rascunho de README para `rubensmacielgomes/Python`.

## Visão geral

Coleção de scripts para cálculos elétricos, processamento de sinais
de sensores e estudos de automação aplicados à engenharia elétrica
e à robótica assistiva.

## Conteúdo atual

- `src/Eng_Eletrica/ley_ohm.py`: calculadora da Lei de Ohm.
- `src/Eng_Eletrica/filtro_sinal.py`: média móvel com NumPy.
- `src/Eng_Eletrica/Calculo_Eletrico/`: dimensionamento de circuitos
  residenciais com base na NBR 5410, caderno e testes.
- `src/Projetos/`: exercícios numerados de Python.
- `src/Teaching/`: exemplos didáticos, incluindo sensores
  biomédicos e cálculo de raízes.

## Como executar

Requer Python 3.10 ou superior e `uv` para instalar dependências.

```bash
uv sync
uv run python src/Eng_Eletrica/ley_ohm.py
uv run python src/Eng_Eletrica/filtro_sinal.py
```

Para os testes da calculadora de carga:

```bash
cd src/Eng_Eletrica/Calculo_Eletrico
python -m unittest test_calculo.py
```

## Estrutura

```text
src/
  Eng_Eletrica/
    Calculo_Eletrico/
    automacao.py
    filtro_sinal.py
    ley_ohm.py
  Projetos/
  Teaching/
```

## Pendências

- O README original tinha bloco de código sem fechar.
- `pyproject.toml` se chama `gemini` e pede Python `>=3.14`.
- Definir licença e topics do repositório.

## Licença

A definir (sugestão: MIT para o código original).

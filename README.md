# NeuroSpace Alert — Global Solution 2026

Simulador de um **sensor neuromórfico de baixo consumo** para detecção de condição
crítica em ambiente espacial (ou estação remota monitorada por satélite). O sensor
converte temperatura, radiação e poeira em uma tensão de entrada e alimenta um
**memristor virtual com memória local**, que aciona um LED de alerta em três níveis:
`APAGADO` → `AMARELO` (observação) → `VERMELHO` (alerta crítico).

---

## Integrantes do grupo

| Nome                                | RM     |
| ----------------------------------- | ------ |
| Luis Fernando de Oliveira Salgado   | 561401 |
| Nícolas Lemos Ribeiro               | 553273 |
| Murilo de Faria Benhossi            | 562358 |

---

## Estrutura do projeto

```
CLUSTER/
├── README.md
├── enunciado/
│   └── atividade_neurospace_alert.docx        # Enunciado fornecido pelo professor
├── notebook/
│   └── neurospace_alert.ipynb                 # Notebook da simulação
├── dados/
│   └── dataset_neurosensor_espacial_5h.csv    # Dataset (5 h, leitura a cada 5 min)
└── resultados/                                # Artefatos gerados pelo grupo
    ├── painel_interativo.html                 # Painel visual (HTML/CSS autocontido)
    ├── relatorio.html                         # Relatório final
    ├── resumo_execucao.json                   # Resumo numérico da execução
    └── tabelas/
        ├── comparativo_transicoes.csv         # Transições de LED por ajuste
        ├── comparativo_diferencas.csv         # Diferenças Original × Alterado
        ├── saida_original_ajuste_b.csv        # Saída do ajuste recomendado (original)
        └── saida_alterada_ajuste_b.csv        # Saída do ajuste recomendado (alterado)
```

---

## Como executar

O projeto roda no **Google Colab**, onde `pandas` e `numpy` já vêm instalados —
não há nada a instalar.

1. Abra `notebook/neurospace_alert.ipynb` no [Google Colab](https://colab.research.google.com/).
2. Execute as células em ordem.
3. Na etapa de upload, envie `dados/dataset_neurosensor_espacial_5h.csv`.

> Para rodar localmente no Jupyter, basta ter `pandas` e `numpy` no ambiente e
> manter o CSV acessível ao notebook (a célula de upload faz *fallback* automático
> para o arquivo `dataset_neurosensor_espacial_5h.csv`).

---

## Como o sensor funciona

1. **Normalização** das variáveis físicas (temperatura, radiação, poeira) para `[0, 1]`.
2. **Índice do sensor** ponderado: `0.45·temp + 0.35·radiação + 0.20·poeira`.
3. **Tensão de entrada** conceitual: `V = 15 + 25·índice`.
4. **Memristor virtual** acumula estado `w` quando `V` ultrapassa `V_limiar`
   (e relaxa lentamente abaixo dele), simulando memória e baixo consumo.
5. **LED**: `w ≥ 0.65` → VERMELHO · `w ≥ 0.35` → AMARELO · caso contrário → APAGADO.

Como camada mínima de governança acadêmica, a leitura do protótipo segue quatro
cuidados simples:

- o dataset é sintético e serve para estudo, não para operação real;
- o LED é uma sinalização de apoio e não substitui revisão humana;
- qualquer ajuste de limiar deve comparar o tempo do primeiro aviso com a
  condição real simulada;
- mudanças futuras precisam registrar o impacto em `primeiro_LED_nao_apagado_min`,
  `primeiro_LED_vermelho_min` e no estado final do memristor.

Cada grupo calibra dois parâmetros — `V_limiar` (limiar de disparo) e
`taxa_chaveamento` (velocidade de acúmulo) — em três ajustes: **A (sensível)**,
**B (equilibrado)** e **C (conservador)**.

---

## Resultados

O dataset simula **5 horas** de operação (61 leituras). Na simulação, a condição
real entra em **atenção a partir de 155 min** e em **crítica a partir de 200 min**.

Foram comparados os ajustes **Original** e **Alterado**. O grupo recomenda o
**`Ajuste_B_equilibrado_alterado`** como protótipo conceitual:

| Parâmetro                         | Valor    |
| --------------------------------- | -------- |
| `V_limiar`                        | 29       |
| `taxa_chaveamento`                | 0.005    |
| 1º LED não apagado                | 210 min  |
| 1º LED vermelho                   | 235 min  |
| Estado final do memristor         | 0.98     |
| LED final                         | VERMELHO |

O ajuste B equilibrado entrega um disparo próximo da condição crítica real
(200 min) **sem ser sensível demais** como o ajuste A, evitando alarmes precoces,
e sem o atraso do ajuste C conservador. O detalhamento numérico completo está em
`resultados/resumo_execucao.json` e o relatório em `resultados/relatorio.html`.

A recomendação considera o equilíbrio entre antecedência e estabilidade, não só o
alerta mais cedo. Em um cenário real, esse tipo de saída deveria ser tratado como
triagem técnica: o sistema destaca risco, mas a decisão final dependeria de
validação operacional, calibração com dados reais e acompanhamento por equipe
responsável.

---

*Global Solution 2026 — FIAP.*

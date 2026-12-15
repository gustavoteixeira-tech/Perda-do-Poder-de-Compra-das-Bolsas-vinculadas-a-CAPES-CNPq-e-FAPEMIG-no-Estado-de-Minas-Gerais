# Poder de compra das bolsas de pesquisa do CNPq, da CAPES e da FAPEMIG em Minas Gerais

Repositório de apoio ao artigo **"Perda do poder de compra das bolsas do CNPq, da CAPES e da FAPEMIG no Estado de Minas Gerais"**, trabalho de economia que analisa a rigidez nominal e a erosão do valor real das bolsas de iniciação científica, mestrado, doutorado e pós-doutorado em universidades públicas mineiras (2008–2026).

O repositório reúne as três bases de dados brutas, o notebook que as processa e analisa e o texto do artigo escrito a partir dos resultados gerados pelo notebook.

> **Fluxo do trabalho:** bases brutas (CSV e XLSX) → notebook (pipeline, EDA, modelagem) → tabelas e figuras → artigo.

---

## Conteúdo do repositório

| Arquivo | Tipo | Papel no trabalho |
|---|---|---|
| `bolsas-cotas-concedidas.csv` | Dados (FAPEMIG) | Base bruta das bolsas concedidas pela FAPEMIG |
| `bolsas_cnpq_valor_mensal_mg.xlsx` | Dados (CNPq) | Pagamentos de bolsas do CNPq em MG, com valor mensal estimado |
| `CAPES_bolsas_valor_mensal_2002-2025.xlsx` | Dados (CAPES) | Bolsas da CAPES por UF, modalidade e ano, com valor mensal |
| `script_bolsas.ipynb` | Código | Notebook Jupyter/Colab com todo o pipeline e as análises |
| `artigo_bolsas.docx` | Texto | Artigo científico em formato IMRaD, nas normas ABNT |

```
.
├── README.md
├── bolsas-cotas-concedidas.csv
├── bolsas_cnpq_valor_mensal_mg.xlsx
├── CAPES_bolsas_valor_mensal_2002-2025.xlsx
├── script_bolsas.ipynb
└── artigo_bolsas.docx
```

---

## Bases de dados

### `bolsas-cotas-concedidas.csv` — FAPEMIG

- **Fonte:** conjunto "Bolsas de Cotas Concedidas", do Estado de Minas Gerais, no portal de dados abertos (<https://dados.gov.br/dados/conjuntos-dados/bolsas-cotas-concedidas>). Publicado em 15/06/2026.
- **Cobertura:** de 2013 ao primeiro semestre de 2026; 132.073 linhas (uma por bolsa e ano) e 83 instituições executoras.
- **Formato:** CSV com separador `;`, decimal com vírgula e UTF-8 com BOM.
- **Colunas:** `ano`, `instituicaoexecutora_sigla`, `instituicaoexecutora_nome`, `programa`, `idbolsa`, `bolsista`, `valortotalprevisto`, `datadisponibilizacao`.
- **Observações:** o valor é o **previsto**, não o efetivamente pago (cancelamentos e atrasos não aparecem). O notebook mantém as 14 instituições públicas de MG e as modalidades BIC, BIC-Jr, mestrado e doutorado (PAPG), e exclui BICAP e BAT.

### `bolsas_cnpq_valor_mensal_mg.xlsx` — CNPq

- **Fonte:** relatórios de dados abertos de pagamentos de bolsas e auxílios do CNPq, publicados pela Controladoria-Geral da União (<https://dados.gov.br/dados/conjuntos-dados/bolsas-e-auxilios-pagos>).
- **Cobertura:** 2022 a 2025, UF MG, universidades públicas; 33.867 linhas (processo × ano).
- **Abas:**
  - `LEIA-ME`: escopo, método e ressalvas da base.
  - `bolsas`: `ano`, `processo`, `modalidade`, `programa`, `instituicao`, `cidade`, `uf`, `inicio`, `termino`, `linhas_pagamento`, `valor_pago_total`, `meses_previstos` (**inferido**), `valor_mensal` (fórmula: `valor_pago_total / meses_previstos`) e `obs`.
  - `valores_mensais`: calendário de valores mensais inferido por programa, com vigência (AAAA-MM), valor, proporção de processos explicados e observação.
- **Observações:** nomes e CPF dos beneficiários **não constam** neste arquivo. O valor mensal é inferido a partir do total pago no ano; deve ser conferido nas portarias do CNPq.

### `CAPES_bolsas_valor_mensal_2002-2025.xlsx` — CAPES

- **Fonte:** GeoCAPES (<https://geocapes.capes.gov.br/geocapes/>), reorganizada e complementada com os valores nominais de gráficos do PNPG.
- **Cobertura:** 2002 a 2025, 27 UFs; no artigo usa-se UF = MG (mestrado, doutorado e pós-doutorado).
- **Abas:** `Leia-me`, `Parametros` (vigências dos valores), `Valores_por_Ano`, `Base_Bolsas` (1.932 linhas: ano, região, UF, modalidade, quantidade, valor mensal e total mensal), `Resumo_Brasil`, `Matriz_UF_Ano`, `Investimento_CAPES` e `Outras_Modalidades`.
- **Observações:** a base é agregada por UF, modalidade e ano. O total anual em MG é **estimado** (cotas × valor × 12). Os valores anteriores a 2008 vêm de gráficos, não de atos normativos, e por isso o artigo inicia a série da CAPES em junho de 2008.

### Séries econômicas e atos normativos

- **IPCA, INPC e salário mínimo:** baixados pelo próprio notebook da API do Sistema Gerenciador de Séries Temporais (SGS) do Banco Central (séries 433, 188 e 1619). Não estão versionados no repositório e exigem acesso à internet na execução.
- **Valores mensais oficiais e datas de reajuste:** transcritos de portarias, deliberações e tabelas oficiais da CAPES, do CNPq e da FAPEMIG e registrados no notebook, com fonte e qualificação de cada data. Estão listados nas referências do artigo.

---

## Notebook: `script_bolsas.ipynb`

Notebook único, pensado para o Google Colab, com código e narrativa analítica. Contém saídas de execução. Está organizado em cinco partes:

| Parte | Conteúdo |
|---|---|
| **A. Pipeline de dados** | Leitura das três bases, descarte de colunas pessoais, download de IPCA, INPC e salário mínimo, construção das séries mensais nominal, real e em salários mínimos, identificação dos reajustes, painéis de quantidade e gráficos |
| **B. Análise exploratória (EDA)** | Qualidade dos dados, estatísticas descritivas, distribuições, atípicos (cercas de Tukey e escore z robusto), séries temporais, correlações, quantidades e reajustes |
| **C. Modelagem** | Medidas de perda de poder de compra na janela comum; inferência por decisão (bootstrap, Wilcoxon exato, Clopper-Pearson, Spearman por permutação, Theil-Sen); sobrevivência (Kaplan-Meier, log-rank, modelo exponencial); regressões complementares com erros-padrão robustos (HC3, HAC); 11 cenários de sensibilidade; validação fora da amostra (leave-one-event-out e origem móvel); figuras e tabelas no formato do artigo |
| **D. Diagnóstico** | Diagnóstico inicial, limitações e ajustes ao plano original |
| **E. Exportação** | Consolidação das tabelas em `resultados_etapa2.xlsx` e compactação de tabelas e gráficos |

As quatro hipóteses do artigo (H1 corrosão do poder de compra, H2 rigidez nominal, H3 reposição insuficiente, H4 federal × estadual) são testadas nas seções 23.5 a 23.7.

### Parâmetros principais

Definidos no topo da Parte B: `ALFA = 0.05`, `LAGS_HAC = 24`, `JANELA_COMUM_INICIO = "2013-04"` e `SEMENTE = 42`. A variável `AUTO_EXECUTAR` (seção 2) controla se o pipeline roda sozinho ao executar a célula.

### Como reproduzir

1. Abra `script_bolsas.ipynb` no Google Colab (ou em Jupyter local).
2. Coloque os três arquivos de dados no mesmo diretório de execução (no Colab, em `/content` ou no Google Drive). O notebook procura as bases pelo nome e, no Colab, abre o botão de envio se não as encontrar.
3. Execute as células em ordem. A célula A.21 baixa as séries do Banco Central e processa as bases (leva alguns minutos).
4. Os resultados são gravados em `dados/` (tabelas CSV, figuras PNG/PDF e `resultados_etapa2.xlsx`). As tabelas e figuras do artigo são geradas por este notebook.

Bibliotecas: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `openpyxl` e `requests`. O artigo foi produzido com Python 3.13, pandas 2.2.3, numpy 2.4.6, scipy 1.16.3, matplotlib 3.10.0 e seaborn 0.13.2.

> **Nota:** o notebook menciona que parte das funções é exportada para `bolsas_pipeline.py` e testada em `tests/`. Esses arquivos não fazem parte deste repositório; o notebook é autossuficiente para reproduzir os resultados.

---

## Artigo: `artigo_bolsas.docx`

Artigo em formato **IMRaD**, nas normas ABNT, com resumo, 8 figuras, 10 tabelas e 3 quadros. Principais resultados:

- Na janela comum (abril de 2013 a outubro de 2026), as bolsas federais de mestrado e doutorado perderam cerca de um terço do valor real; em salários mínimos, a queda é maior, e todas as agências perdem.
- Os intervalos entre reajustes foram longos: 118 meses para CNPq e CAPES e 104 meses para a FAPEMIG, de 2013 a 2021, com reajustes mais frequentes na FAPEMIG a partir de 2021.
- Há apenas **sete decisões de reajuste independentes**, o que limita a potência dos testes. A diferença entre agências federais e estadual não é estatisticamente distinguível, embora tenha a direção esperada.
- O artigo inclui a declaração de uso de inteligência artificial generativa (Apêndice A).

Todas as referências bibliográficas e URLs que foram utilizadas para dar maior veracidade ao trabalho foram expostas nas referências bibliográficas do artigo.

---

## Limitações e cuidados no uso dos dados

- Valores mensais de CNPq e FAPEMIG são **inferidos** a partir de totais anuais e conferidos com tabelas oficiais; a base de pagamentos e a tabela oficial divergem nos totais de doutorado (provável adicional de taxa de bancada).
- A FAPEMIG informa valor **previsto**, e a base tem lacunas de registros entre 2019 e 2021.
- A linha-base da FAPEMIG em 2013 é **reconstruída** (valores de 11/2021 divididos por 1,25); há cenários de sensibilidade para essa premissa.
- O escopo é Minas Gerais; as conclusões não se generalizam a outras unidades da federação.

### Proteção de dados pessoais

O arquivo `bolsas-cotas-concedidas.csv` é distribuído como publicado pelo Estado de Minas Gerais e **contém a coluna `bolsista` com nomes de pessoas**. O notebook nunca lê essa coluna (ela é descartada na leitura, em conformidade com a LGPD). Antes de tornar o repositório público, recomenda-se remover essa coluna do arquivo publicado. A reprodução dos resultados não é afetada.

---

## Licença

*Uso público.* 

## Como citar

*(GONÇALVES, 2026)*
GONÇALVES, Gustavo Teixeira Costa. Poder de compra das bolsas de pesquisa do CNPq, da CAPES e da FAPEMIG em Minas Gerais. 2026. Artigo (Graduação em Ciências Econômicas) – Universidade Federal de Juiz de Fora, Juiz de Fora, 2026

## Autoria

Artigo e código desenvolvidos como trabalho de economia da disciplina "Introdução a Modelagem Econômica e Ciência de Dados". O desenvolvimento do código e a redação foram assistidos por ferramentas de inteligência artificial generativa, conforme a declaração do Apêndice A do artigo. As IAs de LLM, como Chatgpt e Claude foram utilizados para a construção dos dados e adequação da escrita nas normas ABNT. As decisões metodológicas, a conferência das fontes oficiais e a interpretação dos resultados são de responsabilidade do autor.

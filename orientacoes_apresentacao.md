# Orientações para Apresentação — Etapa 1 (Integrante 1)

**Trabalho Final de Processamento Digital de Imagens (PDI)**  
**Tema:** Detecção de Linhas de Cultivo (Dataset CRDLD v3.0)

> **Objetivo deste roteiro:** organizar, passo a passo, o que foi desenvolvido até o momento na Frente 1 (Etapas 2, 3 e 4), quais decisões técnicas tomamos, quais números e imagens mostrar na apresentação e como responder a perguntas comuns.

---

## 1. Abertura — Contexto e Papel da Frente 1

**Como explicar:**
- Nosso trabalho aborda a detecção de linhas de cultivo em lavouras reais usando técnicas clássicas de **Processamento Digital de Imagens (PDI)**, sem depender de ajuste manual de parâmetros para cada imagem.
- O desafio principal é que imagens de campo variam muito em iluminação, sombra, estágio de crescimento, textura de solo (pedras e palhada) e presença de ervas daninhas.
- A **Frente 1** ficou responsável por preparar uma base sólida, rastreável e reproduzível: curadoria do subconjunto e das anotações, análise de espaços de cor e índices de vegetação, pré-processamento e entrega de uma interface padronizada (`uint8`, `0` a `255`) para as etapas seguintes de segmentação (**Integrante 2**) e extração/avaliação geométrica (**Integrante 3**).

---

## 2. Passo 1 — Ambiente, Dataset Base e Curadoria do Subconjunto

**O que foi feito:**
- Criamos um ambiente virtual isolado (`.venv`, Python 3.13) com `numpy`, `opencv-python` e `matplotlib`.
- Clonamos localmente o repositório oficial **CRDLD v3.0** (`JunfengGaolab/CropRowDetection`) em `Dataset/CropRowDetection` (mantido fora do Git via `.gitignore` para não pesar o repositório).
- Selecionamos um subconjunto estratificado de **15 imagens RGB** (`.png`, `1280 × 720 px`), renomeadas de forma padronizada em `data/raw/` como `Imagem_0.png` a `Imagem_14.png`:
  - **8 imagens de milho** (`maize`) — solo com palhada seca;
  - **7 imagens de beterraba-açucareira** (`sugar_beet`) — solo pedregoso;
  - Todas com exatamente **5 linhas de cultivo anotadas** no *ground truth*.
- Classificamos as 15 imagens em **4 níveis de dificuldade** na tabela de rastreabilidade ([`data/rastreabilidade_imagens.md`](data/rastreabilidade_imagens.md), `.csv` e `.json`):
  - **Baixa / Referência (4):** `Imagem_2`, `4`, `7`, `10` (casos base para calibração);
  - **Baixa–Média / Média (5):** `Imagem_0` (baixa luz/palhada), `Imagem_3` (falhas), `Imagem_5` (trilha de pneu), `Imagem_8` (daninha grande isolada), `Imagem_9`;
  - **Alta (4):** `Imagem_1` (mudas muito pequenas na palhada), `Imagem_6` (curvatura e cerca viva ao fundo), `Imagem_11` (daninhas moderadas), `Imagem_13` (sol forte, sombras projetadas e brilho especular);
  - **Muito Alta / Extremos (2):** `Imagem_12` (tapete denso de ervas daninhas) e `Imagem_14` (sombra frontal do robô/operador + falhas severas).

**Como explicar na apresentação:**
- Destaque que a seleção **não** foi tendenciosa para imagens fáceis: escolhemos propositalmente casos de referência e casos extremos para avaliar onde cada técnica de PDI funciona bem e onde ela encontra limites físicos.
- Ressalte a rastreabilidade: cada `Imagem_X.png` preserva o vínculo exato com o nome original do CRDLD v3.0, permitindo auditoria e reprodutibilidade.

---

## 3. Passo 2 — Loader e Padronização do Ground Truth

**O que foi feito:**
- Implementamos [`src/loader.py`](src/loader.py): carrega qualquer imagem por ID (`0..14`), nome ou caminho usando `cv2.imread(..., cv2.IMREAD_COLOR)` com verificações explícitas (`assert` de leitura, tipo `uint8` e 3 canais), retornando BGR (OpenCV), RGB (Matplotlib), as 5 polilinhas anotadas e utilitários de máscara/sobreposição.
- Implementamos [`src/export_annotations.py`](src/export_annotations.py): extraiu as anotações LabelMe JSON do CRDLD e exportou [`data/annotations/ground_truth_linhas.json`](data/annotations/ground_truth_linhas.json) + [`README.md`](data/annotations/README.md) explicando o formato exato para o Integrante 3.

**Detalhes técnicos que impressionam na explicação:**
- Todas as linhas estão em coordenadas `0-based` `[x, y]` (origem no canto superior esquerdo), ordenadas da **base da imagem** (próximo à câmera) para o **topo** (horizonte), com rótulos espaciais (`center_row`, `left_row_1/2`, `right_row_1/2`).
- Algumas linhas são retas (2 pontos, `"line"`) e outras são polilinhas (3 a 4 pontos, `"linestrip"`) acompanhando perspectiva/curvatura.
- Ao inspecionar os dados, detectamos que **5 imagens (`IDs 8, 9, 11, 12, 14`)** têm pontos originais levemente fora das bordas (ex.: `y = -0.5` ou `x = 1280.4`). Por isso exportamos tanto `"points"` (original) quanto `"points_clipped"` (recortado para `[0, 1279] × [0, 719]`).
- Como o JSON consolidado tem poucos KB e está versionado no Git, o Integrante 3 consegue calcular as métricas finais sem precisar baixar o dataset de ~350 MB.

**Visual recomendado para mostrar:**
- [`data/processed/preview_gt_2.png`](data/processed/preview_gt_2.png) — mostra RGB original, 5 linhas do GT bem alinhadas (linha central em vermelho) e a máscara binária de `6 px`.

---

## 4. Passo 3 — Análise de Espaços de Cor: RGB, HSV e Lab

**O que foi feito:**
- Implementamos [`src/color_histograms.py`](src/color_histograms.py), convertendo as 15 imagens para **RGB**, **HSV** e **CIE Lab** respeitando as faixas `uint8` do OpenCV:
  - **RGB:** `R`, `G`, `B` em `[0, 255]`;
  - **HSV:** `H` em `[0, 179]` (1 unidade = 2 graus, verde ~`35–85`), `S` e `V` em `[0, 255]`;
  - **Lab:** `L*`, `a*`, `b*` em `[0, 255]` (eixo neutro em `128`; em `a*`, `< 128` é verde e `> 128` é vermelho; em `b*`, `< 128` é azul e `> 128` é amarelo).
- Geramos 15 painéis em `data/processed/histograms/` com os 9 histogramas separados por canal, sobrepondo a distribuição global, os pixels sobre a faixa das linhas GT e as regiões escuras/sombra (`V < 60`), além de calcular o **índice de separabilidade de Fisher** entre GT e fundo.

**Principais conclusões e números para citar:**
- **`Lab a*`** foi o melhor canal individual em **13 das 15 imagens** (`Fisher médio = 0,3419`), seguido por `Lab b*` (`0,2342`), `HSV H` (`0,1455`) e `HSV S` (`0,1437`).
- Canais acoplados à luminância (`RGB R/G/B`, `HSV V` e `Lab L*`) tiveram desempenho muito baixo (todos `≤ 0,059`), porque solo, vegetação e sombras se sobrepõem fortemente em brilho.
- **Por que `Lab a*` se destacou?** Porque desacopla crominância (eixo verde–vermelho) da luminância (`L*`).

**Visuais recomendados para mostrar:**
- [`data/processed/histograms/hist_Imagem_2.png`](data/processed/histograms/hist_Imagem_2.png) — mostra claramente a distribuição bimodal no canal `Lab a*` (pico verde da cultura `< 128` bem separado do pico do solo `> 128`), enquanto `R`, `G` e `B` se sobrepõem quase totalmente.
- [`data/processed/histograms/hist_Imagem_14.png`](data/processed/histograms/hist_Imagem_14.png) — mostra o caso extremo da sombra frontal: no mapa `Lab a*`, a sombra praticamente some e a muda dentro da sombra continua destacada em verde; já no HSV, a sombra azulada distorce `H` (`~105`) e eleva artificialmente a saturação `S`.

---

## 5. Passo 4 — Índices de Vegetação (ExG) e Normalização `uint8`

**O que foi feito:**
- Implementamos [`src/vegetation_indices.py`](src/vegetation_indices.py) calculando em ponto flutuante (`float32`) para evitar *overflow*/truncamento de `uint8`:
  - **ExG (*Excess Green*):** a partir do RGB normalizado $r = R/(R+G+B)$, $g = G/(R+G+B)$, $b = B/(R+G+B)$ — tratando explicitamente o caso $R+G+B = 0$ para evitar divisão por zero — calculamos $\text{ExG} = 2g - r - b$ (faixa `[-1, +2]`).
  - **`Lab -a*` (`255 - a*`):** inversão do canal `a*` para que valores maiores indiquem vegetação mais verde (mesma polaridade do ExG).
- Criamos a função explícita `normalize_to_uint8(array, method=...)` com três modos documentados:
  - `"minmax"`: escala linear `[min, max] -> [0, 255]`;
  - `"percentile"` *(padrão `1%–99%`)*: recorta outliers (ex.: reflexos especulares) antes de escalar para `[0, 255]`, melhorando o aproveitamento da faixa dinâmica;
  - `"fixed"`: usa limites fixos calibrados entre imagens.

**Principais conclusões e números para citar:**

Separabilidade média (Fisher, GT vs. fundo) nas 15 imagens:

| Mapa / Canal | Fisher médio | Observação |
| :--- | :---: | :--- |
| **`Lab -a*` (`u8`, percentile)** | **0,3444** | Melhor em 14 de 15 imagens |
| **`ExG` (`u8`, percentile)** | **0,2895** | Superou `ExG float` bruto (`0,2721`) por suprimir outliers extremos |
| `HSV H` | 0,1455 | Sensível a sombras azuladas |
| `HSV S` | 0,1437 | Elevado artificialmente em áreas de sombra |

- **Destaque interessante:** na `Imagem_13` (sol forte e brilho especular), o `ExG` (`0,133`) superou o `Lab -a*` (`0,108`); já na `Imagem_14` (sombra frontal), o `Lab -a*` (`0,171`) superou o `ExG` (`0,120`). Manter ambos como candidatos na pipeline é uma decisão tecnicamente rica para o estudo de ablação do grupo.

**Visual recomendado para mostrar:**
- [`data/processed/vegetation_indices/indices_Imagem_14.png`](data/processed/vegetation_indices/indices_Imagem_14.png) — comparação direta entre `ExG`, `Lab -a*`, `HSV H` e `HSV S` diante da sombra frontal.

---

## 6. Passo 5 — Pré-processamento: Suavização e Contraste

**O que foi feito:**
- Implementamos [`src/preprocessing.py`](src/preprocessing.py) comparando, sobre os mapas normalizados em `uint8` (`exg` nas 15 imagens e `lab_neg_a` no subconjunto representativo):
  - **Suavização espacial:** `GaussianBlur` e `medianBlur` com kernels `3×3`, `5×5` e `7×7`;
  - **Realce de contraste:** `equalizeHist` (global) e `CLAHE` (`clipLimit` `2.0` e `4.0`, grade `8×8`).
- Medimos tanto a separabilidade (**Fisher**) quanto a amplificação de ruído no fundo (`σ_fundo`) e nas sombras (`σ_sombra`), salvando painéis antes e depois em `data/processed/preprocessing/`.

### 1) Suavização espacial (benefício claro)
- Em **`ExG`** (15 imagens): Original (`Fisher = 0,2895`, `σ_fundo = 48,06`) melhorou para **Gauss `5×5`** (`Fisher = 0,3100`, `σ_fundo = 46,34`) e **Mediana `5×5`** (`Fisher = 0,3058`, `σ_fundo = 45,65`).
- Em **`Lab -a*`** (subconjunto): Original (`0,2289`, `σ_fundo = 56,89`) melhorou para **Gauss `5×5`** (`0,2441`, `σ_fundo = 54,92`).
- **Análise visual** ([`smooth_exg_Imagem_0.png`](data/processed/preprocessing/smooth_exg_Imagem_0.png)): o **Gaussiano `5×5`** oferece o melhor equilíbrio — reduz a textura de palhada preservando mudas finas de milho no horizonte, enquanto a Mediana `7×7` tende a erodir/atenuar folhas muito estreitas.

### 2) Realce de contraste — HistEq e CLAHE (não recomendado aqui)
Tanto a equalização global quanto o CLAHE amplificaram fortemente o ruído no solo e nas áreas de sombra, degradando a separabilidade:
- Em **`Lab -a*`**: `Base + G5` (`Fisher = 0,2441`, `σ_fundo = 54,92`, `σ_sombra = 45,20`) caiu para `HistEq` (`0,2090`; `σ_fundo = 73,08`; `σ_sombra = 66,88`), `CLAHE 2.0` (`0,2011`; `σ_fundo = 60,26`) e `CLAHE 4.0` (`0,1714`; `σ_fundo = 66,82`).
- Na **`Imagem_14`** ([`contrast_lab_neg_a_Imagem_14.png`](data/processed/preprocessing/contrast_lab_neg_a_Imagem_14.png)): o ruído na sombra saltou de `σ = 17,8` para `47,5` (`HistEq`) e `46,8` (`CLAHE 4.0`), transformando a sombra uniforme em granulado claro que engole a planta.
- Na **`Imagem_0`** ([`contrast_exg_Imagem_0.png`](data/processed/preprocessing/contrast_exg_Imagem_0.png)): o ruído de palhada no fundo praticamente dobrou com `HistEq` (`σ_fundo` de `35,7` para `72,6`).

> **Conclusão fundamentada:** após a normalização por percentil (`1%–99%`) de um mapa de índice de vegetação já bem separado, equalizar o histograma força o espalhamento da distribuição do solo/sombra (que ocupa a maior parte da imagem), prejudicando a etapa seguinte de limiarização.

### Configuração recomendada entregue para Thresholding e Morfologia
- **Mapa candidato principal:** `lab_neg_a` (com `exg` como baseline comparativo);
- **Normalização:** `percentile` (`1%–99%`) → `uint8` `[0, 255]`;
- **Suavização:** `GaussianBlur 5×5`;
- **Realce de contraste:** desabilitado (`"none"`).

---

## 7. Passo 6 — Interface de Integração com os Integrantes 2 e 3

**Como explicar o fechamento da sua parte:**
- Entregamos um contrato de código limpo e tipado:
  - **Integrante 1 → Integrante 2:** chamada única `preprocess_image(image_bgr, PreprocessConfig(...)) -> result.processed_u8` (matriz `720 × 1280`, `uint8`, valores em `[0, 255]`), pronta para testar Otsu, thresholding adaptativo e morfologia matemática.
  - **Integrante 1 → Integrante 3:** [`data/annotations/ground_truth_linhas.json`](data/annotations/ground_truth_linhas.json) e `rastreabilidade_imagens.csv/.json` prontos para o cálculo automático das métricas finais (erro angular, deslocamento transversal e taxa de detecção).

---

## 8. Perguntas Prováveis do Professor e Respostas Curtas

1. **Por que converter para `float32` antes de calcular o ExG?**  
   Porque em `uint8` ocorrem *overflow* (ex.: `2*G` passa de `255`) e truncamento de valores negativos (`2g - r - b` pode ser negativo no solo). Em `float32` preservamos toda a precisão da razão $R/(R+G+B)$ e só quantizamos para `uint8` ao final, com normalização explícita.

2. **Por que vocês testaram HistEq/CLAHE e decidiram não usar no pipeline final?**  
   Porque em imagens agrícolas o solo/palhada representa a maioria dos pixels. A equalização estica justamente essa região majoritária de fundo e sombras, elevando o desvio-padrão do fundo (até `+167%` na sombra da `Imagem_14`) e reduzindo a margem limpa para o thresholding de Otsu. A normalização por percentil (`1%–99%`) já aproveitou a faixa `[0, 255]` sem amplificar ruído.

3. **Por que `Lab -a*` superou o ExG na maioria das imagens?**  
   Porque no espaço CIE Lab a crominância (eixo verde–vermelho `a*`) é separada da luminosidade (`L*`), tornando o canal mais estável a variações bruscas de sombra (como na `Imagem_14`). Ainda assim, mantivemos o ExG como baseline pois ele se mostrou ligeiramente superior sob reflexo especular intenso (`Imagem_13`).

4. **O que acontece na `Imagem_12` (infestação densa de ervas daninhas)?**  
   É o limite físico da segmentação puramente baseada em cor: como as daninhas têm pigmentação verde muito semelhante à do milho, tanto ExG quanto `Lab -a*` realçam ambas. Por isso registramos esse caso como *Muito Alta (Extremo)* — ele mostra que apenas cor não basta e justifica o uso posterior de morfologia e restrições geométricas/perspectiva (Integrantes 2 e 3).

---

## 9. Sequência Sugerida de Slides / Telas (3 a 5 minutos)

1. **Slide 1:** Estrutura do projeto + 15 imagens em 4 níveis de dificuldade (tabela resumida + exemplo de [`preview_gt_2.png`](data/processed/preview_gt_2.png)).
2. **Slide 2:** Análise de espaços de cor ([`hist_Imagem_2.png`](data/processed/histograms/hist_Imagem_2.png) e [`hist_Imagem_14.png`](data/processed/histograms/hist_Imagem_14.png)), destacando o desempenho do canal `Lab a*` vs. RGB/HSV.
3. **Slide 3:** Índices de vegetação ([`indices_Imagem_14.png`](data/processed/vegetation_indices/indices_Imagem_14.png) + ranking Fisher: `Lab -a* 0,344 > ExG 0,290 >> HSV H/S ~0,145`).
4. **Slide 4:** Pré-processamento — suavização ([`smooth_exg_Imagem_0.png`](data/processed/preprocessing/smooth_exg_Imagem_0.png)) e por que descartamos HistEq/CLAHE ([`contrast_lab_neg_a_Imagem_14.png`](data/processed/preprocessing/contrast_lab_neg_a_Imagem_14.png)).
5. **Slide 5:** Encerramento — interface `uint8` entregue para o Integrante 2 e `ground_truth_linhas.json` entregue para o Integrante 3.
